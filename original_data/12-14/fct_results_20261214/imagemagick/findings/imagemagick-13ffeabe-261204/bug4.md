### 1. 标题

imagemagick: 全局 image registry（`registry` SplayTreeInfo）的节点 key/value 生命周期未受一致同步保护，`GetImageRegistry`/`GetNextImageRegistry` 等在 splay 内部锁释放后解引用/克隆节点 key/value，与并发 `SetImageRegistry`/`DeleteImageRegistry` 释放同 key 值构成 use-after-free。

### 2. 缺陷类型

`use-after-free`（并发释放后使用；底层同时含 data race）。

旁注：RAPID 报的是 `race_detection`（HB / LockSet / WCP / SyncPreserving 四个 race 检测器一致命中）。`atomicity_violation`（RegionTrack/Velodrome/Aerodrome）与 `deadlock_detection`（AirLock）均为 0，因为缺陷本质是"跨锁边界的生命周期问题"，而非锁序环或事务内串行化违规。

### 3. 严重性

`high`。定级理由：任意多线程 ImageMagick 进程在正常使用 image registry（PSD opacity-mask、MPR `mpr:<name>`、`-define`/`-set` registry、MSL `cache:<path>`、`identify` 迭代）时即可触发堆 use-after-free / 撕裂读，可致崩溃（SIGABRT/段错误）或静默内存破坏与数据损坏；ImageMagick 官方文档明确宣称库是线程安全的，因此这不是"用户违反约定"的误用，而是库本身的并发缺陷。

### 4. 涉及变量 / 资源

- `registry` — `MagickCore/registry.c:74-75` — 进程级 `static SplayTreeInfo *`（单例，`RegistryComponentGenesis` 初始化一次）— **无同步保护**：`registry_semaphore` 只在懒创建树与 Terminus 销毁时持有，正常读写路径不持它。
- `registry_semaphore` — `MagickCore/registry.c:77-78` — `SemaphoreInfo *` — 仅保护 `NewSplayTree` 懒创建（registry.c:519-528）与 `DestroySplayTree`（registry.c:324-329），不覆盖 `AddValueToSplayTree`/`GetValueFromSplayTree`/`DeleteNodeFromSplayTree`/`RemoveNodeFromSplayTree`/`GetNextKeyInSplayTree`/`ResetSplayTreeIterator`。
- `splay_tree->semaphore` — `MagickCore/splay-tree.c:163` 等 — splay 树内部锁 — 只保护单次操作内的指针 fetch/store，**不保护** fetch 结束后返回给调用方的 key/value 的存活期。
- `registry_info->value`（`RegistryInfo.value`，`registry.c:64-65`）— 节点持有时为 `Image*`/`ImageInfo*`/`char*` 克隆值 — 释放侧 `DestroyRegistryNode`（registry.c:424-450）在 `AddValueToSplayTree` 替换同 key 时调用 `relinquish_value` 释放 — 读者在 splay 锁外使用该指针。
- 节点 `key`（`ConstantString(key)`，registry.c:529）— 由 splay 树 `RelinquishMagickMemory` 释放 — `GetNextKeyInSplayTree` 在 splay 锁内取 key 指针、出锁后交由调用方使用，可能已被并发 Delete 释放。
- 共享迭代游标 `splay_tree->next` — `MagickCore/splay-tree.c:786,792` — 被 `ResetSplayTreeIterator`/`GetNextKeyInSplayTree` 共享读写 — 无调用方级串行化，多线程迭代互相踩踏。

### 5. 触发位置（file:line，经真实源码比对 + 代码片段）

竞争窗口一：读者在 splay 锁外使用已取回的 value（克隆）——与写者释放同 key value 竞争。

- `MagickCore/registry.c:200` — `GetImageRegistry` 调 `GetValueFromSplayTree` 取节点（splay 内部加锁、取到 `value` 指针后立即解锁）。
- `MagickCore/registry.c:208-209` — 在**锁外**读 `registry_info->type` 并 `CloneImageList((Image *) registry_info->value, ...)`。
- `MagickCore/registry.c:529` — `SetImageRegistry` 调 `AddValueToSplayTree`，同 key 时在 splay 锁内 `relinquish_value`（即 `DestroyRegistryNode`）释放旧 value。
- `MagickCore/registry.c:435/440/445` — `DestroyRegistryNode` 释放 `p->value`（`RelinquishMagickMemory` / `DestroyImageList` / `DestroyImageInfo`）。

