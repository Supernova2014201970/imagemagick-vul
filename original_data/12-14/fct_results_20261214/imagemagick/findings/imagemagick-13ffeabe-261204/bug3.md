### 1. 标题

imagemagick: `log_info->file` 跨锁 use-after-close（`LogMagickEventList` 持 `event_semaphore` 写 `FILE*`，`CloseMagickLog` 持 `log_semaphore` `fclose` 同一 `FILE*`，两锁互不相交）

### 2. 缺陷类型

`use-after-close`（本质是对同一 `FILE*` 的跨锁释放后使用，会导致 UAF/堆破坏）。

RAPID 侧归类为 `race_detection`（以数据竞争的形式暴露：两个线程对 `log_info->file` 的无 happens-before 关系的读/写-释放访问）。多轮分析（HB / LockSet / RegionTrack / AirLock）中未命中该 FILE 竞争（见第 12 节，路径在本构建不可达），结论由结构化源码分析 + 复核确认（F3 confirmed）。

### 3. 严重性

high。

定级理由：并发 `fclose` 与 `fprintf`/`fflush` 作用于同一 `FILE*`，可致崩溃、堆破坏或静默丢日志；属于内存安全类缺陷。之所以不定为 critical：触发需要 FileHandler 被显式启用且恰有线程在收尾期调用 `CloseMagickLog`，需要一定部署条件（第 8 节），不是任意路径必现。

### 4. 涉及变量 / 资源

- `log_info->file` — `MagickCore/log.c:1339`、`:1340`、`:1343`、`:1344`、`:1345`、`:1347`、`:1360`、`:1369`、`:1371`、`:1373`、`:1374`（写路径）与 `:362`、`:364`、`:365`、`:366`（关闭路径）— `FILE *`（`LogInfo` 结构成员）— 写路径受 `event_semaphore` 保护，关闭路径受 `log_semaphore` 保护，**两把锁不同实例，对同一字段的保护不交叠**。
- `log_info->generation` — `MagickCore/log.c:1367`、`:1341`（`log_info->limit`）— 普通整型/字段 — 仅在 `event_semaphore` 下访问。
- `event_semaphore` — `MagickCore/log.c:216` 定义、`:1292-1294`（`LogMagickEventList` 加锁）、`:1393` 解锁 — `SemaphoreInfo *`（互斥锁实例）— 独立锁。
- `log_semaphore` — `MagickCore/log.c:217` 定义、`:361`（`CloseMagickLog` 加锁）、`:368` 解锁 — `SemaphoreInfo *`（互斥锁实例）— 独立锁，与 `event_semaphore` 不是同一把。
- `log_info`（`LogInfo *` 节点）— `MagickCore/log.c:1290`、`:359` 经 `GetLogInfo("*")` 取得 — 链表头节点裸指针 — 无引用计数保护（`GetLogInfo` 解锁后返回裸指针，`log.c:412-413`）。

### 5. 触发位置（file:line，经真实源码比对 + 代码片段）

竞争窗口的两端分别是"写 `log_info->file`"与"关闭并置空 `log_info->file`"，二者分处不同锁下。相关位置：

