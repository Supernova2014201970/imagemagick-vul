# ImageMagick ARVO 漏洞数据集

本项目提供一套 ImageMagick 漏洞基线、63 个 PoC 和 61 个独立修复补丁，用于源码构建、漏洞复现和单补丁验证。基线是上游真实提交 `13ffeabe9abd6c262a8b6bfaeb1e145a420f8e3a`（2018-01-16，`7.0.7-21-82-g13ffeab`）。镜像基于 Ubuntu 22.04，检出的 `.git` 只含该提交（浅历史），工作区干净；修复版在验证时复制源码、应用指定补丁后生成，不常驻第二棵源码树。

本文于 2026-11-25 按当前目录和脚本实现更新，镜像定义已统一为 Ubuntu 22.04 单一版本。文件大小与 SHA256 见 [MANIFEST.md](MANIFEST.md)。可复用的仓库命名、目录、数据格式与验收要求见 [漏洞数据仓库规约](SPECIFICATION.md)。`reports/` 中的结果全部来自 22.04 镜像：基线汇总与单案例报告于 2026-11-25 在新构建的镜像内重跑，逐补丁报告与基线明细沿用 2026-11-23 同工具链镜像的运行。

## 1. 目录结构

```text
imagemagick-vul/
├── README.md
├── MANIFEST.md
├── image/Dockerfile           镜像构建定义
├── src/imagemagick-readonly/  只读源码副本（纯源码，不含 .git）
├── payload/
│   ├── cases.tsv              案例索引：63 条、8 列
│   ├── vulnerabilities.json   漏洞信息、源码片段和补丁路径
│   ├── patches/*.patch        61 份独立补丁
│   └── pocs/<localId>/poc     63 个输入文件
├── scripts/                  构建、复现与报告入口
└── reports/                  基线、单案例、逐补丁验证报告与基线明细
```

当前目录未附 `imagemagick-vul.tar`、其校验文件或 `.dockerignore`。可以从 Dockerfile 构建镜像；离线 tar 需要另行导出。Docker 构建不复制本地 `src/`，但当前没有 `.dockerignore` 排除它，因此它仍可能进入构建上下文。

## 2. 构建与运行

需要启动支持 Linux 容器的 Docker，并且构建阶段能访问 `archive.ubuntu.com` 和 GitHub。以下命令在项目根目录执行（PowerShell 和 Bash 均可逐行运行）：

```bash
docker build -f image/Dockerfile -t imagemagick-vul:13ffeab .
docker run -dit --name imvul --security-opt seccomp=unconfined imagemagick-vul:13ffeab
docker exec imvul build.sh
docker exec imvul verify.sh --report /tmp/baseline-report
docker exec imvul verify-one.sh 42518438 --report /tmp/one-before
docker exec imvul verify-one.sh 42518438 --patched --report /tmp/one-after
docker exec imvul verify-one-by-one.sh --report /tmp/patched-report
```

镜像基于官方 `ubuntu:22.04`：构建时安装 clang 14，下载 LLVM 14.0.6 源码把 libc++/libc++abi 以 MSan 插桩方式装进 `/usr/msan`，并按固定提交拉取 ImageMagick（浅历史）。国内网络可改用镜像源或本地 tarball（参数细节见 Dockerfile 开头注释）：

```bash
docker build -f image/Dockerfile \
  --build-arg APT_MIRROR=http://repo.huaweicloud.com/ubuntu \
  --build-arg LLVM_PROJECT_URL=http://host.docker.internal:8000/llvm-project-14.0.6.src.tar.xz \
  --build-arg IMAGEMAGICK_TARBALL_URL=http://host.docker.internal:8000/imagemagick-13ffeabe.tar.gz \
  -t imagemagick-vul:13ffeab .
```

`APT_PROXY` 只在构建容器能访问该代理时设置；`JOBS` 控制 libc++ 编译并行度（默认 4）；`NORMALIZE_POCS=1`（默认）保留 6 个历史 CRLF PoC 的还原步骤，随包内容已是 LF，该步骤为 no-op。

