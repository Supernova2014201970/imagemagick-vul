# 漏洞数据仓库规约

参考实例：`imagemagick-vul`

## 1. 仓库命名与基本原则

仓库名采用 `<project>-vul`，例如 `imagemagick-vul`、`libpng-vul`、`libxml2-vul`。

- 必须使用小写字母、数字和连字符，project 与元数据中的项目标识一致。

## 2. 标准目录

```text
<project>-vul/
├── README.md
├── MANIFEST.md
├── image/
│   └── Dockerfile
├── src/
│   └── <project>-readonly/
├── payload/
│   ├── vulnerabilities.json
│   ├── patches/
│   │   └── <fix_commit>.patch
│   └── pocs/
│       └── <case_id>/
│           └── poc
├── scripts/
│   ├── lib.sh
│   ├── build.sh
│   ├── verify-one.sh
│   ├── verify.sh
│   └── verify-one-by-one.sh
└── reports/
    ├── verify.json
    ├── verify-one.json
    └── verify-one-by-one.json

```

| 路径 | 要求与用途 |
| --- | --- |
| `README.md` | 必须，使用说明、环境条件和接口契约 |
| `MANIFEST.md` | 必须，文件清单、大小和校验值 |
| `image/Dockerfile` | 必须，定义可重建运行环境 |
| `src/<project>-readonly/` | 必须，只读的基线源码副本 |
| `payload/` | 必须，机器可读的案例、漏洞信息、PoC 和补丁 |
| `scripts/` | 必须，构建与验证入口 |
| `reports/` | 必须，发布前结果、日志及运行环境信息 |

`payload/cases.tsv`（案例索引）与 `scripts/hand_repro.cc`（复现驱动）是本包针对 ImageMagick 的实现，**不属于通用要求**：其他漏洞仓按自身的构建与复现方式组织，可以没有这两个文件，也可以用别的形式承载同样的信息。


## 3. 基线源码格式

`src/<project>-readonly/` 必须对应 `baseline.commit`，该字段使用完整提交 ID。

- 必须包含构建所需源码、配置文件及必要资源。
- 目录名以 `-readonly` 结尾，表示该副本只读：不得在其中构建、打补丁或修改文件。目录名是约定，不在文件系统上强制权限；需要构建或应用补丁时应复制出去再操作。
- 该副本不含 `.git`，作为普通文件随仓库提交，不用子模块（gitlink）记录；基线身份由 `baseline.commit`、`describe` 和 MANIFEST 的 `src/` 统计确定。
- 发布前必须保持基线工作区干净，不混入普通或插桩构建产物。
- 本地源码与镜像中基线的已跟踪文件内容必须一致；
- README、漏洞元数据和 Dockerfile 中的基线身份必须一致。


## 4. 漏洞元数据 vulnerabilities.json

顶层格式：

```json
{
  "project": "imagemagick",
  "repo": "https://github.com/imagemagick/imagemagick",
  "baseline": {
    "commit": "13ffeabe9abd6c262a8b6bfaeb1e145a420f8e3a",
    "describe": "7.0.7-21-82-g13ffeab",
    "date": "2018-01-16",
    "note": "基线说明"
  },
  "paths": {
    "cases": "cases.tsv",
    "pocs": "pocs/<localId>/poc",
    "patches": "patches/<fix_commit>.patch"
  },
  "vulnerabilities": []
}
```

每个漏洞案例的格式如下。示例中的通用路径和代码片段仅说明字段结构：

```json
{
  "id": "42518438",
  "type": {
    "crash_type": "Heap-buffer-overflow READ 1"
  },
  "locations": {
    "flaws": [
      {
        "file": "源码相对路径",
        "line": 100,
        "function": "函数名",
        "cwe": {
          "base": "CWE-131",
          "base_name": "Incorrect Calculation of Buffer Size",
          "variant": null,
          "variant_name": null
        },
        "cwd": {
          "id": "CWD-1003",
          "name": "用于内存分配的缓冲区大小计算错误",
          "source": "dictionary"
        }
      }
    ],
    "sink": {
      "file": "源码相对路径",
      "line": 200,
      "function": "函数名",
      "cwe": {
        "base": "CWE-787",
        "base_name": "Out-of-bounds Write",
        "variant": "CWE-121",
        "variant_name": "Stack-based Buffer Overflow"
      },
      "cwd": {
        "id": "CWD-1028",
        "name": "数组索引越界",
        "source": "inferred"
      },
      "stack": [
        {"function": "函数名", "file": "源码相对路径"},
        {"function": "调用者", "file": "源码相对路径"}
      ]
    }
  },
  "code_snippet": {
    "before": "基线代码片段",
    "after": "应用随包补丁后的代码片段",
    "fix_summary": "修复原理"
  },
  "description": "触发条件、问题原因及修复方式",
  "patch": "patches/9998cd719775e90f9989fd1ecaa84647a56c1b57.patch"
}
```

