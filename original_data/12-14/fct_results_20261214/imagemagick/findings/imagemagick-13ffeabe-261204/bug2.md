> 分析仓：`/src/imagemagick` @ `13ffeab`（工作树无漂移）。本报告所有 `file:line` 与代码片段均对照该真实源码逐一核对。

### 1. 标题

ImageMagick: XGetWindowImage 的进程级 static scratch（window_info/colormap_info/max_windows/number_windows）被并发导入共享，导致 UAF/double-free 堆破坏，且单次导入的窗口采集事务可被另一线程的并发写插入。

### 2. 缺陷类型

`use-after-free`（并伴随 `double free` 与 `data race`；本质是同一块进程级 static 状态的并发释放/增长竞争）。

旁注：RAPID 本轮命中两类检测——`race_detection`（HB / LockSet / WCP / SyncPreserving 对 `window_info`/`colormap_info`/`number_windows`/`max_windows` 的 r→w、w→w）与 `atomicity_violation`（RegionTrack 在 site 4001 的 RT-V1/RT-V2）。

### 3. 严重性

`critical`。定级理由：同一个 `window_info` / `colormap_info` 堆块被两个线程交错 `ResizeQuantumMemory`（realloc）/ `RelinquishMagickMemory`（free）/ 清零，直接造成 double free、use-after-free 与堆破坏，可致 SIGSEGV/SIGABRT 进程崩溃；即便不崩也会读到错乱的窗口索引与 colormap，产出损坏图像。属于内存安全崩溃级。

### 4. 涉及变量 / 资源

- `colormap_info` — `MagickCore/xwindow.c:4013-4014`（`static ColormapInfo *colormap_info`）— 指针（函数内 static，进程级）— 无任何锁/原子/线程本地保护。
- `max_windows` — `MagickCore/xwindow.c:4016-4017`（`static int max_windows = 0`）— 普通 int（进程级 static）— 无同步保护。
- `number_windows` — `MagickCore/xwindow.c:4016-4018`（`static int number_windows = 0`）— 普通 int（进程级 static）— 无同步保护；`number_windows++` 非原子。
- `window_info` — `MagickCore/xwindow.c:4020-4021`（`static WindowInfo *window_info`）— 指针（进程级 static，realloc 主体）— 无同步保护。
- `window_info[id]` 数组元素（`WindowInfo` 结构，含 `window`/`parent`/`visual`/`colormap`/`bounds`/`crop_info`）— 写入 `xwindow.c:4102-4111`、`4123-4124` — 普通内存 — 无同步保护，与 realloc/free 并发即 UAF。
- Xlib `XGrabServer(display)` — `xwindow.c:5042`/`5045` — 仅对**同一个 `Display*` 连接**串行化；每次 `XImportImage` 各自 `XOpenDisplay`（`xwindow.c:4894`），跨连接不串行化上述 static。

### 5. 触发位置（file:line，经真实源码比对 + 代码片段）

`XGetWindowImage`（`static`，`xwindow.c:3963`）用函数内 `static` 维护窗口采集的临时 scratch，然后在其入口处增长/分配、按 `number_windows++` 取得 id 写入数组、递归采集子窗口、append colormap 链表，最后在 base 层（`level <= 1`）统一 free 并归零。所有步骤都在无锁、进程级共享的 static 上进行：

- `xwindow.c:4013-4021`：定义进程级 static scratch（竞争根）。
- `xwindow.c:4083-4094`：`number_windows >= max_windows` 时 `max_windows += 1024`，对 `window_info` 执行 `AcquireQuantumMemory` / `ResizeQuantumMemory`（realloc）。
- `xwindow.c:4101-4111`：`id=number_windows++`，随后写入 `window_info[id]` 各字段（对数组的写）。
- `xwindow.c:4123-4124`：递归前把 `parent` 写回 `window_info[id]`。
- `xwindow.c:4191`：`for (id=0; id < number_windows; id++)` 按当前 `number_windows` 遍历数组读取。
- `xwindow.c:4306-4309`：将新 `ColormapInfo` append 到共享 `colormap_info` 链表头。
- `xwindow.c:4505-4519`：base 层遍历 free `colormap_info` 链表、`RelinquishMagickMemory(window_info)`，再清零 `max_windows`/`number_windows`/`colormap_info`。