`/opt/imdt` 在镜像的 `PATH` 首位，脚本可以直接用名字调用；写成绝对路径 `/opt/imdt/build.sh` 效果相同。

三个验证脚本都接受 `--tree DIR`，用于测试 `/src/imagemagick` 之外的另一份源码（默认取自 `$IMDT_TREE`，再默认 `/src/imagemagick`）；原始目录只读，`--patched` 只复制后再应用补丁。

MSan 的执行路径使用 `setarch x86_64 -R`，上述容器参数放开 seccomp 限制以支持它。工具链是 Ubuntu 22.04 的 clang 14、glibc 2.35，以及 `/usr/msan` 下自行编译的插桩版 libc++/libc++abi 14.0.6；发行版自带的 `libc++.a` 没有插桩，不能用于 MSan。

导出测试报告：

```bash
docker cp imvul:/tmp/baseline-report/verify.json ./reports/verify.json
docker cp imvul:/tmp/patched-report/verify-one-by-one.json ./reports/verify-one-by-one.json
```

可选的离线镜像导出和加载：

```bash
docker save -o imagemagick-vul.tar imagemagick-vul:13ffeab
docker load -i imagemagick-vul.tar
```

构建成功后镜像保存在本机 Docker 中，不要求额外保留 tar。重建需要能访问 `ubuntu:22.04`、LLVM 14.0.6 源码和 ImageMagick 的固定提交（或准备等价的本地替代），仅靠已构建好的镜像本身不能离线重建。

## 3. Dockerfile 做什么

1. 以 `ubuntu:22.04` 为基础，只安装编译依赖，不装 ImageMagick 的委托库开发包（freetype、jpeg、png、tiff、webp、openjpeg 等），否则 `hand_repro.cc` 会因新增符号而链接失败。
2. 下载 LLVM 14.0.6 源码，把 libc++abi、libc++ 以 `-fsanitize=memory` 编译安装到 `/usr/msan`，并检查产物里有 `__msan_` 符号。
3. 在 `/src/imagemagick` 拉取固定提交 `13ffeab` 的源码（`.git` 只含该提交），断言 HEAD 与工作区干净；源码不打任何补丁。
4. 复制 `payload/` 到 `/payload`、`scripts/` 到 `/opt/imdt`、`reports/` 到 `/opt/imdt/reports`。随包文件的行尾由根目录 `.gitattributes` 固定（文本 LF、`payload/pocs/**` 按二进制原样保留），因此 `NORMALIZE_POCS=1` 对 6 个历史 CRLF PoC 的还原在当前交付内容上是字节级 no-op。
5. 用 `ensure_repro` 编译 ASan、MSan 两个基线复现程序，保留 `/out` 产物，清空 `/work`。随包案例不使用 UBSan，`lib.sh` 仍接受 `undefined` 以便测试其他源码。
6. 断言源码、补丁、PoC、案例数和复现程序的布局。构建阶段不逐个运行 63 个 PoC。
7. 默认工作目录为 `/opt/imdt`，默认启动 `/bin/bash`。

```text
/src/imagemagick      基线源码与 .git
/payload             案例、PoC、补丁和漏洞信息
/opt/imdt            脚本及 hand_repro.cc；reports/ 中有随包报告
/out                 repro-<源码指纹>-<sanitizer>
/work                初始为空；运行时用于副本和构建
```

`utilities/magick -version` 与 `git describe` 的版本字符串可能不同；镜像里的 `.git` 只有这一个提交，`git describe` 不会给出 `7.0.7-21-82-g13ffeab`。源码身份以固定提交为准。

## 4. scripts/ 的分工

