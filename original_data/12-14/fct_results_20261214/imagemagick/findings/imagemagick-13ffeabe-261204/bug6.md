### 1. 标题

ImageMagick: `SimilarityImage` 中共享 `similarity_metric`/`offset` 的锁外读与临界区 RMW 构成数据竞争（check-then-act 不在 critical 内）

### 2. 缺陷类型

`data race`

旁注：本次 RAPID 报告的是 `race_detection` 类（HB / WCP / SHB / SyncPreserving / FHB 命中），atomicity 检测器（RegionTrack / Velodrome）返回 0。这是一个纯粹的跨线程数据竞争，根因在于对共享状态 `*similarity_metric`（以及与之配套维护的 `offset`）的"判定读 + 写入"复合操作未整体进入 `#pragma omp critical`。

### 3. 严重性

`high`。

定级理由：多 OpenMP worker 并发地在临界区外测试 `similarity < *similarity_metric`、又在临界区内写回 `offset` 与 `*similarity_metric`，会让"记录的最优相似度"与"对应 offset"来自不同次更新或记录的不是真正最优值——即 `magick compare -subimage-search` / `-compare` / `MagickSimilarityImage` 这条**正常、文档化**的 API 路径会静默返回错误的匹配位置/量化指标（可文档化触发路径上的真实未定义行为 + 静默结果错误），但不会造成内存破坏或崩溃，故为 high 而非 critical。

### 4. 涉及变量 / 资源

- `*similarity_metric`（`double`，指向调用者栈上变量）— 声明/初值 `MagickCore/compare.c:2204`；读在 `compare.c:2244`（行首预检）、`compare.c:2261`（列预检）、`compare.c:2270`（arg-min 判定），写在 `compare.c:2274` — 普通 double — **无同步保护**（写端位于 `omp critical` 内，但其判定读与另两处预检读都在 critical 之外，仅有 `omp flush`，flush 只保证可见性顺序、不提供互斥）。
- `offset->x` / `offset->y`（`RectangleInfo`，指向调用者栈上变量）— 写在 `MagickCore/compare.c:2272`/`:2273` — 普通 `ssize_t` 字段 — **无同步保护**（与 `*similarity_metric` 在同一个锁外 check-then-act 块中一起更新，但该块整体不在 critical 内）。
- OpenMP 临界区名 `MagickCore_SimilarityImage` — `MagickCore/compare.c:2265` — 命名 critical（全局互斥）— 但**保护范围仅覆盖紧随其后的 `1.0-similarity` 单条 if 语句**（该 `if` 无花括号，见第 5 节），并不覆盖 check-then-act。

### 5. 触发位置（file:line，经真实源码比对 + 代码片段）

竞争窗口位于 `SimilarityImage()`（`MagickCore/compare.c:2175`）内部、OpenMP 行并行区（`compare.c:2224`）中。相关位置：

- `MagickCore/compare.c:2224-2226` — `#pragma omp parallel for schedule(static,4) shared(progress,status,similarity_metric) magick_number_threads(...)`：建立 OpenMP 线程团队，多核默认 team 线程数 > 1。
- `MagickCore/compare.c:2242` / `:2244` — 行首 `omp flush(similarity_metric)` + 锁外读 `if (*similarity_metric <= similarity_threshold)`。
- `MagickCore/compare.c:2259` / `:2261` — 列首 `omp flush(similarity_metric)` + 锁外读 `if (*similarity_metric <= similarity_threshold)`（早退判定）。
- `MagickCore/compare.c:2264-2269` — `#pragma omp critical (MagickCore_SimilarityImage)` 仅前缀约束其后的 `if ((metric==...)||(metric==...)) similarity=1.0-similarity;` 单条语句（该 if 无花括号）。
- `MagickCore/compare.c:2270-2275` — **锁外** check-then-act：`if (similarity < *similarity_metric){ offset->x=x; offset->y=y; *similarity_metric=similarity; }`（读 `*similarity_metric`、写 `offset->x/y`、写 `*similarity_metric`）。