```
src/imagemagick/MagickCore/registry.c (真实源码)
187 | MagickExport void *GetImageRegistry(const RegistryType type,const char *key,
...
198 |   if (registry == (void *) NULL)
199 |     return((void *) NULL);
200 |   registry_info=(RegistryInfo *) GetValueFromSplayTree(registry,key);
201 |   if (registry_info == (void *) NULL)
202 |     return((void *) NULL);
...
206 |     case ImageRegistryType:
207 |     {
208 |       if (type == registry_info->type)
209 |         value=(void *) CloneImageList((Image *) registry_info->value,exception);
210 |       break;
211 |     }
```

```
src/imagemagick/MagickCore/registry.c (真实源码)
424 | static void *DestroyRegistryNode(void *registry_info)
...
429 |   p=(RegistryInfo *) registry_info;
430 |   switch (p->type)
...
438 |     case ImageRegistryType:
439 |     {
440 |       p->value=(void *) DestroyImageList((Image *) p->value);
441 |       break;
442 |     }
...
449 |   return(RelinquishMagickMemory(p));
```

```
src/imagemagick/MagickCore/splay-tree.c (真实源码)
921 | MagickExport const void *GetValueFromSplayTree(SplayTreeInfo *splay_tree,
922 |   const void *key)
...
936 |   LockSemaphoreInfo(splay_tree->semaphore);
937 |   SplaySplayTree(splay_tree,key);
...
948 |   value=splay_tree->root->value;
949 |   UnlockSemaphoreInfo(splay_tree->semaphore);
950 |   return(value);
```

```
src/imagemagick/MagickCore/splay-tree.c (真实源码)
154 | MagickExport MagickBooleanType AddValueToSplayTree(SplayTreeInfo *splay_tree,
155 |   const void *key,const void *value)
...
163 |   LockSemaphoreInfo(splay_tree->semaphore);
164 |   SplaySplayTree(splay_tree,key);
...
173 |       if (compare == 0)
174 |         {
175 |           if ((splay_tree->relinquish_value != (void *(*)(void *)) NULL) &&
176 |               (splay_tree->root->value != (void *) NULL))
177 |             splay_tree->root->value=splay_tree->relinquish_value(
178 |               splay_tree->root->value);
...
183 |           splay_tree->root->key=(void *) key;
184 |           splay_tree->root->value=(void *) value;
185 |           UnlockSemaphoreInfo(splay_tree->semaphore);
```

竞争窗口二：读者/迭代器在 splay 锁外使用 key 指针——与并发 Delete 释放 key 竞争；共享迭代游标也被并发破坏。

- `MagickCore/registry.c:274` — `GetNextImageRegistry` 调 `GetNextKeyInSplayTree`，后者在 splay 锁内取 `key=root->key` 后解锁返回该 key 指针。
- `MagickCore/registry.c:391` — `ResetImageRegistryIterator` 调 `ResetSplayTreeIterator`，无调用方级锁。
- `MagickCore/splay-tree.c:638-640` — `DeleteNodeFromSplayTree` 在 splay 锁内 `relinquish_key` 释放 key。
- `MagickCore/splay-tree.c:785-796` — `GetNextKeyInSplayTree` 写 `splay_tree->next`（共享游标）后在锁外把 key 指针返回。

```
src/imagemagick/MagickCore/registry.c (真实源码)
268 | MagickExport char *GetNextImageRegistry(void)
...
272 |   if (registry == (void *) NULL)
273 |     return((char *) NULL);
274 |   return((char *) GetNextKeyInSplayTree(registry));
```

```
src/imagemagick/MagickCore/splay-tree.c (真实源码)
769 | MagickExport const void *GetNextKeyInSplayTree(SplayTreeInfo *splay_tree)
...
784 |   LockSemaphoreInfo(splay_tree->semaphore);
785 |   SplaySplayTree(splay_tree,splay_tree->next);
786 |   splay_tree->next=(void *) NULL;
787 |   node=splay_tree->root->right;
788 |   if (node != (NodeInfo *) NULL)
789 |     {
790 |       while (node->left != (NodeInfo *) NULL)
791 |         node=node->left;
792 |       splay_tree->next=node->key;
793 |     }
794 |   key=splay_tree->root->key;
795 |   UnlockSemaphoreInfo(splay_tree->semaphore);
796 |   return(key);
```

