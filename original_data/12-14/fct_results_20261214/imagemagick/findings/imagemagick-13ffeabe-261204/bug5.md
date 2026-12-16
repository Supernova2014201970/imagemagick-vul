### 1. 标题

imagemagick: `DrawGradientImage` 以 `const DrawInfo *` 传入却原地 `qsort` 调用者的 `gradient.stops`，并发读导致 StopInfo 数组撕裂（渲染静默错误 + 潜在越界读）

### 2. 缺陷类型

`data race`（数据竞争：一处无同步的写——`qsort` 交换 `StopInfo`——与另一处的无同步读——逐扫描线读取 `gradient->stops[i]`——并发于同一内存，无 happens-before）。

旁注：RAPID 的 `race_detection` 算法（HB / SyncPreserving / WCP）报告该竞争；同时 `01-concurrency-structure.md` 将其记为 `[atomicity risk] TB-4`（site 4004），因为 `qsort` 前的数组状态被另一线程在排序中间态读到。本文按去重结论以 data race 归类。

### 3. 严重性

`high`。定级理由：触发后可致梯度渲染的**静默错误**（像素颜色错误、用户无感知）；且后续按 `offset` 有序性做的边界判断（`i`/`j`）在读到撕裂的 offset 时可越界访问 `stops` 数组（OOB 读，可崩溃）。不属 critical（无 RCE/持久化数据损坏），但高于 medium（渲染结果错误 + 潜在 OOB）。

### 4. 涉及变量 / 资源

- `draw_info->gradient.stops` — `MagickCore/draw.h:162`（`GradientInfo.stops`，`StopInfo *`） — 普通指针字段（指向一段 `StopInfo` 数组） — **无任何同步保护**；`DrawGradientImage` 在 `draw.c:3426` 无锁 `qsort` 之，OpenMP worker 在 `draw.c:3488-3537` 等处无锁逐元素读之。
- `StopInfo.offset`（`draw.h:143`，`double`）与 `StopInfo.color`（`draw.h:139`，`PixelInfo`） — 数组中每个元素的字段 — 普通字段 — 无同步；`qsort` 以元素为粒度拷贝/交换，读方可看到 offset 与 color 来自不同步状态（元素级撕裂）。
- `draw_info->gradient.number_stops` — `draw.h:165`（`size_t`） — 普通字段 — 只读（本竞争中不被写），用于循环上界；不作为竞争对象，但与 `stops` 一起决定遍历范围。
- `draw_info` 本身 — 形参 `const DrawInfo *draw_info`（`draw.c:3388`） — const 指针 — 函数却通过 `gradient=(&draw_info->gradient)`（`draw.c:3425`）取得非 const 视图并改写其内容，违反自身 const 契约。

### 5. 触发位置（file:line，经真实源码比对 + 代码片段）

- `MagickCore/draw.c:3387-3388` — `DrawGradientImage` 定义，形参为 `const DrawInfo *draw_info`，契约上承诺不改调用者状态。
- `MagickCore/draw.c:3425` — `gradient=(&draw_info->gradient)`：从 const 入参取出非 const 的 gradient 视图。
- `MagickCore/draw.c:3426-3427` — **写**：`qsort` 原地排序 `gradient->stops`，每个 `StopInfo` 被多次读/写交换（竞争写点，locId 1005）。
- `MagickCore/draw.c:3488-3504`（及 `3522-3538`、`3578-3602` 的 Reflect/Repeat 分支） — **读**：OpenMP worker 逐扫描线按 `gradient->stops[i].offset` 做边界搜索并读取 `.color` 混合（竞争读点）。
- `MagickCore/paint.c:613` — `GradientImage` 内部以自建局部 `draw_info`（`paint.c:429` `AcquireDrawInfo`）调用 `DrawGradientImage`，随后 `paint.c:614` 销毁，不共享；说明内置调用方不暴露该竞争，暴露面是公开 API 被共享 `DrawInfo` 调用。