```c
MagickCore/compare.c (真实源码 @ 13ffeab)
2223 | #if defined(MAGICKCORE_OPENMP_SUPPORT)
2224 |   #pragma omp parallel for schedule(static,4) \
2225 |     shared(progress,status,similarity_metric) \
2226 |     magick_number_threads(image,image,image->rows-reference->rows+1,1)
2227 | #endif
2228 |   for (y=0; y < (ssize_t) (image->rows-reference->rows+1); y++)
...
2241 | #if defined(MAGICKCORE_OPENMP_SUPPORT)
2242 |     #pragma omp flush(similarity_metric)
2243 | #endif
2244 |     if (*similarity_metric <= similarity_threshold)
2245 |       continue;
...
2258 | #if defined(MAGICKCORE_OPENMP_SUPPORT)
2259 |       #pragma omp flush(similarity_metric)
2260 | #endif
2261 |       if (*similarity_metric <= similarity_threshold)
2262 |         break;
2263 |       similarity=GetSimilarityMetric(image,reference,metric,x,y,exception);
2264 | #if defined(MAGICKCORE_OPENMP_SUPPORT)
2265 |       #pragma omp critical (MagickCore_SimilarityImage)
2266 | #endif
2267 |       if ((metric == NormalizedCrossCorrelationErrorMetric) ||
2268 |           (metric == UndefinedErrorMetric))
2269 |         similarity=1.0-similarity;
2270 |       if (similarity < *similarity_metric)
2271 |         {
2272 |           offset->x=x;
2273 |           offset->y=y;
2274 |           *similarity_metric=similarity;
2275 |         }
```

要点：`#pragma omp critical`（2265）只作用于紧随其后的语句。由于 2267 的 `if` 没有花括号，其受控体是单条 `similarity=1.0-similarity;`（2269）。**2264 之后没有第二个 `#pragma omp critical`**，因此 2270-2275 的"比较 `similarity < *similarity_metric` 再更新 `offset`/`*similarity_metric`"整块处于临界区之外，多个 worker 会并发执行该 check-then-act。

### 6. 并发参与方·调用栈

`SimilarityImage()` 自己用 OpenMP 行并行创建 worker 团队；调用它的、可能在不同的外层线程/进程中有多条入口路径。

- **T_main（派生 OpenMP 团队的调用线程，trace 中记为 T0）**：从任一入口进入 `SimilarityImage` 后执行 `#pragma omp parallel for`（`compare.c:2224`），派生 Family A OS 线程团队。调用链（三条真实入口）：
  - `MagickSimilarityImage`（公共 Wand API）`MagickWand/magick-image.c:11027` → `SimilarityImage` `MagickWand/magick-image.c:11044` → `MagickCore/compare.c:2175`
  - `CompareImagesCommand`（CLI `magick compare ... -subimage-search`）`MagickWand/compare.c:1165` → `MagickCore/compare.c:2175`
  - CLI `-compare` 路径 `MagickWand/operation.c:4514` → `MagickCore/compare.c:2175`
- **T_worker（OpenMP 工作线程，trace 中记为 T1..Tn）**：由 2224 的 `parallel for` 创建，按 `schedule(static,4)` 切成若干 y 行条带；每个 worker 在自己的行列迭代里执行 2261 的锁外早退读、以及 2270-2275 的锁外 check-then-act；**只有 2267-2269 的 `1.0-similarity` 那段**由命名 critical 串行化。

持锁关系：全体 worker 共享同一把命名 critical `MagickCore_SimilarityImage`。写端 2267-2269 持锁；arg-min 判定与 `offset`/`*similarity_metric` 写（2270-2275）与两处阈值预检读（2244/2261）**不持锁**。

### 7. 线程交错时序