```
src/imagemagick/MagickCore/splay-tree.c (真实源码)
603 | MagickExport MagickBooleanType DeleteNodeFromSplayTree(
604 |   SplayTreeInfo *splay_tree,const void *key)
...
619 |   LockSemaphoreInfo(splay_tree->semaphore);
620 |   SplaySplayTree(splay_tree,key);
...
638 |   if ((splay_tree->relinquish_key != (void *(*)(void *)) NULL) &&
639 |       (splay_tree->root->key != (void *) NULL))
640 |     splay_tree->root->key=splay_tree->relinquish_key(splay_tree->root->key);
```

注意：splay 树比较回调 `CompareSplayTreeString`（`splay-tree.c:412-421`）的比较实现 `LocaleCompare`（`locale.c:1409`）最终落到 `strcasecmp` 等对字符的读取；当节点 key 已被并发释放、又因树指针被并发 splay 搅动而被比较时，即在 `strcasecmp` 上读到已释放内存。这正是 core-registry 动态复现栈 `strcasecmp ← LocaleCompare ← CompareSplayTreeString ← Splay ← GetNextKeyInSplayTree ← GetNextImageRegistry(registry.c:274)`。

### 6. 并发参与方·调用栈

**Read 方（社群 F1 / R1）——线程 R**
- 创建点：由用户程序（MagickWand / 多线程库宿主）`pthread_create` 的工作线程；或库内部经模块/coder 解析路径。
- `coders/mpr.c:219 WriteMPRImage` 侧是写方，`coders/mpr.c:100 ReadMPRImage` 是读方：`GetImageRegistry(ImageRegistryType, image_info->filename, exception)`。
- MSL 读方：`coders/msl.c:218 GetImageCache` → `GetImageRegistry(ImageRegistryType, "cache:<path>")`。
- 迭代读方：`MagickCore/identify.c:1457-1458` `ResetImageRegistryIterator()` + `GetNextImageRegistry()`。
- 调用链（读）：`caller@coders/mpr.c:100 → GetImageRegistry@registry.c:187 → GetValueFromSplayTree@splay-tree.c:921（加/解锁）→ 回到 registry.c:208-209 锁外 CloneImageList`。**不持 registry_semaphore，splay 锁已在 splay-tree.c:949 释放。**

**Write 方（社群 F1 / R1）——线程 W**
- `coders/mpr.c:219 WriteMPRImage` → `SetImageRegistry(ImageRegistryType, image->filename, image, exception)`。
- MSL 写方：`coders/msl.c:227 GetImageCache` → `SetImageRegistry(ImageRegistryType, key, image, exception)`。
- CLI/wand 写方：`MagickWand/operation.c:163` `GetImageCache` → `SetImageRegistry`；`MagickWand/mogrify.c:2825` `SetImageRegistry(StringRegistryType, ...)`。
- `-define`/`-set`/Cache 删除方：`MagickWand/operation.c:697/4793/4943`、`MagickWand/mogrify.c:2809/6796/8820` 的 `DeleteImageRegistry`。
- 调用链（写）：`caller@coders/mpr.c:219 → SetImageRegistry@registry.c:452 → （registry.c:519-528 仅懒创建树时持 registry_semaphore）→ AddValueToSplayTree@splay-tree.c:154（持 splay 锁）→ compare==0 时 relinquish_value=DestroyRegistryNode@splay-tree.c:177 → 释放旧 Image`。**释放发生在 splay 锁内，但读方的使用在其锁外。**

**Terminus 方（仅销毁窗口，社群 core-registry F6/F7/F8 同源旁证）**
- `RegistryComponentTerminus@registry.c:320` 持 `registry_semaphore` 调 `DestroySplayTree`（registry.c:328）；但读方路径不持该锁，故与在途读无 happens-before。

### 7. 线程交错时序

核心：读者在 splay 锁外克隆 value，写者在 splay 锁内释放同一 value。