真实源码逐字截取（`/src/imagemagick`，基线 13ffeabe / ImageMagick 7.0.7-22）：

```
MagickCore/draw.c
3387 | MagickExport MagickBooleanType DrawGradientImage(Image *image,
3388 |   const DrawInfo *draw_info,ExceptionInfo *exception)
3389 | {
...
3424 |   assert(draw_info != (const DrawInfo *) NULL);
3425 |   gradient=(&draw_info->gradient);
3426 |   qsort(gradient->stops,gradient->number_stops,sizeof(StopInfo),
3427 |     StopInfoCompare);
3428 |   gradient_vector=(&gradient->gradient_vector);
...
3436 | #if defined(MAGICKCORE_OPENMP_SUPPORT)
3437 |   #pragma omp parallel for schedule(static,4) shared(status) \
3438 |     magick_number_threads(image,image,bounding_box.height-bounding_box.y,1)
3439 | #endif
3440 |   for (y=bounding_box.y; y < (ssize_t) bounding_box.height; y++)
3441 |   {
```

```
MagickCore/draw.c  (OpenMP 扫描线体内逐元素读 stops，PadSpread 分支为例)
3488 |           for (i=0; i < (ssize_t) gradient->number_stops; i++)
3489 |             if (offset < gradient->stops[i].offset)
3490 |               break;
3491 |           if ((offset < 0.0) || (i == 0))
3492 |             composite=gradient->stops[0].color;
3493 |           else
3494 |             if ((offset > 1.0) || (i == (ssize_t) gradient->number_stops))
3495 |               composite=gradient->stops[gradient->number_stops-1].color;
3496 |             else
3497 |               {
3498 |                 j=i;
3499 |                 i--;
3500 |                 alpha=(offset-gradient->stops[i].offset)/
3501 |                   (gradient->stops[j].offset-gradient->stops[i].offset);
3502 |                 CompositePixelInfoBlend(&gradient->stops[i].color,1.0-alpha,
3503 |                   &gradient->stops[j].color,alpha,&composite);
3504 |               }
```

```
MagickCore/draw.c  (比较器按 offset 排序；元素级拷贝交换)
3372 | static int StopInfoCompare(const void *x,const void *y)
3373 | {
3374 |   StopInfo
3375 |     *stop_1,
3376 |     *stop_2;
3377 |
3378 |   stop_1=(StopInfo *) x;
3379 |   stop_2=(StopInfo *) y;
3380 |   if (stop_1->offset > stop_2->offset)
3381 |     return(1);
3382 |   if (fabs(stop_1->offset-stop_2->offset) <= DrawEpsilon)
3383 |     return(0);
3384 |   return(-1);
3385 | }
```

```
MagickCore/draw.h  (被撕裂的元素类型)
136 |
137 | typedef struct _StopInfo
138 | {
139 |   PixelInfo
140 |     color;
141 |
142 |   double
143 |     offset;
144 | } StopInfo;
```

### 6. 并发参与方·调用栈

`DrawGradientImage` 是 `MagickExport` 公开 API（声明 `MagickCore/draw.h:377`：`DrawGradientImage(Image *,const DrawInfo *,ExceptionInfo *)`）。内置调用 `paint.c:613` 用局部 `draw_info`，不会并发暴露；暴露面是应用/绑定层直接或经内部调用并发使用同一 `DrawInfo`。

- **T1（排序方 / 另一绘图线程）**：由应用线程池/绑定层的 worker 创建 → 进入 `DrawGradientImage@draw.c:3387` → 在 `draw.c:3426` 执行 `qsort(gradient->stops,...)`。**不持任何锁**。
- **T2（读方 / OpenMP worker，或另一线程的绘图）**：
  - 若为一次 `DrawGradientImage` 内的 OpenMP 并行区：该函数在 `draw.c:3437-3440` 由 `#pragma omp parallel for` 派生 worker（T5..T28 之类的 OpenMP 线程），在扫描线体内于 `draw.c:3488+` 读 `gradient->stops`。**不持任何锁**。
  - 若为另一并发绘图线程：另一路 `DrawGradientImage@draw.c:3387`（不同 `image`、共享 `draw_info`）同样在 `draw.c:3488+` 读 `stops`，同时在 `draw.c:3426` 也 `qsort` 同一数组 → 竞争写-写/写-读叠加。**不持任何锁**。