- `MagickCore/log.c:1294` — `LogMagickEventList` 对 `event_semaphore` 加锁（写路径进入临界区）。
- `MagickCore/log.c:1333` — 进入 FileHandler 分支（仅当 `log_info->handler_mask & FileHandler`）。
- `MagickCore/log.c:1339` — 读 `log_info->file` 是否非 NULL（决定 fstat/fclose）。
- `MagickCore/log.c:1340` — 对 `log_info->file` 执行 `fstat(fileno(...))`。
- `MagickCore/log.c:1343` — 轮转：对 `log_info->file` 写 `</log>`。
- `MagickCore/log.c:1344` — 轮转：`fclose(log_info->file)`。
- `MagickCore/log.c:1345` — 轮转：`log_info->file = NULL`。
- `MagickCore/log.c:1360` — 需要时 `fopen_utf8(filename,"ab")` 重新打开并写回 `log_info->file`。
- `MagickCore/log.c:1373` — `FormatLocaleFile(log_info->file, ...)` 写事件。
- `MagickCore/log.c:1374` — `fflush(log_info->file)` 刷新。
- `MagickCore/log.c:361` — `CloseMagickLog` 对 `log_semaphore` 加锁（关闭路径进入临界区，**不同锁**）。
- `MagickCore/log.c:362` — 读 `log_info->file` 是否非 NULL。
- `MagickCore/log.c:364` — 对同一 `log_info->file` 写 `</log>`。
- `MagickCore/log.c:365` — `fclose(log_info->file)`。
- `MagickCore/log.c:366` — `log_info->file = NULL`。

```text
MagickCore/log.c (真实源码，LogMagickEventList，写路径，持 event_semaphore)
1290 |   log_info=(LogInfo *) GetLogInfo("*",exception);
1292 |   if (event_semaphore == (SemaphoreInfo *) NULL)
1293 |     ActivateSemaphoreInfo(&event_semaphore);
1294 |   LockSemaphoreInfo(event_semaphore);
...
1333 |   if ((log_info->handler_mask & FileHandler) != 0)
1334 |     {
1335 |       struct stat
1336 |         file_info;
1337 |
1338 |       file_info.st_size=0;
1339 |       if (log_info->file != (FILE *) NULL)
1340 |         (void) fstat(fileno(log_info->file),&file_info);
1341 |       if (file_info.st_size > (ssize_t) (1024*1024*log_info->limit))
1342 |         {
1343 |           (void) FormatLocaleFile(log_info->file,"</log>\n");
1344 |           (void) fclose(log_info->file);
1345 |           log_info->file=(FILE *) NULL;
1346 |         }
1347 |       if (log_info->file == (FILE *) NULL)
1348 |         {
...
1360 |           log_info->file=fopen_utf8(filename,"ab");
...
1373 |       (void) FormatLocaleFile(log_info->file,"  <event>%s</event>\n",text);
1374 |       (void) fflush(log_info->file);
1375 |     }
...
1393 |   UnlockSemaphoreInfo(event_semaphore);
```

```text
MagickCore/log.c (真实源码，CloseMagickLog，关闭路径，持 log_semaphore)
348 | MagickExport void CloseMagickLog(void)
349 | {
350 |   ExceptionInfo
351 |     *exception;
352 |
353 |   LogInfo
354 |     *log_info;
355 |
356 |   if (IsEventLogging() == MagickFalse)
357 |     return;
358 |   exception=AcquireExceptionInfo();
359 |   log_info=GetLogInfo("*",exception);
360 |   exception=DestroyExceptionInfo(exception);
361 |   LockSemaphoreInfo(log_semaphore);
362 |   if (log_info->file != (FILE *) NULL)
363 |     {
364 |       (void) FormatLocaleFile(log_info->file,"</log>\n");
365 |       (void) fclose(log_info->file);
366 |       log_info->file=(FILE *) NULL;
367 |     }
368 |   UnlockSemaphoreInfo(log_semaphore);
369 | }
```

```text
MagickCore/log.c (真实源码，GetLogInfo 返回未加引用的裸节点)
407 |   LockSemaphoreInfo(log_semaphore);
408 |   ResetLinkedListIterator(log_cache);
409 |   p=(LogInfo *) GetNextValueInLinkedList(log_cache);
410 |   if ((name == (const char *) NULL) || (LocaleCompare(name,"*") == 0))
411 |     {
412 |       UnlockSemaphoreInfo(log_semaphore);
413 |       return(p);
414 |     }
```