| step | T_R（ReadMPRImage / GetImageCache 读） | T_W（WriteMPRImage / GetImageCache 写） |
|---|---|---|
| 1 | `registry_info = GetValueFromSplayTree(registry,key)` 取到节点；在 splay-tree.c:948 读到 `value`，splay-tree.c:949 `UnlockSemaphoreInfo` 释放 splay 锁 | |
| 2 | | `SetImageRegistry` 完成 `clone_value=CloneImageList(...)` @ registry.c:493 |
| 3 | | 进入 `AddValueToSplayTree` @ splay-tree.c:154，registry.c:529；`LockSemaphoreInfo` @ splay-tree.c:163 |
| 4 | | `compare==0` → `relinquish_value(root->value)=DestroyRegistryNode` @ splay-tree.c:177-178 → `DestroyImageList` 释放旧 Image @ registry.c:440 |
| 5 | | 换入新 value @ splay-tree.c:184，`UnlockSemaphoreInfo` @ splay-tree.c:185 |
| 6 | 回到 registry.c:208 读 `registry_info->type`，registry.c:209 `CloneImageList((Image *) registry_info->value)` 读已释放的 Image → **UAF**（实测断言 `clone_image->signature == MagickCoreSignature` 失败 / 堆 use-after-free） | |

key 生命周期交错（`GetNextImageRegistry` 迭代 vs 并发 Delete）：

| step | T_iter（GetNextImageRegistry） | T_del（DeleteImageRegistry） |
|---|---|---|
| 1 | `GetNextKeyInSplayTree` @ registry.c:274，splay-tree.c:784 加锁 | |
| 2 | `key=root->key` @ splay-tree.c:794，写入共享游标 `splay_tree->next=node->key` @ splay-tree.c:792 | |
| 3 | `UnlockSemaphoreInfo` @ splay-tree.c:795，返回 key 指针 | |
| 4 | | `DeleteNodeFromSplayTree` @ registry.c:157，splay-tree.c:619 加锁，`relinquish_key(root->key)` 释放该 key @ splay-tree.c:640 |
| 5 | 调用方在 identify.c:1468 把 `registry`（key）交给 `GetImageRegistry`/`FormatLocaleFile` 读取 → **UAF / 读到已释放字符串** | |
| 6 | 同时另一迭代线程改写 `splay_tree->next`（splay-tree.c:786/792），游标被踩踏 → 重复/漏遍历或死循环 | |

### 8. 真实世界触发方式

- 部署形态：任何在多线程中使用 ImageMagick 库的宿主（MagickWand、ImageMagick 绑定的语言扩展、Web 图像服务、批处理服务器）。这些线程各自处理"独立"图像，但共享进程级 `registry` 单例。
- 自然调用路径（无需违反任何 API 约定）：
  - 对同名 `mpr:<name>` 图像并发 `ReadImage`/`WriteImage`——`coders/mpr.c` 读走 `GetImageRegistry`、写走 `SetImageRegistry`，同一 key 一读一写。
  - 同一 MSL 文档或并发 MSL 文档对同一 `cache:<path>` 并发加载——`coders/msl.c:218/227` 同 key `Get`-then-`Set`。
  - PSD 解析 `preserve-opacity-mask`：`coders/psd.c:537` `SetImageRegistry`、`:2839/:3217` `GetImageRegistry`、`:3342` `DeleteImageRegistry` 对 `property` key 的存取；多线程处理各自 PSD 时若 key 相同即可碰撞。
  - 命令行/wand 的 `-define registry:...`、`-set`、`cache:<path>`（`MagickWand/operation.c` / `mogrify.c`）与 `identify`（`identify.c:1457-1472`）迭代并发。
- 并发度/负载：≥2 个线程对同一 registry key 交错读写即可；key 冲突概率取决于业务（同名 MPR 名、同名 cache 路径、PSD 同一属性名）。无需特殊构建或平台，pthreads 下即触发。

### 9. 触发后果

- 堆 use-after-free：读线程克隆/读取已释放的 `Image`/`ImageInfo`/字符串。实测在断言构建下于 `CloneImage`/`CloneImageProfiles` 以 `clone_image->signature == MagickCoreSignature` 断言失败 `SIGABRT`（architectur R1 复现 6/10）；非断言发布构建下表现为释放后读写，可能**静默内存破坏或任意内存损坏**。
- 撕裂读：`Image`/`ImageInfo` 结构在释放/重建之间被读到半新半旧状态，导致解析结果错误或崩溃。
- splay 树结构破坏：并发 splay 与释放使树指针/共享迭代游标 `splay_tree->next` 被踩踏，可致段错误、迭代死循环（`identify` 遍历卡死）或漏遍历。
- 数据损坏：`SetImageRegistry` 的 clone-then-release 语义在并发写同 key 时，可能把仍应被 registry 引用的图像提前按 UAF 释放，PSD opacity mask 等在 `DestroyLayerInfo` 之后仍被当有效图像取出。
- 用户可见影响：图像处理请求崩溃、服务进程 abort/挂起、批处理静默产出损坏图像。