向上：调用方（应用多线程渲染、`MagickWand`/脚本绑定的并行 worker）把同一个 `const DrawInfo *` 传给多次 `DrawGradientImage` 调用——const 签名让共享看起来合法。向下：两侧都直接触达 `gradient->stops`，中间没有任何 semaphore / 互斥 / 原子。注意 `DrawGradientImage` 内部也没有对 `draw_info->gradient` 加任何 `draw_semaphore`（全函数无 `LockSemaphoreInfo`）。

### 7. 线程交错时序

| step | T1（qsort 写） | T2（读 stops） |
|---|---|---|
| 1 | 进入 `DrawGradientImage@draw.c:3387`，`gradient=(&draw_info->gradient)@3425` | |
| 2 | `qsort` 开始，在 `draw.c:3426` 交换 `stops[i]` 与 `stops[j]`，元素的 `offset`/`color` 拷贝处于中间态 | |
| 3 | | 进入 OpenMP 体 / 另一绘图线程，在 `draw.c:3488` 读 `gradient->number_stops` 做循环，在 `3489` 读 `gradient->stops[i].offset`（该元素正被 qsort 移动 → 读到中间态/错位 offset） |
| 4 | `qsort` 继续交换，另一元素被就地改写 | 在 `draw.c:3500-3502` 用读到的不一致 `stops[i].offset`/`stops[j].offset` 计算 `alpha`，并读 `.color`——offset 与 color 可能来自不同元素（元素级撕裂） |
| 5 | 排序完成 | 边界搜索基于被移动过的 offset 得出错误的 `i`，回退分支使 `i--` 后 `i` 可能为负或 `j==number_stops` → `stops[i]`/`stops[j]` 越界读 → **错误像素 / OOB 读** |

若为两个线程各自调用 `DrawGradientImage`（都做 `qsort`）：step 2 的写与另一线程在 `draw.c:3426` 的写直接构成写-写竞争，`qsort` 的交换在彼此之间被打断，数组最终可能既不等于 A 的排序也不等于 B 的排序，读方在任何时刻都得不到一致快照。

### 8. 真实世界触发方式

- 部署形态：应用（或语言绑定、批处理服务器）使用 `DrawGradientImage` 公开 API 渲染梯度，并在多个 worker 线程间**复用同一个 `DrawInfo`**。由于签名为 `const DrawInfo *`，"共享只读 DrawInfo" 是调用者眼中完全合法的用法（const 即"我不会改它"的承诺）。
- 并发度：≥2 线程（或单次调用内部的 OpenMP worker 与一次重叠的另一次调用）同时触达同一 `gradient.stops`。需要 `number_stops > 1` 才会真正发生元素交换（单 stop 时 `qsort` 无可交换元素）。
- 负载模式：两个线程同时对**不同** `Image` 做梯度绘制但共享 `DrawInfo`；或一次绘制的 OpenMP 扫描线体仍在对同一 stops 读取时，另一线程对同一 `DrawInfo` 再次触发 `DrawGradientImage`。
- 平台/构建：OpenMP 已启用时，在函数**自身**内就会派生并发读方（`draw.c:3437`），无需多线程调用方即可能触发（一次调用内 qsort 与 worker 读之间存在窗口，主要在多线程调用方场景下被放大）；无 OpenMP 时需外部多线程共享 `DrawInfo` 才会触发。
- 契约层面：严格说这是"共享 `DrawInfo` 跨调用"的用法，但函数自身以 `const` 承诺不改入参，**正是这种共享被 const 契约鼓励**，因此不是纯粹"违反 API 约定"的误用；这一事实支撑了 high 而非降级。

### 9. 触发后果

