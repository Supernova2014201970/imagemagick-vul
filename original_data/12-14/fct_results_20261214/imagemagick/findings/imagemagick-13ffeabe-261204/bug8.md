### 1. 标题

imagemagick: SetImageProperty 对 `image->properties` 的 check-then-create 非原子，多线程并发首次写入互相覆盖导致属性静默丢失并泄漏整棵 splay tree。

### 2. 缺陷类型

**data race**（并发 check-then-create 形式的丢失更新，整体表现为数据竞争；对同一指针槽的非原子读写导致一方新建的 splay tree 不可达）。旁注：RAPID 报为 **race_detection**（HB / WCP / SyncPreserving / LockSet 命中），RegionTrack / Velodrome（atomicity_violation）与 AirLock（deadlock_detection）对本路径均报 0。

### 3. 严重性

**high**。定级理由：并发首写会导致用户显式设置的属性值静默丢失（读者之后再也看不到该属性，属静默正确性损坏），并泄漏整棵 splay tree 及其 key/value 内存；无崩溃、无 RCE，但难以察觉，归为 high。

### 4. 涉及变量 / 资源

- `image->properties` — `MagickCore/image.h:315`（`Image` 结构体的 `*properties` 字段，splay tree 根） / 写入点 `MagickCore/property.c:4022-4024`、使用点 `MagickCore/property.c:4463` — 普通指针字段（splay tree 根） — **无锁保护**：`Image` 结构体虽有 `SemaphoreInfo *semaphore`（`image.h:339-340`），但 `SetImageProperty` 全程不获取它。
- `image->semaphore` — `MagickCore/image.h:339-340` — 对象级互斥信号量（`SemaphoreInfo *`） — 存在但**未被本路径使用**（仅 Image 引用计数、像素缓存等内部路径使用）。
- `Image` 实例本身 — 由两个线程共享，无任何序列化保证；`AcquireImage`/`SetImageProperty` 均在 MagickCore 层，无全局锁。

### 5. 触发位置（file:line，经真实源码比对 + 代码片段）

竞争窗口集中在 `SetImageProperty` 的惰性建树（check-then-create）与随后的写入：

- `MagickCore/property.c:4022` — 线程读取 `image->properties` 是否为 NULL（读指针，无锁）。
- `MagickCore/property.c:4023-4024` — 判断为 NULL 时调用 `NewSplayTree(...)` 新建树并赋回 `image->properties`（写指针，无锁）。此"检查 + 赋值"不是原子操作。
- `MagickCore/property.c:4463-4464` — 最终把 `property/value` 加入 `image->properties` 所指向的树（对树的写入；若指针已被另一线程覆盖，则写入的是已不可达的旧树）。
- 相关同构路径：`MagickCore/property.c:1763-1765`（`GetXMPProperty` 中同样对 `image->properties` 做 check-then-create）——一个 `SetImageProperty` 与一个触发 XMP 惰性填充的 `GetImageProperty` 并发也会触发同一缺陷。

真实源码片段：

```
MagickCore/property.c (真实源码)
4009 | MagickExport MagickBooleanType SetImageProperty(Image *image,
4010 |   const char *property,const char *value,ExceptionInfo *exception)
4011 | {
...
4018 |   assert(image != (Image *) NULL);
4019 |   assert(image->signature == MagickCoreSignature);
4020 |   if (image->debug != MagickFalse)
4021 |     (void) LogMagickEvent(TraceEvent,GetMagickModule(),"%s",image->filename);
4022 |   if (image->properties == (void *) NULL)
4023 |     image->properties=NewSplayTree(CompareSplayTreeString,
4024 |       RelinquishMagickMemory,RelinquishMagickMemory);  /* create splay-tree */
4025 |   if (value == (const char *) NULL)
4026 |     return(DeleteImageProperty(image,property));  /* delete if NULL */
...
4461 |   }
4462 |   /* Default: not an attribute, add as a property */
4463 |   status=AddValueToSplayTree((SplayTreeInfo *) image->properties,
4464 |     ConstantString(property),ConstantString(value));
4465 |   /* FUTURE: error if status is bad? */
4466 |   return(status);
4467 | }
```

