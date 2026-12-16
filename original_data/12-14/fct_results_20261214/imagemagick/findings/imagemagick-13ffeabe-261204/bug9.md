### 1. 标题

imagemagick: `SetImageArtifact` 对 `image->artifacts` 的 check-then-create 非原子致并发首写丢失 artifact

### 2. 缺陷类型

`atomicity violation`（check-then-create 复合操作非原子）。

旁注：RAPID 的判定类别为 `race_detection`——HB / WCP / LockSet / SyncPreserving 均在同一位置（`image->artifacts` 指针槽位）报出跨线程 read↔write 冲突；RegionTrack / Velodrome（atomicity_violation）与 AirLock（deadlock_detection）在所有 seed 上均为 0。即：从静态判定上它表现为指针槽位上的 data race，而该竞态的内涵是一段“判空-建树-挂载-写入”复合操作被并发打断导致的原子性违规（lost-update）。

### 3. 严重性

`high`。

定级理由：一旦两线程对同一个新 `Image` 并发首次 `SetImageArtifact`，二者都读到 `image->artifacts == NULL`，各自 `NewSplayTree`，后赋值的指针覆盖先前指针——先建的 splay 树连同刚写入的 artifact 一并变为不可达，即**静默数据丢失 + 整棵 splay 树（含 key/value 堆内存）泄漏**。无崩溃、无内存越界，但属于静默正确性损坏且难以发现，故为 high（若认为仅“首次写”窗口偏窄，可下调至 medium，但后果本身是数据丢失，按高处理）。

### 4. 涉及变量 / 资源

- `image->artifacts` — `MagickCore/artifact.c:458`（读判空）/ `:459`（写指针，惰性建树）/ `:469`（作为参数传给 `AddValueToSplayTree`）— `Image` 实例字段 `void *artifacts` — 普通指针字段 — **无同步保护**（未使用 `image->semaphore`，见第 10 节）。
- `image->semaphore` — `MagickCore/image.h:339-340` — `SemaphoreInfo *` —— 存在但仅用于引用计数/像素缓存等路径（`MagickCore/image.c:1195`、`MagickCore/cache.c:1609`），**本路径从不获取**。
- 新建 `SplayTreeInfo`（`NewSplayTree` 产物）—— 每线程各建一棵 —— 堆对象 —— 每棵树内部有私有 `splay_tree->semaphore`（`MagickCore/splay-tree.c:1159`），但它只保护**单棵树内部**，不保护“用哪棵树”这个指针槽位本身。
- 丢失后不可达的键/值堆内存 —— `ConstantString(artifact)` / `ConstantString(value)`（`artifact.c:470`）—— 由 splay 树的 `relinquish_key/relinquish_value`（`RelinquishMagickMemory`，`artifact.c:459-460`）负责释放；一旦整棵树被覆盖，这些释放再也不会发生 → 泄漏。

### 5. 触发位置（file:line，经真实源码比对 + 代码片段）

竞争窗口位于 `SetImageArtifact` 开头的惰性建树段：

- `MagickCore/artifact.c:458` — 读 `image->artifacts` 判断是否为 NULL（无锁）。
- `MagickCore/artifact.c:459-460` — 若为 NULL，调用 `NewSplayTree(...)` 并把返回值**写回** `image->artifacts`（无锁）。
- `MagickCore/artifact.c:469-470` — 把 artifact 插入 `image->artifacts` 指向的树（此插入本身在树内 `splay_tree->semaphore` 保护下完成，但保护的是“哪棵树”已被别的线程替换后的树或另一棵独立树）。
- 相关读方：`MagickCore/artifact.c:284`（`GetImageArtifact` 读 `image->artifacts`）、`:329/:372/:412`（迭代/删除路径读该槽位），均同样无锁依赖该指针的稳定性。

真实源码：

```
MagickCore/artifact.c (真实源码)
445 | MagickExport MagickBooleanType SetImageArtifact(Image *image,
446 |   const char *artifact,const char *value)
447 | {
...
455 |   /*
456 |     Create tree if needed - specify how key,values are to be freed.
457 |   */
458 |   if (image->artifacts == (void *) NULL)
459 |     image->artifacts=NewSplayTree(CompareSplayTreeString,RelinquishMagickMemory,
460 |       RelinquishMagickMemory);
461 |   /*
462 |     Delete artifact if NULL --  empty string values are valid!,
463 |   */
464 |   if (value == (const char *) NULL)
465 |     return(DeleteImageArtifact(image,artifact));
466 |   /*
467 |     Add artifact to splay-tree.
468 |   */
469 |   status=AddValueToSplayTree((SplayTreeInfo *) image->artifacts,
470 |     ConstantString(artifact),ConstantString(value));
471 |   return(status);
472 | }
```

