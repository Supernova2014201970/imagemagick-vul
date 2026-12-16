### 1. 标题

ImageMagick PerlMagick: `CLONE` 遍历进程级 `magick_registry` 与并发 `DESTROY` 的 refcount 检查-删除-销毁竞争，导致对已释放 `Image` 调用 `ReferenceImage` 的 use-after-free。

### 2. 缺陷类型

`use-after-free`（同时是一个 `data race` + `atomicity violation`）。

- RAPID 报告类型：`race_detection`（HB / LockSet / WCP / SyncPreserving）与 `atomicity_violation`（RegionTrack / Velodrome）；崩溃点表现为 UAF。
- 本仓属于 Perl XS 绑定，并发来自 Perl `ithreads`（每线程独立解释器，但共享进程级 C 静态数据）。

### 3. 严重性

**critical**。

定级理由：真实并发交错下会释放 `Image` 之后仍被 `ReferenceImage` 解引用（读 `image->signature`），实测在全部 3 个 s2 运行种子上触发断言失败并 abort 解释器，最坏情况为堆损坏或静默读取错误 `Image`；触发无需违反任何 API 约定，只要 `threads->create` 与对象回收并发即可。

### 4. 涉及变量 / 资源

- `magick_registry` — `PerlMagick/Magick.xs:571-572`（定义）/ `Magick.xs:2439`（BOOT 中创建）— `SplayTreeInfo *` 进程级静态指针 — 无跨调用锁；其内部 `splay_tree->semaphore` 只保证单次调用原子。
- `splay_tree->next`（迭代游标）— `MagickCore/splay-tree.c:1472-1480`（`ResetSplayTreeIterator`）、`splay-tree.c:769-795`（`GetNextKeyInSplayTree`）— 普通字段 — 单次读写受 `splay_tree->semaphore` 保护，但跨多次调用不保护。
- 节点值 `*p`（即注册表中的 `Image *`）— `Magick.xs:3210-3214` — 指针 — 无生命周期同步。
- `image->reference_count` — `MagickCore/image.c:1541-1556`（读）、`image.c:2122-2133`（`ReferenceImage` 自增）、`image.c:1195-1198`（`DestroyImage` 自减）— `ssize_t` 普通字段 — 单次 ++/-- 受 `image->semaphore` 保护，但 `==1` 决策使用的是过期读。
- `image->signature` — `MagickCore/image.c:1191`、`image.c:2127`、`image.c:1225` — 普通字段（魔数）— 无保护；`DestroyImage` 末尾写成 `~MagickCoreSignature` 并释放内存。
- `Image *image` 所指向的堆内存 — `MagickCore/image.c:1226`（`RelinquishMagickMemory`）— 指针/内存块 — 无保护。

### 5. 触发位置（file:line，经真实源码比对 + 代码片段）

#### 5.1 全局注册表定义（进程级共享）

```
PerlMagick/Magick.xs (真实源码)
 571 | static SplayTreeInfo
 572 |   *magick_registry = (SplayTreeInfo *) NULL;
```

在 `BOOT` 段创建（`Magick.xs:2439`），`UNLOAD` 段销毁（`Magick.xs:2446-2447`）。所有 ithread 共享这一个 SplayTree。

#### 5.2 入表宏 `AddImageToRegistry`

```
PerlMagick/Magick.xs (真实源码)
  93 | #define AddImageToRegistry(sv,image) \
  94 | { \
  95 |   if (magick_registry != (SplayTreeInfo *) NULL) \
  96 |     { \
  97 |       (void) AddValueToSplayTree(magick_registry,image,image); \
  98 |       (sv)=newSViv(PTR2IV(image)); \
  99 |     } \
 100 | }
```

`AddImageToRegistry` 在 `new`/`Read`/`Clone` 等多种对象创建路径调用（如 `Magick.xs:2654/2747/2895/3071/3168/3290` 等，见 Grep 结果），与 `CLONE` 的迭代、`DESTROY` 的删除并发。

#### 5.3 出表宏 `DeleteImageFromRegistry`（check-then-act）

```
PerlMagick/Magick.xs (真实源码)
 102 | #define DeleteImageFromRegistry(reference,image) \
 103 | { \
 104 |   if (magick_registry != (SplayTreeInfo *) NULL) \
 105 |     { \
 106 |       if (GetImageReferenceCount(image) == 1) \
 107 |        (void) DeleteNodeByValueFromSplayTree(magick_registry,image); \
 108 |       image=DestroyImage(image); \
 109 |       sv_setiv(reference,0); \
 110 |     } \
 111 | }
```