```
MagickCore/xwindow.c (真实源码)
4013 |   static ColormapInfo
4014 |     *colormap_info = (ColormapInfo *) NULL;
4015 |
4016 |   static int
4017 |     max_windows = 0,
4018 |     number_windows = 0;
4019 |
4020 |   static WindowInfo
4021 |     *window_info;
...
4083 |   if (number_windows >= max_windows)
4084 |     {
4088 |       max_windows+=1024;
4089 |       if (window_info == (WindowInfo *) NULL)
4090 |         window_info=(WindowInfo *) AcquireQuantumMemory((size_t) max_windows,
4091 |           sizeof(*window_info));
4092 |       else
4093 |         window_info=(WindowInfo *) ResizeQuantumMemory(window_info,(size_t)
4094 |           max_windows,sizeof(*window_info));
4095 |     }
...
4101 |   id=number_windows++;
4102 |   window_info[id].window=window;
4103 |   window_info[id].visual=window_attributes.visual;
4104 |   window_info[id].colormap=window_attributes.colormap;
4105 |   window_info[id].bounds.x1=(short) crop_info.x;
...
4123 |       status=XQueryTree(display,window,&root_window,&window_info[id].parent,
4124 |         &children,&number_children);
...
4303 |                 p=(ColormapInfo *) AcquireMagickMemory(sizeof(*p));
4306 |                 p->colormap=window_info[id].colormap;
4307 |                 p->colors=colors;
4308 |                 p->next=colormap_info;
4309 |                 colormap_info=p;
...
4505 |       while (colormap_info != (ColormapInfo *) NULL)
4506 |       {
4507 |         next=colormap_info->next;
4508 |         colormap_info->colors=(XColor *) RelinquishMagickMemory(
4509 |           colormap_info->colors);
4510 |         colormap_info=(ColormapInfo *) RelinquishMagickMemory(colormap_info);
4511 |         colormap_info=next;
4512 |       }
4516 |       window_info=(WindowInfo *) RelinquishMagickMemory(window_info);
4517 |       max_windows=0;
4518 |       number_windows=0;
4519 |       colormap_info=(ColormapInfo *) NULL;
```

公共入口 `XImportImage`（`MagickExport`，`xwindow.c:4852`）每次调用**独立** `XOpenDisplay`，其 `XGrabServer` 只对本次连接生效：

```
MagickCore/xwindow.c (真实源码)
4894 |   display=XOpenDisplay(image_info->server_name);
...
5042 |   (void) XGrabServer(display);
5043 |   image=XGetWindowImage(display,target,ximage_info->borders,
5044 |     ximage_info->descend ? 1U : 0U,exception);
5045 |   (void) XUngrabServer(display);
...
5090 |   (void) XCloseDisplay(display);
```

### 6. 并发参与方·调用栈

两个参与方都是**同一进程内**的合法并发导入线程，分别走独立的 `XImportImage` → `XGetWindowImage`：

- **T1（import A 线程）**：上游入口 `coders/x.c:106`（`ReadXImage`，magick `x:` 格式）或 `MagickWand/import.c:460`（`ImportImageCommand`）或 `coders/screenshot.c:246` → `XImportImage`@`xwindow.c:4852`（本线程 `XOpenDisplay`@4894，`XGrabServer`@5042）→ `XGetWindowImage`@`xwindow.c:3963`（写/读共享 static scratch）→ base 层 `free`/归零@`xwindow.c:4505-4519`。**全程不持任何库级锁**。
- **T2（import B 线程）**：同上调用链，另一个线程各自的 `XImportImage`/`XGetWindowImage`。**同样不持库级锁**；其 `XGrabServer` 作用于**自己的独立 Display**，对 T1 无互斥效果。

向上看：`ReadXImage`/`ImportImageCommand`/`ReadScreenshotImage` 均为公共/文档承诺线程安全的入口（`www/index.html:219`、`www/architecture.html:533`）。向下看：`XGetWindowImage` 在 `level != 0` 时递归调用自身（`xwindow.c:4145`）采集子窗口，递归与 base 层 free 共用同一 static。谁都没持锁。

### 7. 线程交错时序

| step | T1 (import A) | T2 (import B) |
|---|---|---|
| 1 | 进入 `XGetWindowImage`，`number_windows==0`、`max_windows==0` @ xwindow.c:3963 | 进入 `XGetWindowImage`，读到同样初值 |
| 2 | 判定 `number_windows>=max_windows` @4083，`max_windows=1024`，`window_info=Acquire…` @4088-4091 | 同时判定 `number_windows>=max_windows` @4083 成立（共享同一 `max_windows`/`window_info`） |
| 3 | `id=number_windows++` → id=0 @4101，写 `window_info[0]` @4102-4108 | `id=number_windows++` → id=1 @4101，写 `window_info[1]` @4102-4108（**同一块 realloc 缓冲**） |
| 4 | 递归采集子窗口 @4145，把 `parent` 写回 `window_info[id]` @4123-4124 | 同样写自己的 id 槽位 @4123-4124 |
| 5 | 经 `4308-4309` `colormap_info=p` 把节点 append 到**同一**共享链表头 | 同样 append 到**同一** `colormap_info` 头 @4308-4309（链表交错/丢节点） |
| 6 | base 层 @4505-4512 遍历 free `colormap_info`，@4516 `RelinquishMagickMemory(window_info)`，@4517-4519 归零 | 仍在用 `window_info`（遍历/写 @4191/4123）或 @4083-4094 触发 `ResizeQuantumMemory` 或 @4505 再次 free 已被 T1 释放的块 |
| 7 | 返回 image | **double free / UAF / use-after-realloc** → glibc 报 `double free`/`invalid chunk` 或 SIGSEGV |

