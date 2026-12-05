# 第 2 章：仓级适配器（`.mops-verify.yaml`）Schema、跨目录发现与 Kernel 编译合成

> **对应决策**：[#4](https://github.com/xmm-prio/mops-verify/issues/4)、[#5](https://github.com/xmm-prio/mops-verify/issues/5)、[#6](https://github.com/xmm-prio/mops-verify/issues/6)、[#10](https://github.com/xmm-prio/mops-verify/issues/10)、[ADR-0002](../adr/0002-layout-agnostic-repo-adapter.md)

---

## 1. 设计定位与失败分级

依据 ADR-0002，`mops-verify` 内核不硬编码任何算子仓目录结构或 CMake 宏。每个目标算子仓在根目录维护一份声明式**仓级适配器** `.mops-verify.yaml`。

- 所有路径字段均为**相对仓根 POSIX 路径**（严禁 `..` 路径逃逸出仓根，仅 `kernel_compile.system_include_dirs` 允许 `${CANN_HOME}` 受控占位符）。
- 顶层与各区块 Schema 均强制 `additionalProperties: false`。
- 配置文件缺失、YAML 解析错、不支持的 `config_schema_version`、路径越界或校验失败，均直接以**退出码 `3`（`INPUT / ENV / CONFIG ERROR`）**阻断。

---

## 2. `.mops-verify.yaml` 完整 Schema 规范

```yaml
config_schema_version: "1.0"

repo:
  name: "custom-ops-repo"
  default_chip: "arch5102"                           # 可选；CLI --chip 与契约 target_chip 优先
  compile_commands: "build/compile_commands.json"    # Host/Graph/API 编译数据库
  chip_dir_map:                                      # 规范芯片 ID → 物理架构子目录名
    arch5102: ["arch35"]
    arch3510: ["arch35"]

contract:
  path_template: "contracts/{op_snake}/{chip}.yaml"  # 必选；支持 {op}/{op_snake}/{op_kebab}/{chip}/{category}
  search_templates: []                               # 可选备用模板列表；命中 >1 个报 DISCOVERY_AMBIGUITY (exit 3)

discovery:
  exclude_globs:
    - "build/**"
    - "build_out/**"
    - "**/tests/**"
    - "**/examples/**"
  roles:
    host_def:
      globs: ["**/op_host/{op_snake}_def*.cpp"]
      symbol_anchors: ["OP_ADD({op})"]
      required: true
    host_infershape:
      globs: ["**/op_host/{op_snake}_infershape*.cpp"]
      symbol_anchors: ["IMPL_OP_INFERSHAPE({op})"]
      required: true
    host_tiling:
      globs:
        - "**/op_host/{op_snake}_tiling*.cpp"
        - "**/op_host/{chip_dir}/*tiling*.cpp"
        - "**/op_host/op_tiling/{chip_dir}/*tiling*.cpp"
      symbol_anchors: ["IMPL_OP_OPTILING({op})"]
      required: true
    kernel_entry:
      globs:
        - "**/op_kernel/{chip_dir}/{op_snake}.cpp"
        - "**/op_kernel/{op_snake}.cpp"
      symbol_anchors: ["__global__", "__aicore__"]
      singleton: true
      required: true
    kernel_impl:
      globs:
        - "**/op_kernel/{op_snake}*.h"
        - "**/op_kernel/{chip_dir}/*.h"
    tiling_data:
      globs: ["**/op_kernel/*tiling_data*.h", "**/op_host/*tiling_data*.h"]
    tiling_key:
      globs: ["**/op_kernel/*tiling_key*.h"]
    graph_proto:
      globs: ["**/op_graph/*proto*.h"]
      symbol_anchors: ["REG_OP({op})"]
    graph_infer:
      globs: ["**/op_graph/*graph*.cpp"]
      symbol_anchors: ["IMPL_OP({op})"]
    graph_fusion:
      globs: ["**/op_graph/fusion_pass/*pass*.{h,cpp}"]
      symbol_anchors: ["REG_FUSION_PASS"]
    api_aclnn:
      globs: ["**/op_api/*{op_snake}*.{h,cpp}"]
    build_cmake:
      globs: ["**/{op_snake}/**/CMakeLists.txt"]
  shared_headers:
    - "common/inc/**"
  explicit_overrides: {}                             # { "<OpType>": { "kernel_entry": ["..."], ... } }

kernel_compile:
  std: "c++17"
  include_dirs:
    - "common/inc"
    - "common/inc/op_kernel"
  system_include_dirs:
    - "${CANN_HOME}/include"
    - "${CANN_HOME}/include/ascendc"
  defines:
    - "__CCE_AICORE__=1"
  extra_flags:
    - "-Wno-unknown-attributes"
  cce_attribute_macros:
    - "__global__"
    - "__aicore__"
    - "__cube__"
    - "__vector__"
    - "__mix__"
    - "__host__"
    - "__aicpu__"
    - "__simd_vf__"
    - "__simt_vf__"
    - "__gm__"
    - "__ubuf__"
    - "__kfc_workspace__"
  chip_macros:
    arch5102:
      - "__NPU_ARCH__=5102"
      - "__CUBE_VECTOR_FUSION_ONLY__=1"
      - "__FIXED_POINT_ONLY_CUBE_TO_L0C__=1"
  cmake_option_extractors: []                        # 可选：声明式 CMake 宏参数提取规则（不硬编码 ops-nn 宏）
  max_variants: 64                                   # 分发变体实例化硬上限（超限 → UNKNOWN: VARIANT_EXPLOSION）
  per_op_overrides: {}                               # { "<OpType>": { "defines": [...], "max_variants": 128 } }

helper_summaries:                                    # 仓级纯辅助函数模型摘要（供 Stage 4/5/6 复用）
  files:
    - "verify/helper_summaries/*.yaml"
  inline: []

extensions:                                          # 仓级扩展规则包路径（严禁环境变量隐式发现）
  rules_dirs:
    - "verify/rules"

lint:
  clang_format_file: ".clang-format"
  require_semantic_arch_macros: false                # true 时激活 MOPS-S3-ARCH-003 拦截裸 __NPU_ARCH__
  arch_macro_allowlist: ["SetL2CacheHint"]
  legacy_tiling_mode: false                          # true 时允许兼容传统 TILING_KEY_IS
  optype_registry_paths: []                          # 可选内置/自定义算子 JSON 清单，驱动重名检查
  allow_experimental_reg_simt: false                 # arch5102 上默认禁止 reg_compute / simt_api
```

---

## 3. 跨目录发现、角色标注与歧义消解

### 3.1 12 个标准逻辑角色

Stage 2~6 所有结构、头隔离与跨模块规则均针对下述逻辑角色编写，与物理目录解耦：

- **Host 域**：`host_def`、`host_infershape`、`host_tiling`
- **Device 域**：`kernel_entry`、`kernel_impl`
- **Host/Device 共享头**：`tiling_data`、`tiling_key`
- **Graph 域**：`graph_proto`、`graph_infer`、`graph_fusion`
- **API 与构建**：`api_aclnn`、`build_cmake`

### 3.2 确定性三阶发现管线

1. **阶段 A（显式覆盖优先）**：若 `discovery.explicit_overrides[<OpType>]` 存在，直接使用其显式角色清单并校验每个文件存在；
2. **阶段 B（占位符展开与 Glob 收集）**：将 `{op}`（如 `AddCustom`）、`{op_snake}`（`add_custom`）、`{op_kebab}`（`add-custom`）及 `{chip_dir}`（按 `repo.chip_dir_map[chip]` 展开）替换入 `roles.<r>.globs`，剔除 `exclude_globs`，按 POSIX 字典序排序；
3. **阶段 C（符号锚点与编译库交叉核验）**：
   - 若某角色配置了 `symbol_anchors`，仅保留包含对应符号/宏锚点的候选文件（支持跨多个顶层目录精准归集同一算子）；
   - 对所有已发现的 Host/Graph/API `.cpp` 文件校验其在 `compile_commands.json` 中具备编译条目；缺失直接报退出码 `3`（`MISSING_COMPILE_COMMAND`），不做猜测降级；
   - 通过 `#include` 闭包自动吸收同算子私有头文件（排除命中 `shared_headers` 与外部 CANN 路径的文件）。

### 3.3 冲突与歧义阻断规则（退出码 `3`）

| 异常情形 | 错误码 `error.code` | 行为 |
| --- | --- | --- |
| 必选角色（`required: true`）命中 0 个文件 | `DISCOVERY_EMPTY` | 退出码 `3`，列出已展开的 Glob 模式。 |
| 单例角色（`singleton: true`，如 `kernel_entry`）或契约路径命中 >1 个文件 | `DISCOVERY_AMBIGUITY` | 退出码 `3`，在 `error.details.candidates` 完整列出冲突路径。 |
| 同一物理文件同时落入两个互斥角色 | `ROLE_CONFLICT` | 退出码 `3`，标明冲突文件路径与角色对。 |

成功发现后，全部文件按 `(role, path)` 规范排序并全量回显至输出 `target.discovered_files[]`。

---

## 4. Device Kernel Clang 编译参数确定性合成

Device 侧核函数不在 CMake Host `compile_commands.json` 中，由 `mops-verify` 按固定 5 层顺序确定性合成 Clang 解析参数并计算 `compile_args_sha256`：

1. **芯片画像内置层**：注入芯片不可变宏（如 `-D__NPU_ARCH__=5102`、`-D__CCE_AICORE__=1`）及 `${CANN_HOME}` 系统头目录；针对 `arch5102` 启动前强制探测 `dav_m510` 实现头文件存在性，缺失报退出码 `3`（`CANN_CHIP_HEADERS_MISSING`）。
2. **最小 CCE 语义保留头层**：通过 `-include <builtin_cce_retain.h>` 将 `cce_attribute_macros` 保留为可被 Clang AST 识别的注解属性：
   ```cpp
   #define __global__ __attribute__((annotate("mops_cce:global")))
   #define __aicore__ __attribute__((annotate("mops_cce:aicore")))
   #define __gm__     __attribute__((annotate("mops_cce:gm")))
   #define __ubuf__   __attribute__((annotate("mops_cce:ubuf")))
   ```
   保留异构执行域与地址空间语义，杜绝将关键字擦除为空导致语义丢失。
3. **仓级适配器声明层**：追加 `kernel_compile.include_dirs`、`defines`、`extra_flags`、`chip_macros[chip]` 以及 `per_op_overrides[op]`。
4. **可选声明式 CMake 提取层**：仅当配置显式提供 `cmake_option_extractors` 时，解析 `build_cmake` 文件抽取宏选项，并严格经白名单过滤（仅放行 `-D`/`-U`/`-I`/`-std=`，自动丢弃 `bisheng` 私有后端参数如 `--cce-no-dcache-flush`、`-mllvm ...`）。
5. **受控分发变体注入层**：按有效**分发变体** × **类型组合矩阵**去重后注入实例化宏（如 `DTYPE_*`/`ORIG_DTYPE_*`）或显式模板实例化桩，总数不得超过 `max_variants`（默认 `64`）；超限确定性输出 `UNKNOWN`（`VARIANT_EXPLOSION`，退出码 `2`）。

---

## 5. 自有文件、仓内共享头与外部 CANN 头文件归属边界

| `ownership` | 判定条件 | 静态校验与诊断策略 |
| --- | --- | --- |
| `OP_OWNED` | 归属于当前目标算子发现集与算子私有头文件 | 全量执行 Stage 2~6 校验并作为诊断主位置上报。 |
| `REPO_SHARED` | 命中 `discovery.shared_headers` 或其他算子共享基类头 | 仅作只读语义/内联解析上下文，**不直接上报** Stage 2 格式/Lint 诊断；若 `OP_OWNED` 调用 `REPO_SHARED` 触发 Stage 4~6 违规，主位置锚定于 `OP_OWNED` 调用点，`REPO_SHARED` 定义点记入 `related_locations[]`（`role: "shared_callee"`）。 |
| `EXTERNAL_CANN` | 位于 `--cann-home` / `$ASCEND_HOME_PATH` 下（路径虚拟化为 `@cann/...`） | 完全只读外部依赖，由内置**模型摘要**与 **API 语义表**解释其语义，永不对 CANN 头文件自身报 Lint 错。 |

---

## 6. 仓级纯函数模型摘要（`helper_summaries`）格式

允许算子仓在 `verify/helper_summaries/*.yaml` 中为仓级公共纯辅助函数提供符号语义规约（供 Stage 4~6 符号求解消解 `OPAQUE_CALL`）：

```yaml
helper_summary_schema_version: "1.0"
summaries:
  - symbol: "Ops::Base::CeilAlign"
    params:
      - { name: "x", type: "int64" }
      - { name: "align", type: "int64" }
    precondition: "x >= 0 && align > 0"
    return_type: "int64"
    return_expr: "ceil_align(x, align)"
    pure: true
```