| step | T0（持锁 worker） | T1（另一 worker） |
|---|---|---|
| 1 | 在 2261 读 `*similarity_metric`（当前 M）判定大于阈值，进入内层循环 | 在 2261 读 `*similarity_metric`（当前 M）判定大于阈值，进入内层循环 |
| 2 | 计算 similarity_A；在 2270 锁外读 `*similarity_metric`=M，判定 `A < M` 成立 | 计算 similarity_B（B < A）；在 2270 锁外读 `*similarity_metric`=M，判定 `B < M` 成立 |
| 3 | | 在 2272-2274 写 `offset=(x_B,y_B)`、`*similarity_metric=B` |
| 4 | 在 2272-2274 写 `offset=(x_A,y_A)`、`*similarity_metric=A` | |
| 5 | 结束该行迭代；最终 `*similarity_metric=A` 但 `offset=(x_A,y_A)`，而 B<A | 先前写入被覆盖；两 worker 的读(M)与对方写(A/B)之间无 happens-before |

关键：step 2 的锁外读（2270，以及 2261）与 step 3/4 的写（2274）是同一内存 (`*similarity_metric`、`offset`) 的无 HB 并发读写 → 数据竞争。更糟的是 check 与 act 相邻但**不在同一互斥区**：T1 可能"先 check 为真（看到旧 M）→ T0 写入更优值 B → T1 再 act 把更差值 A 覆盖回去"，造成最终记录值非真正最小值，且 `offset` 与 `*similarity_metric` 可能来自不同 worker 的更新（arg-min 失配）。

### 8. 真实世界触发方式

- 部署形态：任何以多线程/多核运行 ImageMagick 的正常部署。构建开启 `MAGICKCORE_OPENMP_SUPPORT`（`configure`/`AC_OPENMP` 默认开启）。
- 并发度：`SimilarityImage` 内部 `magick_number_threads(...)`（`MagickCore/thread-private.h:34`）在内存/mmap 缓存下取 `min(ThreadResource, chunk/64)`，chunk 为相似度搜索窗口行数 `image->rows-reference->rows+1`；只要该行数 ≥ 64 且 `ThreadResource ≥ 2`（多核默认满足），team 线程数即 > 1。
- 负载模式/配置：调用文档化的 `magick compare -metric NCC -subimage-search big sub diff`（`www/compare.html:128-130`）、`-compare` 路径，或程序内直接调用公共 API `MagickSimilarityImage` / `MagickWand/compare.c` 的 subimage 搜索。均为正常 API/CLI 用法，**不需要用户违反任何线程安全约定**。
- 平台：Family A OS 线程（OpenMP），无需特殊构建标志即可自然发生；多个 CCT seed（wand-display 3 个、core-imageops 4 个）均自然复现。

### 9. 触发后果

- 静默结果错误：`-subimage-search` / `MagickSimilarityImage` 返回的最优 `offset` 可能与记录的 `*similarity_metric` 不一致，或记录的不是真正最小值——用户得到错误的匹配位置/量化相似度，且无任何报错。
- 性能放大：早退判定（2244/2261）读到陈旧值，worker 会重复计算本应因"已足够优"而跳过的候选。
- 内存模型层面：对 `double`/`ssize_t` 的并发无同步读写是 C11 数据竞争（未定义行为），可被编译器重排/tearing 破坏。
- 无崩溃、无内存破坏、无泄漏。与第 3 节 high 一致（静默错误而非内存安全）。

### 10. 为何非误报（排除同步保护的论证）