插入操作内部的锁只覆盖单棵树（证明“锁存在但不保护指针槽位”）：

```
MagickCore/splay-tree.c (真实源码)
154 | MagickExport MagickBooleanType AddValueToSplayTree(SplayTreeInfo *splay_tree,
155 |   const void *key,const void *value)
...
163 |   LockSemaphoreInfo(splay_tree->semaphore);
164 |   SplaySplayTree(splay_tree,key);
...
215 |   splay_tree->root=node;
216 |   splay_tree->key=(void *) NULL;
217 |   splay_tree->nodes++;
218 |   UnlockSemaphoreInfo(splay_tree->semaphore);
```

树私有的 semaphore 在构造时创建、在其生命期内只守护这棵树自身：

```
MagickCore/splay-tree.c (真实源码)
1159 |   splay_tree->semaphore=AcquireSemaphoreInfo();
```

`image->semaphore` 确实存在，但只服务于引用计数等路径：

```
MagickCore/image.h (真实源码)
339 |   SemaphoreInfo
340 |     *semaphore;
```

```
MagickCore/image.c (真实源码)
1195 |   LockSemaphoreInfo(image->semaphore);
1196 |   image->reference_count--;
...
1199 |   UnlockSemaphoreInfo(image->semaphore);
```

### 6. 并发参与方·调用栈

artifact 是 ImageMagick 公开支持的“并发可见的按图像配置通道”（`identify:features`、`compose:args`、`deskew:angle` 等大量功能通过它传递），多个执行线程共享同一个 `Image` 并对其写入 artifact 是文档允许的用法（见第 8、13 节）。在这一首次写入窗口内，至少两个线程同时充当写者：

- **T1（worker 线程，首次 SetImageArtifact）**：由应用或分析 driver 的 `pthread_create` 创建（driver 见 `fct-analysis/driver.c:112-113`，模式 1 走 `artifact_worker` 隐式调用 `pthread_create`）。调用链：外部/驱动 `artifact_worker`（`driver.c:32-42`，循环 `SetImageArtifact(shared_image, k, v)` @ `driver.c:39`）→ 公共 API `MagickSetImageArtifact`（`MagickWand/magick-property.c:2275`，最终 `:2285` 调 `SetImageArtifact`）或直接 `SetImageArtifact` → `MagickCore/artifact.c:445`。**进入时不持任何锁**。
- **T2（worker 线程，首次 SetImageArtifact）**：与 T1 同构、同一 `Image`、同一“首次”时点；同样**不持锁**进入 `SetImageArtifact`。
- **读方（并发读者，可选）**：任何调用 `GetImageArtifact`（`MagickCore/artifact.c:273`，`:284` 读槽位）或迭代（`ResetImageArtifactIterator` `:406`/`GetNextImageArtifact`）的线程，同样无锁读该槽位，可能与写者的指针替换并发。

关键点：三方的公共函数都**不持 `image->semaphore`**，而树内 `splay_tree->semaphore` 只在 T1/T2 各自拿到自己那棵树之后才起作用——保护不到“谁先建树、谁覆盖谁”。

### 7. 线程交错时序

| step | T1 (SetImageArtifact "a1_0") | T2 (SetImageArtifact "a2_0") |
|---|---|---|
| 1 | 读 `image->artifacts == NULL` → true @ artifact.c:458 | |
| 2 | | 读 `image->artifacts == NULL` → true @ artifact.c:458 |
| 3 | `NewSplayTree(...)` 得树 A @ artifact.c:459 | |
| 4 | 写 `image->artifacts = A` @ artifact.c:459-460 | |
| 5 | | `NewSplayTree(...)` 得树 B @ artifact.c:459 |
| 6 | | 写 `image->artifacts = B`（覆盖 A）@ artifact.c:459-460 |
| 7 | `AddValueToSplayTree(A,"a1_0")` @ artifact.c:469-470——写入树 A；A 已不再被槽位引用 | |
| 8 | | `AddValueToSplayTree(B,"a2_0")` @ artifact.c:469-470——写入树 B |
| 结果 | "a1_0" 随树 A 一起不可达 → **丢失**；树 A（含其 key/value 堆内存）再无任何指针可达 → **泄漏** | 槽位最终指向 B，仅 "a2_0" 保留 |

第 6 步的指针覆盖发生在一个线程（T1）已通过第 1 步判定“需要建树”之后、尚未完成其插入之前——这正是原子性违规的中间状态被另一方观察到并据以行动：Check 与 Create/Insert 之间不是原子的。

### 8. 真实世界触发方式