要点：两把锁 `event_semaphore`（`:216`）与 `log_semaphore`（`:217`）是不同的 `SemaphoreInfo` 实例，`GetLogInfo("*")` 对两者都返回 `log_cache` 的同一个头节点（`log.c:408-413`）。因此写者持 A 锁、关闭者持 B 锁，对 `log_info->file` 没有共同互斥。

### 6. 并发参与方·调用栈

- **T1（日志写者，调用 `LogMagickEvent*`）**：
  - 创建点：任意线程（业务线程、worker 线程池线程、ImageMagick 内部并发进行的操作线程）。`LogMagickEvent` 在 `MagickWand`/`coders`/`MagickCore` 各处分发（如 `MagickWand/composite.c:122`、`MagickWand/drawing-wand.c:176`）。
  - 调用链：`LogMagickEvent@MagickCore/log.c:1397` →（`IsEventLogging()` 为真后）`LogMagickEventList@MagickCore/log.c:1269` → `GetLogInfo("*")@MagickCore/log.c:1290` → `LockSemaphoreInfo(event_semaphore)@MagickCore/log.c:1294` → FileHandler 分支 `@MagickCore/log.c:1333-1374` 读写 `log_info->file`。
  - 持锁状态：持 `event_semaphore`；**不持** `log_semaphore`。

- **T2（关闭者，调用 `CloseMagickLog`）**：
  - 创建点：组件/命令收尾、`MagickWand`/工具结束日志会话、或应用显式收尾路径中的线程。`CloseMagickLog` 为 `MagickExport` 公开 API（`MagickCore/log.h:89`），契约标 `mt-safe`（见第 13 节）。
  - 调用链：应用/收尾线程 → `CloseMagickLog@MagickCore/log.c:348` →（`IsEventLogging()` 为真）→ `GetLogInfo("*")@MagickCore/log.c:359` → `LockSemaphoreInfo(log_semaphore)@MagickCore/log.c:361` → `fclose(log_info->file)@MagickCore/log.c:365` + 置 NULL `@MagickCore/log.c:366`。
  - 持锁状态：持 `log_semaphore`；**不持** `event_semaphore`。

- 组件收尾另有一处同类释放：`LogComponentTerminus@MagickCore/log.c:896` 持 `log_semaphore`（`:905`）销毁 `log_cache`，最终 `DestroyLogElement@MagickCore/log.c:874` 在 `:882-884` 对 `p->file` `fclose` 并置 NULL；与写路径同样只在 `event_semaphore` 下保护，构成同族的跨锁释放窗口（见第 11 节修复建议一并覆盖）。

### 7. 线程交错时序（表格）

| step | T1（LogMagickEventList，持 event_semaphore） | T2（CloseMagickLog，持 log_semaphore） |
|---|---|---|
| 1 | | `GetLogInfo("*")` 取得头节点 @ log.c:359 |
| 2 | `GetLogInfo("*")` 取得同一头节点 @ log.c:1290 | |
| 3 | `LockSemaphoreInfo(event_semaphore)` @ log.c:1294 | |
| 4 | | `LockSemaphoreInfo(log_semaphore)` @ log.c:361（不同锁，不受 T1 影响） |
| 5 | 读 `log_info->file` != NULL @ log.c:1339 | 读 `log_info->file` != NULL @ log.c:362 |
| 6 | | `fclose(log_info->file)` @ log.c:365；`log_info->file=NULL` @ log.c:366 |
| 7 | `fstat(fileno(log_info->file))` @ log.c:1340（file 已释放）| `UnlockSemaphoreInfo(log_semaphore)` @ log.c:368 |
| 8 | `FormatLocaleFile(log_info->file,"<event>...")` @ log.c:1373 / `fflush(log_info->file)` @ log.c:1374（对已关闭 FILE 的读写）| |
| 9 | `UnlockSemaphoreInfo(event_semaphore)` @ log.c:1393 | |

