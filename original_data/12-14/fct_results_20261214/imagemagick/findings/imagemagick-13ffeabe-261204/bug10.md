> 分析仓：`/src/imagemagick`。本报告所有 `file:line` 与代码片段均对照该真实源码逐一核对，不复述复审转述。

### 1. 标题

ImageMagick: SetImageProfileInternal 对 `image->profiles` 的惰性创建（check-then-create）非原子，多线程在同一新 `Image` 上并发首次设置 profile 时会各自建树、后写覆盖先写，导致新建的 profile 静默丢失并泄漏整棵 splay tree。

### 2. 缺陷类型

`atomicity violation`（本质是「判空 → 建树 → 赋值」这一复合操作的检查与写入之间被另一线程插入，表现为对 `image->profiles` 指针槽的 data race / lost update）。

旁注：RAPID 本轮把该位置作为 `race_detection` 命中（HB / WCP / SyncPreserving / LockSet 对 `image->profiles` 指针槽的 r↔w 竞争）；`atomicity_violation`（RegionTrack / Velodrome）与 `deadlock_detection`（AirLock）在 5 个 seed 上均为 0。这与「丢失写入最终表现为指针槽上的一次普通数据竞争」一致——复合操作的中间状态被另一方读到后，直接退化为指针覆盖。

### 3. 严重性

`high`。定级理由：触发后不崩溃，而是静默丢失用户/解码器显式设置的 profile（影响色彩管理、EXIF/IPTC/XMP 等元数据读写）并泄漏整棵 splay tree（内存泄漏）；属于「静默错误 + 资源泄漏」，未到 RCE/堆破坏的 critical 级，故定 high。

### 4. 涉及变量 / 资源

- `image->profiles` — `MagickCore/profile.c:1634-1636` — 普通指针字段（`SplayTreeInfo *`）— 无锁/无原子保护；`SetImageProfileInternal` 在此处读判空、建树、赋值，全程不取 `image->semaphore`。
- `image->profiles`（读）— `MagickCore/profile.c:1639` — `AddValueToSplayTree` 的入参读指针 — 仅 splay 树自身的 `splay_tree->semaphore` 保护树内部结构，不保护 `image->profiles` 这个槽本身的初始化竞争。
- 被比较/替换的两棵 `SplayTreeInfo`（含 `Root NodeInfo`、其下引用的 `StringInfo` profile 副本）— 分别由并发两线程 `NewSplayTree` 创建于 `profile.c:1635` — 堆对象 — 被覆盖的一方成为不可达内存，随 `image->profiles` 失去引用而泄漏。
- `image->semaphore` — `MagickCore/image.c:212` 创建、`image.c:1195`/`1550`/`2128` 等在引用计数等处使用 — 实例级 `SemaphoreInfo` — 存在但**未被 `profile.c` 中任何 Set/Get 函数获取**（grep `MagickCore/profile.c` 无 `LockSemaphoreInfo`），故对本竞争不提供保护。

### 5. 触发位置（file:line，经真实源码比对 + 代码片段）

竞争根在 `SetImageProfileInternal`（`static`，`profile.c:1619`），由公共入口 `SetImageProfile`（`profile.c:1657`）以 `recursive=MagickFalse` 调用：

- `profile.c:1634`：读 `image->profiles`，判是否为 NULL（检查步骤，竞态读点）。
- `profile.c:1635-1636`：若为 NULL 则 `NewSplayTree(...)` 建树并赋值给 `image->profiles`（创建/写入步骤，非原子）。
- `profile.c:1639-1640`：`AddValueToSplayTree((SplayTreeInfo *) image->profiles, ...)` 将该 profile 写入当前 `image->profiles` 所指向的树；此时读的 `image->profiles` 可能已被另一方覆盖。
- `profile.c:1641-1648`：`status` 为真时按名字递归处理 8bim 或写回 `WriteTo8BimProfile`。
- `profile.c:1652-1653`：把 profile 名作为 property 前缀注入 `image->properties`（并发下会与 property 惰性创建竞争叠加，属同一族的 F3）。