### 10. 为何非误报

- **无覆盖性的锁**：`registry_semaphore`（registry.c:77）只在懒创建 `NewSplayTree`（registry.c:521-528）与 `RegistryComponentTerminus` 销毁（registry.c:324-329）时持有，`GetImageRegistry`/`GetNextImageRegistry`/`SetImageRegistry`/`DeleteImageRegistry` 的业务路径均不持它。
- **splay 锁不覆盖生命周期**：`splay_tree->semaphore` 保护的是单次操作内的 fetch/store；`GetValueFromSplayTree`（splay-tree.c:948-950）在取到 `value` 后即 `UnlockSemaphoreInfo` 并把裸指针返回，`GetNextKeyInSplayTree`（splay-tree.c:794-796）同样把 key 指针在锁外返回。读者在锁外使用，写者在锁内释放——二者之间**没有任何 happens-before 边**，无引用计数、无快照、无第二权威通道兜底。
- **非上游串行化**：registry 是进程级单例（registry.c:74-75），不按线程隔离；无 GIL 语义；ImageMagick 的像素处理线程化不等于对 registry 串行化。RAPID 的 LockSet/WCP/SyncPreserving 与 HB 结果完全一致，说明两个访问点在 lockset 里都是空集——即该路径确实无锁保护（见第 12 节）。
- **非类型系统消解**：C 语言、裸指针 + `void*`，所有权靠调用约定；`RegistryInfo.value` 无 `Send+Sync`/`Arc` 之类保护。
- **非仅特殊构建**：pthreads 默认构建即触发（`--disable-openmp` 仅为稳定复现而关闭，缺陷与 OpenMP 无关）；core-registry 用 ASan 在 `GetNextImageRegistry` 的 `strcasecmp` 上稳定报 UAF，R1 用 ASan/断言 6/10 复现 abort。
- **排除"安全回退"**：与 core-registry 中 F4/F5 被判 by_design 的陈旧哨兵不同，此处读者使用的正是被释放对象的**内容**，不是"读陈旧值后重算"，无任何等价回退路径。

### 11. 修复建议

1. 让 registry 的 value 在锁内完成克隆再返回：修改 `GetImageRegistry`，在持有能保护 value 存活的锁内执行 `CloneImageList`/`CloneImageInfo`/`ConstantString`，而不是在 `GetValueFromSplayTree` 解锁后到 registry.c:208-209 才克隆。可直接在 registry 层加一把 `registry_semaphore` 覆盖整个 get-modify-set，或给 `SplayTreeInfo` 增加"在锁内对 value 调用用户回调克隆"的接口。
2. 保证 key 生命周期：`GetNextKeyInSplayTree`/`GetNextImageRegistry` 在返回 key 前对其做深拷贝（`ConstantString`），或用引用计数保护 key，避免调用方在锁外读取已被 `DeleteNodeFromSplayTree` 释放的 key。
3. 把写路径的释放与读路径对齐到同一临界区：`SetImageRegistry` 的 clone-then-release（registry.c:493 clone、splay-tree.c:177 release）与 `GetImageRegistry` 的 clone 必须互斥，不能只靠 splay 内部锁保护指针 fetch。
4. 共享迭代器 `splay_tree->next` 是全局状态，多线程 `ResetSplayTreeIterator`/`GetNextKeyInSplayTree` 必须整体加锁（把 reset+多次 next 的遍历做成一个持锁快照，或每线程独立游标），否则 splay 游标会被并发踩踏。
5. 修复后需**重新验证**：clone 在锁内会让锁临界区变长，注意不要在持锁时回调用户代码或触发会重入 registry 的路径（防重入/自死锁）；Terminus 销毁（registry.c:320）与在途读仍需协调（引用计数或"销毁前先停所有工作线程"约定），避免 F6/F7/F8 同源销毁窗口的 UAF。

### 12. RAPID 分析证据