另一条等价交错（轮转分支）：step 5 后 T1 在 `log.c:1343` 写 `</log>`、`:1344` `fclose`、`:1345` 置 NULL，而此时 T2 也可能在 `:365` 对同一 `FILE*` `fclose`，导致**双重 fclose / double free**；或 T1 置 NULL 后 T2 `:362` 读到 NULL 跳过，而 T1 随后 `:1360` 重新 `fopen`，此时 file 与 T2 的判断不一致——两种交错都破坏 `FILE*` 的生命周期。

### 8. 真实世界触发方式

- **部署形态**：进程内多线程使用 ImageMagick（`MAGICKCORE_THREAD_SUPPORT`，家族 A / pthread）。典型的服务端图片处理、批处理守护进程、`MagickWand` 常驻服务、或任何把 `LogMagickEvent` 路径与收尾路径放在不同线程的应用。
- **配置**：需启用文件日志 handler。`config/log.xml`（经 `LoadLogCache`→`ParseLogHandlers`，`log.c:1637-1640` 解析 `output=` 关键字）设置 `output="file"` 即可；`MagickCore/log.c:1639` 的 `handler_mask` 会在 `output` 中带 `file` 时被或上 `FileHandler`。此外 `SetLogEventMask`/`MAGICK_DEBUG` 需让事件真正被记录（`IsEventLogging()` 为真，`log.c:356`、`:1407`）。
- **负载/并发度**：至少一个线程在持续记录事件，并在日志累积到 `1024*1024*log_info->limit` 时进入轮转分支（`log.c:1341`，会 `fclose` 后重新 `fopen`，属正常负载下自然发生的关闭-重开窗口），同时另一线程在日志会话收尾时调用 `CloseMagickLog`。图像批处理流水线在线程池里并发记日志、主协程在结果聚合完毕后关闭日志，就是自然的形态。
- **构建/平台**：与 `MAGICKCORE_XML_DELEGATE` 无关——`GetConfigureOptions`（`configure.c:654`/`:176`）直接读取磁盘上的 `log.xml`，仓库自带的 `config/log.xml` 即文档化了 `output="file"` 的用法，属受支持配置，非"仅特殊构建才可达"。
- 是否需要用户违反 API 约定：**否**。`LogMagickEvent`/`LogMagickEventList`（`log.c:1274`）与 `CloseMagickLog`（`log.c:348`）均标注 `mt-safe`，从不同线程分别调用它们是 API 允许的用法。因此本缺陷在合规调用下即可触发，不依赖误用。

### 9. 触发后果

- 对已被 `fclose` 的 `FILE` 执行 `fstat`/`FormatLocaleFile`/`fflush`（use-after-close），底层 FILE 结构与关联缓冲区已被释放，可导致**堆破坏、段错误崩溃**。
- 轮转分支与关闭路径叠加时可能**双重 fclose**（double free of `FILE`），进一步破坏堆。
- 若交错导致 `log_info->file` 状态不一致，可能对 `NULL` 执行 `FormatLocaleFile`/`fflush`（对 NULL 流写入，行为未定义/崩溃），或静默丢失日志事件。
- 对用户可见影响：服务端进程可能在日志收尾/轮转时崩溃，导致正在处理的请求失败、批处理中断；日志缺失掩盖问题排查。

### 10. 为何非误报（排除同步保护）