```
MagickCore/profile.c (真实源码)
1619 | static MagickBooleanType SetImageProfileInternal(Image *image,const char *name,
1620 |   const StringInfo *profile,const MagickBooleanType recursive,
1621 |   ExceptionInfo *exception)
1622 | {
...
1634 |   if (image->profiles == (SplayTreeInfo *) NULL)
1635 |     image->profiles=NewSplayTree(CompareSplayTreeString,RelinquishMagickMemory,
1636 |       DestroyProfile);
1637 |   (void) CopyMagickString(key,name,MagickPathExtent);
1638 |   LocaleLower(key);
1639 |   status=AddValueToSplayTree((SplayTreeInfo *) image->profiles,
1640 |     ConstantString(key),CloneStringInfo(profile));
1641 |   if (status != MagickFalse)
1642 |     {
1643 |       if (LocaleCompare(name,"8bim") == 0)
1644 |         GetProfilesFromResourceBlock(image,profile,exception);
1645 |       else
1646 |         if (recursive == MagickFalse)
1647 |           WriteTo8BimProfile(image,name,profile);
1648 |     }
...
1652 |   (void) FormatLocaleString(property,MagickPathExtent,"%s:*",name);
1653 |   (void) GetImageProperty(image,property,exception);
1654 |   return(status);
1655 | }
1656 |
1657 | MagickExport MagickBooleanType SetImageProfile(Image *image,const char *name,
1658 |   const StringInfo *profile,ExceptionInfo *exception)
1659 | {
1660 |   return(SetImageProfileInternal(image,name,profile,MagickFalse,exception));
1661 | }
```

对照：树内部写入确有锁，但锁的是**某一个具体树实例**的 `splay_tree->semaphore`，不是 `image->profiles` 槽：

```
MagickCore/splay-tree.c (真实源码)
154 | MagickExport MagickBooleanType AddValueToSplayTree(SplayTreeInfo *splay_tree,
155 |   const void *key,const void *value)
156 | {
...
163 |   LockSemaphoreInfo(splay_tree->semaphore);
164 |   SplaySplayTree(splay_tree,key);
...
```

即：一旦两线程各自 `NewSplayTree` 得到不同实例，各自对**各自的树**加锁写入互不互斥；后一次 `image->profiles=` 赋值让先写的树整体脱链，先写的 profile 随之不可达。

### 6. 并发参与方·调用栈

两个并发写者都是「对同一 `Image` 实例调用公共 `SetImageProfile`」。`Image` 是 IM 中在解码/处理线程间共享的常用对象；`SetImageProfile` 被大量 coder 与 Wand 路径在解码时调用（例如 `coders/png.c:1977` "exif"、`coders/png.c:2750/2755` "icc"、`coders/jpeg.c:534` "icc"）。

- **T1（首次写 profile 的线程）**：由应用层 `pthread_create`/线程池 / Wand 多线程使用等创建 → `SetImageProfile(image,...,MagickFalse,exception)` `profile.c:1657` → `SetImageProfileInternal` `profile.c:1619` → 读 `image->profiles` 判空 `profile.c:1634` →（若 NULL）`NewSplayTree` `profile.c:1635` → `AddValueToSplayTree` `profile.c:1639`。**全程不持 `image->semaphore`**；仅在 `AddValueToSplayTree` 内对「自己新建的那棵树」持其叶锁写入。
- **T2（另一并发首次写 profile 的线程）**：同 T1 路径，独立进入 `SetImageProfileInternal` `profile.c:1619`，同样在 `profile.c:1634` 读到**尚未被写的同一 NULL**，同样 `NewSplayTree` `profile.c:1635`，同样 `AddValueToSplayTree` `profile.c:1639`。**同样不持 `image->semaphore`**。

两者之间没有任何 happens-before：`image->profiles` 既非 `_Atomic`，也没有在 `profile.c` 任何位置被 `image->semaphore`（或其他锁）保护；两棵树的叶锁各管各的实例，不构成对槽的互斥。

### 7. 线程交错时序（必须用表格）

初始条件：新 `Image`，`image->profiles == NULL`；T1、T2 分别 `SetImageProfile(image,"icc",p1,...)` 与 `SetImageProfile(image,"exif",p2,...)`，二者名不同，均为「首写」。