第 106 行读取引用计数并判定 `==1`（check），第 107 行删除注册表节点，第 108 行 `DestroyImage` 递减计数并在归零时释放内存（act）。`==1` 的判定与随后的删除/销毁是两个独立步骤，中间没有锁跨越。

#### 5.4 `DESTROY` 入口（触发 `DeleteImageFromRegistry`）

```
PerlMagick/Magick.xs (真实源码)
 3809 | void
 3810 | DESTROY(ref)
 ...
 3864 |       case SVt_PVMG:
 3865 |       {
 3866 |         Image
 3867 |           *image;
 ...
 3872 |         image=INT2PTR(Image *,SvIV(reference));
 3873 |         if (image != (Image *) NULL)
 3874 |           DeleteImageFromRegistry(reference,image);
```

用户 `undef $obj` 或标量作用域结束时，Perl 调用该 `DESTROY`，进入 `DeleteImageFromRegistry`。

#### 5.5 `CLONE` 入口（迭代注册表 + `ReferenceImage`）

```
PerlMagick/Magick.xs (真实源码)
 3198 | void
 3199 | CLONE(ref,...)
 3200 |   SV *ref;
 3201 |   CODE:
 3202 |   {
 3203 |     PERL_UNUSED_VAR(ref);
 3204 |     if (magick_registry != (SplayTreeInfo *) NULL)
 3205 |       {
 3206 |         register Image
 3207 |           *p;
 3208 | 
 3209 |         ResetSplayTreeIterator(magick_registry);
 3210 |         p=(Image *) GetNextKeyInSplayTree(magick_registry);
 3211 |         while (p != (Image *) NULL)
 3212 |         {
 3213 |           ReferenceImage(p);
 3214 |           p=(Image *) GetNextKeyInSplayTree(magick_registry);
 3215 |         }
 3216 |       }
 3217 |   }
```

`CLONE` 每创建一个新 ithread 就调用一次：重置迭代游标 → 循环取下一个节点 `p` → 对 `p` 调 `ReferenceImage`。整个“迭代-引用”复合序列没有任何跨调用锁。

#### 5.6 callee：迭代游标共享字段

```
MagickCore/splay-tree.c (真实源码)
 769 | MagickExport const void *GetNextKeyInSplayTree(SplayTreeInfo *splay_tree)
 ...
 784 |   LockSemaphoreInfo(splay_tree->semaphore);
 785 |   SplaySplayTree(splay_tree,splay_tree->next);
 786 |   splay_tree->next=(void *) NULL;
 787 |   node=splay_tree->root->right;
 ...
 794 |   UnlockSemaphoreInfo(splay_tree->semaphore);
```

```
MagickCore/splay-tree.c (真实源码)
1472 | MagickExport void ResetSplayTreeIterator(SplayTreeInfo *splay_tree)
 ...
1478 |   LockSemaphoreInfo(splay_tree->semaphore);
1479 |   splay_tree->next=GetFirstSplayTreeNode(splay_tree);
1480 |   UnlockSemaphoreInfo(splay_tree->semaphore);
```

`splay_tree->next` 是共享迭代游标：per-call 信号量让每次 `GetNextKey`/`Reset` 自身原子，但游标在两次调用之间仍可被另一线程的重置/推进覆盖，且不保护 `p` 指向的 `Image` 的生命周期。

#### 5.7 callee：`ReferenceImage` 先断言签名再加计数

```
MagickCore/image.c (真实源码)
2122 | MagickExport Image *ReferenceImage(Image *image)
2123 | {
2124 |   assert(image != (Image *) NULL);
2125 |   if (image->debug != MagickFalse)
2126 |     (void) LogMagickEvent(TraceEvent,GetMagickModule(),"...");
2127 |   assert(image->signature == MagickCoreSignature);
2128 |   LockSemaphoreInfo(image->semaphore);
2129 |   image->reference_count++;
2130 |   UnlockSemaphoreInfo(image->semaphore);
2131 |   return(image);
2132 | }
```

第 2127 行在加锁之前读取 `image->signature`；若 `image` 已被 `DestroyImage` 释放，即为 UAF。

#### 5.8 callee：`DestroyImage` 在归零时释放内存

```
MagickCore/image.c (真实源码)
1194 |   destroy=MagickFalse;
1195 |   LockSemaphoreInfo(image->semaphore);
1196 |   image->reference_count--;
1197 |   if (image->reference_count == 0)
1198 |     destroy=MagickTrue;
1199 |   UnlockSemaphoreInfo(image->semaphore);
1200 |   if (destroy == MagickFalse)
1201 |     return((Image *) NULL);
 ...
1225 |   image->signature=(~MagickCoreSignature);
1226 |   image=(Image *) RelinquishMagickMemory(image);
1227 |   return(image);
```