要求：

- `id` 与 TSV 的 `localId` 必须一一对应，集合一致，不能重复或缺失。
- `patch` 必须与 TSV 一致；补丁正文不重复内嵌到 JSON 中。
- `before`、`after` 必须来自实际基线和应用随包补丁后的源码，不能仅按上游最新代码填写。
- `type.crash_type` 是 ARVO 记录的崩溃现象，与 `cases.tsv` 的 `alert` 一致。
- `locations` 固定两部分：`flaws` 是缺陷点（补丁里真正改掉缺陷的位置），`sink` 是崩溃报告位置（sanitizer 栈顶）。两部分都记基线中的 `file`、`line`、`function`，且各带自己的 `cwe`。因此 63 个案例是「同一处崩溃可以对应多处缺陷、同一处缺陷也可以对应不同崩溃现象」的多对多关系，不能把位置相同当作案例重复。
  - `flaws` 是数组，长度不小于 1。一个补丁在多个位置修同一处缺陷时，每个位置记一条（如 `coders/miff.c` 与 `coders/mpc.c` 两份解码器、`string.c` 里两个缓冲区构造函数）；缺陷点恰好就是崩溃位置时只保留一条，即该位置本身，不重复记录同一处。
  - 每条缺陷点取该处改动的锚点：替换或删除取第一处被替换的基线行，纯插入取插入位置之后的第一个基线行；`function` 取该改动所在的基线函数。为修复新增的辅助函数、头文件声明、ChangeLog 条目、注释、纯排版与纯 `(void)` 强转不单列，必要说明写在 `description` 或 `fix_summary` 里。
  - `sink.line` 是基线行号；首帧定位不到源码行时取其后的第一个可定位帧（首帧仍原样留在栈里）。
- `code_snippet` 只给 `before`、`after`、`fix_summary`，不重复携带 `file`/`function`/`line`。片段出处就是 `patch` 所指补丁中对应 hunk 的位置，取第一条缺陷点对应的 hunk；崩溃点落在头文件内联函数、缺陷点在调用方时，两者文件不同，属于正常情况。
- `locations.sink.stack` 是同一份报告里的调用栈（sanitizer 的 `#N` 帧）：由内向外，只保留源码树内的业务代码帧——去掉 `LLVMFuzzerTestOneInput`、`main` 这类入口和 `*/fuzz/*`、`*_fuzzer.c`/`*_fuzzer.cc` 这类 fuzz 驱动文件，从第一个业务帧开始；路径按报告里的相对写法，最多 10 帧（截断时保留靠内一侧）。每帧只记 `function` 和 `file`，**不记行号**：行号会随修复漂移，而且同一函数里的不同分支在栈上没有区别。
- `stack` 里必须有一帧的 `function`、`file` 与 `locations.sink` 相同（通常是首帧）。栈的用途是把「`sink` 相同」的案例分开：位置相同不代表同一个问题，同一个头文件内联函数可以由不同解码器的不同调用路径走到。
- 判断顺序：先看 `locations.sink.stack`；栈也完全相同的案例（同一函数里两处缺陷、或多条 PoC 走同一条调用链）以 `patch` 和 `description` 区分。栈只到函数/文件粒度，同一函数内的不同分支不会体现出来。未知时 `stack` 允许为 `null`。
- `cwe`（`flaws[]` 每一条与 `sink` 各一份）用 `base` + `variant` 两个槽位表示该位置上的分类层级，各处各记各的，不要求一致：
  - 分类落在 `Base` 层时，`base`/`base_name` 填该词条，`variant`/`variant_name` 为 `null`。
  - 分类落在 `Variant` 层时，`variant`/`variant_name` 填该词条，`base`/`base_name` 填它在 CWE 视图 1000 中直接 `ChildOf` 的 Base 祖先（如栈越界写 CWE-121 的 base 为 CWE-787；未初始化变量 CWE-457 的 base 为 CWE-908）。
  - 越界读写的 Base 统一取 CWE-787（写）和 CWE-125（读）；崩溃报告能区分堆/栈时再补 Variant，栈用 CWE-121、堆用 CWE-122，两者在视图 1000 里都以 CWE-787 为父，`UNKNOWN WRITE` 或 `Negative-size-param` 这类不区分堆栈的报告不补 Variant。
  - 两个槽位都必须取自 MITRE CWE 词条，且 `Abstraction` 只能是 **`Base` 或 `Variant`**；不得使用 `Pillar`、`Class`、`Compound` 层级，也不得填视图或类别编号（如 CWE-1000、CWE-699）。名称与词条一致。
  - `sink` 记的是崩溃现象，`flaws` 记的是该处被消除的缺陷类别，两者可以不同。例如同一条案例的 sink 为越界写 CWE-787、缺陷点为长度算术的整数下溢 CWE-191，或者 sink 为未初始化值 CWE-457、缺陷点为未检查返回值 CWE-252。CWE 相同或不同都不构成判定重复的依据，也不得把 CWE 的种类数当作独立漏洞数。
  - 缺陷点按补丁实际改掉的东西取类：只收紧循环或比较边界（`i < n` → `i < n-1`、`>` → `>=`、把读取挪进边界判断）记 CWE-193；检查读入字节数或函数返回值记 CWE-252；改缓冲区大小计算记 CWE-131；补下标/边界判断、而崩溃本身就是越界读写时，仍记 CWE-787 或 CWE-125。
  - 同一仓库内保持选择稳定，新增案例沿用已有选择；README 漏洞分布按案例统计时取 `locations.sink` 的主 CWE，按缺陷点统计时用 `flaws` 的全部条目，两者都要列明 `base` 与 `variant` 的组合，Base 与其 Variant 不合并计数。