| step | T1 (SetImageProfile "icc") | T2 (SetImageProfile "exif") |
|---|---|---|
| 1 | 读 `image->profiles`，得 NULL @ profile.c:1634 | |
| 2 | | 读 `image->profiles`，得 NULL @ profile.c:1634 |
| 3 | `NewSplayTree` 建树 TA @ profile.c:1635 | |
| 4 | | `NewSplayTree` 建树 TB @ profile.c:1635 |
| 5 | `image->profiles = TA` @ profile.c:1635 | |
| 6 | | `image->profiles = TB` @ profile.c:1635（覆盖 TA） |
| 7 | `AddValueToSplayTree(image->profiles=TB, "icc", p1)` @ profile.c:1639 —— "icc" 实际写进了 TB | |
| 8 | | `AddValueToSplayTree(image->profiles=TB, "exif", p2)` @ profile.c:1639 |
| 9 | TA 已无人引用 →整棵 TA（若步骤 7 早于步骤 6 已写入过则连同其数据）泄漏；若步骤 7 晚于步骤 6，读到的 TB 正确，"icc" 也进 TB，但 TA 仍泄漏 | |

另一个次序（步骤 7 早于步骤 6 的赋值）才是**丢数据**形态：

| step | T1 (SetImageProfile "icc") | T2 (SetImageProfile "exif") |
|---|---|---|
| 1 | 读 `image->profiles`=NULL @ profile.c:1634 | |
| 2 | `NewSplayTree` TA，`image->profiles=TA` @ profile.c:1635 | |
| 3 | `AddValueToSplayTree(TA,"icc",p1)` @ profile.c:1639（写进 TA）| |
| 4 | | 读 `image->profiles`（在步骤 2 之前已得 NULL 的陈旧判断）→ `NewSplayTree` TB，`image->profiles=TB` @ profile.c:1634-1635（覆盖 TA）|
| 5 | | `AddValueToSplayTree(TB,"exif",p2)` @ profile.c:1639 |
| 6 | 后续任何读 `image->profiles` 的线程（如 `GetImageProfile` `profile.c:258-261`）只见 TB → **"icc" profile 丢失**，且 TA 整棵泄漏（含其中的 "icc" 副本） | |

关键点在第 4 步：T2 的判空发生在 T1 赋值之前，这是 check-then-create 复合操作的经典 TOCTOU 窗口；`image->profiles` 槽的写之间无互斥，故后写者赢，先写者创建的整棵树（及其中数据）被吞。

### 8. 真实世界触发方式

- **部署形态**：同进程多线程共享一个 `Image`（或其 clone 后仍共享树初始化阶段的写）。IM 的 `Image` 本就是解码/处理管线里在多个 coder 回调与 Wand 调用间传递的共享对象，并非只能单线程使用。
- **触发路径**：任一「新 `Image` 的 `profiles` 尚为 NULL」阶段，被两条线程各自调用 `SetImageProfile`（或经 coder 隐式调用，如 PNG 同时带 ICC+EXIF、TIFF/JPEG 解码写 ICC）即可。例如 png 解码在 `png.c:1977` 写 "exif"、`png.c:2750` 写 "icc"，若这两条解码分支被放在不同线程的同一 `Image` 流水线上并发执行，即天然构造出「不同名首写」的交错。
- **并发度/负载**：需要两条线程在大致同一时刻处于「`image->profiles==NULL`」的首写窗口。窗口越宽（插入解码、内存分配、树构建耗时）越易命中。纯解码单线程路径不触发；需应用层确实以线程并发处理同一 `Image` 的 profile 写入。
- **构建/平台**：与平台无关，默认构建即可发生（非 free-threaded 专属，也不是特殊编译才出现）。未观察到需要特定 `--with-*` 选项。
- **API 约定**：`SetImageProfile` 及其底层在源码中**无文档化的「不可多线程并发写同一 Image」约定**（`undocumented`，见 `cct/concurrency-structure.json` 对 `image->profiles` 的 `api_contract`）。共享 `Image` 并发写 profile 是 IM 允许的使用形态，不属「用户违反明示约定」。