（该表同时是 `atomicity_violation` 的论证：T1 的“id 查找+分配(@4083-4101) … base 层 free/归零(@4505-4519)”这段事务区内，T2 的写操作被插入，破坏其独占/顺序语义；RegionTrack 在 site 4001 用 RT-V1/RT-V2 检出该插入。）

### 8. 真实世界触发方式

- **部署形态**：单个进程内被多个线程并发驱动 X 截图/导入。典型场景是宿主应用（含 ImageMagick 库）用两个以上线程分别以 `magick x:` / `import` 命令的能力或直接调用 `ImportImageCommand` / `ReadImage`（`x:` 编码器）/ `ReadScreenshotImage` 去抓取同一 X 服务器的窗口——这是库文档明确承诺支持的线程安全用法，无需“违反 API 约定”。
- **并发度**：≥2 个线程同时进入导入路径；每次 import 各自 `XOpenDisplay`，故库的 `XGrabServer` 不跨连接串行化这些进程级 static。
- **负载/配置**：目标窗口需存在子窗口层级并让 `level != 0` 递归采集（`x:` 默认 `descend`），从而既有非空 `window_info` 数组又有 `colormap_info` 链表被真正使用/realloc/free。普通桌面（窗口管理器嵌套窗口）即可满足。
- **平台**：需要 X11 构建（`MAGICKCORE_X11_DELEGATE`），在无 X 服务器或 Windows 下不涉及；这是默认 Unix/X11 构建的常见形态。

### 9. 触发后果

`window_info` 被一方 `RelinquishMagickMemory`（free）后另一方仍读取/写/再次 free → double free、use-after-free、堆破坏，导致 `SIGABRT`（glibc `double free or corruption`）或 `SIGSEGV` 进程崩溃。即便侥幸不崩，`colormap_info` 链表/`window_info` 索引被并发改乱，导入产出的图像像素/窗口合成错乱（静默错误）。对用户可见：截图/导入进程崩溃（服务挂起/请求失败），或得到损坏的截图。与第 3 节 `critical` 自洽。

### 10. 为何非误报（排除同步保护的论证）

- **无锁/原子/内存屏障**：`MagickCore/xwindow.c` 全文 `grep` 对 `pthread_mutex`/`pthread_create`/`std::mutex`/`_Atomic`/`__atomic`/`thread_local` **零命中**；`colormap_info`/`window_info`/`max_windows`/`number_windows` 是裸的函数内 `static`，无 atomic、无 thread-local、无 happens-before 保护。
- **唯一同步不覆盖**：模块唯一的同步是 Xlib `XGrabServer`/`XUngrabServer`（`xwindow.c:5042`/`5045`），它只对**一个 `Display*` 连接**串行化；`XImportImage` 每次 `XOpenDisplay`（`4894`）用独立连接，两个导入线程的服务器 grab 互不影响，因此**完全不保护**这些进程级 static。MagickCore 的组件/semaphore 机制也不包裹 `XGetWindowImage`。
- **上游未串行化**：入口来自多个公共路径（`coders/x.c:106`、`MagickWand/import.c:460`、`coders/screenshot.c:246`），库没有任何单线程 executor / GIL / 调度器不变量使其串行；文档反而承诺线程安全。
- **非类型系统消解**：C 代码，无所有权/`Send`+`Sync` 机制；`static` 指针非 `const`、无原子封装。
- **非仅非默认构建**：默认 X11 构建即触发，无需 free-threaded 特殊编译。

综上，没有任何机制保证该 scratch 的独占/一致，确为真实缺陷而非误报。

### 11. 修复建议