- **是否同一把锁保护？** 否。写路径 `LogMagickEventList` 使用 `event_semaphore`（`log.c:216` 定义，`:1294` 加锁），关闭路径 `CloseMagickLog` 使用 `log_semaphore`（`log.c:217` 定义，`:361` 加锁）。二者是 `AcquireSemaphoreInfo()` 分别创建的**两个不同互斥量实例**，对同一字段 `log_info->file` 的保护范围不交叠：持 `event_semaphore` 的写者无法与持 `log_semaphore` 的关闭者互斥。组件收尾 `LogComponentTerminus`（`log.c:905`）同样走 `log_semaphore`，与写路径不互斥。
- **是否有原子/引用计数/共享所有兜底？** 否。`log_info->file` 是普通 `FILE *` 字段，无 `atomic`、无引用计数、无 `shared_ptr`。`GetLogInfo("*")` 在解锁后直接返回裸节点指针（`log.c:412-413`），调用方（`LogMagickEventList:1290`、`CloseMagickLog:359`）拿到的是同一节点，但没有任何"使用期间节点/字段不被关闭"的保证。
- **是否上游已串行化？** 否。`LogMagickEvent*` 与 `CloseMagickLog` 是分离的公开 API，可由任意线程在不同时间调用；无单线程 executor、无全局大锁覆盖二者的 `log_info->file` 访问（`event_semaphore` 与 `log_semaphore` 彼此独立）。
- **是否类型系统/所有权消解？** 不适用（C 语言，无所有权模型；C 的 `FILE*` 生命周期需显式同步）。
- **是否仅非默认构建才发生？** 否。启用 FileHandler 只需 `log.xml` 写 `output="file"`，不依赖 XML delegate（`GetConfigureOptions` 直读磁盘配置）。默认 `config/log.xml` 即给出 `output="console"` 作为示例，`file` 是文档化且受支持的同族取值，因此不是边缘构建特例。
- **RAPID 未命中的解释**：本构建 `--without-xml` 且驱动未启用 FileHandler，`log_info->file` 恒为 NULL，FileHandler 分支（`log.c:1339-1374` 的 fstat/fprintf/fflush）在该 trace 中不可达，故 HB/LockSet 只抓到 `event_logging`（1205/1206）而非 FILE 竞争（1201–1204 在 trace 中无写端，见第 12 节）。这不否定缺陷，属路径不可达（`cannot_reproduce`，复核判 F3 confirmed）。

### 11. 修复建议

- **统一锁**：让 `LogMagickEventList` 的 FileHandler 分支与 `CloseMagickLog`（及 `LogComponentTerminus`/`DestroyLogElement`）对 `log_info->file` 使用**同一把锁**。最直接的做法是让写路径在访问 `log_info->file` 时改持 `log_semaphore`（或在 `event_semaphore` 与 `log_semaphore` 之间建立明确的锁序并在两处都加同一把），确保"关闭"与"写/轮转/重开"互斥。
- **或引入生命周期保护**：对 `LogInfo` 节点加引用计数/使用期标记——`GetLogInfo` 返回前递增引用，`LogMagickEventList`/`CloseMagickLog` 用完递减；`CloseMagickLog` 仅在无写者在用时才 `fclose`（或把关闭推迟到引用归零）。这样即使两把锁不同也能保证 FILE 不被他方在使用中被关闭。
- **注意重入/锁序**：`GetLogInfo` 本身已持 `log_semaphore`（`log.c:407-424`）；若写路径改持 `log_semaphore`，应避免 `GetLogInfo` 返回后再次对同一非递归锁重复加锁导致自锁——宜在 `GetLogInfo` 返回节点的同一临界区内完成引用/使用标记，或用递归锁/引用计数方案。修复后需重点复验：并发 `LogMagickEvent` 与 `CloseMagickLog` 在 FileHandler 开启、日志轮转（`log.c:1341`）与收尾并发下不再出现 `fclose` 与写并发。
- **补测**：以 `log.xml` 设 `output="file"`、多线程持续 `LogMagickEvent(ResourceEvent,...)` 同时周期性 `CloseMagickLog`，配合 ASan/valgrind 验证无 use-after-close。

### 12. RAPID 分析证据

本 bug 对应子系统 `imagemagick-core-semaphore` 的唯一来源 `F3`（`merged_from: ["imagemagick-core-semaphore/F3"]`）。