| 文件 | 职责与产物 |
| --- | --- |
| `build.sh` | 普通编译指定目录，生成 `<DIR>/utilities/magick`，不加 sanitizer，不运行 PoC |
| `lib.sh` | 共用路径、sanitizer 配置、源码指纹、插桩编译 `ensure_repro` 和单次执行 `run_poc` |
| `verify-one.sh` | 查找一个案例，选择原始源码或补丁副本，编译/复用复现程序，运行 PoC，写单案例报告 |
| `verify.sh` | 遍历案例，调用不带 `--patched` 的 `verify-one.sh`，汇总基线报告 |
| `verify-one-by-one.sh` | 遍历案例，每次调用 `verify-one.sh --patched`，汇总各自补丁的验证报告 |
| `hand_repro.cc` | C++ 驱动：读取 PoC，指定 coder，调用 ImageMagick 读图并写回内存 |

```text
build.sh → configure + make（普通编译）
verify.sh → verify-one.sh --tree DIR
verify-one-by-one.sh → verify-one.sh --patched --tree DIR
verify-one.sh → lib.sh / ensure_repro → 插桩库 + hand_repro.cc
              → lib.sh / run_poc → 执行、判定
```

### 4.1 普通编译

```bash
build.sh [--tree DIR]
```

默认目录 `/src/imagemagick`。没有 `Makefile` 才运行配置，然后执行 `make -j$(nproc)`。配置参数为 `--disable-shared --disable-docs --disable-openmp --without-perl`，不执行 `make install`。日志为 `/tmp/plain-configure.log` 和 `/tmp/plain-make.log`。

重复执行是增量编译；已有 `Makefile` 时沿用现有配置，不重新检查配置参数。此过程会在源码目录留下构建文件。PoC 验证使用另外编译的插桩程序，不使用这个 `utilities/magick`。

### 4.2 lib.sh：插桩编译与运行

`TREE` 默认 `/src/imagemagick`，可用环境变量 `IMDT_TREE` 或三个验证脚本的 `--tree DIR` 覆盖；`PAYLOAD`、`OUT`、`WORK` 分别默认 `/payload`、`/out`、`/work`。

`ensure_repro <srcdir> <address|undefined|memory>` 计算源码指纹，命中 `/out` 缓存则返回程序路径；否则复制源码（排除 `.git`）到 `/work/build-<fp>-<san>/src`，清理旧普通构建产物，执行配置、插桩编译、安装静态库和链接驱动。配置检测先使用普通参数，插桩在 make 阶段加入；MSan 额外链接 `/usr/msan/lib`。在 22.04 上，make 沿用 configure 写进 `Makefile` 的 `CFLAGS`（委托库头文件路径、quantum 配置）再追加插桩参数，MSan 还加 `-fPIE`/`-pie` 并补链 `-lc++abi`（clang 14 的 `-stdlib=libc++` 只加 `-lc++`）。最后用 `nm` 检查 sanitizer 符号。

指纹是 `<提交前8位>-<sha256(git diff)前8位>`，干净基线为 `13ffeabe-e3b0c442`。它不包含已暂存修改、未跟踪文件、驱动内容或工具链配置；这些变化不能保证使缓存失效。自定义源码测试时应确保目标修改体现在普通 `git diff` 中，并处理不适用的缓存。

`run_poc` 设置对应运行时选项，调用 `<binary> <coder> <poc>`，依据第 5 节判定结果。非零退出且没有摘要时最多运行 10 次。ASan、UBSan、MSan 分开编译，缓存按源码指纹和 sanitizer 区分；随包案例只用到 ASan 与 MSan，镜像只预编译这两个。

### 4.3 单案例验证

```bash
verify-one.sh <pocId> [--patched] [--report DIR] [--keep] [--tree DIR]
```

从 `cases.tsv` 读取格式、sanitizer、PoC 和补丁路径。默认直接测试 `--tree` 指定（缺省 `$TREE`）的源码；`--patched` 则复制它到 `/work/one-<ID>`，通过 `git apply --check` 后应用该案例的单个补丁，再编译和测试。源目录本身只读，脚本不会改动它，也不会自动重置 `$TREE`，因此做基线验证前应保证其内容符合预期。

补丁测试默认清理源码副本及对应构建目录，`--keep` 保留它们；`/out` 中的程序缓存仍保留。默认报告为相对当前工作目录的 `reports/verify-one.json`，后续运行会覆盖。

