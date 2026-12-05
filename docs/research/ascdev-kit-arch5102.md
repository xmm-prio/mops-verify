# `asc-devkit` 现有工具链能力与 `arch5102` 硬件及 API 特性调研

> **关联工单**：[xmm-prio/mops-verify#3](https://github.com/xmm-prio/mops-verify/issues/3)  
> **调研日期**：2026-12-05  
> **一手证据基线**：
> - CANN 官方 `asc-devkit` 仓（主站 [gitcode.com/cann/asc-devkit](https://gitcode.com/cann/asc-devkit)，源码逐行核验自官方同步镜像 [github.com/hicann/asc-devkit](https://github.com/hicann/asc-devkit) `master` 分支 commit `82afd9f25351864e3f5c7a62942b042c6d379b5c`，对应 CANN PR `!7484`）
> - CANN 官方 `runtime` 仓（[gitcode.com/cann/runtime](https://gitcode.com/cann/runtime)）
> - CANN 官方 `asc-tools` 仓（[gitcode.com/cann/asc-tools](https://gitcode.com/cann/asc-tools)）
> - CANN 官方 `ops-nn` 仓（[gitcode.com/cann/ops-nn](https://gitcode.com/cann/ops-nn)）
> - 昇腾官方文档（[hiascend.com](https://www.hiascend.com/en-sg/document/detail/en/Glossary/productform/hardwaredesc_0001.html)）

---

## 一、核心结论摘要

1. **仓名与定位澄清**：口语常说的 `ascdev-kit` 在 CANN 开源生态中的正式仓库名为 **`cann/asc-devkit`**（简称 `AscDevKit`，[gitcode.com/cann/asc-devkit](https://gitcode.com/cann/asc-devkit)），它是 Ascend C 算子编程语言的核心类库与编译构建仓；工程脚手架 `msopgen` 与 CPU 孪生调试 API 校验属于其姊妹仓 **`cann/asc-tools`**（[gitcode.com/cann/asc-tools](https://gitcode.com/cann/asc-tools)）。
2. **复用与自建边界**：`asc-devkit` 已具备成熟的 **CANN 头文件体系**、**OpType 冲突检查（`optype_collector` / `ascendc_check_optype_duplicate.py`）**、**代码格式与合规 Lint（`clang-format` / `ruff` / `codespell` / `oat-check`）** 以及 **面向 AI Agent 的提示词级 Skill（`.agent/skills/`，含 `npu-arch-facts.json`、`asc-ar-dev`、`asc-code-dev-standards`、`ascendc-api-kernel-debug/scripts/scan_debug_apis.py`）**。但仓内**不存在**面向 AscendC 算子源码的**纯静态确定性语义校验内核**——Clang AST 解析 + Fact IR 抽取、**算子契约**（Op Contract）对齐校验、UB/L1/L0 静态容量边界校验、32B/256B/512B 对齐静态校验、硬件 Pipe 数据流同步/死锁分析、`TQue`/`TBuf`/BufId 生命周期静态分析，以及 `arch5102` 专属指令/dtype/`RoundMode` 静态门禁均为空白，必须由 `mops-verify` 的**系统规格**（System Spec）主导自建。
3. **`arch5102` 一手硬件画像**：源码明确证实 `arch5102` 对应 `NpuArch::DAV_5102`（`__NPU_ARCH__ == 5102`）、`asc-devkit` 目录 `impl/basic_api/dav_m510/`、SoC 型号 `MC62CM12A` / `MC62CM12AA`（`SocVersion::MC62`），但**昇腾公开产品清单未披露其商用产品名称与完整公开数据手册**，且 `asc-devkit` `9.1.0` 发布分支曾裁剪 `5102` 放开而 `master` 仍保留完整 `dav_m510` 实现。
4. **`arch5102` 最关键的静态校验差异点**：
   - **Cube+Vector 耦合架构**（`ASCEND_IS_AICORE == true`、`InitCoupledArchSpr()`、`Kernel_FUC_TYPE_SUPP_AICORE`），物理 UB 256 KB / 默认用户可用 **248 KB**（`253,952 B`），L1 为 **1024 KB**（`3510` 为 512 KB），`RESERVED_WORKSPACE` 仅 **1024 B**（`2201`/`3510` 为 16 MB）。
   - **Vector `TQue` 隐式同步改走硬件 BufId 池**（`UseBufIdSync() == true`，`MAX_MUTEXID = 27`）；核间 `CrossCoreSetFlag` / `CrossCoreWaitFlag` / `NotifyEvent` / `WaitEvent` 在 `dav_m510` 中为**空实现 `{}`**，`SetNextTaskStart` / `WaitPreTaskEnd` 显式报不支持。
   - **BF16 能力边界分明**：二元算术 `Add`/`Sub`/`Mul`/`Max`/`Min`/`FusedMulAdd` 和随路原子操作 `SetAtomicAdd`/`Max`/`Min` 原生支持 `bfloat16_t`，但 `Div`、所有常用一元指令（`Exp`/`Ln`/`Sqrt`/`Rsqrt`/`Abs`/`Relu`/`Reciprocal`/`Neg`）与全部 `Reduce` 指令均**不支持 `bfloat16_t`**；且 `Cast(bf16, float, RoundMode::CAST_NONE)` 在 `5102` 触发断言失败（必须显式指定 `CAST_RINT`/`CAST_ROUND` 等舍入模式）。

---

## 二、`asc-devkit` 现有工具链能力盘点与复用边界

### 2.1 仓库定位与顶层目录结构

`cann/asc-devkit` 是 CANN 推出的昇腾 AI 处理器专用算子开发语言 Ascend C 的核心开源仓，由类库（`Basic API`、`Adv API`、`Tensor API`）和语言扩展层（`SIMD C API`、`SIMT API`）构成，同时承载算子构建工具与仓内 Agent Skill 配置（来源：[cann/asc-devkit `README.md`](https://gitcode.com/cann/asc-devkit/blob/master/README.md)、[cann/community `CANN/sigs/ascendc`](https://gitcode.com/cann/community/tree/master/CANN/sigs/ascendc)）。

| 目录 / 文件 | 职责说明 | 来源路径 |
| --- | --- | --- |
| `include/` | 对外公开头文件：`basic_api/`（含 `reg_compute/`）、`adv_api/`、`c_api/`、`simt_api/`、`experimental/tensor_api/`、`utils/`（含 `base/sys_constants.h`、`tiling/platform/platform_ascendc.h`） | `asc-devkit/include/` |
| `impl/` | 内部实现头文件，按架构分目录：`basic_api/dav_c100`, `dav_m200`, `dav_c220`, `dav_m300`, `dav_m310`, `dav_3510`, **`dav_m510`**, `dav_5161`, `dav_5162`, `dav_l300`, `dav_l310`, `dav_l311`, `dav_9201`, `dav_9202`, `reg_compute/` 等 | `asc-devkit/impl/basic_api/` |
| `tools/` | 编译期与运行期构建工具：`tools/build/`（`asc_opc`、`asc_op_compile_base`、`asc_compile_exporter`、`asc_pack_kernel`、`asc_rt`、`elf_tool`、`opbuild`）、`tools/aclrtc/`（运行时编译特化） | `asc-devkit/tools/` |
| `cmake/` | Ascend C / AICPU 编译模块（`cmake/asc/`）及框架构建脚本（`cmake/asc/fwk_modules/util/`，含 `ascendc_check_optype_duplicate.py`、`ascendc_build_kernel_spec.py`、`ascendc_compile_kernel.py`、`ascendc_gen_options.py`） | `asc-devkit/cmake/asc/` |
| `.agent/` | 仓内 AI Agent Skill 唯一事实源（`.claude/`、`.codex/`、`.opencode/` 为兼容软链入口），含 7 类 Skill 与配套 Shell 回归测试 | `asc-devkit/.agent/README.md` |
| `scripts/` | 打包脚本、目录结构快照校验（`devkit_dir_check.sh`）、Markdown 链接检查（`markdown_link_check.sh`）、`clangd` 初始化（`setup_clangd.py`）及预冒烟测试调度框架（`scripts/presmoke/`） | `asc-devkit/scripts/` |
| `.pre-commit-config.yaml` | 统一代码风格、拼写、开源合规（OAT）与文档链接检查配置 | `asc-devkit/.pre-commit-config.yaml` |
| `docs/`、`examples/`、`tests/` | 中英文 API 文档与编程指南、样例工程、API 单元测试（GTest + mockcpp） | `asc-devkit/docs/` |

> **关联仓边界说明**：自定义算子工程脚手架 **`msopgen`** 与 CPU 孪生调试校验器 **`cpudebug/src/api_check`**（含各芯片参数头如 `mc62cm12aa_ini.h`）位于姊妹仓 **`cann/asc-tools`**（[gitcode.com/cann/asc-tools](https://gitcode.com/cann/asc-tools)），而非 `asc-devkit` 仓内。

### 2.2 现有算子开发工具、检查器、Lint 与 Agent Skills 盘点

#### 1. 构建、打包与命名检查工具

| 工具 / 脚本 | 位置与归属 | 核心能力 | 是否纯静态 |
| --- | --- | --- | --- |
| `optype_collector` | 随 CANN 包发布，文档位于 `asc-devkit/docs/zh/guide/编程指南/附录/optype_collector工具.md`（PR #2617） | 扫描 CANN 内置算子包与 `ASCEND_CUSTOM_OPP_PATH` 自定义算子包的 OpType，支持 `--detect-conflicts` 检测重名冲突（exit 0 无冲突 / 1 冲突） | 是（元数据扫描） |
| `ascendc_check_optype_duplicate.py` | `asc-devkit/cmake/asc/fwk_modules/util/ascendc_check_optype_duplicate.py` | 解析自定义算子 `.ini` 文件并与内置 `ai_core/tbe/config/<soc>/*.json` 比对，拦截 OpType 重名 | 是（配置比对） |
| `asc_opc` / `asc_op_compile_base` / `opbuild` | `asc-devkit/tools/build/`（及 `asc-tools/utils/opbuild/`） | 算子编译后端、SuperKernel 选项解析与源码宏扫描（如扫描 `SetNextTaskStart`/`WaitPreTaskEnd` 调用次数注入宏，PR #2535）、ELF 元数据与 `.ascend.meta` TLV 打包；`opbuild` 额外对 OpType 非 PascalCase 输出告警（`op_build.cpp`） | 编译期/半动态（`opbuild` 需 `dlopen` Host `.so`） |
| `msopgen` | `cann/asc-tools`（文档见 `asc-devkit/docs/zh/guide/编程指南/附录/简易自定义算子工程.md`） | 根据算子原型 JSON 生成 Host/Kernel/CMake 工程脚手架（支持 `-f aclnn` 等） | 是（代码生成） |
| `setup_clangd.py` | `asc-devkit/scripts/setup_clangd.py` | 生成 `.clangd` 配置，辅助编辑器/Clang 前端解析 Ascend C 头文件与宏 | 是（环境辅助） |

#### 2. 仓内 Lint 与质量门禁（`.pre-commit-config.yaml` & `scripts/`）

根据 `asc-devkit/.pre-commit-config.yaml`（[源码](https://github.com/hicann/asc-devkit/blob/82afd9f25351864e3f5c7a62942b042c6d379b5c/.pre-commit-config.yaml)）：

- **基础文本检查**：`trailing-whitespace`、`end-of-file-fixer`、`check-yaml`、`check-json`、`check-added-large-files`、`check-merge-conflict`、`detect-private-key`。
- **C/C++/AscendC 格式检查**：`clang-format` v18.1.8，覆盖 `\.(c|h|cpp|hpp|cc|hh|cxx|hxx|asc)$`。
- **Python 检查**：`ruff-check` + `ruff-format`（v0.14.14）。
- **拼写、合规与文档链接**：`codespell`、`oat-check`（Open Source Audit Tool 开源合规）、`markdown-link-check`（`lychee`）。
- **目录与冒烟测试**：`scripts/devkit_dir_check.sh`（检查安装目录一级结构变更）、`scripts/presmoke/`（基于动态编译/运行的用例编排）。

#### 3. 仓内 AI Agent Skills（`.agent/skills/`）

根据 `asc-devkit/.agent/README.md` 与各 `SKILL.md` 源码：

| Skill | 入口路径 | 核心能力与局限 |
| --- | --- | --- |
| `asc-npu-arch` | `.agent/skills/asc-npu-arch/SKILL.md`、`references/npu-arch-facts.json`、`references/npu-arch-guide.md` | 维护芯片调用名、`__NPU_ARCH__`、`SocVersion`、内置 dtype 大小与 32B 对齐元素数的结构化 JSON 事实源（**注意**：当前 `npu-arch-facts.json` v2 仅收录 1001/2002/2201/3002/3510，**尚未收录 `5102`**）。 |
| `asc-ar-dev` | `.agent/skills/asc-ar-dev/SKILL.md` | 提示词级规范：定义 Host/`__global__`/`__aicore__` 调用层级规则、新 API 文档核查门禁与评审清单；**无确定性静态分析脚本**。 |
| `asc-code-dev-standards` | `.agent/skills/asc-code-dev-standards/SKILL.md` | 提示词级 C/C++/AscendC/Shell 编码规范（如 ASC-01 魔鬼数字、ASC-26 单函数 ≤ 50 行、ASC-27 嵌套 ≤ 3 层、ASC-28 不以测试代码为产品依据）；**无内建确定性检查器**。 |
| `asc-api-ut-gen` | `.agent/skills/asc-api-ut-gen/SKILL.md`、`scripts/ut_generator.py` | 为 `tests/api/` 生成 GTest + mockcpp 单元测试（面向 API 库而非业务算子仓）。 |
| `ascendc-api-kernel-debug` | `.agent/skills/ascendc-api-kernel-debug/SKILL.md`、`scripts/scan_debug_apis.py` | 调试 API 选型指南 + 文本级正则扫描脚本 `scan_debug_apis.py`（支持 `--json`、`--fail-on-excluded`，扫描 `printf`/`assert`/`__trap`/`asc_dump`/`clock`/`asc_time_stamp` 残留）。 |
| `asc-search` | `.agent/skills/asc-search/SKILL.md` | 为 C API 文档与头文件建立检索索引，供 Agent 查文档用。 |
| `asc-doc-checker` | `.agent/skills/asc-doc-checker/SKILL.md` | Markdown 术语与芯片标签写作规范检查。 |

### 2.3 `mops-verify` 复用 vs 自建决策矩阵

结合本项目的**系统规格**定位（面向 AI Agent 在 `ops-nn` 类算子仓新增/重构算子的 100% 确定性纯静态 CLI 验证工具），明确职责划分如下：

| 能力领域 | `asc-devkit` 现状 | `mops-verify` 策略 | 具体落地方式 |
| --- | --- | --- | --- |
| CANN / AscendC 头文件与编译宏 | 完备（`include/` + `impl/`） | **直接复用** | 作为 Clang 前端解析时的系统 include 路径，并注入 `-D__NPU_ARCH__=5102` 等目标宏，避免手写 Stub。 |
| 芯片基础 dtype 表与结构化事实源范式 | `npu-arch-facts.json`（缺 5102） | **借鉴 Schema 并扩展自建** | 复用“结构化 JSON/YAML 作为唯一芯片事实源、脚本不解析 Markdown”的范式，在 `mops-verify` 内建立包含 `arch5102` 的完整硬件 Profile。 |
| OpType 重名与命名检查 | `optype_collector` / `ascendc_check_optype_duplicate.py` | **外部集成或轻量复用** | 若运行环境存在 `optype_collector` 可在 Stage 1/2 集成调用，或复用其扫描内置/自定义算子包 JSON 与 PascalCase 校验逻辑。 |
| 代码格式与调试接口残留扫描 | `.clang-format`、`ruff`、`scan_debug_apis.py` | **直接复用 / 吸收为规则** | 格式交由 `clang-format`；将 `scan_debug_apis.py` 的调试残留拦截（禁止提交残留 `printf`/`asc_dump`/`DumpTensor`）沉淀为声明式规则。 |
| 调用层级规则（Host / `__global__` / `__aicore__`） | 仅存在于 `asc-ar-dev` 提示词文档 | **由 `mops-verify` 确定性自建** | 基于 Clang AST 调用图与属性修饰符实现 100% 确定性检查，替代 LLM 自查。 |
| **算子契约**校验与代码-需求对齐 | **完全空白** | **核心自建** | 自建算子契约 Schema 校验器，静态核对 Host 原型注册（输入/输出/属性/dtype/format）、TilingKey 路由与 Kernel 入口的一致性。 |
| Clang AST 解析内核与统一 Fact IR | **完全空白** | **核心自建** | 构建稳定的 C++/libclang 或 Clang LibTooling 解析层，产出统一 Fact IR，支撑约 80% 规则以 YAML/Python 插件编写。 |
| 静态内存容量与对齐验证（UB/L1/L0、32B/256B/512B） | 仅在运行期/CPU Debug 宏 `ASCENDC_ASSERT` 中校验 | **核心自建** | 静态解析 `TPipe::InitBuffer`、`TQue`/`TBuf`、`DataCopy`/`DataCopyPad`、`Compare`/`Reduce`/`Mmad`，在无运行态下拦截超 UB、错对齐与越界。 |
| 硬件 Pipe 同步、死锁与资源生命周期分析 | **完全空白**（仅动态 `msSanitizer` 事后检测） | **核心自建** | 基于 CFG/数据流分析 `SetFlag`/`WaitFlag` 配对、`EventID` 泄漏、`PipeBarrier` 缺失、`TQue` Alloc/EnQue/DeQue/Free 状态机与 `arch5102` 空实现跨核同步误用。 |
| `arch5102` API / dtype / `RoundMode` / 原子操作静态兼容校验 | 分散在 `impl/basic_api/dav_m510/*.h` 的 `static_assert` 与运行期 `ASCENDC_ASSERT` 中 | **核心自建（从一手源码抽取规则）** | 将 `dav_m510` 源码中**运行期才会炸的 `ASCENDC_ASSERT(false)`**（如 `Cast` 非法 `RoundMode`、`GetReduceMaxMinCount`、`CrossCoreSetFlag` 空实现）前置到纯静态规则引擎拦截。 |

---

## 三、`arch5102` 硬件规格与 AscendC API 特性（一手源码核实）

### 3.1 芯片代号、系列映射与公开披露状态

| 维度 | 一手源码核实结果 | 一手来源 |
| --- | --- | --- |
| 架构枚举与编译宏 | `NpuArch::DAV_5102 = 5102`；Device 侧编译宏 `__NPU_ARCH__ == 5102`；`GetArchVersion()` 返回 `5102U` | `cann/runtime/pkg_inc/platform/soc_spec.h`；`asc-devkit/impl/basic_api/dav_m510/kernel_operator_sys_var_impl.h:61` |
| 实现代码目录 | `asc-devkit/impl/basic_api/dav_m510/`（共 35 个内部实现头文件） | `asc-devkit/impl/basic_api/dav_m510/` |
| SoC 型号与短名 | 短名 `MC62CM12A`，`SocVersion::MC62`，典型 `soc_version` 为 `MC62CM12AA`（同族注册设备共 14 个：`MC62CM12AA/AC/AD/AE/AF`、`MC62CM13AA/AB`、`MC62DM22AA/AC/AD/AE/AF`、`MC62DM23AA/AB`） | `cann/ops-nn/pull/1680`（`conv_base.h`）；`cann/runtime/src/runtime/config/mc62cm12a/dev_info_reg.cc`；`asc-devkit/include/utils/tiling/platform/platform_ascendc.h:76` |
| 商用产品系列 / 型号名称 | **公开资料未披露**。证据：昇腾官方文档《Ascend Product Forms》（`hardwaredesc_0001.html`）仅公开列出 `NPU_ARCH` `1001`（Atlas 训练）、`2002`（Atlas 推理/310P）、`2201`（Atlas A2/A3）、`3002`（Atlas 200I/500 A2/310B）、`3510`（Ascend 950PR/950DT），未收录 `5102` 或 `MC62CM12A`；`asc-devkit/.agent/skills/asc-npu-arch/references/npu-arch-facts.json` 也未收录 `5102`。 | [hiascend.com `hardwaredesc_0001.html`](https://www.hiascend.com/en-sg/document/detail/en/Glossary/productform/hardwaredesc_0001.html)；`asc-devkit/.agent/skills/asc-npu-arch/references/npu-arch-facts.json` |
| 分支演进差异（重要风险） | `asc-devkit` `master` 分支完整保留 `impl/basic_api/dav_m510/` 与 `__NPU_ARCH__ == 5102` 支持；但在 `9.1.0` 发布分支中，PR #3363（`delete dav_m510 and __NPU_ARCH__ == 5102`）与 PR #3773（移除 `DropOut`/`Pad`/`UnPad`/`AscendAntiQuant` 及 19 个 `reg_compute` 头文件的 `5102` 放开）已裁剪 `5102` 分支。因此 `mops-verify` 解析 `arch5102` 算子时必须校验本地 CANN Toolkit 头文件是否包含 `dav_m510` 实现。 | [cann/asc-devkit PR #3363](https://gitcode.com/cann/asc-devkit/pull/3363/discuss)；[cann/asc-devkit PR #3773](https://gitcode.com/cann/asc-devkit/pull/3773) |

### 3.2 片上存储容量与字节对齐约束

#### 1. 片上存储容量（与 `2201` / `3510` 横向对照）

全部数值核验自 `asc-devkit/include/utils/base/sys_constants.h`、`asc-devkit/impl/basic_api/utils/kernel_utils_constants.h`（L60–70, L145–156, L395）及 `cann/asc-tools/cpudebug/src/api_check/inc/mc62cm12aa_ini.h`：

| 存储项 | `arch5102` (`DAV_5102`) | `arch3510` (Ascend 950) | `arch2201` (Atlas A2/A3) | 一手源码依据与备注 |
| --- | --- | --- | --- | --- |
| **物理 UB 容量** | **256 KB**（64 banks × 4 KB） | 256 KB | 192 KB | `mc62cm12aa_ini.h`: `UB_BANK_SIZE=4096, UB_BANK_NUM=64` |
| **默认用户可用 UB** (`TOTAL_UB_SIZE` / `ASC_UB_SIZE`) | **248 KB**（`253,952 B`） | 248 KB（`253,952 B`） | 192 KB - 256 B | `sys_constants.h:106`；`kernel_utils_constants.h:147`；`mc62cm12aa_ini.h:UB_SIZE=253952`。系统默认保留 8 KB = `2048 B`（reserved ubuf，关闭宏 `__ASC_DISABLE_RESERVED_UBUF__`）+ `6144 B`（VF stack，关闭宏 `__ASC_DISABLE_VF_STACK_RESERVED__`）。 |
| **L1 Buffer** (`TOTAL_L1_SIZE` / `ASC_L1_SIZE`) | **1024 KB**（1 MB） | 512 KB | 512 KB - 256 B | `sys_constants.h:107`；`kernel_utils_constants.h:149`；`mc62cm12aa_ini.h:L1_SIZE=1048576` |
| **L0A / L0B Buffer** | **64 KB / 64 KB** | 64 KB / 64 KB | 64 KB / 64 KB | `sys_constants.h:108-109`；`mc62cm12aa_ini.h:L0A_SIZE=65536, L0B_SIZE=65536` |
| **L0C Buffer** (`TOTAL_L0C_SIZE` / `ASC_L0C_SIZE`) | **256 KB** | 256 KB | 128 KB | `sys_constants.h:110`；`kernel_utils_constants.h:152`；`mc62cm12aa_ini.h:L0C_SIZE=262144` |
| **Bias Table (BT)** | **4 KB**（`asc-devkit`） / **1 KB**（`asc-tools`） | 4 KB | 1 KB | **源码存在差异**：`asc-devkit/include/utils/base/sys_constants.h:111` 定义 `ASC_BT_SIZE = 4 * 1024`，而 `cann/asc-tools/.../mc62cm12aa_ini.h` 定义 `BT_SIZE = 1024`；静态检查建议以当前 CANN Toolkit 头文件 `ASC_BT_SIZE` 或 `PlatformAscendC::GetCoreMemSize(BT)` 为准，并对 `> 1 KB` 给出兼容性提示。 |
| **Fixpipe Buffer (FB0~FB3)** | `2048 / 1024 / 1024 / 2048 B` | — | — | `mc62cm12aa_ini.h`: `FB0~FB3` 枚举常量 |
| **系统保留 Workspace** (`RESERVED_WORKSPACE`) | **1024 B**（1 KB） | 16 MB | 16 MB | `kernel_utils_constants.h:395-396`（`5102`/`5162` 均为 `1024`，远小于 `2201`/`3510` 的 `16 * 1024 * 1024`） |

#### 2. 对齐与向量/矩阵粒度要求

| 对齐粒度 | 源码常量 | 适用指令与硬件约束 | 一手源码依据 |
| --- | --- | --- | --- |
| **32 B** | `ONE_BLK_SIZE = 32`、`BYTE_32_ALIGN = 32`、`DEFAULT_C0_SIZE = 32`、`UB_BLOCK_SIZE = 32` | 1. UB/L1 数据块最小粒度；`TPipe::InitBuffer` 自动向上按 32B 对齐。<br>2. 普通 `DataCopy` 的 `count * sizeof(T)`、`blockLen`、`srcStride`/`dstStride`、UB/L1 起始地址均须 32B 对齐。<br>3. `DataCopyPad` 的 GM 侧长度与 stride 单位为 1B，但 `PaddingMode::Normal` 下 UB/L1 侧 `dstStride`（GM→UB/L1）与 `srcStride`（UB→GM）仍按 32B 对齐向上取整。<br>4. `IBSet`/`IBWait` 的 `ubWorkspace` 至少 32B，`gmWorkspace` 按每核每事件 32B 步进。 | `dav_m510/kernel_operator_data_copy_impl.h:35,64-138`；`kernel_operator_data_copy_intf_impl.h:963-1127`；`kernel_tpipe_impl.h:289,375`；`mc62cm12aa_ini.h` |
| **64 B** | `CACHE_LINE_SIZE = 64`、`SINGLE_MSG_SIZE = 64` | 1. L1 Cache Line 与核间消息单条粒度。<br>2. `DataCopy` L1 (`C1`) → BiasTable (`C2`) 目的地址须 **64B 对齐**（源 L1 须 32B 对齐）。<br>3. Fixpipe `reluPre` 地址按 64B 对齐（`addr >> 6`），L1→FBUF burst 长度单位为 64B。 | `kernel_utils_constants.h:150-151`；`kernel_operator_data_copy_intf_impl.h:482,555`；`dav_m510/kernel_operator_fixpipe_impl.h:45,180` |
| **128 B** | `deqTensorAddrAlignValue = 128` | `DataCopy` L1 → Fixpipe Buffer (`C2PIPE2GM`) 目的地址及 Fixpipe `quantPre` 地址须 **128B 对齐**（`addr >> 7`）。 | `kernel_operator_data_copy_intf_impl.h:494`；`dav_m510/kernel_operator_fixpipe_impl.h:46,171` |
| **256 B** | `ONE_REPEAT_BYTE_SIZE = 256`、`VECTOR_REG_WIDTH = 256`、`BLK_NUM_PER_REP = 8` | 1. Vector 单元单次 Repeat 处理 256B（8 个 32B DataBlock：`fp32` 64 元素、`fp16`/`bf16` 128 元素、`int8` 256 元素、`int64` 32 元素），单指令 `MAX_REPEAT_TIMES = 255`。<br>2. `Compare` 指令在 `5102` 上显式断言 `(count * sizeof(T)) % 256 == 0`。 | `kernel_utils_constants.h:50,153,357`；`kernel_operator_vec_cmpsel_intf_impl.h`；`mc62cm12aa_ini.h` |
| **512 B** | `BYTE_PER_FRACTAL = 512`、`VECTOR_REG_WIDTH_2XVL = 512`、`VALUE_512 = 512` | 1. Cube 矩阵分形块大小（16×16×2B = 512B，对应 `CUBE_M/N/K_SIZE = 16`），L0A/L0B/L0C 分形排布与 `Nz2NdParamsFull` 等矩阵通路对齐约束。<br>2. 2× 向量寄存器宽度 `VECTOR_REG_WIDTH_2XVL = 512B`。 | `kernel_utils_constants.h:77,154,320`；`kernel_operator_data_copy_intf_impl.h:1145`；`mc62cm12aa_ini.h` |

### 3.3 核数与 Cube/Vector 架构形态（耦合 vs 分离）

通过对 `asc-devkit` 与 `cann/runtime` 两层一手源码交叉验证，必须严格区分 **AscendC 编程模型层** 与 **Runtime 设备属性层**：

1. **Cube/Vector 架构形态为「耦合架构（Coupled AiCore）」**：
   - `asc-devkit/impl/basic_api/kernel_macros.h` 明确将 `5102` 归类为统一 AI Core：
     ```cpp
     #if defined(__NPU_ARCH__) && (__NPU_ARCH__ == 1001 || __NPU_ARCH__ == 2002 || __NPU_ARCH__ == 5102 || __NPU_ARCH__ == 3102)
     #define ASCEND_IS_AICORE constexpr(true)
     ```
   - `asc-devkit` PR #2308（`5102 init soc state like 3510`）在 `kernel_utils_base.h` 中将 `5102` 放入 **`InitCoupledArchSpr()`**（一次性初始化 Cube `set_padding` 与 Vector `set_vector_mask`/DMA loop size/atomic cfg），而 `3510` 放入 **`InitSplitArchSpr()`**（通过 `if ASCEND_IS_AIC ... else ...` 拆分）。
   - `cann/runtime/src/runtime/config/mc62cm12a/dev_info_reg.cc` 中注册的核函数类型为 **`.kernelFuncType = KernelFuncType::Kernel_FUC_TYPE_SUPP_AICORE`**。
   - `asc-devkit/impl/basic_api/kernel_event.h`（L240–245、L1105、L1237）与 `kernel_tpipe_impl.h`（L667–690、L706–721）：`5102` 的 `EventToIndex` 不按 `SPLIT_CORE_CUBE`/`SPLIT_CORE_VEC` 拆分；`HardEvent` 原生支持核内 `FIX_V`/`V_FIX` 与 `M_V`/`V_M` 同步；`TShareBuf` 支持共享 `UB`；`TPipe::InitSpmBuffer(L1)` 启用；`Fixpipe` 支持 `L0C -> UB`（`FixpipeL0cToUB`）与 `L0C -> L1`、`L0C -> GM`。
2. **核数配置与公开披露边界**：
   - 在 `cann/runtime/src/runtime/config/mc62cm12a/dev_info_reg.cc` 中，`CHIP_MC62CM12A_PROPERTIES` 注册了 `.engineType = "STARS"`（`isStarsV2 = true`）、`.aicNum = RT_AICORE_NUM_25`（25）、`.aivNum = RT_AIVECTOR_NUM_50`（50）、`.aicNumForCoreStack = RT_AICORE_NUM_25`。
   - **公开资料未披露说明**：除 `runtime` 默认注册表中的上述逻辑上限常量外，`MC62CM12AA` 及同族 14 个子型号的具体物理核数、SKU 裁剪档位及实测频率/算力指标在**公开文档中未披露**。因此 `mops-verify` 应强制要求算子 Host 侧通过 `PlatformAscendC::GetCoreNumAic()` / `GetCoreNumAiv()` / `GetCoreNum()` 动态读取核数，禁止硬编码 `25`/`50` 或其他固定核数。

### 3.4 硬件 Pipe 列表与同步原语

#### 1. 硬件流水线列表

来源：`asc-devkit/impl/basic_api/kernel_event.h:252-254`（`__NPU_ARCH__ != 1001 && __NPU_ARCH__ != 2002`）。`arch5102` 共支持 **7 条硬件流水**（外加全流水通配 `PIPE_ALL`）：

| 流水线 | 职责说明（结合 `dav_m510` 源码） |
| --- | --- |
| `PIPE_S` | Scalar 标量单元：控制流、地址计算、`SetAtomic*` 状态配置、硬件同步控制；硬件自动保序，**不支持 `PipeBarrier<PIPE_S>()`** |
| `PIPE_V` | Vector 矢量计算单元及 `UB -> UB`（`copy_ubuf_to_ubuf`）搬运 |
| `PIPE_M` | Cube 矩阵计算单元（`Mmad`） |
| `PIPE_MTE1` | `L1 -> L0A/L0B`（`LoadData`）、`L1 -> UB`（`copy_cbuf_to_ubuf`）、`L1 -> BT`（`copy_cbuf_to_bt`）、`L1 -> FBUF` |
| `PIPE_MTE2` | `GM -> UB`（`copy_gm_to_ubuf_align_v2`）、`GM -> L1`（`copy_gm_to_cbuf_align_v2`） |
| `PIPE_MTE3` | `UB -> GM`（`copy_ubuf_to_gm_align_v2`）、`UB -> L1`（`copy_ubuf_to_cbuf`） |
| `PIPE_FIX` | Fixpipe 后处理搬运通道：`L0C -> GM` / `L0C -> UB` / `L0C -> L1`（支持随路量化、ReLU、NZ2ND/NZ2DN 转换） |

#### 2. 核内同步、隐式同步与核间同步特性

| 同步机制 | `arch5102` 行为与约束 | 一手源码依据 |
| --- | --- | --- |
| **单流水同步 `PipeBarrier<pipe>()`** | 直接发射 `pipe_barrier(pipe)`。不支持 `PIPE_S`；同一流水地址重叠（如两次 `DataCopy` 写同一 UB/GM 区域）必须插入 `PipeBarrier<PIPE_MTE2/MTE3>()`。注意：`5102` **未**像 `3003/5161/5162` 那样在 `PipeBarrierInternal` 中跳过 `PIPE_V`，仍会发射 `pipe_barrier(PIPE_V)`。 | `kernel_event.h:280-303`；`PipeBarrier_ISASI.md` |
| **跨流水同步 `SetFlag`/`WaitFlag`** | 支持 **8 个硬件 Event ID**（`QUE_MAX_EVENT = 8`，`EVENT_ID0..7`）。除标准组合外，`5102` 显式支持与 `PIPE_FIX` 相关的全部事件：`M_FIX`/`FIX_M`、`MTE1_FIX`/`FIX_MTE1`、`MTE2_FIX`/`FIX_MTE2`、`FIX_MTE3`、`FIX_S` 以及耦合架构专属的 **`FIX_V`/`V_FIX`**。 | `kernel_macros.h:57-61`；`kernel_event.h:1074-1113,1206-1244` |
| **数据同步屏障 `DataSyncBarrier`** | 支持（`__NPU_ARCH__ == 5102` 在宏白名单内）。 | `kernel_operator_block_sync_intf_impl.h:126-135` |
| **硬件互斥锁 `Mutex::Lock/Unlock`** | 支持，通过 `AllocMutexID()` / `ReleaseMutexID()` 管理硬件 BufId，合法 `MutexID` 范围 **`[0, 27]`**（`MAX_MUTEXID = 27`）。 | `include/basic_api/kernel_common.h:132-186`；`kernel_event.h:777` |
| **`TQue` / `TQueBind` 隐式同步** | **关键差异**：`UseBufIdSync()` 在 `5102` 对所有 Vector 队列（及开启 `enableStaticEvtId` 的队列）返回 **`true`**，EnQue/DeQue 底层改为调用 `GetBuffImpl`/`ReleaseBuffImpl`（硬件 BufId 同步池），而非传统 `SetFlag`/`WaitFlag` EventID；且 `TQueBind` 通过 `GetPipeByPos(srcUserPos, dstUserPos)` 推导用户侧流水（`GM<->VECIN` 用 `PIPE_MTE2`/`PIPE_V`，`UB<->UB` 用 `PIPE_V`，PR #2670）。 | `kernel_event.h:584-600,817-830`；[PR #2670](https://gitcode.com/cann/asc-devkit/pull/2670/diffs) |
| **硬件全核同步 `SyncAll()`** | 无参 `SyncAll()` 内部执行 `PipeBarrier<PIPE_ALL>()` + `ffts_cross_core_sync(PIPE_MTE3, GetffstMsg(0x0, SYNC_AIV_ONLY_ALL))` + `wait_flag_dev(PIPE_S, SYNC_AIV_ONLY_ALL)`（占用 `flagId = 14`）。 | `dav_m510/kernel_operator_sync_impl.h:88-127` |
| **软件核间同步 `SyncAll(gm, ub, usedCores)` / `IBSet` / `IBWait`** | 支持。通过 GM 共享 workspace 轮询实现；`IBSet`/`IBWait` 要求 `ubWorkspace >= 32B`、`gmWorkspace >= blockNum * 32B * (eventID_max + 1)`，且在 `5102` 上**不**跳过 `ASCEND_IS_AIC` 分支。确定性顺序同步支持 `InitDetermineComputeWorkspace`/`WaitPreBlock`/`NotifyNextBlock`。 | `dav_m510/kernel_operator_sync_impl.h:48-85`；`kernel_operator_block_sync_intf_impl.h:150-245` |
| **`CrossCoreSetFlag` / `CrossCoreWaitFlag` / `NotifyEvent` / `WaitEvent`** | **高危静默失效陷阱**：在 `dav_m510/kernel_operator_sync_impl.h:129-135` 中，`NotifyEventImpl` 和 `WaitEventImpl` **均为空函数体 `{}`**！上层 `CrossCoreSetFlag`/`CrossCoreWaitFlag` 直接转发到这两个空实现，编译通过但运行期**零同步效果**。 | `dav_m510/kernel_operator_sync_impl.h:129-135`；`kernel_operator_block_sync_intf_impl.h:277-304` |
| **任务间同步 `SetNextTaskStart` / `WaitPreTaskEnd`** | 显式不支持（调用 `ASCENDC_REPORT_NOT_SUPPORT`）。 | `dav_m510/kernel_operator_sync_impl.h:106-116` |

### 3.5 `TQue`/`TBuf`、原子操作、`fp16`/`bf16` 与 `Cast` `RoundMode` 及常见指令约束

#### 1. `TQue` / `TBuf` / `TPipe` 资源管理限制

- **Buffer 数量上限**：单 `TPipe` 通过 `InitBuffer` 创建的总 buffer 槽位数 **`<= QBUF_MAX_LEN (64)`**，队列池上限 `QBUFPOOL_MAX_LEN = 16`，最大消息数 `MAX_MSG_COUNT = 64`（`kernel_macros.h:18-29`；`kernel_tpipe_impl.h:242,268`）。
- **Buffer 长度自动对齐**：`InitBuffer` 将申请长度向上按 `ONE_BLK_SIZE (32B)` 对齐；静态容量核算必须按对齐后的实际字节累加，且总额不得超过 `TOTAL_UB_SIZE (248 KB)`（或对应 `L1/L0A/L0B/L0C` 容量）。
- **GlobalManageQue（静态全容量队列）**：`5102` 与 `3510` 共用 `GlobalManageQueConfig`（`kernel_tpipe_base.h:35-72`）：最小块 `MIN_BUFFER_BLOCK_SIZE = 32 KB`，L1 最多 16 块（bufId 0..15）、L0C 最多 8 块（bufId 20..27）、L0A 最多 2 块（bufId 28..29）、L0B 最多 2 块（bufId 30..31）。
- **共享内存与 SPM**：`5102` 支持 `InitShareBufStart`/`InitShareBufEnd` 复用 `L1`/`L0C`/`UB`，且支持 `TPipe::InitSpmBuffer(bufferSize)` 使用 L1 作为 SPM（`kernel_tpipe_impl.h:667-722`）。

#### 2. 原子操作支持边界

| API 类别 | 函数名 | `arch5102` 支持的数据类型（`static_assert` 核实） | 关键同步约束 | 一手源码依据 |
| --- | --- | --- | --- | --- |
| **随路 DMA 原子操作**（配置 `PIPE_S`，作用于后续 `MTE3`/`FIX` 写 GM） | `SetAtomicAdd` / `SetAtomicMax` / `SetAtomicMin` / `SetAtomicType` / `SetAtomicNone` | **`float`, `half`, `bfloat16_t`, `int8_t`, `int16_t`, `int32_t`**（6 种全支持） | 1. 须配对使用 `SetAtomicNone()` 恢复，防止污染后续写 GM。<br>2. 确定性计算要求：开启原子前的普通 GM 写与 `SetAtomic*` 之间、连续浮点原子累加之间须插入 `PipeBarrier<PIPE_MTE3>()`（单核）或软件核间同步（多核）。 | `dav_m510/kernel_operator_set_atomic_impl.h:25-190`；`docs/zh/api/SIMD-API/basic_api/atomic_operations/key_features.md` |
| **GM 直接标量原子操作** | `AtomicAdd` / `AtomicMax` / `AtomicMin` | **`uint32_t`, `int32_t`, `uint64_t`, `int64_t`, `float`**（不支持 `half`/`bfloat16_t`） | 直接操作 `__gm__ T*` 地址 | `dav_m510/kernel_operator_atomic_impl.h:22-46` |
| **GM 原子比较交换** | `AtomicCas` / `AtomicExch` | **`uint32_t`, `uint64_t`** | 直接操作 `__gm__ T*` 地址 | `dav_m510/kernel_operator_atomic_impl.h:49-65` |

#### 3. `fp16`（`half`）与 `bf16`（`bfloat16_t`）Vector 指令支持矩阵

基于 `dav_m510/kernel_operator_vec_binary_impl.h`、`kernel_operator_vec_unary_impl.h`、`kernel_operator_vec_reduce_impl.h` 逐项核实：

| 指令类别 | 具体 API | `half` (FP16) | `bfloat16_t` (BF16) | 其他支持类型 / 限制 |
| --- | --- | :---: | :---: | --- |
| **基础二元算术** | `Add`, `Sub`, `Mul`, `Max`, `Min` | ✅ | ✅ | `float`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t` |
| **二元融合乘加** | `FusedMulAdd` | ✅ | ✅ | `float` |
| **除法与带 ReLU/累加二元** | `Div` | ✅ | ❌ | `float`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t` |
| | `AddRelu`, `SubRelu` | ✅ | ❌ | `float`, `int16_t` |
| | `FusedMulAddRelu`, `MulAddDst` | ✅ | ❌ | `float`（`MulAddDst` 支持 `(half,half)->float`） |
| | `And`, `Or` | ❌ | ❌ | 仅 `int16_t`, `uint16_t`, `int32_t`, `uint32_t` |
| **常用一元计算** | `Exp`, `Ln`, `Sqrt`, `Rsqrt` | ✅ | ❌ | `float`（`Rsqrt` `FAST_INVERSE` 模式仅支持 `float`） |
| | `Abs`, `Reciprocal`, `Relu`, `Neg`, `Not` | ✅ | ❌ | `float` 及部分整数/复数（连续版支持更宽整数集，但**均不含 `bfloat16_t`**） |
| **规约（Reduce）** | `PairReduceSum`, `BlockReduceSum/Max/Min` | ✅ | ❌ | `float` |
| | `RepeatReduceSum`, `WholeReduceSum` | ✅ | ❌ | `src`: `int16/uint16/int32/uint32/half/float`；`dst`: `int32/uint32/half/float`（`5102` 允许 `ReduceRepeat<SUM>` 的 `dst` 与 `src` 异构，但 `MAX`/`MIN` 必须同型） |
| | `WholeReduceMax/Min` | ✅ | ❌ | `int16/uint16/int32/uint32/half/float` |
| | `ReduceSum`（连续 `count` 版） | ✅ | ❌ | `float`, `uint64_t`, `int64_t`（mask/repeat 版仅 `half`/`float`） |
| | `ReduceMax/Min`（连续 `count` 版） | ✅ | ❌ | `int16/uint16/int32/uint32/half/float/uint64/int64` |
| **已禁用辅助规约查询** | `GetReduceMaxMinCount`, `GetAccVal` | ❌ | ❌ | **运行期 `ASCENDC_ASSERT(false)` 直接报错不支持**（`kernel_operator_vec_reduce_impl.h:1174-1188`） |

> **关键静态检查规则**：在 `arch5102` 上编写 BF16 算子时，若调用 `Div`、任何常见一元非线性函数（`Exp`/`Ln`/`Sqrt`/`Rsqrt`/`Relu` 等）或任何 `Reduce*` 指令，必须先通过 `Cast<float, bfloat16_t>(..., RoundMode::CAST_NONE, ...)` 提升为 `float` 计算后再转换回 `bfloat16_t`。

#### 4. `Cast` 与 `RoundMode` 完整约束（`dav_m510/kernel_operator_vec_vconv_impl.h:325-415`）

`RoundMode` 枚举包含 8 个值：`CAST_NONE`、`CAST_RINT`（四舍六入五成双）、`CAST_FLOOR`、`CAST_CEIL`、`CAST_ROUND`（四舍五入）、`CAST_TRUNC`（向零截断）、`CAST_ODD`（冯诺依曼奇数舍入）、`CAST_HYBRID`（仅用于输出 `hifloat8_t`）。在 `arch5102` 上，**非法 `(DstT, SrcT, RoundMode)` 组合不会触发 `static_assert` 编译报错，而是在运行期触发 `ASCENDC_ASSERT(false)`**，因此极其适合 `mops-verify` 纯静态拦截：

| `RoundMode` | `arch5102` 允许的 `SrcT -> DstT` 组合 | 典型静态防坑点 |
| --- | --- | --- |
| **`CAST_RINT` / `CAST_FLOOR` / `CAST_CEIL` / `CAST_ROUND` / `CAST_TRUNC`**（`cast_round_all`） | `float -> {half, bfloat16_t, int64_t, int32_t, int16_t, float}`；`half -> {bfloat16_t, int32_t, int16_t, int8_t, uint8_t, int4x2_t}`；`bfloat16_t -> {half, int32_t, fp4x2_e1m2_t, fp4x2_e2m1_t}`；`{int16_t, int32_t} -> half`；`{int32_t, int64_t} -> float`；`complex64 -> {complex64, complex32}` | `half -> float` 与 `bfloat16_t -> float` **不在**此集合内！对其传入 `CAST_RINT`/`CAST_ROUND` 等会在运行期触发 `"illegal type for cast ..."` 断言失败。 |
| **`CAST_NONE`** | 1. 无损/原生集合（`cast_none`）：`half -> float`、`bfloat16_t -> float`、`int16_t -> float`、各类整数升降位宽与无符号截断、`{hifloat8_t, fp8_e4m3fn_t, fp8_e5m2_t} -> float`、`hifloat8_t -> half`、`{fp4x2_*, int4x2_t} -> bfloat16_t`、`int4x2_t -> {half, int16_t}`、`complex32 -> complex64`。<br>2. 自动回退 `CAST_RINT` 集合（`using_cast_rint`）：`float -> half`、`half -> {int8_t, uint8_t, int4x2_t}`、`int16_t -> half`、`int32_t -> float`、`complex64 -> complex32`。 | **高发错误**：`float -> bfloat16_t` **既不在 `cast_none` 也不在 `using_cast_rint`**！因此 `Cast(bf16Dst, fp32Src, RoundMode::CAST_NONE, n)` 在 `5102` 上非法（必须显式用 `CAST_RINT`/`CAST_ROUND`/`CAST_FLOOR`/`CAST_CEIL`/`CAST_TRUNC`），而 `float -> half` 用 `CAST_NONE` 则合法（自动按 `CAST_RINT` 执行）。 |
| **`CAST_ODD`** | 仅支持 `float -> half`、`complex64 -> complex32` | 不支持 `float -> bfloat16_t`。 |
| **低精度浮点专用扩展** | `float -> {fp8_e5m2_t, fp8_e4m3fn_t}` 仅支持 `CAST_RINT`；`{float, half} -> hifloat8_t` 仅支持 `CAST_ROUND` 与 `CAST_HYBRID`。 | `CAST_HYBRID` 不可用于非 `hifloat8_t` 目标类型。 |

#### 5. 常见数据搬运、Cube 与平台特性约束

1. **`DataCopy` vs `DataCopyPad`**（`dav_m510/kernel_operator_data_copy_impl.h`、`kernel_operator_data_copy_intf_impl.h`）：
   - `DataCopy` 底层调用 `copy_gm_to_ubuf_align_v2` / `copy_ubuf_to_gm_align_v2` / `copy_gm_to_cbuf_align_v2`，长度与 stride 单位为 **32B**；`DataCopyPad` 的 GM 侧长度与 stride 单位为 **1B**，支持 `PaddingMode::Normal`（UB/L1 stride 仍向上按 32B 对齐）和 `PaddingMode::Compact`（零 padding、紧凑搬运）。
   - `DataCopyPad` 支持 FP8（`fp8_e5m2_t`/`fp8_e4m3fn_t`/`fp8_e8m0_t`/`hifloat8_t`）和 FP4（`fp4x2_e1m2_t`/`fp4x2_e2m1_t`），pad 值类型通过 `GetPadValueType` 映射为 `uint8_t`（`kernel_utils_constants.h:625-655`）。
   - `SmallC0Checker`：使能 `enableSmallC0` 时 `dValue` 必须 `<= 4`。
   - `DataCopyGM2UBImpl` 不支持 `void*` 模板参数（`ASCENDC_ASSERT(false)`）。
2. **Cube 矩阵通路（`LoadData` / `Mmad` / `Fixpipe`）**（`dav_m510/kernel_operator_mm_impl.h`、`kernel_operator_fixpipe_impl.h`）：
   - `LoadData2D`（v2）支持 `int4b_t`/`uint8_t`/`int8_t`/`hifloat8_t`/`fp8_e5m2_t`/`fp8_e4m3fn_t`/`half`/`bfloat16_t`/`int16_t`/`float`/`int32_t`/`uint32_t`；`LoadDataWithTranspose` 仅支持 L1→L0B，**不支持 L1→L0A**（`ASCENDC_ASSERT(false)`）。
   - **明确不支持的 Cube API**（在 `dav_m510/kernel_operator_mm_impl.h` 中均直接 `ASCENDC_ASSERT(false)`）：`LoadData2DGM2L0A`/`L0B`、`LoadData2DMxParams`、`LoadData3DV1`（L1→L0A/L0B/UB）、`LoadData3DV2L12UB`、`LoadData3DParamsV2Pro`、`SetLoadDataBoundary`。
   - `Fixpipe` 支持 `L0C -> GM` / `L0C -> UB` / `L0C -> L1`，支持 `FixpipeParamsArch3510` 形态与 `F322F16`/`F322BF16`/`QF322HIF8_PRE(_HYBRID)`/`QS322BF16_PRE` 等量化模式；L0C→UB 的双目的模式（`dualDstCtl`）要求 `0b01` 时 `mSize % 2 == 0`、`0b10` 时 `calNSize % 32 == 0`。
   - 在 `cann/ops-nn` 卷积算子中，`arch5102` **暂不支持 `group opt preload` 特性**（[ops-nn PR #5163](https://gitcode.com/cann/ops-nn/pull/5163)）。
3. **系统控制与调试限制**：
   - `SetCtrlSpr`/`GetCtrlSpr`/`ResetCtrlSpr` 在 `5102` 上仅允许操作 bit 区间 `[6, 10]` 或单 bit `{45, 48, 50, 53, 59, 60}`，默认 `ctrl = 0x1000000000000008`（`dav_m510/kernel_operator_common_impl.h:81-130`）。
   - `CheckLocalMemoryIA` 显式不支持（`ASCENDC_ASSERT(false)`）。
   - `GetSpr`/`ClearSpr` 仅支持 `SpecialPurposeReg::AR`。
   - `DumpShapeImpl` / `DumpTensorGM2GMImpl` / `DumpTensorLocal2GMImpl` 在 `dav_m510/kernel_operator_dump_tensor_impl.h` 中为空桩实现。
   - **关于 `regbase` 与 `SIMT` API**：`asc-devkit/.agent/skills/asc-npu-arch/references/npu-arch-guide.md` 与 `asc-api-ut-gen` 声明 `regbase` 与 `SIMT` 公开主入口仅针对 `3510`，且 `9.1.0` 分支 PR #3773 移除了 `reg_compute` 对 `5102` 的放开（但 `master` 分支中 `dav_m510` 的 Basic API 内部实现仍依赖 `Reg::` 寄存器微原语，且 `runtime` `dev_info_reg.cc` 保留 `simtWarpSize`/`simtMaxThreadPerVectorCore` 字段）。**建议 `mops-verify` 对用户直接调用 `reg_compute` 或 `simt_api` 的 `arch5102` 算子默认发出架构兼容性告警/拦截**（除非显式确认目标 CANN 头文件已开放）。

---

## 四、对 `mops-verify` 系统规格与算子契约设计的直接建议

1. **硬件 Profile（`arch5102.yaml`）基准参数**：
   - 锁定 `npu_arch: 5102`、`arch_mode: coupled`（`ASCEND_IS_AICORE=true`）、`ub_physical_bytes: 262144`、`ub_user_bytes: 253952`、`l1_bytes: 1048576`、`l0a_bytes: 65536`、`l0b_bytes: 65536`、`l0c_bytes: 262144`、`bt_bytes: 4096`（附 `asc-tools` 1024B 告警阈值）、`reserved_workspace_bytes: 1024`、`blk_align_bytes: 32`、`repeat_bytes: 256`、`fractal_bytes: 512`、`que_max_event: 8`、`qbuf_max_len: 64`、`max_mutex_id: 27`、`pipes: [PIPE_S, PIPE_V, PIPE_M, PIPE_MTE1, PIPE_MTE2, PIPE_MTE3, PIPE_FIX]`。
2. **高价值 `arch5102` 确定性静态规则（可直接纳入 Stage 4~6）**：
   - **R-5102-SYNC-01（阻断）**：禁止在 `arch5102` 上使用 `CrossCoreSetFlag`/`CrossCoreWaitFlag`/`NotifyEvent`/`WaitEvent`（`dav_m510` 中为空实现 `{}`，会导致静默数据竞争）及 `SetNextTaskStart`/`WaitPreTaskEnd`。
   - **R-5102-CAST-01（阻断）**：静态检查 `Cast<DstT, SrcT>(..., roundMode, ...)` 三元组是否在 `dav_m510` 合法表中，重点拦截 `Cast<bfloat16_t, float>(..., CAST_NONE)`、`Cast<float, bfloat16_t/half>(..., CAST_RINT/CAST_ROUND)`、`Cast<bfloat16_t, float>(..., CAST_ODD)`。
   - **R-5102-DTYPE-01（阻断）**：拦截对 `bfloat16_t` 直接调用 `Div`、一元非线性指令（`Exp`/`Ln`/`Sqrt`/`Rsqrt`/`Abs`/`Relu`/`Reciprocal`/`Neg`）及全部 `Reduce*` 指令，以及调用已禁用的 `GetReduceMaxMinCount`/`GetAccVal`。
   - **R-5102-ATOMIC-01（阻断/告警）**：校验 `SetAtomic*` 与 `SetAtomicNone()` 成对闭合、`AtomicAdd/Max/Min` 不传入 `half`/`bfloat16_t`，以及确定性算子中 `SetAtomicAdd` 浮点搬运之间是否插入 `PipeBarrier<PIPE_MTE3>()` 或核间同步。
   - **R-5102-BUF-01（阻断）**：静态累计 `TPipe::InitBuffer`（按 32B 向上取整）不得超过 `248 KB`（UB）/`1024 KB`（L1）且槽位总数 `<= 64`；校验 `Compare` 的 `count * sizeof(T) % 256 == 0`、`DataCopy` 的 32B 对齐以及 L1→BT（64B）/ L1→Fixpipe（128B）对齐。
   - **R-5102-CUBE-01（阻断）**：拦截 `dav_m510` 显式不支持的 Cube 接口（`LoadData3DV1`、`LoadData3DV2L12UB`、`LoadData2DGM2L0A/B`、`LoadData2DL12L0ATranspose`、`LoadData2DMxParams`、`LoadData3DParamsV2Pro`、`SetLoadDataBoundary`、`CheckLocalMemoryIA`）。
   - **R-5102-HOST-01（告警/阻断）**：禁止在 Host Tiling 中硬编码核数或 UB 容量，强制检查调用 `PlatformAscendC::GetCoreNum*` / `GetCoreMemSize`。
3. **关于 `Not yet specified` 中 Cube 通路范围的决策建议**：由于 `arch5102` 是 **Cube+Vector 耦合架构**（无独立 AIC/AIV 物理分离核间 `CrossCoreSetFlag` 同步，核内同步统一走 `HardEvent::M_FIX`/`FIX_V`/`V_FIX`/`MTE1_M`），首版**系统规格**的同步图模型天然可以覆盖 7 条流水；至于 L1/L0A/L0B/L0C 分形容量与 `Mmad`/`Fixpipe` 细粒度校验，可先在首版以「不支持 API 拦截 + L1/L0 容量与 64B/128B/512B 对齐规则」落地，复杂矩阵切分符号求解留作扩展包。