- **命中算法**：HB、LockSet（race_detection，作为"对 `log_info->file` 的跨锁读写"目标变量之一建模）；AirLock（deadlock_detection，用于排除死锁）、RegionTrack（atomicity）对本 bug 无命中。实际 struct 分析阈值为：本次 5 seed 的 trace 中，FileHandler 写路径**不可达**，故 FILE 竞争（1201–1204）未在任一 seed 触发，RAPID 结果中表现为 `cannot_reproduce`（路径不可达），缺陷由结构化源码复核确认。
- **locmap 反查**（`imagemagick-core_locmap.json`）：

  | locId | file:line | var | function |
  |---|---|---|---|
  | 1201 | `MagickCore/log.c:363` | `log_info->file` | CloseMagickLog |
  | 1202 | `MagickCore/log.c:368` | `log_info->file` | CloseMagickLog |
  | 1203 | `MagickCore/log.c:1353` | `log_info->file` | LogMagickEventList |
  | 1204 | `MagickCore/log.c:1360` | `log_info->file` | LogMagickEventList |

  其中 1201/1202 对应第 5 节的 `CloseMagickLog` 关闭与置空（真实源码 `:362-368` 附近）；1203/1204 对应 `LogMagickEventList` 的 FileHandler 写/重开分支（真实源码 `:1347-1374` 区域）。
- **报告的操作对/线程**：目标竞争对为 `w(log_info->file)`（写路径，线程 T0 `LogMagickEventList`，持 `event_semaphore`）vs `w/r(log_info->file)`（关闭路径，线程 T1 `CloseMagickLog`，持 `log_semaphore`），即 `LogMagickEventList` 与 `CloseMagickLog` 两线程对同一 `FILE*` 的无 happens-before 访问。
- **多 seed 复现情况**：5 个 seed（base `2459841295815473`）均无 FILE 竞争命中——实测 trace 中 `1201`（`CloseMagickLog` 侧 `log_info->file` 读）每 seed 出现 4000 次，但 `1202/1203/1204`（写/关闭端）在全部 5 seed 中均为 0 次，印证 FileHandler 写路径与关闭端在本构建未同时到达，故 HB/LockSet 只能对 `event_logging`（locId 1205/1206）与 `temporary_resources`（1105–1108）报出竞争。该 FILE 竞争属"结构确定但本构建路径不可达"的 latent 缺陷（复核 F3 = confirmed）。
- **旁证**：同一子系统 `review-verdict.json` 将 F3 列为 `confirmed`（severity high），note 明确"两把互斥量 `event_semaphore` vs `log_semaphore` 对同一 `log_info->file` 的保护不交叠"，与本节一致。

### 13. 备注

- **契约**：`LogMagickEvent`/`LogMagickEventList`（`MagickCore/log.c:1397`/`:1274`）与 `CloseMagickLog`（`MagickCore/log.c:348`，`MagickCore/log.h:89`）均为 `MagickExport` 且标注 `mt-safe`（`01-concurrency-structure.md` 的 Thread-Safety Contracts 表）。即在 API 允许的并发用法下，二者可被不同线程调用，故本缺陷非误用。
- **相关内部状态**：`GetLogInfo`（`log.c:396`）对静态缓存返回无引用计数的裸节点，是同类跨锁问题的根源之一（`01-concurrency-structure.md` 标其为 undocumented / 返回未引用节点）；修复时建议同步审视 `GetLogInfo` 的节点生命周期约定。
- **去重来源**：本 canonical bug 仅由一个子系统发现——`imagemagick-core-semaphore`（原始 id `F3`）。同子系统的 `F1`（temporary_resources SplayTree，误报）、`F2`（`event_logging` 陈旧读，by-design）与本 bug 无关，不并入本篇。
- **分析构建限制**：本次 trace 构建 `--without-xml` 且驱动 `instrument/driver.c` 未启用 FileHandler，故 RAPID 未能现场触发本路径（见第 12 节）；但这只是分析环境的不可达，不影响缺陷在真实部署（`log.xml` 设 `output="file"`）下的可发生性。