对象级 semaphore 的存在（但本路径未使用）：

```
MagickCore/image.h (真实源码)
336 |   volatile ssize_t
337 |     reference_count;   /* image data sharing memory management */
338 | 
339 |   SemaphoreInfo
340 |     *semaphore;
```

同构的 XMP 惰性创建路径：

```
MagickCore/property.c (真实源码)
1763 |       if (image->properties == (void *) NULL)
1764 |         ((Image *) image)->properties=NewSplayTree(CompareSplayTreeString,
1765 |           RelinquishMagickMemory,RelinquishMagickMemory);
...
1782 |               (void) AddValueToSplayTree((SplayTreeInfo *) image->properties,
1783 |                 xmp_namespace,ConstantString(content));
```

### 6. 并发参与方·调用栈

两个线程共享**同一个** `Image` 实例（该实例由 `AcquireImage` 创建，尚未设置任何属性，故 `properties == NULL`），分别调用公共 API `SetImageProperty`。库文档宣称 MagickWand 层"完全线程安全"、整体"thread safe"，多线程共享一个 Image 并写属性是正常用法。

- **T1（应用线程 A / driver worker w0）**：线程由应用用 `pthread_create` 创建（`repro_property_lostupdate.c:12`）→ 进入公共入口 `SetImageProperty@MagickCore/property.c:4009` → 读 `image->properties`（:4022）→ 若 NULL 建树（:4023）→ 末尾 `AddValueToSplayTree(image->properties,...)`（:4463）。**全程不持 `image->semaphore`。**
- **T2（应用线程 B / driver worker w1）**：同样由应用 `pthread_create` 创建（`repro_property_lostupdate.c:12`）→ `SetImageProperty@MagickCore/property.c:4009` → 读 `image->properties`（:4022）→ 建树（:4023）→ `AddValueToSplayTree`（:4463）。**同样不持锁。**

两者均无锁、无 happens-before 边，对 `image->properties` 指针的读与写相互竞争。

### 7. 线程交错时序

| step | T1 (SetImageProperty "k0") | T2 (SetImageProperty "k1") |
|---|---|---|
| 1 | 读 `image->properties` 得 NULL（真）@ property.c:4022 | |
| 2 | | 读 `image->properties` 得 NULL（真）@ property.c:4022 |
| 3 | `image->properties=NewSplayTree()`（树 A）@ property.c:4023-4024 | |
| 4 | | `image->properties=NewSplayTree()`（树 B）@ property.c:4023-4024，**覆盖**指向 A 的指针 |
| 5 | `AddValueToSplayTree(A,"k0")` @ property.c:4463（A 已无引用）| |
| 6 | | `AddValueToSplayTree(B,"k1")` @ property.c:4463 |
| 结果 | "k0" 丢失（写到不可达的树 A），树 A 及其 key/value 泄漏 | 仅 "k1" 保留（slot 指向 B） |

关键中间状态：第 1-4 步之间，`image->properties` 指针被 T2 后写覆盖 T1 刚建的树 A；T1 第 5 步对 A 的写入落在无任何引用的对象上，属丢失更新 + 内存泄漏。

### 8. 真实世界触发方式

- 部署形态：任何多线程应用/服务共享同一个 `Image` 对象（例如一个已解码、尚未设置任何自定义属性的图像，在并行流水线中由多个工作线程分别打标签、写 EXIF 派生属性、写处理元数据）。`ImageMagick` 文档明确鼓励在各自线程中使用算法，MagickWand"完全线程安全"。
- 并发度 / 负载：至少 2 个线程，对同一 `Image` 在其 `properties == NULL` 的**首次**写入窗口内并发调用 `SetImageProperty`（或一个 `SetImageProperty` 与一个会触发 XMP 惰性填充的 `GetImageProperty` 并发）。窗口只存在于对象生命周期的第一次建树，概率随并发首设的线程数与调度竞争增大；窗口过去后（树已存在）不再触发，因此端到端"丢键"症状时序敏感（见第 12 节复现率）。
- 配置 / 平台：与构建选项无关；纯 C/pthread 运行时，无 GIL 兜底，默认多线程即可能触发。不需要任何"违反 API 约定"的误用——这正是库宣称支持的用法。