### 9. 触发后果

- 静默丢失 profile：先写者写入的 profile（如 ICC 色彩配置或 EXIF）随其树被覆盖而不可达，后续 `GetImageProfile`（`profile.c:248`）读到的是仅含后写者内容的树。对用户可见：色彩管理失效、元数据缺失、`IdentifyImage` 字段缺失等静默错误。
- 内存泄漏：被覆盖的整棵 `SplayTreeInfo`（含其 `StringInfo` profile 副本）失去引用且不会被 `DestroyImageProfiles`（`profile.c:221`）回收，长期运行的进程反复触发会持续增长内存。
- 叠加竞争：当 `status` 为真时函数还会 `GetImageProperty` 注入 property（`profile.c:1653`），与 property 惰性创建竞争（同族 F3）叠加，可能连带丢失注入的 property。
- 不直接崩溃、不破坏已存在数据——与 high（静默错误 + 泄漏）定级自洽。

### 10. 为何非误报（关键，必须论证）

- **是否有锁/原子/happens-before/内存屏障？** 无。`image->profiles` 是普通指针字段，`profile.c` 全文（`SetImageProfile`/`SetImageProfileInternal`/`GetImageProfile`/`DeleteImageProfile`/`ResetImageProfileIterator` 等 Set/Get 家族）无任何 `LockSemaphoreInfo`；对它的读（:1634）、写（:1635）之间不存在原子性或屏障。
- **splay 叶锁能否兜底？** 不能。`AddValueToSplayTree` 锁的是传入的具体 `splay_tree->semaphore`（`splay-tree.c:163`）；但在 check-then-create 阶段树尚未创建，两线程各自 `NewSplayTree` 得不同实例，两把叶锁各锁各的树，对 `image->profiles` 这个槽的重写毫无互斥。
- **`image->semaphore` 是否保护？** 否。该实例信号量存在（`image.c:212` 创建，用于引用计数 `image.c:1195`/`1550`/`2128` 等），但 `profile.c` 从不获取它来保护 profiles 槽，保护范围不覆盖此处。
- **上游是否已串行化（单线程 executor / GIL / 调度器不变量）？** 否。IM 是 C 库，无 GIL；`Image` 被应用层在多线程间共享是该库支持的用法；多条 coder 解码分支可运行在不同线程。
- **类型系统/所有权是否消解？** 否。C 无 `Send+Sync`/`Arc<Mutex>` 之类编译期约束，这里是裸指针赋值。
- **是否仅非默认构建才发生？** 否。默认构建 + 普通多线程即触发，无需 free-threaded 或特殊编译；因此维持 high 不降级。

### 11. 修复建议

- **首选：在 `SetImageProfileInternal` 的判空-建树段用`image->semaphore` 互斥**，把「检查 `image->profiles`、必要时 `NewSplayTree` 并赋值」包进 `LockSemaphoreInfo(image->semaphore)` / `UnlockSemaphoreInfo(image->semaphore)`；但注意 `AddValueToSplayTree` 内部会再取 `splay_tree->semaphore`，与 `image->semaphore` 形成 层→叶 的锁序，需保证全局一致（不要在持 splay 叶锁时反向取 `image->semaphore`），避免引入新的锁序反转。
  - 更稳妥的写法：仅在锁内完成「创建 + 赋值」并把单一指针原子地发布，再在锁外做 `AddValueToSplayTree`；或将首建改为「一次 CAS/`InitOnce` 式」发布，保证只有一棵树被安装。