- 静默错误：梯度像素颜色/位置错误（`offset` 在 qsort 中间态被读，插值 `alpha` 出错），用户不感知失败即得到错误图像。
- OOB 读：边界搜索依赖 `offset` 有序性，撕裂时 `i` 可能落在 `[0, number_stops]` 之外或 `j` 越界，`stops[i]`/`stops[j]` 越界访问，可能读脏内存乃至崩溃。
- 调用者状态被改写：`DrawGradientImage` 违反了 `const DrawInfo *` 契约，原地把调用者 `gradient.stops` 排成有序——调用者后续若假设 stops 保持原有顺序也会得到意外结果。
- 与第 3 节一致：high（静默渲染错误 + 潜在 OOB），非 critical（无远程代码执行/持久化损坏）。

### 10. 为何非误报

- **锁/原子/屏障？** 无。`DrawGradientImage`（`draw.c:3387-3602`）全函数未见任何 `LockSemaphoreInfo`/`omp critical`/原子操作；`qsort` 与扫描线读之间没有任何同步点。`gradient.stops` 是普通 `StopInfo *`，非 atomic。
- **上游已串行化？** 否。`DrawGradientImage` 是公开导出函数，不假设单线程 executor；其内部用 OpenMP `parallel for`（`draw.c:3437`）主动引入并行。存在多个调用方线程时无任何串行保证。
- **类型/所有权已消解？** 否。C 语言指针无所有权/Rust `Send+Sync` 之类约束；`const` 仅是编译期契约，函数通过 `gradient=(&draw_info->gradient)@3425` 绕过并写入，编译器不阻止，运行期也无保护。
- **仅非默认构建才发生？** 否。启用 OpenMP 后（默认发行构建通常启用）函数内部即并发；即便无 OpenMP，多线程共享 `DrawInfo` 亦触发。竞争是逻辑缺陷，不依赖特殊构建。
- **复现佐证**：定向复现驱动（`fct_repro`）以 2+ 线程共享 `DrawInfo` 调 `DrawGradientImage`、另一处并发读 `gradient.stops`，在 10/10 次运行中均观测到重复/缺失 offset（qsort 中间态的撕裂读），多次违反。分析端口径下 HB / SyncPreserving 在 4 个 seed 一致命中同一写点 locId 1005。

### 11. 修复建议

- **首选：排序到私有副本，不改调用者状态。** 在 `draw.c:3425` 处分配一份局部 `StopInfo` 数组并 `memcpy` 原 `stops`，对副本 `qsort`，函数体其余部分改读该局部副本，函数结束时释放：

  ```c
  /* 伪代码：与现有代码风格一致的改法 */
  StopInfo *sorted_stops = (StopInfo *) AcquireQuantumMemory(
    draw_info->gradient.number_stops, sizeof(StopInfo));
  CopyMagickMemory(sorted_stops, draw_info->gradient.stops,
    draw_info->gradient.number_stops * sizeof(StopInfo));
  qsort(sorted_stops, draw_info->gradient.number_stops,
    sizeof(StopInfo), StopInfoCompare);
  /* 3428 起用 sorted_stops[i] 取代 gradient->stops[i] */
  ...
  sorted_stops = (StopInfo *) RelinquishMagickMemory(sorted_stops);
  ```

  这样既消除对调用者 `const DrawInfo` 的原地写，又彻底消除跨调用/跨 worker 的共享写；每个调用各自持有独立副本，与现有 OpenMP 读天然安全，无需加锁（推荐，且点明 `CloneDrawInfo@draw.c:321-334` 本就已经在做 stops 深拷贝，可实现时复用该模式）。
- **次选（若必须保留原地语义）：** 去掉 `const` 限定符并在文档中明确要求调用者为每次 `DrawGradientImage` 提供独占的非共享 `DrawInfo`——但这会缩窄 API 且与此前的 const 契约相悖，不如首选。
- **不要只"加一把锁"：** 即使加锁包住 `qsort` 与扫描线读，也会把整个 OpenMP 渲染区串行化、破坏性能，并可能在持锁时执行图像混合导致长临界区。
- **修复后需重新验证：** 用共享 `DrawInfo` 的多线程压力用例确认 `gradient.stops` 不再被调用方观测到被改写；确认 OOB 边界分支（`i--`、`j` 取值）在新的有序私有副本下不再越界；回归 `paint.c:613`（`GradientImage`）及 `coders/gradient.c` 路径渲染结果不变。