### 9. 触发后果

真发生会导致：用户通过 `SetImageProperty` 写入的属性**静默丢失**（后续 `GetImageProperty`、`ResetImagePropertyIterator`/`GetNextImageProperty` 遍历看不到该项），以及被覆盖的整棵 splay tree（含其 key/value 的 ConstantString 副本）**堆内存泄漏**。对用户可见影响：属性/元数据缺失、导出的图像丢失标签信息、长时间运行的服务内存缓慢增长。无崩溃、无内存安全破坏、无 RCE，与第 3 节 high 定级自洽（静默正确性损坏 + 泄漏）。

### 10. 为何非误报（关键，必须论证）

- **是否有锁 / 原子 / 内存屏障？** 无。`SetImageProperty` 对 `image->properties` 做 `if (NULL) ... = NewSplayTree(...)`（property.c:4022-4024）是普通指针的读后再写，既非原子交换（不是 CAS / atomic store），也无内存屏障。`AddValueToSplayTree` 只对树内部节点加 splay 自身信号量，不保护这个槽指针本身。
- **是否上游已串行化（单线程 executor / GIL / 调度器不变量）？** 否。MagickCore 是 C 库，无 GIL；`SetImageProperty` 是线程可并发的公共 API，无全局锁、无 per-Image 锁被获取，两个线程的读写之间不存在 happens-before。
- **是否对象级 semaphore 已覆盖此处？** 否。`Image` 确实有 `SemaphoreInfo *semaphore`（image.h:339-340），但 property.c 中 `SetImageProperty`/`GetImageProperty` 从不 `LockSemaphoreInfo(image->semaphore)`；grep 该文件无 `semaphore` 引用。存在锁但保护范围不覆盖此槽。
- **是否类型系统 / 所有权已消解（Rust Send+Sync / Arc/Mutex）？** 否，这是 C 代码，靠裸指针与调用方约定，无所有权模型。
- **是否仅在非默认构建才发生（free-threaded / 特殊编译）？** 否，默认 pthread 多线程构建即可能触发，与 `--disable-shared` 等配置无关。

综上，无任何同步机制保证该 check-then-create 的正确性，为真实数据竞争导致的丢失更新。

### 11. 修复建议

- **用 `image->semaphore` 串行化建树**：在 `SetImageProperty` 中对"检查 NULL + 新建并赋值 `image->properties`"这一临界区加 `LockSemaphoreInfo(image->semaphore)` / 结束释放，保证只有一个线程创建树、其余线程在锁内看到已建好的树。伪形：
  ```c
  LockSemaphoreInfo(image->semaphore);
  if (image->properties == (void *) NULL)
    image->properties = NewSplayTree(CompareSplayTreeString,
      RelinquishMagickMemory, RelinquishMagickMemory);
  UnlockSemaphoreInfo(image->semaphore);
  ```
  注意：`NewSplayTree` 仅在锁内做"是否需要建"的判断，`AddValueToSplayTree` 自身已有 splay 内部锁，避免在持 `image->semaphore` 时再做耗时插入（防锁序/争用问题）。
- **统一到一处惰性初始化**：`SetImageProperty`（property.c:4022）与 `GetXMPProperty`（property.c:1763）都在对同一槽做 check-then-create，应抽成一个 `EnsureImageProperties(image)` 辅助函数并在同一把锁下调用，避免两条路径各写一份竞态。
- **或使用原子指针交换**：将 `image->properties` 视为原子指针，新建后以 `atomic_compare_exchange` 安装，失败方释放自己新建的树并复用赢家的树（省去对象级锁），但需谨慎处理树的归属与释放，避免双重释放。
- **修复后需重新验证**：`SetImageProperty`/`GetImageProperty`/`DeleteImageProperty`/`ResetImagePropertyIterator`+`GetNextImageProperty` 在多线程下互斥正确；注意"并发首写丢属性"的丢失更新复现循环（见第 12 节 repro）应稳定通过；且勿在持 `image->semaphore` 时回调或触发 `GetImageProperty`（其内部可能再次进入建树路径，须确保可重入或用同一锁体系），防止自死锁。

