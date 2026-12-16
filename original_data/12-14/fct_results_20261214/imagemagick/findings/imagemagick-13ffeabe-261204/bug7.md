### 1. 标题

`imagemagick: FxImage 将 caller 的 ExceptionInfo 转发进 OpenMP worker,锁定写 exception->severity 与无锁读形成数据竞争`

### 2. 缺陷类型

`data race`

旁注:RAPID 报告类别为 `race_detection`(HB / WCP / LockSet / SyncPreserving 一致命中);另外 AirLock 报 0(无死锁)、RegionTrack 报 0(无可分离的原子性违规,原子性意图表现为本数据竞争)。

### 3. 严重性

`high`。定级理由:对共享的非原子 `ExceptionType severity` 的裸读与另一线程带锁写构成 C 语言层面的未定义行为;即便不发生撕裂,worker 也可能读到被别的 worker 清除/瞬时设置的 severity,导致 FX 像素值被静默算错或整行被错误跳过——属于静默数据损坏,不是崩溃但结果错误,故为 high。

### 4. 涉及变量 / 资源

- `exception->severity` — `MagickCore/exception.h:103`(声明,`ExceptionType` 普通 int 枚举)— 普通字段(非 atomic)— **写侧**在 `exception->semaphore` 保护下(`ThrowException` / `ClearMagickException`);**读侧**在 FX 热路径无锁,不受保护。
- `exception->semaphore` — `MagickCore/exception.h:120` — `SemaphoreInfo *` 锁 — 是写 `severity` 时持有的唯一锁。
- 被共享的 `ExceptionInfo *exception` 对象本身 — 由公开 API 的 caller 传入,FX 并行区内所有 worker 收到同一个指针 — 无对象级隔离。

### 5. 触发位置(file:line,经真实源码比对 + 代码片段)

竞争窗口有两处无锁读、两处锁内写:

- `MagickCore/fx.c:2112` — `FxEvaluateSubexpression` 每个子表达式入口无锁读 `exception->severity`,≥ `ErrorException` 则直接 `return(0.0)`(中止本行求值)。
- `MagickCore/fx.c:2977` — `FxEvaluateChannelExpression` 在每像素求值后无锁读 `exception->severity == OptionError` 决定返回 MagickFalse/MagickTrue。
- `MagickCore/fx.c:2314` — 表达式出现 `=` 赋值运算符时调用 `ClearMagickException(exception)`(最终在锁内把 severity 写回 `UndefinedException`)。
- `MagickCore/fx.c:2160 / 2173 / 2310 / 2347` 等 — 解析错误/除零等路径调用 `ThrowMagickException`,最终 `ThrowException` 在锁内抬高 `exception->severity`。
- `MagickCore/exception.c:960` — `ThrowException` 在 `LockSemaphoreInfo(exception->semaphore)` 之后写 `exception->severity=p->severity`。
- `MagickCore/exception.c:166` — `ClearMagickException` 在锁内写 `exception->severity=UndefinedException`。

读侧代码(`MagickCore/fx.c`):

```
2111 |   *beta=0.0;
2112 |   if (exception->severity >= ErrorException)
2113 |     return(0.0);
2114 |   while (isspace((int) ((unsigned char) *expression)) != 0)
```

(注:RAPID 插桩版定位为 2116,原始仓此处 `if` 为 2112;下文按原始版行号。)

```
2963 | MagickPrivate MagickBooleanType FxEvaluateChannelExpression(FxInfo *fx_info,
2964 |   const PixelChannel channel,const ssize_t x,const ssize_t y,
2965 |   double *alpha,ExceptionInfo *exception)
...
2976 |   *alpha=FxEvaluateSubexpression(fx_info,channel,x,y,fx_info->expression,&depth,
2977 |     &beta,exception);
2978 |   return(exception->severity == OptionError ? MagickFalse : MagickTrue);
2979 | }
```

赋值运算符触发清除(`MagickCore/fx.c`):