```
MagickCore/image.c (真实源码)
1541 | MagickExport ssize_t GetImageReferenceCount(Image *image)
 ...
1551 |   LockSemaphoreInfo(image->semaphore);
1552 |   reference_count=image->reference_count;
1553 |   UnlockSemaphoreInfo(image->semaphore);
1554 |   return(reference_count);
```

`GetImageReferenceCount` 只在加锁瞬间读取，返回后计数可能已变；`DeleteImageFromRegistry:106` 据此 `==1` 判定后，`DestroyImage` 再次无视外部状态地把计数减到 0 并 `RelinquishMagickMemory`。

### 6. 并发参与方·调用栈

### T1：新 ithread（触发 `CLONE`）

- 创建点：用户 Perl 代码 `threads->create { ... }`。Perl 在把解释器克隆进新 ithread 时回调该模块的 `CLONE`。
- 调用链：`threads->create` → Perl internals 调 `CLONE@PerlMagick/Magick.xs:3199` → `ResetSplayTreeIterator(magick_registry)@Magick.xs:3209` → 循环 `GetNextKeyInSplayTree@Magick.xs:3210/3214` → `ReferenceImage(p)@Magick.xs:3213` → `ReferenceImage@MagickCore/image.c:2122`（读 `p->signature` @ image.c:2127）。
- 持锁情况：不持任何注册表/Image 生命周期锁；只依赖 SplayTree/Image 的 per-call 信号量。

### T2：回收对象的 ithread（触发 `DESTROY`）

- 创建点：任意已有 ithread，其 Perl 标量 `undef` 或离开作用域。
- 调用链：`undef $obj` / 作用域结束 → `DESTROY@PerlMagick/Magick.xs:3810`（PVMG 分支 :3864）→ `DeleteImageFromRegistry@Magick.xs:102` → `GetImageReferenceCount(image)@Magick.xs:106` → `DeleteNodeByValueFromSplayTree@Magick.xs:107` → `DestroyImage(image)@Magick.xs:108 → image.c:1182`（`RelinquishMagickMemory` @ image.c:1226）。
- 持锁情况：每步只有 callee 内部短锁，不持跨步骤锁。

此外还有 T3（对象创建）：`new`/`Read`/`Clone` → `AddImageToRegistry@Magick.xs:93` → `AddValueToSplayTree@Magick.xs:97`，与 T1 的迭代在 `magick_registry` 上竞争（locId 1001）。

> 说明：PerlMagick 采用 Perl ithreads（每个线程独立解释器），不是 POSIX 线程；但 `magick_registry` 及其指向的 `Image *` 是进程级静态数据，被所有解释器共享，故仍然是真正的多线程竞争。

### 7. 线程交错时序

| step | T1 (CLONE 迭代) | T2 (DESTROY 销毁) |
|---|---|---|
| 1 | `GetNextKeyInSplayTree` 返回 p（游标指向节点 N 的 `Image *`）@ Magick.xs:3210/3214 | |
| 2 | | `GetImageReferenceCount(p) == 1` 判定为真（check，过期读）@ Magick.xs:106 |
| 3 | | `DeleteNodeByValueFromSplayTree(registry,p)` 释放节点 N @ Magick.xs:107 |
| 4 | | `DestroyImage(p)`：refcount 1→0，写 `p->signature=~Sig` 并 `RelinquishMagickMemory(p)` @ image.c:1196/1225/1226 |
| 5 | `ReferenceImage(p)`：在 `image.c:2127` 读已释放的 `p->signature` → 断言失败 / 堆损坏 | |

关键点：步骤 2 的 `==1` 判定与步骤 4 的销毁之间没有 happens-before；CLONE 在步骤 1 已经拿到 `p`，步骤 5 的解引用晚于步骤 4 的释放。

### 8. 真实世界触发方式

- 部署形态：使用 Perl `ithreads`（`use threads`）并发调用 `Image::Magick` 的 Perl 程序。这正是该绑定提供 `CLONE` 回调所要支持的目标场景。
- 并发度/负载：至少两个活跃 ithread；一个线程反复 `threads->create`（线程池常见形态），同时另一个线程处理 `Image::Magick` 对象的创建/回收（`undef`、局部变量离开作用域）。
- 配置：只要注册表非空（存在至少一个存活的 `Image::Magick` 对象）即可。无需特定构建或特殊平台；这是默认构建下的正常使用路径。
- 与 `AddImageToRegistry` 的并发同样无需非常规用法：对象创建的 `new`/`Read` 与 `threads->create` 天然并存。
- 触发不依赖“用户违反 API 约定”：库内置 `CLONE` 即表明并发使用是被支持的设计目标。