- 是否有锁/原子/happens-before？→ 写端（2274 及 2272/2273）名义上虽与 2267 的 critical 同属 `MagickCore_SimilarityImage`，但 2265 的 `#pragma omp critical` 因 2267 的 `if` 无花括号而**只覆盖 `similarity=1.0-similarity;` 一条语句**；2270-2275 的 check-then-act 位于该 critical 之外。两处阈值预检读（2244/2261）同样在 critical 之外。`#pragma omp flush(similarity_metric)`（2242/2259）只是内存可见性屏障，**不提供互斥/原子性**，故读写之间无 happens-before 边 → 确为数据竞争。
- 是否上游已串行化（单线程 executor/GIL/调度器不变量）？→ 否。竞争就在 `SimilarityImage` 自己的 `#pragma omp parallel for`（2224）内部，多 worker 天然并发执行；`schedule(static,4)` 按行条带切分，不同 worker 处理不同 y，但共享同一 `*similarity_metric`/`offset`。
- 是否类型系统/所有权已消解（Rust Send+Sync / Arc/Mutex）？→ 否，这是 C + OpenMP，无所有权/类型级互斥，`shared(...)` 仅声明共享不提供同步。
- 是否仅非默认构建才发生（free-threaded/特殊编译）？→ 否，默认 OpenMP 构建、默认多核 ThreadResource 即触发；documented 的 `-subimage-search` 路径直接命中。故未因"仅特殊构建"降级。

补充：极小的窗口（例如窗口行数 < 64 导致单线程）不触发；这不改变默认多核部署下"可文档化触发"的判定。

### 11. 修复建议

- 首选：把整段 arg-min 复合操作（`if (similarity < *similarity_metric){...}`，2270-2275）**移入同一个 `#pragma omp critical (MagickCore_SimilarityImage)` 区**，即让 check 与 act 在同一命名 critical 内原子完成；同时让 2244/2261 的阈值早退判定也在其自身的临界区读或用原子方式读，避免锁外撕裂读。
- 替代（更彻底、避免每像素 critical 的串行化开销）：改用 `#pragma omp` 的 `reduction(min:...)` 或先各 worker 局部求各自的 (best, x, y)，循环结束后再在单一临界区/串行段里合并；对 `*similarity_metric` 的早退读取用 `#pragma omp atomic read` 或把 `similarity_metric` 包成 C11 `_Atomic double`（注意 double 原子需平台支持，否则用互斥封装）。
- 修复后需重新验证的点：(a) `offset` 与 `*similarity_metric` 必须来自同一次更新（arg-min 一致）；(b) 早退判定的读要能观察到其它 worker 已写入的更优值才可提前退出（否则只是性能损失、不是错误，但需保证不读到撕裂值）；(c) 不要把 `SetImageProgress`（2306-2313 已在其自有 critical 内）与像素处理合并进同一临界区以免放大锁竞争或引入重入问题；(d) 用 TSan/`-fsanitize=thread -fopenmp` 复跑确认 2270/2274 及 2244/2261 的读写对不再报 race。

### 12. RAPID 分析证据

两个子系统的分析（同为 `/src/imagemagick @ 13ffeab`）都命中同一根因的 `SimilarityImage` 竞争。

### imagemagick-wand-display（CCT，Family A，3 seeds）

- 命中算法：`SHB` / `SyncPreserving` / `FHB`（预测式、去重算法）在 3 个 seed 上一致收敛到 **1 个唯一竞争对（2 个 racy events）**：`T0|w(*similarity_metric)|1009 ↔ T1|r(*similarity_metric)|1008`。`HB`/`WCP` 保守地报告全部读 vs 单写（18947/18868/12622 条），`LockSet` 全部过近似；`RegionTrack`/`Velodrome` 均 0（整段并行搜索被模型化为单个事务）。
- 多 seed 复现：3/3 seed 均命中（`cct/runs/{1,2,3}`）。例：`runs/1/rapid/SyncPreserving.stdout.txt` 报 `event 10 T0|w(0x7ffcd5e33ce0)|1009` 与 `event 12 T1|r(0x7ffcd5e33ce0)|1008`；`trace.std` 可见 `T0|fork(T1)|9001`、`T0|begin|4001` ... `T0|w(0x...ce0)|1009` ... `T1|r(0x...ce0)|1008`。
- locId 反查（`imagemagick-wand-display_locmap.json`）：`1008` = `MagickCore/compare.c` `SimilarityImage` 的"critical 内 RMW 读 `*similarity_metric`"（`if (similarity < *similarity_metric)`），`1009` = 同处"critical 内 RMW 写 `*similarity_metric=similarity`"。对应本报告第 5 节 `compare.c:2270`/`:2274`。另有 `1006`/`1007` 为锁外阈值预检读（对应 2244/2261）。