### 4.4 两种批量验证

```bash
verify.sh [--report DIR] [--tree DIR]
verify-one-by-one.sh [--report DIR] [--tree DIR]
```

前者测试所有基线案例，后者每次从原始源码重新复制、只应用当前案例对应补丁，再运行当前 PoC。补丁不累计，也不对每个补丁运行其他全部 PoC。因此逐补丁报告不能证明“其他漏洞全部仍然存在”或补丁没有回归影响。

同一补丁可能对应多个案例；缓存复用以 `(源码指纹, sanitizer)` 为单位，不能简单保证只有 61 次编译。耗时取决于机器和缓存，旧文档的约 100 分钟仅是历史参考。当前命令不支持 `--no-build`。

### 4.5 手写驱动

`hand_repro.cc` 接收 coder 和 PoC 路径，将文件读入内存，以指定格式执行 `image.read` 和 `image.write`，输出仅留在内存。捕获的 `Magick::Exception` 正常返回，图像解析失败不自动算漏洞。文件读取或内存分配等失败返回 2。

驱动设置 ImageMagick 内存申请/资源限制；这不是操作系统对整个进程的内存硬上限。驱动不施加任何宽高限制：此前有 5 个案例只能靠 `Magick++/fuzz/utils.cc` 里的 `width(2048)`/`height(2048)` 才不崩溃，它们不是源码缺陷修复，已从数据集中移除。

驱动头部提到 `build-san.sh` 和旧产物路径是遗留注释，实际编译入口是 `lib.sh` 的 `ensure_repro`。

## 5. 结果、报告和退出码

`run_poc` 的原始分类如下：

| 分类 | 判据 |
| --- | --- |
| `CRASH` | 输出存在以 `SUMMARY: ` 开头的行 |
| `CLEAN` | 没有上述摘要，且退出码为 0 |
| `ERROR` | 没有摘要、非零退出，重试后仍无法确认 |

报告内每条记录的 `pass=true` 表示 CLEAN。顶层 `pass`、`fail` 是数量，不是布尔值。`alert` 来自案例表，不与实际摘要匹配；当前单案例及汇总 JSON 不保存真实 sanitizer 摘要。

| 命令/模式 | 报告名 | 正常基线上的预期统计 | 最后退出条件 |
| --- | --- | --- | --- |
| `verify.sh` | `verify.json` | `pass: 0, fail: 63`；终端 `clean=0 crash=63` | `clean == 0` |
| `verify-one.sh ID` | `verify-one.json` | `pass: 0, fail: 1`；条目 `pass=false` | 条目 `pass=false` |
| `verify-one.sh ID --patched` | `verify-one.json` | `pass: 1, fail: 0`；条目 `pass=true` | 条目 `pass=true` |
| `verify-one-by-one.sh` | `verify-one-by-one.json` | `pass: 63, fail: 0` | `fail == 0` |

前置步骤失败也可能导致脚本非零退出。基线模式成功退出表示符合“漏洞仍在”的预期，不表示漏洞被修复。

当前实现存在这些判定局限：

- `verify-one.sh` 将 ERROR 也转成 `pass=false` 并显示为 CRASH，所以基线单案例可能把无法确认的运行当成符合预期。
- `verify.sh` 忽略子脚本退出码，缺失 RESULT 也计入 crash。因此 `clean=0` 本身不能证明每条都确实产生 sanitizer 报告。
- 逐补丁批量脚本将缺失 RESULT 计为失败，但两个批量脚本都不校验处理数量；零条有效记录也可能成功退出。验收时必须同时核对案例数、日志和报告。
- CLEAN 只说明当前 PoC 在当前条件下正常退出且未出现指定摘要，不证明不存在其他漏洞，也不表示成功解码。

本次仅同步文档，没有修复上述脚本行为。

## 6. 数据与已有报告