- **把 scratch 改为按调用独占**：将 `colormap_info`/`window_info`/`max_windows`/`number_windows` 从函数内 `static` 改为**线程本地**（`MagickThreadKey`/`thread_local`，ImageMagick 内已有 `AcquireMagickThreadKey` 机制）或**显式 per-call 上下文结构体**（新增 `XImportContext *` 参数贯穿 `XGetWindowImage` 的递归，递归共享**同一**上下文），使每次 `XImportImage` 拥有自己的窗口/colormap 数组。
- **优先上下文方案**：相比 thread-local，per-call 上下文更干净——递归调用（`xwindow.c:4145`）需把上下文指针一起下传，base 层 free/归零（`4505-4519`）作用于本上下文，从而天然消除跨线程共享与跨调用的“事务插入”。
- **不要在持有任何全局锁的情况下做 X 调用**：若退而采用互斥锁保护 scratch，锁必须只包裹对 static 的读改写（4083-4101、4306-4309、4505-4519），**不要**在持锁时调用 `XQueryTree`/`XQueryColors`/`XGetImage` 等可能阻塞的 X I/O，否则会串行化所有导入并可能引入重入/长阻塞；推荐 thread-local/per-call 而非锁。
- **修复后重验**：确认两个线程并发 `XImportImage`（不同 `Display`）各自得到正确窗口层级与 colormap；确认递归采集与 base 层 free 使用同一上下文；跑并发压测（复用 `repro/F1_repro` 思路改造为调用真实入口）确认不再出现 double free/SIGSEGV。

### 12. RAPID 分析证据

- **命中算法**：`race_detection` 组（HB / LockSet / WCP / SyncPreserving）与 `atomicity_violation` 组（RegionTrack）。与本 bug 相关的竞争根为 R1 scratch state（`06-analysis-results.md` 表：locIds 1001-1008、1020、1022-1023、1030-1031、1040-1043），原子性根为 T1（site 4001）。
- **报告的竞争对 / 原子区**：
  - HB（代表 seed …211054，`HB.analysis-result.json`）：`race_count=12223`、`racy_locations=16`；逐条样例含 `T1|w(0x5600ca310078)|1008`、`T2|w(...)|1008`、`T1|r(...)|1007`、`T2|r(...)|1008` 等对本 static 的 r→w、w→w 竞争（操作对指向同一 `number_windows/max_windows/window_info` 地址）。
  - RegionTrack（`RegionTrack.analysis-result.json`，seed …211054）：`violation_detected=true`，`violation_count=1`，原始输出多处以 `*********RT-V1************ / SiteID: 4001` 命中；多 seed 上另有 RT-V2（见 `06-analysis-results.md`：seed 1055/1057/1058 出现 RT-V1/RT-V2 @4001）。
- **多 seed 复现**：7 个 seed（base …211054，1054..1060）中，R1 竞争与 T1 在 1054-1058（及 1059 的长循环）稳定命中；RegionTrack 在 1054-1059 命中 site 4001（1060 为仅 `xerror_alert` 的短 trace，`has_transactions` 为假、返回 `precondition_failed`，不计入）。影子副本复现率见 `08-final.md`/`07-findings.json`：F1/F4 为 `40/40`（glibc double-free / SIGSEGV），但需注意该 repro 为手写影子副本（`repro/F1_repro.c`），仅证明同等变量争用会崩，真实可触发性以第 5-10 节的真实源码分析为准。
- **locId 反查（`imagemagick_xwindow_locmap.json`）**：`1001/1003`→`xwindow.c:4083`(`max_windows`)、`1002`→`:4083`(`number_windows`)、`1004/1005/1006`→`:4090/:4093/:4094`(`window_info`)、`1007/1008`→`:4101`(`number_windows`)、`1020`→`:4191`(`number_windows`)、`1022/1023`→`:4308/:4309`(`colormap_info`)、`1030/1031`→`:4505/:4510`(`colormap_info`)、`1040`→`:4516`(`window_info`)、`1041`→`:4517`(`max_windows`)、`1042`→`:4518`(`number_windows`)、`1043`→`:4519`(`colormap_info`)、`4001`→`:4013`(`XGetWindowImage_scratch_txn`)——与第 5 节逐一对齐。

### 13. 备注

- **契约**：`www/index.html:219`「ImageMagick is thread safe and most internal algorithms execute in parallel」；`www/architecture.html:533`「the MagickWand API, are completely thread safe so there are no special precautions for threads of execution」（唯一例外是四个 pixel-cache 方法，与 xwindow 无关）。`XImportImage`（`xwindow.c:4852`）为 `MagickExport`，是文档承诺线程安全的公共入口，故本缺陷属库级违约，而非用户误用。
- **去重来源**：本 canonical bug（`bug2`）由 `imagemagick-core-xwindow` 的 F1（race + UAF/double-free 视角）与 F4（atomicity 视角，RegionTrack site 4001 的 RT-V1/RT-V2）合并而成，两者同源——同一块 static scratch 既是数据竞争又是事务被插入的原子性违规。
- **同源函数内旁证**：`colormap_info` 链表既被 `4239` 的 `for (p=colormap_info; ...)` 查找读取、又被 `4308-4309` append、又被 `4505-4512` free，进一步放大跨线程交错面。
- 相关未合并项：`xwindow.c` 另有进程级 static gamma（F2/F5，`xwindow.c:210-213`）等类似线程本地化缺失，修复本 bug 时建议一并审视同模块其它 `static` 可变状态。