### 9. 触发后果

- 直接后果：use-after-free。`ReferenceImage` 读取已释放内存中的 `image->signature`，触发 `MagickCore/image.c:2127: ReferenceImage: Assertion image->signature == MagickCoreSignature failed`，解释器 abort（实测 3/3 s2 种子硬 abort）。
- 若断言未启用（如 NDEBUG 构建），则可能继续对已释放内存加锁/自增 `reference_count`，造成堆损坏；若该内存被复用为另一对象，会静默地对错误 `Image` 加引用，导致后续数据损坏或二次释放。
- 对用户可见影响：使用 Perl 多线程处理图片的脚本崩溃、进程退出、数据损坏。与第 3 节 critical 定级自洽。

### 10. 为何非误报

- 是否有跨调用锁 / 原子 / 内存屏障？→ 无。`magick_registry` 是普通静态指针，`Magick.xs` 中无任何用户级互斥锁（Grep 全文件无 `pthread_mutex`/`MUTEX` 包围注册表操作）。SplayTree 的 `splay_tree->semaphore` 与 Image 的 `image->semaphore` 均为 per-call 短锁，只保证单次 `AddValue`/`DeleteNode`/`GetNextKey`/`Reset`/计数 `++`/`--` 原子，不覆盖 `CLONE` 的“迭代-ReferenceImage”复合序列，也不覆盖 `DeleteImageFromRegistry` 的“`==1` 判定 → 删除 → 销毁”序列，更没有让 `p` 在 `ReferenceImage` 之前保持存活的 happens-before。
- 是否上游已串行化（单线程 executor / GIL / 调度器不变量）？→ 否。Perl ithreads 每个解释器独立，`CLONE`/`DESTROY` 可真正并行执行；共享的是进程级 C 静态数据，Perl 不为其提供串行化。
- 是否类型系统/所有权已消解？→ 否。这是 C XS 代码，裸 `Image *` 指针，无生命周期类型约束。
- 是否仅在非默认构建才发生？→ 否。默认构建即触发（实测断言 abort 在默认构建的 s2 种子上复现）。
- 是否为设计容忍的 teardown-only？→ 否。`CLONE` 在正常 `threads->create` 即触发，不是仅进程/线程退出路径；且后果是 UAF/崩溃而非安全回退。

### 11. 修复建议

- 引入一把全局注册表锁（或针对 `magick_registry` 的读写锁），覆盖以下两个复合操作，使其互斥：
  1. `CLONE` 的整个 `ResetSplayTreeIterator + while GetNextKey + ReferenceImage` 循环（`Magick.xs:3209-3215`）；
  2. `DeleteImageFromRegistry` 的 `GetImageReferenceCount==1 → DeleteNodeByValue → DestroyImage` 序列（`Magick.xs:106-108`），以及 `AddImageToRegistry` 的 `AddValue` + `newSViv`（`Magick.xs:97-98`）。
  这样 add/iterate/delete/destroy 相互排除，`CLONE` 在持锁期间拿到的 `p` 不会被并发 DESTROY 释放。
- 更彻底的方案：把“读引用计数→判定→删除→销毁”改成一个由 Image 的 per-image 锁在单次临界区内完成的原子操作（例如在 `DestroyImage` 语义基础上提供 `UnregisterAndDestroy`，在同一锁内检查计数归属并解链），避免依赖外部调用方做 check-then-act。
- 迭代游标改为线程局部：`CLONE` 不应复用共享的 `splay_tree->next`，而应使用局部快照/局部游标（例如先 `GetFirstSplayTreeNode` 得到的本地链），避免与其他线程的迭代互相干扰；或在全局锁内完成整个迭代，使游标共享不构成问题。
- 修复后需重新验证的点：持注册表锁期间不要在持锁状态下回调用户 Perl 代码（避免重入死锁）；确认 `new`/`Read`/`Clone` 等所有 `AddImageToRegistry` 调用点都走上同一把锁；跑到 s2 场景（`threads->create` 与对象 churn 并发）确认不再出现 `image->signature` 断言失败。
- 无论是否修复，至少应在文档中写明线程安全契约（当前 `PerlMagick/README.txt`、`Magick.pm`、`Magick.xs` POD 均无并发说明；Grep 无 `thread`/`CLONE` 文档）。

### 12. RAPID 分析证据