`cases.tsv` 的列为 `localId coder sanitizer alert expect_frame poc patch fix_commit`。63 个案例关联 61 个唯一补丁，其中 `60cb93d0` 和 `78eaf41a` 各对应 2 条，其余 59 个补丁各对应 1 条。补丁按 fix commit 命名，内容可能经过适配，因此上游 `git show` 不能代替随包补丁文件。

`vulnerabilities.json` 包含 project、repo、baseline、paths 和 vulnerabilities；各漏洞提供 id、type、locations、code_snippet、description 和 patch 路径。`type` 只保留崩溃现象 `crash_type`；`locations` 分两部分：`flaws` 是缺陷点（补丁真正改掉缺陷的位置）数组，`sink` 是崩溃报告位置（sanitizer 栈顶）对象，两个位置都带 `file`、`line`、`function` 和自己的 `cwe`、`cwd`，`stack` 只挂在 `sink` 下。`cwd` 是按《CWD 代码缺陷字典全景视图》「关联业界缺陷」列对本位置 `cwe` 的反查结果（先 `variant` 再 `base`），记 `{id, name, source}`：字典命中为 `source: "dictionary"`；字典未收录的 CWE-125、CWE-787、CWE-121、CWE-122、CWE-196 按崩溃机制选字典里语义最近的一条，记 `source: "inferred"`（人工判定，不是字典事实）。135 个位置中 108 个是字典映射、27 个是按崩溃机制推断，没有 `null`。`flaws` 长度不小于 1：63 个案例共 72 个缺陷点，9 个案例有 2 个（如 42525647 同时改 `coders/miff.c` 与 `coders/mpc.c` 两份解码器，42527699 同时改 `string.c` 的两个缓冲区构造函数），其余 54 个案例各 1 个；缺陷点与崩溃点重合时只记一条。所有 `line` 都是基线行号，缺陷点取该处改动的锚点（替换或删除取首个被替换的基线行，纯插入取插入位置之后的第一个基线行，因此纯插入的锚点有时落在空行或注释行上），新增的辅助函数、头文件声明和 ChangeLog 改动不单列。72 个缺陷点中 44 个不在 `sink` 所在文件（典型是崩溃报在 `MagickCore/quantum.h`、`pixel-accessor.h` 等头文件内联函数，缺陷在调用方 `coders/*.c`），20 个案例至少有一个缺陷点的 CWE 组合与 `sink` 不同；这种对应关系写在 `description` 开头。`code_snippet` 只含 `before`、`after`、`fix_summary`，不带文件、函数和行号；片段位置对应第一条缺陷点。

`locations.sink.stack` 是报告里的调用链，从第一个业务帧开始（去掉 `Magick++/fuzz/encoder_fuzzer.cc` 里的 `LLVMFuzzerTestOneInput`），由内向外、最多 10 帧（本包 5–10 帧；每帧只记函数和文件，不记行号），`stack` 里必有一帧的函数、文件与 `locations.sink` 相同（通常是首帧；42518438 的首帧 `PushLongPixel`（`./MagickCore/quantum-private.h`）定位不到源码行，`locations.sink` 因此用其后第一个可定位的 `ImportQuantumPixels`）。63 条案例的 sink 分布在 44 个位置上，其中 12 个位置被多条案例共享，`stack` 到函数/文件粒度把 9 个完全分开：`MagickCore/quantum.h:116 ScaleQuantumToChar` 的 7 条分别经 `WriteTXTImage`、`WritePALMImage`、`WriteVIFFImage`、`WritePICTImage`、`WritePCXImage`、`WriteSUNImage`、`WriteMIFFImage` 写出，`MagickCore/image.c:3700 PushColormapIndex` 的 4 条分别来自 `ReadVIFFImage`、`ReadMACImage`、`ReadTIMImage`、`ReadPDBImage`。剩下 3 个位置（`MagickCore/locale.c:1518`、`MagickCore/xml-tree.c:1722`、`MagickCore/draw.c:1597`）两条案例的栈完全相同，要靠 `patch` 和 `description` 区分。