命中算法：HB / LockSet / WCP / SyncPreserving 四者一致（race_detection）。Atomicity（RegionTrack/Velodrome/Aerodrome）与 Deadlock（AirLock）均为 0。

**社群 imagemagick-coder-media-b（R1）**——locmap `imagemagick-coders-media-b_locmap.json`：
- 竞争对：locId `1001`（`registry.c:208` `GetImageRegistry` `r(registry_info->value)`，shared_read）↔ locId `1002`（`registry.c:437` `DestroyRegistryNode` `w(p->value)`，shared_write_free）。
- 线程：写方 T1–T4 vs 读方 T5–T8（全组 pair），地址重叠经 `comm -12` 校验确认读/写在跨线程指向同一地址。
- 样本（seed 588839491051389，HB.stdout）：`Race detected at event 24 : T4|w(0x7f90d800e2a8)|1002`、`Race detected at event 28 : T3|w(0x7f90d800e1e8)|1002` 等，读侧 `T?|r(...)|1001` 落在同一地址。
- 多 seed 复现：5 个 seed（588839491051389..393）四检测器逐 seed 完全一致（counts 2950/3029/1372/2987/2932），每 seed `racy_locations=2`；物理复现 6/10（SIGABRT 于 `CloneImageProfiles`）。

**社群 imagemagick-core-registry（F1）**——locmap `imagemagick_core_registry_locmap.json`：
- 命中 locId 覆盖 registry 全部读写/迭代点：`1001`(registry.c:158 Delete)、`1002`(161 Delete)、`1003`(205 Get)、`1004`(208 Get)、`1005`(281 GetNext)、`1006`(284 GetNext)、`1007`(371 Remove)、`1008`(374 Remove)、`1009`(402 Reset)、`1010`(405 Reset)、`1011`(536 Set)、`1014`(546 Set)、`1016`(553 Set)。
- 05-race-findings 统计：F1 相关 locId 在 4 个算法 × 5 seed 上多为 5/5（如 1016/1011/1004/1003/1002/1006/1010/1008 全 5/5），每 seed 约 9k 事件，为最主导竞争点。
- 多 seed 复现：5 个 seed（1976980129226924..928），HB 每 seed race_count 约 8763–9380（04-cct-runs 表）；样本 `Race detected at event 99 : T2|r(...)|1003`、`event 103 : T1|w(...)|1016`、`event 107 : T2|r(...)|1001`、`event 108 : T3|w(...)|1016`。ASan 动态复现：`strcasecmp ← LocaleCompare ← CompareSplayTreeString ← Splay ← GetNextKeyInSplayTree ← GetNextImageRegistry (registry.c:274)` 确定性 UAF。

locId 反查回 file:line 与第 5 节一致：读侧 `1001`→registry.c:208、`1004`→registry.c:208、`1006`→registry.c:284；写/释放侧 `1002`→registry.c:437(DestroyRegistryNode) 与 registry.c:161(Delete)、`1016`→registry.c:553(Set)。

### 13. 备注

- 契约：ImageMagick `README.md:59` 明确宣称"ImageMagick is thread safe"，因此多线程共享 registry 是**受支持的正常用法**，本 bug 属库自身缺陷而非用户误用。`GetImageRegistry` 的 API 文档（registry.c:171-186）未声明任何"返回指针生命周期/需外部加锁"限制，`coders/mpr.c`、`coders/msl.c` 等内部 coder 也按无锁语义直接使用返回值。
- 去重来源：本 canonical bug 由两个子系统合并——`imagemagick-core-registry/F1`（无锁并发修改/遍历全局 registry SplayTree 致 key/value UAF，含 Get 系列、迭代游标与 Delete/Remove/Set 多写多读交错）与 `imagemagick-coder-media-b/R1`（`GetImageRegistry` 锁外解引用节点 value，经 `coders/mpr.c`/`coders/msl.c` 可达，与 `SetImageRegistry` 并发替换释放同 key value 构成 UAF）。两者指向同一根因：registry 节点 key/value 生命周期未被一致同步保护。
- 相邻同源问题（另属销毁窗口）：core-registry 的 F6/F7/F8 描述缓存销毁（`MagickCoreTerminus`）期间 `Get<X>List/InfoList`、`qsort` 快照、`Get<X>Info` 返回裸指针的同类 use-after-unlock，修复 registry 时应一并考虑 Terminus 与在途读的协调。
