# 第 3 章：算子契约（Op Contract）Schema 与受限一阶公式 DSL

> **对应决策**：[#5](https://github.com/xmm-prio/mops-verify/issues/5)、[ADR-0003](../adr/0003-symbolic-equivalence-with-deterministic-rlimit.md)

---

## 1. 文件粒度与零耦合原则

- **文件粒度**：严格遵循 `1 OpType × 1 目标芯片画像 = 1 独立算子契约 YAML 文件`（例如 `contracts/add_custom/arch5102.yaml`）。
- **芯片间零耦合**：不设 `base + chip_overrides` 继承与列表合并机制，修改某一芯片的契约绝对不会波及已验证芯片的语义基线。
- **契约唯一真值源**：新增与重构算子均须提供完整**算子契约**并通过全量 Stage 1~6 门禁。

---

## 2. 算子契约完整 Schema（`contract_schema_version: "1.0"`）

顶层及所有嵌套对象强制 `additionalProperties: false`：

```yaml
contract_schema_version: "1.0"
op_type: "AddCustom"                               # 必选；PascalCase
target_chip: "arch5102"                            # 必选；单一规范芯片画像 ID

inputs:
  - name: "x"
    param_type: "REQUIRED"                         # REQUIRED | OPTIONAL | DYNAMIC
    rank_range: [1, 8]                             # 闭区间 [min_rank, max_rank]
    dynamic_shape: true
    dynamic_rank: true
  - name: "y"
    param_type: "REQUIRED"
    rank_range: [1, 8]
    dynamic_shape: true
    dynamic_rank: true

outputs:
  - name: "z"
    param_type: "REQUIRED"
    rank_range: [1, 8]
    dynamic_shape: true
    dynamic_rank: true

attrs:                                             # 公有属性（OpDef::Attr）
  - name: "alpha"
    type: "float"                                  # bool | int64 | float | string | list_int64 | list_float | list_bool
    required: false
    default: 1.0
    domain: "alpha > 0.0"                          # 可选受限 DSL 值域约束

private_attrs:                                     # 私有属性（OpDef::PrivateAttr，必须显式登记）
  - name: "enable_uncache"
    type: "bool"
    default: false

# 类型组合矩阵（二选一或组合声明，解析期规范化展开为精确 (port -> dtype, format) 元组集合）
type_matrix:
  # 方式 A：统一类型简写糖（适用于同构算子，自动展开为等价组合行）
  uniform_dtypes: ["float16", "bfloat16", "float32"]
  uniform_formats: ["ND"]
  # 方式 B：显式组合行（适用于混合精度与量化算子，如 int8 x int8 + int32 bias -> fp16）
  type_combinations: []
  # 示例：
  # type_combinations:
  #   - x: { dtype: "int8", format: "ND" }
  #     y: { dtype: "int8", format: "ND" }
  #     bias: { dtype: "int32", format: "ND" }
  #     z: { dtype: "float16", format: "ND" }

preconditions:                                     # 合法输入完备前置条件（DSL 布尔公式列表，合取）
  - "rank(x) == rank(y)"
  - "forall i in 0..rank(x): dim(x, i) == dim(y, i) || dim(x, i) == 1 || dim(y, i) == 1"
  - "forall i in 0..rank(x): dim(x, i) > 0 && dim(y, i) > 0"

infer_shape:                                       # 输出 Shape 闭式推导公式
  z:
    rank: "rank(x)"
    dim_i: "max(dim(x, i), dim(y, i))"             # 对 i in 0..rank(z)

infer_datatype:                                    # 输出 Dtype 闭式推导公式（须与 type_matrix 一致）
  z: "dtype(x)"

precision_policy:                                  # 可选；驱动 Stage 6 MOPS-S6-PREC-003
  fp32_accumulate_for_low_precision: false         # true 时要求 fp16/bf16 规约/归一化升 fp32 累加
  cast_down_round_modes: ["CAST_RINT", "CAST_ROUND"]

tiling:
  workspace:
    policy: "none"                                 # none | fixed | symbolic_expr
    expr: "0"                                      # policy=fixed/symbolic_expr 时必选
  invariants:                                      # 需求与硬件级数学不变量（合取）
    - "block_dim >= 1 && block_dim <= chip.core_num_aiv_max"
    - "ub_tile_bytes > 0 && ub_tile_bytes <= chip.ub_usable_bytes"
    - "ub_tile_bytes % chip.blk_align_bytes == 0"
  dispatch_variants:                               # 逻辑分发变体覆盖要求
    - name: "vec_elemwise"
      condition: "true"
  locked_fields: []                                # 可选；显式锁定底层 C++ TilingData 字段名与类型（默认空）
  locked_keys: []                                  # 可选；显式锁定 TilingKey 编码（默认空）

# 以下三块为条件必选区块（graph / fusion 与仓内发现模块双向强制一致；api.aclnn 按显式声明触发）
graph:
  reg_op: true
  infer_datatype_location: "graph"                 # graph | host（全仓唯一注册）

fusion:                                            # 存在 graph_fusion 模块时必选，否则须省略或置 null
  pass_class: "AddCustomFusionPass"
  stage: "kAfterInferShape"
  pattern_nodes:
    - { id: "n0", op_type: "Cast" }
    - { id: "n1", op_type: "AddCustom" }
  pattern_edges:
    - { from: "n0:0", to: "n1:0" }
  forbid_conditions:
    - "dtype(x) == int8"

api:                                               # 显式声明时触发 Stage 4 aclnn C API 签名对齐
  aclnn:
    workspace_func: "aclnnAddCustomGetWorkspaceSize"
    exec_func: "aclnnAddCustom"
    params:
      - { name: "x", c_type: "const aclTensor*", port_ref: "x" }
      - { name: "y", c_type: "const aclTensor*", port_ref: "y" }
      - { name: "alpha", c_type: "const aclScalar*", attr_ref: "alpha" }
      - { name: "z", c_type: "aclTensor*", port_ref: "z" }
```

---

## 3. 类型组合矩阵规范化语义

1. 规范化算法在 Stage 1 执行，将 `uniform_dtypes × uniform_formats` 与 `type_combinations[]` 展开合并为有序不可变集合 `TCM = { tuple((port_i, dtype_i, format_i) for port_i in sorted_ports) }`。
2. 合法 `dtype` 规范名集：`float32`、`float16`、`bfloat16`、`int8`、`uint8`、`int16`、`uint16`、`int32`、`uint32`、`int64`、`uint64`、`bool`、`int4`、`fp8_e4m3fn`、`fp8_e5m2`、`hifloat8`、`fp4_e1m2`、`fp4_e2m1`、`complex32`、`complex64`。
3. 合法 `format` 规范名集：`ND`、`NCHW`、`NHWC`、`FRACTAL_NZ`、`FRACTAL_Z`、`NC1HWC0`、`HWCN`。
4. 对于 `OPTIONAL` 端口，组合行中可显式标注 `null` 表示该端口缺省态。
5. **契约与硬件支持解耦**：`type_matrix` 声明算子对外支持的逻辑类型（如 `arch5102` 上 `Exp` 支持 `bfloat16`），Stage 1 **不**因某底层 Vector 指令原生不支持该 dtype 而误杀，交由 Stage 6 检查 Kernel 是否完成升精度 `Cast` 降落。

---

## 4. 受限一阶整数 / 布尔 / 维度代数 DSL

为确保 100% 确定性与 SMT（Z3 QF_NIA / LIA + 有限量化展开）可判定性，公式 DSL 严禁通用脚本、副作用或无界递归，语法严格限定为：

| 类别 | 支持语法与内建函数 |
| --- | --- |
| 字面量与类型 | 64 位有符号整数、布尔值、`dtype`/`format` 枚举常量、浮点数常量（仅限 `attrs.domain` 与非整数属性比对） |
| 算术与对齐运算 | `+`, `-`, `*`, `/`(整除), `%`(取模), `ceil_div(a, b)`, `ceil_align(a, align)`, `floor_align(a, align)`, `min(a, b)`, `max(a, b)`, `abs(a)` |
| 比较与逻辑 | `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `\|\|`, `!`, `if <cond> then <e1> else <e2>` |
| 端口与张量查询 | `present(port)`, `count(port)`（DYNAMIC 端口数量）, `port[k]`, `rank(p)`, `dim(p, i)`, `numel(p)`, `dtype(p)`, `format(p)`, `sizeof_dtype(d)` |
| 有限 Rank 量化 | `forall i in <lo>..<hi>: <bool_expr>`、`exists i in <lo>..<hi>: <bool_expr>`（上下界受 `rank_range` 最大值静态有界展开，最大 Rank 上限 `16`） |
| 语义量与芯片常量 | Tiling 标准语义量：`block_dim`、`workspace_size`、`ub_tile_bytes`、`l1_tile_bytes`；芯片画像只读常量：`chip.*`（如 `chip.ub_usable_bytes`、`chip.blk_align_bytes`） |

---

## 5. 退出码 `3` 与 Stage 1（契约自检）职责划分

| 失败类型 | 退出码 | 归属 | 说明 |
| --- | :---: | --- | --- |
| 契约文件缺失/不可读、YAML 语法无法解析、不支持的 `contract_schema_version`、`target_chip` 未知或与 CLI `--chip` 冲突 | `3` | 前置加载错误 | 无法构建校验上下文，顶层输出 `verdict: "ERROR"`。 |
| 必填字段缺失、非法额外字段（`additionalProperties: false`）、字段类型错 | `1` | Stage 1 (`MOPS-S1-SCHEMA-*`) | 带精确 YAML 行列与 `remediation`，便于 Agent 自修复。 |
| 端口/属性重名、DSL 引用未声明符号或静态类型错 | `1` | Stage 1 (`MOPS-S1-REF-*`) | 同上。 |
| `type_matrix` 展开为空、存在重复行、漏覆盖 `REQUIRED` 端口、未知 dtype/format | `1` | Stage 1 (`MOPS-S1-TCM-*`) | 同上。 |
| 契约常量或预算超越**芯片画像**硬上限（如 `ub_tile_bytes` 硬常量 > `chip.ub_usable_bytes`） | `1` | Stage 1 (`MOPS-S1-CHIP-*`) | 同上。 |
| `preconditions` / `infer_shape` / `tiling.invariants` 自身矛盾（UNSAT） | `1` | Stage 1 (`MOPS-S1-SMT-001`) | SMT 证明无任何合法输入可满足契约。 |
| 契约自满足性求解达到固定 `rlimit` 未收敛 | `2` | Stage 1 (`MOPS-S1-SMT-002`) | `UNKNOWN`（`SOLVER_RLIMIT_EXCEEDED`），阻断 Stage 2~6。 |
| `fusion` 子图含环、边端点越界或边界端口与契约不匹配 | `1` | Stage 1 (`MOPS-S1-FUS-*`) | 阻断后续融合校验。 |