- **同族一致性**：F3（`image->properties` `property.c:4024`）、F4（`image->artifacts` `artifact.c:458`）与 F6（`image_info->options` `option.c:3242`，`ImageInfo` 无 semaphore）是同一惰性创建竞态族，建议用一个统一的「惰性 splay 槽初始化」辅助（加锁 double-check 或原子发布）统一修复，避免只补一处。
- 可选的更广修复：在这些 Set/Get 家族对 `image->profiles` 槽的读（`GetImageProfile`/迭代器）也纳入同一保护或至少原子读，以消除读者看到半初始化槽的风险。
- **修复后重新验证**：(1) 并发首建 profile 不再丢失、不再泄漏（用按名独立的两个线程各写一个 profile，断言二者都在）；(2) 确认 `image->semaphore` 与 `splay_tree->semaphore` 的锁序无反转、`AddValueToSplayTree` 回调（`compare`/`relinquish`）不在持锁时反向取外观锁；(3) 复跑多线程 repro 与 RAPID race 检测，确认 `image->profiles` 槽 1009/1010 不再报竞争。

### 12. RAPID 分析证据

来自 `findings/imagemagick-core-misc/fct-analysis/`（子系统 `imagemagick-core-misc`，canonical bug 10 ← 来源 F5）：

- **命中算法**：HB、WCP、SyncPreserving、LockSet 四种 race 检测器在 5 个 seed 上均收敛命中 `image->profiles` 槽的竞争对。`atomicity_violation`（RegionTrack、Velodrome）与 `deadlock_detection`（AirLock）在所有 seed 上均为 0（本子系统无显式事务、无嵌套锁）。
- **报告竞争对 / locId**：
  - locId `1009` — `r` @ `MagickCore/profile.c:1634` — shared var `image->profiles` — 函数 `SetImageProfile`（locmap 反查：`MagickCore/profile.c:1634`，与第 5 节 :1634 判空读点对齐）。
  - locId `1010` — `w`/create-write @ `MagickCore/profile.c:1635` — `image->profiles`（建树赋值）；LockSet 额外报告 create-write（版面 `profile.c:1635`，与第 5 节 :1635 对齐），属锁纪律视角的合理 over-approximation。
  - `SetImageProfileInternal` 事务区 locId `4003` — `txn:create-profiles` @ `profile.c:1634`（RegionTrack/Velodrome 在此设事务，但实测 0 违规）。
  - 典型竞争报文（seed 4446525590042234）：`HB` 报 `Race detected at event 7223 : T8|r(0x55690d2ca428)|1009`，同一地址的 `r` 在多事件上重复命中；`LockSet` 同时给出 `T8|r(...)|1009` 与 `T7|r(...)|1009`，佐证多个线程在同一指针槽上交错。
- **多 seed 复现**：5 个 seed（4446525590042234–4446525590042238）每个都命中 locId 1009（各 seed HB 计数 400 条、LockSet 799 条），复现率 **5/5**；`08-final.md` 记 F5 为「reproduced (RAPID 5/5)」。
- **locmap 反查对齐**：`imagemagick-core-misc_locmap.json` 中 `1009 → {file: MagickCore/profile.c, line: 1634, var: image.profiles, function: SetImageProfile}`、`1010 → {MagickCore/profile.c:1635, image.profiles, SetImageProfile}`，与第 5 节真实源码行号一致。

### 13. 备注（可选）

- 线程安全契约：`SetImageProfile`/`GetImageProfile` 等对 `image->profiles` 无文档化线程安全保证，`cct/concurrency-structure.json` 将 `image->profiles`（`profile.c:1634` read、`:1635` write）标为 `api_contract: undocumented`；本实现在 undocumented + 无同步 + 运行时操作共享状态三个条件下判定为真实缺陷。
- 去重来源：本 canonical bug（bug10）合并自 `imagemagick-core-misc/F5`（单一子系统来源，无跨子系统合并）。
- 同族风险：与 F3（`image->properties`）、F4（`image->artifacts`）、F6（`image_info->options`）共享同一「惰性创建 splay 槽检查-创建-赋值非原子」根因，建议统一修复范式（见第 11 节）；其中 F6 的 `ImageInfo` 连 per-instance semaphore 都没有，需另配锁。
- 注：`08-final.md` 中 F5 标「cannot_reproduce symptom」是指症状级（丢 profile）未在专用 repro 中稳定观测到，而 RAPID 在多 seed 稳定复现了该指针槽的竞争（见 `07-findings.json`/`08-final.md` 状态列）；两者不矛盾——race 属确定命中，症状是否外显取决于交错是否落在判空窗口内。