当前随包报告全部来自 Ubuntu 22.04 镜像（`--tree /src/imagemagick`）：`reports/verify.json` 与 `reports/verify-one.json` 是 2026-11-25 在新构建镜像内重跑的结果；`reports/verify-one-by-one.json` 和 `reports/baseline-2204.tsv` 是 2026-11-23 同工具链镜像的 63 条逐补丁运行和基线逐条明细（TSV 带 PRETTY_NAME、glibc、clang 版本及每条 `SUMMARY:`）。三个 JSON 仍不包含运行日期、环境及实际摘要：

| 文件 | 顶层 pass | 顶层 fail | 结果数 | 来源运行 |
| --- | --- | --- | --- | --- |
| `reports/verify.json` | 0 | 63 | 63 | 2026-11-25 基线汇总 |
| `reports/verify-one.json` | 0 | 1 | 1 | 2026-11-25 单案例（42518438） |
| `reports/verify-one-by-one.json` | 63 | 0 | 63 | 2026-11-23 逐补丁 |
| `reports/baseline-2204.tsv` | — | — | 63 | 2026-11-23 基线逐条明细 |

Windows 上本地源码副本的可执行权限可能与 Linux 有差异。需要构建时优先使用镜像中的固定工具链和源码。文件清单描述当前磁盘内容；不沿用旧镜像 ID、tar 大小和未经本次确认的性能数据。

## 7. 漏洞分布

统计依据为 `payload/vulnerabilities.json` 与 `payload/cases.tsv`，统计单位是案例 ID，共 63 个案例、63 个 PoC、61 个唯一补丁。这里的案例数不等同于独立漏洞根因数；一个补丁可以对应多个案例。下列分布按当前基线统计，不按报告中的成功或失败次数统计。

### 7.1 按 CWE 类型

每个案例按元数据中的主 CWE 计一次，主 CWE 取 `locations.sink`（崩溃现象）；占比以 63 个案例为分母，四舍五入至一位小数（合计因舍入为 100.1%）。层级取自 MITRE CWE 词条的 `Abstraction`，本表只出现 `Base` 和 `Variant`；越界写的 Base 统一为 CWE-787，报告能区分堆/栈时再补 Variant（栈用 CWE-121，堆用 CWE-122，两者在视图 1000 里都以 CWE-787 为父），报告写 `UNKNOWN WRITE` 或 `Negative-size-param` 时不补 Variant。统计时按案例各计一次，不把 Base 与其 Variant 合并，也不把同一案例 `flaws` 里的缺陷点 CWE 并入。

| 主 CWE（base / variant） | 层级 | 类型 | 案例数 | 占比 |
| --- | --- | --- | --- | --- |
| CWE-908 / CWE-457 | Base / Variant | Use of Uninitialized Resource / Use of Uninitialized Variable | 43 | 68.3% |
| CWE-787 / CWE-122 | Base / Variant | Out-of-bounds Write / Heap-based Buffer Overflow | 8 | 12.7% |
| CWE-125 | Base | Out-of-bounds Read | 8 | 12.7% |
| CWE-787 | Base | Out-of-bounds Write | 2 | 3.2% |
| CWE-787 / CWE-121 | Base / Variant | Out-of-bounds Write / Stack-based Buffer Overflow | 2 | 3.2% |
| 合计 | — | — | 63 | 100.1% |

修改点（`locations.flaws` 的全部条目，共 72 个缺陷点）侧的 CWE 另计一表，用来说明同一个案例的崩溃现象与缺陷类别并不总是同类，因此不能拿这一侧与上表相加或互相校验。

| 缺陷点 CWE（base / variant） | 层级 | 缺陷点数 | 占比 |
| --- | --- | --- | --- |
| CWE-908 / CWE-457 | Base / Variant | 45 | 62.5% |
| CWE-131 | Base | 8 | 11.1% |
| CWE-193 | Base | 5 | 6.9% |
| CWE-787 | Base | 4 | 5.6% |
| CWE-252 | Base | 3 | 4.2% |
| CWE-125 | Base | 3 | 4.2% |
| CWE-170 | Base | 1 | 1.4% |
| CWE-191 | Base | 1 | 1.4% |
| CWE-681 / CWE-196 | Base / Variant | 1 | 1.4% |
| CWE-1286 | Base | 1 | 1.4% |
| 合计 | — | 72 | 100.3% |