- `cwd`（同样 `flaws[]` 每一条与 `sink` 各一份）是 CWE 对应的 CWD 缺陷编号，取自随包的《CWD 代码缺陷字典全景视图》中「关联业界缺陷」列的映射，记 `id`、`name` 和来源 `source`：
  - 反查顺序为先 `variant`、再 `base`；命中字典时 `source` 为 `dictionary`，`name` 用字典原文。
  - 字典未收录该 CWE 时（本包为 CWE-125、CWE-787，以及只作 variant 出现的 CWE-121、CWE-196），按该位置的崩溃机制挑字典里语义最近的一条，`source` 为 `inferred`，`name` 用字典原文；这类取值是人工判定，不是字典事实，统计与引用时必须与 `dictionary` 分开。
  - 连推断也做不出时 `cwd` 为 `null`，不得按名称相近硬凑；README 需把这类位置单列为「未映射」。本包 135 个位置都能落到字典条目或按访问方式推断，没有 `null`。
  - `cwe` 是分类来源，`cwd` 只是映射或推断结果：不得为了凑出 CWD 而改动 `cwe`，也不得用 `cwd` 判定重复或层级。
  - README 的 `cwd` 分布要同时给出条目、来源（`dictionary` / `inferred`）以及 sink 案例数与缺陷点数，本包 CWE-908 所在的案例按 variant CWE-457 命中 CWD-1140。
- 未知的 CWE、源码位置、函数和片段允许使用 `null`，不得猜测填充；其他必需字段必须有效。
- `description` 必须区分源码缺陷修复、资源限制、测试驱动约束等不同修复方式。

## 5. PoC 与补丁

PoC 保存为 `payload/pocs/<case_id>/poc`，

补丁保存为 `payload/patches/<fix_commit>.patch`：

- 必须是可供 `git apply` 使用的 unified diff，路径相对于源码根目录。
- 必须在干净基线上通过 `git apply --check`，且能独立应用。
- 多个案例引用同一补丁时必须复用同一文件。

## 6. 脚本与复现接口

| 接口 | 职责 |
| --- | --- |
| `build.sh [--tree DIR]` | 普通构建指定源码并检查产物，不运行 PoC |
| `verify-one.sh ID [--tree DIR]` | 在指定源码（缺省基线）上测试一个案例 |
| `verify-one.sh ID --patched [--tree DIR]` | 复制指定源码、应用当前案例补丁，测试同一个 PoC |
| `verify.sh [--tree DIR]` | 遍历全部案例，汇总基线结果 |
| `verify-one-by-one.sh [--tree DIR]` | 遍历案例，分别验证各自补丁 |

通用要求：

- 普通编译与插桩编译必须使用独立产物，不得错误混用。
- 补丁验证必须复制源码，不能修改原始基线；各案例补丁不累计。
- 三个验证脚本必须能通过 `--tree DIR` 指向 `/src/<project>` 之外的源码目录，且不修改该目录。
- 不设命令分发层：脚本本身就是接口，交付文档与示例一律直接写 `build.sh`、`verify.sh`、`verify-one.sh`、`verify-one-by-one.sh`，不引入 `build`/`verify`/`verify-one` 这类包装命令或二级子命令。
- 脚本目录（本数据集为 `/opt/imdt`）必须加入 `PATH`，脚本带执行位，因此上表四条命令可直接按名调用，读者不需要拼全路径。

参考调用关系：

```text
build.sh → 普通 configure + make
verify.sh → verify-one.sh --tree DIR
verify-one-by-one.sh → verify-one.sh --patched --tree DIR
```

## 7. README 漏洞分布要求

README 必须包含“漏洞分布”章节，依据随包元数据与案例索引统计，不得仅给出总数或用测试运行次数替代案例数。必须写明统计所用文件、基线范围、统计单位、去重规则和占比的分母。