- 命中场景：s2（CLONE churn 与对象 churn 并发），3 个种子 `1351763400982799_s2 / 1351763400982800_s2 / 1351763400982801_s2`。
- 命中算法与计数（见 `06-analysis-results.md` 与各 seed 的 `rapid/*.stdout.txt`）：
  - HB / LockSet / WCP：三 seed 分别报 **20 / 31 / 195** 处竞争（racy_locations 均为 6，locId 1001/1002/1004/1005/1006/1007）。
  - SyncPreserving：**13 / 18 / 78**（SyncPreserving 丢弃了部分可证已同步的对，仍是子集）。
  - RegionTrack：种子 `...9801_s2` 报 **RT-V1 @ SiteID 4002**；Velodrome 同 seed 报原子性违规（unsat transaction count）。
- 样本竞争对（`1351763400982801_s2/rapid/HB.stdout.txt` 逐字）：
  - `Race detected at event 24 : T1|w(0x7f4e15a83048)|1005` — 迭代游标重置/推进（T1 写）
  - `Race detected at event 39 : T2|w(0x7f4e15a83048)|1001` — `AddImageToRegistry` 写注册表（T2）
  - `Race detected at event 44 : T2|w(0x7f4e15a83048)|1002` — `DeleteImageFromRegistry` 写注册表（T2）
  - `Race detected at event 100 : T1|r(0x7f4e08022850)|1006` 与 `event 101 : T1|w(0x7f4e08022850)|1007` — CLONE 读节点 `*p` / `ReferenceImage` 写计数
  - `Race detected at event 104 : T2|w(0x7f4e08022850)|1004` — `DestroyImage` 使 `*image` 失效（T2）→ 与 T1 的 1006/1007 直接构成 UAF 竞争对。
- 多 seed 复现率：分析脚本注入层面 `5/20`（25%）命中该竞争；被选中分析的 3/3 个 s2 种子均以
  `MagickCore/image.c:2127: ReferenceImage: Assertion image->signature == MagickCoreSignature failed` 硬 abort 收尾（s2 trace 在崩溃处截断）。
- locId 反查（`magick_locmap.json`）对齐第 5 节：

| locId | file:line | 变量 / 操作 | 对应正文 |
|---|---|---|---|
| 1001 | Magick.xs:192 | `magick_registry`（`AddImageToRegistry` 写）| 5.2 |
| 1002 | Magick.xs:208 | `magick_registry`（`DeleteImageFromRegistry` 写）| 5.3 |
| 1003 | Magick.xs:203 | `*image`（refcount 读）| 5.3 / 5.8 |
| 1004 | Magick.xs:211 | `*image`（`DestroyImage` refcount 失效）| 5.8 |
| 1005 | Magick.xs:3372 | `magick_registry` 迭代游标重置（`splay_tree->next`）| 5.5 / 5.6 |
| 1006 | Magick.xs:3377 | `*p`（CLONE 读节点）| 5.5 |
| 1007 | Magick.xs:3381 | `*p`（`ReferenceImage` 写 refcount）| 5.5 / 5.7 |
| 4002 | Magick.xs:202 | `DeleteImageFromRegistry` check-then-delete 原子区 | 5.3 |

> 注：`magick_locmap.json` 中 1005-1007、4002 的坐标是插桩版（相对原始源码 `Magick.xs` 有约 +165 行左右的系统偏移）；本报告第 5 节的 `file:line` 已按真实源码 `PerlMagick/Magick.xs` 重新核对于 `CLONE@3199 / Reset@3209 / ReferenceImage@3213 / DeleteImageFromRegistry 宏 @102` 与 `MagickCore/splay-tree.c`、`MagickCore/image.c` 的原始行号，二者语义一致。

### 13. 备注

- 线程安全契约：`PerlMagick/README.txt`、`Magick.pm`、`Magick.xs` 的 POD 均未声明并发语义（Grep 无 `thread`/`CLONE`/`concurren` 文档），属 undocumented；但 `Magick.xs` 明确提供 `CLONE` 回调（`Magick.xs:3199`）以支持 ithreads，表明并发使用是设计目标，因此该缺陷是真实库缺陷而非故意容忍。
- 根因与 F1（`GetList` 每次方法调用重写共享 `Image` 的 `previous`/`next`，`Magick.xs:1041-1046`）同源：PerlMagick 的进程级注册表与共享 `Image` 结构体在跨复合操作上缺少锁。F1 本身在正常使用下为幂等 NULL 重赋值、无释放，被本缺陷（更严重的生命周期路径）吸收。
- 去重来源：本 canonical bug 仅由 `imagemagick-perl` 子系统报告（`merged_from: ["imagemagick-perl/F2"]`），未见跨子系统来源。
- 分析仓基准：`/src/imagemagick @ 13ffeab`。