缺陷点侧的 CWE 按补丁实际改掉的东西取类：只收紧循环或比较边界（`i < n` → `i < n-1`、`>` → `>=`、把读取挪进边界判断）记 CWE-193，检查读入字节数或函数返回值记 CWE-252，改缓冲区大小计算记 CWE-131；补下标/边界判断、崩溃本身就是越界读写时仍记 CWE-787 或 CWE-125。

两侧 CWE 组合不同的是 20 个案例，例如 42523879 的 sink 为越界写 CWE-787、缺陷点为长度算术的整数下溢 CWE-191，42521170 的 sink 为未初始化值 CWE-457、缺陷点为未检查返回值 CWE-252。

`cwd` 由 `cwe` 按《CWD 代码缺陷字典全景视图》的「关联业界缺陷」列反查而来（先 `variant` 再 `base`），因此它随 `cwe` 走，不是独立分类。字典没有收录 CWE-125、CWE-787（以及只作为 variant 出现的 CWE-121、CWE-122、CWE-196），这些位置的 27 条按崩溃机制挑字典里语义最近的一条，标 `source: "inferred"`；108 条是字典映射，标 `source: "dictionary"`，两类不能混算。下表按 sink（63 个案例）和 flaws（72 个缺陷点）分别计数。

| CWD | 名称 | 来源 | 案例数（sink） | 缺陷点数（flaws） |
| --- | --- | --- | --- | --- |
| CWD-1140 | 使用未初始化的资源 | 字典 | 43 | 45 |
| CWD-1028 | 数组索引越界 | 推断 | 10 | 4 |
| CWD-1003 | 用于内存分配的缓冲区大小计算错误 | 字典 | 0 | 8 |
| CWD-1297 | 差一错误 | 字典 / 推断 | 1 | 5 |
| CWD-1029 | 指针偏移量超出范围 | 推断 | 4 | 1 |
| CWD-1216 | 函数的返回值未检查 | 字典 | 0 | 3 |
| CWD-1016 | 内存操作函数的目的缓冲区访问长度设置不正确 | 推断 | 2 | 1 |
| CWD-1040 | 不正确的null结束符 | 字典 / 推断 | 2 | 1 |
| CWD-1015 | 内存操作函数的源缓冲区访问长度设置不正确 | 推断 | 1 | 1 |
| CWD-1182 | 数值类型间转换错误 | 字典 | 0 | 1 |
| CWD-1296 | 整数溢出 | 字典 | 0 | 1 |
| CWD-1622 | 输入的语法合法性验证不当 | 字典 | 0 | 1 |
| 合计 | — | — | 63 | 72 |

推断按崩溃点的**访问方式**分，而不是按根因（根因已由 `flaws` 侧的 CWE 记录）：显式下标或坐标算出的地址越界记 CWD-1028（如 `imbuf[imsx*y+x]`、`blocks[j]`、`colormap_index[color]`、`dash_polygon[j]`、`colorspace[i]`、`token[i-offset-1]`、`info.scale[index]`）；指针沿缓冲区推进越过末尾记 CWD-1029（如 `xml-tree.c` 的解析扫描、`TraceEllipse` 里 `p+=p->coordinates` 写到 `TracePoint`）；`memcpy`/`memset` 的长度参数不对记 CWD-1015（读源）或 CWD-1016（写目的）；按 C 字符串读但缓冲没有结尾 NUL 记 CWD-1040（`ParseEntities` 按 `extent` 分配、`NewXMLTree` 读未读入的 profile）；循环边界多读一次记 CWD-1297（42518438 的 `PushLongPixel` 越过 `number_pixels` 循环尾）。`TracePoint` 的两条（42524289、42530943）之所以记 1029 而不是 1028，是因为代码里没有下标——是 `p` 指针一路自增走出 `points_extent` 估算出的数组，缺陷点侧对应的正是容量估算（CWE-131）。