### 12. RAPID 分析证据

命中该 bug 的算法：**HB**、**SyncPreserving**、**WCP**（均为 `race_detection`），写点统一落在 locId 1005。Atomicity 视角下该位置记为 site 4004（`[atomicity risk] TB-4`），但 RegionTrack 的主要 RT-V1 证据落在 type-cache 的两个事务（site 4001/4003，属 B2），故 4004 仅作原子性视角佐证。

- **locId 反查**（`imagemagick-core-draw_locmap.json`）：`1005 → MagickCore/draw.c:3428, var="draw_info->gradient.stops", function="DrawGradientImage"`（与第 5 节 `draw.c:3426` 的 `qsort` 写及随后的读对齐；locmap 记录行为 3428，与真实源码 `qsort` 起于 3426、`gradient_vector` 赋值在 3428 的分行相差 2 行，均为加行号注释所致的同一语句区间）。site 4004 → `draw.c:3427, var="gradient.stops qsort", function="DrawGradientImage"`。
- **竞争对**：`T5/T6/T7/T8`（OpenMP worker）对同一地址（示例 `0x560081edffb0`）执行 `w` 操作，locId `1005`，与 qsort 写形成竞争；HB 中表现为 160+ 条写-写/写-读对。
- **多 seed 复现**：4 个 seed（`2669637362080760..763`）全部命中。HB `race_count` 分别为 166 / 166 / 160 / 166；SyncPreserving 为 161 / 161 / 160 / 161；按 seed 0 的 `06-analysis-results.md`，SyncPreserving 的 161 条 = R2 的 160 条 stops 写 + R1 的 1 条 type_cache；seed 2 中 HB/SyncPreserving 均为 160 且 `racy_locations=2`，即本 bug 的 stops 写全部命中（4/4 seed）。
- **定向复现**：`fct_repro r2 400 4`（见 `08-final.md` 证据摘要）10/10 次运行观测到重复/缺失 offset。
- **CCT 说明**：本子系统采用自然 OS 线程并行（`cct/injection-report.md`：未插入 `cct_maybe_delay`，0 次注入），因此没有基于注入的 rate 指标；schedule 多样性来自 4 个 seed 的真实多线程调度。RAPID 各算法在 4 seed 上均跑通且对该写点给出一致结果。

### 13. 备注

- **契约**：`DrawGradientImage(Image *,const DrawInfo *,ExceptionInfo *)`（`draw.h:377`）以 `const DrawInfo *` 声明，逻辑上承诺不改调用者状态，实际却在 `draw.c:3426` 原地排序 `draw_info->gradient.stops`，违反自身契约。`01-concurrency-structure.md` 将其标注为 `mt-unsafe-shared`：安全的前提是"每次调用使用独立的 `image` 与 `draw_info`"，而 const 签名恰恰诱导跨线程共享同一个 `DrawInfo`。
- **暴露面**：内置调用 `paint.c:613`（`GradientImage`）用局部 `draw_info` 并在 `paint.c:614` 销毁，不暴露；`coders/gradient.c:176` 走 `GradientImage` 同理。真正的暴露面是公开 `DrawGradientImage` 被应用直接并发调用，或经 `MagickWand`/脚本绑定以共享 `DrawInfo` 并行绘制。
- **去重来源**：本条为单一子系统去重合并结果（`merged_from = ["imagemagick-core-draw/B1"]`），所有证据来自 `imagemagick-core-draw` 子系统。
- **相关文件**：`MagickCore/draw.c`、`MagickCore/draw.h`、`MagickCore/paint.c`、`coders/gradient.c`。