- **部署形态**：进程内多线程共享同一个 `Image` 对象并对其写 artifact，是 ImageMagick 明示支持的模式——`www/architecture.html:533` 与 `www/index.html:219` 声明 “ImageMagick is thread safe”；artifact 通道被 `MagickWand/mogrify.c`（如 `mogrify.c:1602` `identify:features`、`:1844` `compare:highlight-color`）、`MagickCore/draw.c`（`:1759`/`:2330` 等 `SetImageArtifact`）、`MagickCore/shear.c:636`（`deskew:angle`）等大量正常路径写入。
- **并发度/负载**：≥2 个线程对**同一新创建**（或者说在该 `Image` 生命周期内 `artifacts` 仍为 NULL）的 `Image` 并发首次调用 `SetImageArtifact` / `MagickSetImageArtifact` / `DefineImageArtifact`。窗口是“第一次把 artifacts 建起来”的那一次写入；一旦树已存在，后续 `AddValueToSplayTree` 由树内锁串行化，不再丢写。
- 因此触发窗口相对窄（对象生命周期内首次写），概率随并发首次写的线程数、任务启动同步度（如 barrier/同时 spawn）上升。**这不是“用户违反 API 约定”才触发的误用**——库宣称线程安全，把同一 `Image` 跨线程写 artifact 属正常用法。
- 构建：无特殊构建/平台要求（普通 pthread 构建即可；这与 free-threaded 解释器之类的特殊条件无关）。

### 9. 触发后果

- **静默数据丢失**：被覆盖那棵树上已写入的 artifact（`artifact` key 及其 `value`）永久不可见——后续 `GetImageArtifact`、迭代、`identify` 等都取不到；依赖该 artifact 的功能（如 `compose:args`、`deskew:angle`、`identify:*` 等）行为悄悄偏离意图。
- **堆内存泄漏**：被覆盖的整棵 `SplayTreeInfo`（结构体 + 根节点链 + `ConstantString` 出的 key/value，外加该树的 `SemaphoreInfo`）不再有任何所有权指针，`DestroyImageArtifacts`（`artifact.c:239-241`）只会销毁最终槽位指向的那棵，先前树永不释放。长生命周期、反复执行“新建 Image + 并发首写”的服务会持续累积泄漏。
- 对用户可见的影响：输出图像缺失某些由 artifact 驱动的行为、内存随时间增长；无崩溃/挂死，因此更难被定位。与第 3 节 high 定级自洽（静默正确性损坏且难以发现）。

### 10. 为何非误报（排除同步保护）

- **无锁保护该槽位**：`SetImageArtifact` 的判空-建树-写指针段（`artifact.c:458-460`）全仓 grep 确认**未调用** `LockSemaphoreInfo(image->semaphore)`；`artifact.c` 内完全不出现 `semaphore`。
- **对象级 semaphore 存在但不覆盖此处**：`image->semaphore`（`image.h:339-340`）只在 `image.c:1195/1550/2128`、`cache.c:1609` 等引用计数与像素缓存路径被持有；artifact 存取函数从不取它。因此“上游已有锁”的说法不成立——锁的保护范围不包含本路径。
- **树内锁不解决指针槽位**：`splay_tree->semaphore`（`splay-tree.c:1159`）只串行化对**单棵树**的增删查；两个线程在 step 1-6 各自建了**两棵不同的树**，树内锁只保证各自树内部一致，无法阻止 step 6 的指针覆盖——保护范围不覆盖此处。
- **无原子/无内存屏障**：槽位是普通 `void *` 裸读写，非 `_Atomic`，无 CAS/原子换指针，也无显式 barrier 建立 happens-before。
- **无上游串行化**：这是 C/pthread 库，无 GIL；库明示支持多线程并声明线程安全（`www/index.html:219`、`www/architecture.html:533`），并不存在“单线程 executor / 调度器不变量”兜底。
- **非特殊构建专属**：普通构建即触发，与 free-threaded 等特殊编译无关（否则应按规则降级，此处不适用）。

综上，`image->artifacts` 指针槽位上的 check-then-create 复合操作确实无任何同步保护，非误报。

### 11. 修复建议

- 用 `image->semaphore` 串行化整段“判空-建树-取用”：
  - 在 `SetImageArtifact` 进入判空前 `LockSemaphoreInfo(image->semaphore)`，在 `image->artifacts` 非空且已复制出本地指针后再解锁；更稳妥的做法是在持锁段内完成 `NewSplayTree` 与指针赋值，并**在持锁状态下把 `image->artifacts` 读入一个局部变量**再释放锁，之后对局部指针做 `AddValueToSplayTree`（避免释放锁后槽位又被别处 `DestroyImageArtifacts`/`CloneImageArtifacts` 改掉）。
  - 同理需审视 `GetImageArtifact`（`artifact.c:284`）、`DeleteImageArtifact`（`:205`）、`ResetImageArtifactIterator`（`:412`）、`GetNextImageArtifact`（`:329`）、`RemoveImageArtifact`（`:372`）等路径对该槽位的无锁读取，至少保证“读取槽位得到树指针”这一步与建树/销毁互斥。