### 12. RAPID 分析证据

命中算法：**HB、WCP、SyncPreserving、LockSet** 四种竞争检测器都在同一 racy 位置收敛；RegionTrack / Velodrome（atomicity_violation）与 AirLock（deadlock_detection）对本路径报 0。

- 命中 locId：**1005**（`图 5` 竞争对：`r(image.properties)`，函数 `SetImageProperty`）。locmap 反查（`imagemagick-core-misc_locmap.json`）：`1005 → MagickCore/property.c:4022, var=image.properties, function=SetImageProperty`，与第 5 节触发位置对齐。同一建树写槽在 locmap 中另有 `1006 → property.c:4026`（LockSet 额外报出的建树写，属 lock-discipline 过近似）；XMP 同构路径反查为 `1017/1018 → property.c:1764/1768, function=GetXMPProperty`。
- 报告的操作对：对共享变量 `image.properties` 的跨线程 `r`/`w` 竞争。原始 trace 中示例（seed 4446525590042234，HB/LockSet）：
  ```
  Race detected at event 11 : T2|r(0x55690d2ca5f8)|1005
  Race detected at event 14 : T1|r(0x55690d2ca5f8)|1005
  ```
  即 T1 与 T2 对同一地址的 `image->properties` 读数相互竞争（读-写 / 读-读建树窗口）。
- 多 seed 复现：5 个 seed 全部命中该 locId（`HB.analysis-result.json` 的 `racy_locations=8` 在 5/5 seed 中均包含 1005；细化到本 bug 的 `image->properties` 槽，HB/WCP/SyncPreserving/LockSet 在 **5/5 seed** 均报告）。locId 1005 的竞争命中计数：每 seed HB/WCP 约数百条事件级命中（如 seed ...234 中 WCP 对 1005 计数 400、LockSet 1198、SyncPreserving 1 条代表性报告）。
- 端到端症状复现：`07-findings.json` 记录 F3 为 `cannot_reproduce`（症状层面），原因是丢失更新的窗口仅为对象首次建树，压力测试 `fct-analysis/repro_property_lostupdate.c` 在早期 20 轮中命中 1/20，后续 50-100 轮为 0/N——**竞争本身**由 RAPID 5/5 稳定确认，**症状**时序敏感。复现程序要点：50 轮，每轮 `AcquireImage` 后两个线程各写 `iters` 个属性（`SetImageProperty(img,"A%d"...)` / `"B%d"`），最后统计遍历键数是否少于 `2*iters` 判丢（`repro_property_lostupdate.c:5-19`）。

### 13. 备注

- 契约：`SetImageProperty` 无逐 API 的线程安全说明（`api_contract=undocumented`，`random_.h`/`property.c` 均无相关注释）；但项目整体文档 `www/index.html:219` 称 "ImageMagick is thread safe"，`www/architecture.html:533` 称除像素缓存四个方法外其它算法与 MagickWand "completely thread safe"，故多线程共享 Image 并写属性属文档支持的正常用法，不构成"违反约定"的误用。
- 去重来源：本 canonical bug（bug8）来自 `imagemagick-core-misc/F3`（`merged_from` 仅此一个子系统来源）。同一根因模式还出现在 `image->artifacts`（artifact.c:458，F4）、`image->profiles`（profile.c:1634，F5）、`image_info->options`（option.c:3242，F6）——但它们是不同共享变量，属各自独立的 canonical bug，本报告只针对 `image->properties`。
- 已知同构点：`GetXMPProperty`（property.c:1763）对同一 `image->properties` 槽做相同的 check-then-create，修复时建议一并覆盖，否则 Set 与 XMP 惰性填充并发仍可丢属性。