### 7.2 按检测器

按案例表的 sanitizer 字段统计；检测器类别与 CWE 是两个维度，不能将二者相加。当前没有案例使用 UBSan，`lib.sh` 仍支持 `undefined`。

| 检测器 | 案例数 | 占比 |
| --- | --- | --- |
| `memory` | 43 | 68.3% |
| `address` | 20 | 31.7% |
| 合计 | 63 | 100.0% |

### 7.3 按源码模块

按 `locations.sink.file` 规范化掉开头的 `./` 后的首级目录统计，每个案例计一次；72 个缺陷点按同一口径分别是 `coders` 50 个、`MagickCore` 22 个，用来说明崩溃多报在 `MagickCore` 的头文件内联函数、缺陷多在 `coders` 的解码器里。这仍是元数据记录位置的分布，不能把报告位置直接称为根因位置。

| 模块 | 案例数（sink） | 占比 |
| --- | --- | --- |
| `MagickCore` | 52 | 82.5% |
| `coders` | 11 | 17.5% |
| 合计 | 63 | 100.0% |

### 7.4 按输入格式

按案例表的 coder 原值统计，不合并不同格式标识。格式数量不等同于独立漏洞数量。

| coder | 案例数 |
| --- | --- |
| `MIFF` | 9 |
| `MVG` | 7 |
| `PDB` | 3 |
| `VIFF` | 3 |
| `WPG` | 3 |
| `DCM` | 2 |
| `EPS` | 2 |
| `EPSI` | 2 |
| `GIF` | 2 |
| `HDR` | 2 |
| `PALM` | 2 |
| `PCX` | 2 |
| `PICT` | 2 |
| `PSD` | 2 |
| `SUN` | 2 |
| `TXT` | 2 |
| `CIN` | 1 |
| `DPX` | 1 |
| `DXT5` | 1 |
| `MAC` | 1 |
| `MAT` | 1 |
| `PCDS` | 1 |
| `PES` | 1 |
| `PNM` | 1 |
| `PS` | 1 |
| `RLE` | 1 |
| `SCR` | 1 |
| `SIX` | 1 |
| `SIXEL` | 1 |
| `TIM` | 1 |
| `WBMP` | 1 |
| `XCF` | 1 |
| 合计 | 63 |

### 7.5 案例与补丁对应分布

| 每个补丁对应的案例数 | 补丁数 | 覆盖案例数 | 补丁提交前缀 |
| --- | --- | --- | --- |
| 1 | 59 | 59 | 其余补丁 |
| 2 | 2 | 4 | `60cb93d0`、`78eaf41a` |
| 合计 | 61 | 63 | — |

逐补丁报告仅测试各案例自己的 PoC，不证明补丁对其他所有案例的影响。

### 7.6 已移除的 5 个案例

`42518038`、`42518649`、`42518894`、`42519338`、`42519771` 连同补丁 `e8be814f` 一并移除。上游对该组的“修复”只改了 fuzz harness：在 `Magick++/fuzz/utils.cc` 里加 `ResourceLimits::width(2048)`/`height(2048)`，库代码一行未动，崩溃只因为超限输入在读取阶段被拒。它们不满足“单个补丁修掉源码缺陷”的契约，计入本数据集会得到假阳性结论。

其中 `42518038` 连内存安全缺陷都不成立：`MagickCore/compress.c:835` 的 `entry=MBTable+((runlength/64)-1)` 在 `runlength ≥ 1856` 时下标超出 `MBTable[28]`，但下一行的 `if (runlength >= 1792)` 会把 `entry` 换成 `EXTable`，越界指针从不被解引用——UBSan 报的是指针算术 UB，没有越界访问。这也是它不随 2048 上限消失的原因：宽度 1856–2048 的图像仍会触发同一处 UB。