- 注意 `CloneImageArtifacts`（`artifact.c:102-122`，先 `DestroyImageArtifacts` 再 `CloneSplayTree`）与 `SetImageArtifact` 对同一 `image->semaphore` 的锁序：二者都以 `image->semaphore` 为最外层，内部再取 `splay_tree->semaphore`；`splay_tree->semaphore` 是叶子锁（`splay-tree.c` 中不嵌套其他锁），因此按“`image->semaphore` → `splay_tree->semaphore`”的固定顺序加锁不会引入锁序反转。
- 备选：把 `artifacts` 改为原子指针 + CAS 建树（首次写用 `atomic_compare_exchange` 只让一个线程成功挂树，失败方释放自己建的树并对胜出的树做插入）。
- 修复后重新验证：补一个“多线程并发首次 `SetImageArtifact` 到同一新 `Image`”的压力/回归测试，确认参与键数等于写入键数、无泄漏（结合 splay 节点计数与内存工具）；尤其验证释放锁后使用局部树指针期间，不会与并发的 `DestroyImageArtifacts`/`CloneImageArtifacts` 交错导致对新释放树的使用。

### 12. RAPID 分析证据

- **命中算法**：HB、WCP、LockSet、SyncPreserving 四类 race 检测器一致命中同一位置；RegionTrack、Velodrome（atomicity）、AirLock（deadlock）均为 0。
- **报告的竞争对**：本 bug 对应 locId **1007**（`image->artifacts` 读，`MagickCore/artifact.c:458`）与 locId **1008**（`artifact.c:461`，建树/写槽位的另一端）。根据本子系统 `imagemagick-core-misc_locmap.json` 反查：
  - `"1007": {"file": "MagickCore/artifact.c", "line": 458, "var": "image.artifacts", "function": "SetImageArtifact"}`
  - `"1008": {"file": "MagickCore/artifact.c", "line": 461, "var": "image.artifacts", "function": "SetImageArtifact"}`
  与第 5 节的 `artifact.c:458-460` 对齐。另 `imagemagick-core-misc_locmap.json` 中 `1014`（`artifact.c:284`，`GetImageArtifact` 读同一槽位）为并发读方一侧的参考位置。
- **HB 输出样例**（seed 4446525590042234，`rapid/HB.stdout.txt`）：
  ```
  Race detected at event 2416 : T3|r(0x55690d2ca600)|1007
  Race detected at event 2419 : T3|r(0x55690d2ca600)|1007
  ```
  即线程 T3 在 locId 1007 处对同一地址 `0x55690d2ca600` 的读，与另一线程的写构成无 HB 边的冲突。LockSet 同 seed 在 1007 上报出 `T3|r(...)` / `T4|r(...)` 等多线程读，WCP 与 SyncPreserving 亦在 1007 命中（SyncPreserving `rapid/SyncPreserving.stdout.txt:3`）。
- **多 seed 复现情况**：5 个 seed（4446525590042234 – 4446525590042238）全部命中 locId 1007，HB 每个 seed 各报 400 条该位置竞态（`rate = 5/5 seeds`）。`06-analysis-results.md` 的并集表中 1007 对应 `artifact.c:458` `image->artifacts` / `SetImageArtifact`，与其他 race 算法收敛一致；`08-final.md` 覆盖表记 artifact.c `image->artifacts` 场景（mode 1）为 `HB=race@1007`。
- **注意**：`07-findings.json` 将该条状态记为 `cannot_reproduce`——指“端到端丢失 artifact 的可观察症状”因窗口仅在首次写而难以稳定复现（同一 `Image` 上后续写入被树内锁串行化）；但指针槽位上的竞态本身在 5/5 seed 上均由 RAPID 确证，属真实存在的并发缺陷。

### 13. 备注

- **契约**：artifact 相关 API 的线程安全性在头文件/源码中 `undocumented`（无显式契约注释），但库整体对外宣称线程安全（`www/index.html:219` “ImageMagick is thread safe”、`www/architecture.html:533` 明确 MagickWand 接口 “completely thread safe”）。故“多线程共享 Image 并发写 artifact”属正常用法，本竞态为库缺陷而非调用方误用。
- **去重来源**：本 canonical bug（bug9）由 `imagemagick-core-misc/F4` 合并而来（子系统 `imagemagick-core-misc`）。同一子系统内与之同构（同一 check-then-create 模式、不同槽位）的还有 F3 `image->properties`、F5 `image->profiles`、F6 `image_info->options`——四者根因一致，建议一并按 `image->semaphore`（`ImageInfo` 无 semaphore，需新增或改用全局 options 锁）统一修复。
- **分析仓版本**：imagemagick @ `13ffeabe`；行号按基线逐行核对，与插桩版一致（无偏移）。