```
2310 |               (void) ThrowMagickException(exception,GetMagickModule(),
2311 |                 OptionError,"UnableToParseExpression","`%s'",subexpression);
2312 |               return(0.0);
2313 |             }
2314 |           ClearMagickException(exception);
2315 |           *beta=FxEvaluateSubexpression(fx_info,channel,x,y,++p,depth,beta,
2316 |             exception);
```

写侧带锁(`MagickCore/exception.c`):

```
934 |   LockSemaphoreInfo(exception->semaphore);
...
958 |   if (p->severity >= exception->severity)
959 |     {
960 |       exception->severity=p->severity;
961 |       exception->reason=p->reason;
962 |       exception->description=p->description;
963 |     }
964 |   UnlockSemaphoreInfo(exception->semaphore);
```

```
157 | MagickExport void ClearMagickException(ExceptionInfo *exception)
...
163 |   LockSemaphoreInfo(exception->semaphore);
164 |   ClearLinkedList((LinkedListInfo *) exception->exceptions,
165 |     DestroyExceptionElement);
166 |   exception->severity=UndefinedException;
...
169 |   UnlockSemaphoreInfo(exception->semaphore);
```

把 caller exception 转发进 worker 的并行区(`MagickCore/fx.c`):

```
3118 |   image_view=AcquireVirtualCacheView(image,exception);
3119 |   fx_view=AcquireAuthenticCacheView(fx_image,exception);
3120 | #if defined(MAGICKCORE_OPENMP_SUPPORT)
3121 |   #pragma omp parallel for schedule(static,4) shared(progress,status) \
3122 |     magick_number_threads(image,fx_image,fx_image->rows,1)
3123 | #endif
3124 |   for (y=0; y < (ssize_t) fx_image->rows; y++)
3125 |   {
3126 |     const int
3127 |       id = GetOpenMPThreadId();
...
3169 |         alpha=0.0;
3170 |         (void) FxEvaluateChannelExpression(fx_info[id],channel,x,y,&alpha,
3171 |           exception);
3172 |         q[i]=ClampToQuantum(QuantumRange*alpha);
```

注意 `shared(progress,status)` 里并未包含 `exception`,但 `exception` 是从外层函数作用域直接捕获进 OMP 区的——OMP 的缺省对立即/可见对象在 `parallel for` 中被所有线程共享引用,`exception` 是函数参数指针,故各 worker 拿到同一个 `ExceptionInfo` 对象地址。

### 6. 并发参与方·调用栈

FxImage 并行区里共 `GetMagickResourceLimit(ThreadResource)` 个工作线程(本分析驱动为 4 个,T0..T3)。所有 worker 都运行同一份循环体、转发同一个 caller `exception`。

- **主线程(caller)**:
  `MagickWand/mogrify.c:8206` `fx_image=FxImage(*images,argv[i+1],exception);`(命令行 `-fx`)
  或 `MagickWand/magick-image.c:3530` `fx_image=FxImage(wand->images,expression,wand->exception);`(`MagickFxImage` Wand API)
  → `FxImage@MagickCore/fx.c:3070` → `AcquireFxThreadSet@fx.c:3100`(为每个线程 `fx_info[i]->exception=AcquireExceptionInfo()` 建了**每线程私有**的 exception,见 `fx.c:180`)
  → 进入 `#pragma omp parallel for`(`fx.c:3121`),**但循环体仍把 caller 的 `exception` 一路传下去**,未使用 `fx_info[id]->exception`。

- **worker T0..T3(OpenMP 线程)**:
  由 `fx.c:3121` 的 `parallel for` 创建/fork → 循环体 `@fx.c:3124` → `FxEvaluateChannelExpression@fx.c:3170`(持 caller exception,无锁)→ `FxEvaluateSubexpression@fx.c:2112`(无锁读 severity);表达式含 `=` 时 → `@fx.c:2314` `ClearMagickException(exception)`(取 `exception->semaphore` 加锁写);解析错误/除零时 → `ThrowMagickException` → `ThrowException@exception.c:934`(加锁写)。

- **谁持锁、谁没持锁**:`ThrowException`(`exception.c:934-964`)与 `ClearMagickException`(`exception.c:163-169`)持 `exception->semaphore` 写 `severity`;而 `FxEvaluateSubexpression@fx.c:2112` 与 `FxEvaluateChannelExpression@fx.c:2977` 的读**完全不取该信号量**。因此同一 `ExceptionInfo` 上,一个 worker 的锁内写与另一个 worker 的裸读之间没有互斥。

### 7. 线程交错时序(必须用表格)

设 T1、T2 为并行区中的两个 worker,表达式含赋值 `=`(例如 `-fx "u=a; u"` 之类的赋值构造会触发 `ClearMagickException`,而某行求值中出现除零/解析错误会触发 `ThrowMagickException`)。

| step | T1 (worker A) | T2 (worker B) |
|---|---|---|
| 1 | 求值到含 `=` 的赋值子表达式 @ fx.c:2314,调用 `ClearMagickException(exception)` | 处理另一行像素,进入 `FxEvaluateSubexpression` @ fx.c:2112 |
| 2 | `LockSemaphoreInfo(exception->semaphore)` @ exception.c:163 | 执行到 `if (exception->severity >= ErrorException)` @ fx.c:2112,**无锁读** severity |
| 3 | `exception->severity=UndefinedException` @ exception.c:166(锁内写) | 读到的值取决于是否与第 3 步构成竞争:可能读到被清除的 `UndefinedException`,也可能读到 T1 之前/之后另一 worker 的瞬时值 |
| 4 | `UnlockSemaphoreInfo` @ exception.c:169 | 依据读到值决定是否 `return(0.0)` @ fx.c:2113 |
| 5 | (另一时刻 T1 走 `ThrowMagickException` → `ThrowException`) `LockSemaphoreInfo` @ exception.c:934,`exception->severity=p->severity` @ exception.c:960 | 在 `FxEvaluateChannelExpression` 末尾 `return(exception->severity == OptionError ? ...)` @ fx.c:2977,**无锁读**,判定受另一 worker 写影响 |

关键:第 2/5 步的裸读与第 3/5 步的锁内写之间**无 happens-before**(读侧不取同一把锁,也无 atomic/acquire),对同一 `int` 的读-写构成数据竞争;由于写方的事务性(clear 把 severity 降回 0、throw 把 severity 抬高),读到的是"别的 worker 的中间异常状态",而不是本 worker 自己的求值状态。

### 8. 真实世界触发方式

- **部署形态**:ImageMagick 以 `MAGICKCORE_OPENMP_SUPPORT` 构建(发行版默认)且 `ThreadResource` 限制 ≥ 2,使 `#pragma omp parallel for` 真正多线程。
- **调用路径**:正常公开 API——命令行 `magick ... -fx "<expr>"`(`mogrify.c:8206`)、Wand 的 `MagickFxImage`(`magick-image.c:3530`)、或直接调用 `FxImage`。
- **负载条件**:处理的行数 ≥ 线程数(多行分给多个 worker);FX 表达式在求值过程中会写 caller severity——即包含 `=` 赋值(触发 `ClearMagickException`,把 severity 归零),或包含可能抛错的分支(除零、无法解析的子表达式,触发 `ThrowMagickException` 抬高 severity)。
- **并发度**:某 worker 在写 severity 的同时,另一个 worker 正在其自身的行上读同一 severity 判据。自然窗口较窄(需要写与读在时间上重叠且无同步),但完全在正常输入/正常表达式下可发生,**不需要用户违反任何 API 约定**;分析中 CCT 延迟注入可稳定放大,原始分析 4/4 seed 均触发。

### 9. 触发后果

- 对非原子 `ExceptionType`(int)的无锁读 + 锁内写是 C 级未定义行为(编译器可假定无竞争进行优化,极端情况下行为不可预测)。
- 即便不撕裂:worker 可能在本应继续求值时读到被另一个 worker 清除的 `UndefinedException`(不会误判中止,但会丢失本 worker 已抛出的错误),或在 `FxEvaluateChannelExpression@fx.c:2977` 读到另一个 worker 瞬时的 `OptionError`,从而返回错误的 `MagickTrue/MagickFalse`;在 `fx.c:2112` 读到别的 worker 抬高的 severity 而 `return(0.0)`,使该像素被当作 0 处理。
- 用户可见影响:**FX 输出像素值静默错误 / 部分行被错误跳过或整幅 FX 结果失效**,且不会报错崩溃,属静默数据损坏,与第 3 节 high 自洽。

### 10. 为何非误报(关键,必须论证)

逐条排除同步保护:

- **是否有锁/原子/happens-before/内存屏障?** 写侧 `ThrowException@exception.c:934`、`ClearMagickException@exception.c:163` 确实持 `exception->semaphore`,证明作者意图让该对象可并发共享;但两个读点 `fx.c:2112`、`fx.c:2977` **完全没有取 `exception->semaphore`**,也无 `atomic_load`/acquire 语义。读侧没有任何同步与写侧配对,故读-写之间无 happens-before。写侧加锁反而说明"作者认为这里有并发",而读侧却漏了锁。
- **是否上游已串行化(单线程 executor / GIL / 调度器不变量)?** 否。FX 求值正是跑在 `#pragma omp parallel for`(`fx.c:3121`)的并行区内,是 C 库、无 GIL;`FxImage` 在并行区内把同一个 caller `exception` 直接转发(`fx.c:3170`),没有任何外层互斥把整个 OMP 区包住。
- **是否类型系统/所有权已消解?** 否。`ExceptionInfo` 是 C 结构体 + 裸指针(Wand/Core 用,无所有权/生命周期检查),`severity` 是普通枚举字段(非 atomic)。尽管 `AcquireFxThreadSet@fx.c:180` 已经为每个 worker 建了私有 `fx_info[i]->exception`,但循环体没使用它,而是继续用 caller 的 `exception`——即"私有隔离设施存在却未启用",因此隔离并未消除竞争。
- **是否仅在非默认构建才发生?** 否。OpenMP 是 ImageMagick 的常规构建选项且发行版普遍开启;一旦 `ThreadResource > 1`,默认构建即触发。

排除结论:确无任何机制保证该读-写对有序,是真实数据竞争,而非误报。

### 11. 修复建议

- **首选(结构性)**:在 `FxImage@fx.c:3124` 起的并行循环体内,使用每线程私有的 `fx_info[id]->exception` 代替 caller 的 `exception` 传入 `FxEvaluateChannelExpression@fx.c:3170`;并在并行区结束后(`fx.c` 循环收尾处)**串行**地把各 worker 的 `fx_info[i]->exception` 中最高 severity 合并回 caller 的 `exception`。这样读/写都在单线程私有对象上,彻底消除共享。
- **次选(最小改动)**:在 `fx.c:2112` 与 `fx.c:2977` 两个读点改走 `exception->semaphore`:读前 `LockSemaphoreInfo(exception->semaphore)`、读后 `UnlockSemaphoreInfo`,或把 `severity` 改为 atomic 并用 acquire load、写侧用 release store。注意:`FxEvaluateSubexpression` 是热路径,频繁加锁会显著降低性能,故优先结构性修复。
- **重新验证点**:修复后需复核(a)每个 worker 只访问自己的 exception,worker 之间不共享 `severity`;(b)`ClearMagickException` 与 `ThrowException` 仍只在各自私有对象上操作,不会因合并阶段重入死锁;(c)并行区外的合并是串行且在有 happens-before 的 join 之后进行;(d)错误/警告语义与单线程执行一致(FX 结果的错误报告不丢失、不串味)。

### 12. RAPID 分析证据

- **命中算法**:HB、WCP、LockSet、SyncPreserving 一致命中同一结构性竞争;AirLock = 0(单锁,无锁序环);RegionTrack = 0(原子性意图即表现为 F1 数据竞争)。
- **报告的操作对**(以 seed `3297532137769455` 的 HB 为例,同一地址 `0x5595c2e2ea50` = caller `ExceptionInfo.severity`):
  - 读侧 `r(...)`:`locId 1106`(`FxEvaluateSubexpression`,`fx.c:2112`,无锁)、`locId 1107`(`FxEvaluateChannelExpression`,`fx.c:2977`,无锁)。
  - 写侧 `w(...)`:`locId 1101`(`ClearMagickException`,`exception.c:166`,锁内)、`locId 1102`(`ThrowException`,`exception.c:960`,锁内)。
  - 样例事件行:`Race detected at event 501 : T3|w(0x5595c2e2ea50)|1101`、`Race detected at event 513 : T2|r(0x5595c2e2ea50)|1106`。
  - 线程分布(同 seed HB):T0/T1/T2/T3 均出现 `r|1106`、`r|1107`、`w|1101`,并有 `w|1102`,证明 4 个 worker 同时参与读-写竞争。
- **多 seed 复现**:4 个 CCT seed(`3297532137769455..58`)全部命中。HB race_count 分别 19918 / 20037 / 20077 / 19923;SyncPreserving 5849 / 5762 / 6522 / 5944;seed-0 另跑 LockSet 28418、WCP 19918。rate = `4/4`。所有计数去重后归并到同一地址上的单一结构性竞争(不同 seed 计数差异来自 CCT 延迟扰动带来的调度多样性)。
- **locId 反查**(`imagemagick-core-fx_locmap.json`):`1106 → fx.c:2116`(插桩版,原版 2112)、`1107 → fx.c:2989`(插桩版,原版 2977)、`1101 → exception.c:171`(插桩版,原版 166)、`1102 → exception.c:975`(插桩版,原版 960),与第 5 节对齐。

### 13. 备注

- **契约状态**:`FxImage`(`MagickCore/fx.h:45`)的声明与文档注释中没有任何线程安全约定,属 undocumented;`ExceptionInfo` 的 `severity` 由 `exception->semaphore` 保护的设计表明对象本应可并发共享,但 FX 热路径读侧未遵守该约定。
- **跨子系统去重来源**:本 canonical bug(bug7)由 `merged_from: imagemagick-core-fx/F1` 单一来源合并而来,无其它子系统来源。
- **相关旁证(未提交)**:同子系统的 F2(`ClearMagickException@exception.c:161` 对 `exception->exceptions` 的锁外早读 vs `ThrowException` 锁内写)被判定为 by_design 安全回退、cannot_reproduce,不作为缺陷;但它与 F1 同源于"caller ExceptionInfo 在 worker 间共享"的根因,建议一并纳入结构性修复考虑。
- **机制核对**:本报告所有 `file:line` 与代码片段均以 `/src/imagemagick` 原始源码(commit `13ffeabe`)Read/Grep 核对;RAPID locmap 记录的是插桩版行号,正文同时给出插桩版与原版行号并已对应。