至少包含以下内容：

| 维度 | 必需内容与统计口径 |
| --- | --- |
| 总体规模 | 案例数、PoC 数、唯一补丁数；明确案例数不等于独立根因数 |
| 漏洞类型 | 按主 CWE 分组，列出 CWE 编号、名称、Abstraction 层级（`Base` 或 `Variant`）、案例数及占比；未知类型单列，不能省略。混用层级时须说明 Base 与其 Variant 不合并统计 |
| CWD 分类 | 随包提供 CWD 字典时，按 `cwd.id` 汇总案例数与缺陷点数，并标明每条来自字典映射还是按机制推断（`source`）；字典与推断都不成立的位置单列为「未映射」。CWD 由 CWE 映射而来，不能替代 CWE 统计 |
| 检测方式 | 按 sanitizer 或项目对应检测方式分组，列出案例数及占比 |
| 源码模块 | 按 `locations.sink.file` 的目录/模块分组，可另列 `locations.flaws[].file` 作为对照；明确路径规范化和模块划分规则，不能把报告位置直接称为根因位置 |
| 输入类别 | 按输入格式、协议或功能入口分组并列出案例数；项目不适用时明确说明 |
| 补丁对应关系 | 列出每个补丁对应案例数的分布，以及各组补丁数、覆盖案例数；共享补丁给出可追溯的提交或路径 |

各维度必须独立统计，不能跨维度相加。默认以案例 ID 去重，每个案例在同一维度只计入一个主分类；使用多标签时必须明确可能重复计数及其分母。比例必须注明舍入精度，分类总数应与总体规模核对。表格可合并长尾为“其他”，但必须给出其数量及合并规则。

资源限制、测试驱动约束等补丁应说明作用方式，不得将多个 PoC 的消失直接表述为多个独立根因被修复。分布必须随案例或补丁变化同步更新，并重新生成 MANIFEST 中受影响文件的校验值。

## 8. 报告格式与退出码

三份报告由脚本直接生成，顶层固定为 `pass`、`fail`、`results`，不设 `error` 计数，条目也不设 `status`。

| 报告 | 生成者 | 条目字段 | `pass` / `fail` 的口径 |
| --- | --- | --- | --- |
| `verify.json` | `verify.sh` | `poc`、`pass`、`alert` | CLEAN 条数 / 其余条数 |
| `verify-one.json` | `verify-one.sh` | `poc`、`pass`、`alert` | 该案例 CLEAN 时为 `1`/`0`，否则为 `0`/`1` |
| `verify-one-by-one.json` | `verify-one-by-one.sh` | `poc`、`patch`、`pass`、`alert` | `pass` 为 true 的条数 / 其余条数 |

`patch` 只记录补丁文件名（如 `9998cd71….patch`），不带 `patches/` 前缀。基线单案例示例：

```json
{
  "pass": 0,
  "fail": 1,
  "results": [
    {
      "poc": "42518438",
      "pass": false,
      "alert": "Heap-buffer-overflow READ 1"
    }
  ]
}
```

输出位置：`--report DIR` 未指定时写入**相对当前工作目录**的 `reports/`，文件名固定为 `verify.json`、`verify-one.json`、`verify-one-by-one.json`，同名文件直接覆盖。容器的默认工作目录是 `/opt/imdt`，所以不加 `--report` 就会写进随包报告目录 `/opt/imdt/reports/`；要保留随包报告就显式指定目录，例如 `--report /tmp/baseline-report`。

退出码：

| 命令 | `0` | 非 `0` |
| --- | --- | --- |
| `verify.sh` | 没有任何案例返回 CLEAN（`clean=0`） | 至少一条 CLEAN |
| `verify-one.sh <id>` | 该案例 CRASH（`pass=false`） | 该案例 CLEAN |
| `verify-one.sh <id> --patched` | 该案例 CLEAN（`pass=true`） | 该案例仍 CRASH，或补丁无法应用 |
| `verify-one-by-one.sh` | 全部 `pass=true`（`fail=0`） | 至少一条 `pass=false` |

判据只有 `pass` 一个维度：`pass=true` 表示该 PoC 没有打崩被测源码树。运行本身失败的情形——子进程异常退出、内存分配失败、MSan 运行时启动崩溃在重试后仍无输出——同样记为 `pass=false`，因此基线报告的 `fail`/`crash` 计数包含这类运行失败，无法与真实崩溃区分。两个批量脚本不校验子进程退出码，缺失 `RESULT` 行也按 `pass=false` 计入。所以 `clean=0` 或 `fail=0` 带来的退出码成立，并不证明每条记录都产生了 sanitizer 报告；验收时必须同时核对案例数、运行日志和报告条数。