### imagemagick-core-imageops（CCT，4 seeds）

- 命中算法：`HB` 与 `WCP`（seed 3942873152798708 各 2,543,869 事件 / 14 racy loc，二者完全一致），`RegionTrack` 0、`Velodrome` 未在预算内出结论。
- 与本 bug 相关 locId（`imagemagick_libMagickCore_locmap.json` 反查）：`1302`→`compare.c:2250`（行首预检读）、`1305`→`compare.c:2277`、`1306`→`compare.c:2279`（arg-min 判定读）、`1307`→`compare.c:2285`（`offset->x` 写）、`1308`→`compare.c:2286`（`offset->y` 写）、`1309`→`compare.c:2287`（`*similarity_metric` 写）——均属 `SimilarityImage`。注意该子系统的插桩版此处行号较原始版有系统偏移（locmap 因插桩行偏移标注为 2250/2277/,…，而真实原始源码为 2244/2261/2270/2272/2273/2274，见第 5 节，以原始 `compare.c` 为准）。trace 中可见 `T2|begin|4502` → `T2|r(…6b8)|1306`/`w(…710)|1307`/`w(…718)|1308`/`w(…6b8)|1309` → `T2|end|4502`，即区域 4502（TB2 `compare-then-update similarity_metric/offset`，`compare.c:2270`）为 check-then-act 事务。
- 多 seed 复现：4/4 seed（`cct/runs/{3942873152798708..8711}`）均报 `SimilarityImage` 的 `*similarity_metric`/`offset` 竞争（union-dedup 中 1302/1305/1306/1307/1308/1309 列为 genuine race，分别出现在 3-4 个 seed）。
- 与第 5 节对齐：`1306`（判定读）= `compare.c:2270`；`1307/1308/1309`（写）= `compare.c:2272/2273/2274`；`1302/1305`（预检读）= `compare.c:2244/2261`。

> 说明：core-imageops 的 RegionTrack 报 0，是因为其把整段 `parallel for` 当作单一事务（begin/end 包裹 4502），竞争发生在"临界区外读 vs 临界区内写"而非事务内串行化违规；wand-display 的预测式 SHB/SyncPreserving 才精确定位到 1008↔1009 这一唯一竞争对。

### 13. 备注

- 契约：`MagickCore` 声称线程安全（含 data race detection 承诺）；`SimilarityImage` 的并行归约本意是通过命名 critical 串行化，但因 `#pragma omp critical` 只作用于无花括号 `if` 的单条语句，实际未覆盖 arg-min，属实现缺陷而非调用方误用。`MagickWand/compare.c` / `MagickWand/magick-image.c` 调用处无额外线程安全约定。
- 去重来源：本 canonical bug 由两处发现合并——`imagemagick-core-imageops/F2`（`MagickCore/compare.c` 的 check-then-act，high）与 `imagemagick-wand-display/F1`（`*similarity_metric` 锁内 RMW ↔ 锁外阈值读，high）。二者指向同一函数、同一共享状态、同一未加锁 check-then-act，故合并。
- 相关但不属于本 bug（仅作背景，维持原判定）：core-imageops F1（`GetImageTotalInkDensity` 的 `total_ink_density` 竞争，medium）、wand-display F2（composite/compare/attribute 的 `shared status` 错误路径竞争，判 by-design 安全回退）、FP1–FP5（Hull 跨 barrier 误报、display.c static X11 编辑态违约误用）均与本 bug 无关。
