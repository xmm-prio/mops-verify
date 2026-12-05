# 第 4 章：双进程架构、6 域统一事实中间表示（Fact IR）与双层规则引擎

> **对应决策**：[#6](https://github.com/xmm-prio/mops-verify/issues/6)、[ADR-0004](../adr/0004-subprocess-clang-extractor-and-python-dual-layer-runtime.md)

---

## 1. 双进程边界与崩溃隔离

为在保留 Clang LibTooling 完整 C++ 模板实例化/CFG/结构体布局能力的同时，确保 LLVM 异常崩溃绝不击穿 CLI JSON 输出契约，系统采用严格双进程边界：

- **前端进程：`mops-ir-extractor`（独立 C++ 可执行文件，基于 Clang LibTooling 18+）**：
  - 仅承担确定性解析（消费 Host `compile_commands.json` 与合成的 Device Kernel 参数）、分发变体受控实例化与输出规范 JSON **统一事实中间表示（Fact IR）**；
  - 不内置任何业务校验规则。
- **主控与规则进程：`mops-verify`（纯 Python 3.10+）**：
  - 负责 CLI 解析、Stage 1 契约自检、懒触发 `mops-ir-extractor`（仅在 Stage 1 通过后或 `dump-ir` 时调用）、对抽取器输出的 Fact IR 执行严格 JSON Schema 自检、统一驱动 Stage 2~6 双层规则引擎与进程内确定性 `z3-solver`；
  - 若 `mops-ir-extractor` 非零异常退出（SIGSEGV/SIGABRT）或产出不合 Schema 的 JSON，Python 主控层 100% 捕获并输出合法的**退出码 `4`（`INTERNAL ERROR`）** Native Agent JSON。

### 1.1 分发变体受控实例化与错误分流

- **语义去重实例化**：抽取器依据契约 `type_matrix` 与源码声明的**分发变体**（`ASCENDC_TPL_ARGS_DECL`/`ASCENDC_TPL_SEL` 模板组合或传统 `TilingKey` 分支）去重生成有限实例化集合，按规范指纹排序并赋予唯一 `variant_id`（如 `v00_bf16_nd`）。
- **变体上限守卫**：实例化总数超过 `.mops-verify.yaml` 的 `kernel_compile.max_variants`（默认 `64`）时，抽取器中止实例化并在 Fact IR `metadata.variant_explosion: true` 中记录实际组合总数，主控层在 Stage 2 前确定性返回 `UNKNOWN`（`VARIANT_EXPLOSION`，退出码 `2`），**绝不随机抽样**。
- **编译期错误分流**：
  - 头文件缺失、`-I` 目录不存在、`dav_m510` 缺失、`compile_commands.json` 缺失目标条目 → **退出码 `3`**；
  - 算子自有源码语法错、类型错或触发 CANN `static_assert` → 收录至 `tu_units[].compile_diagnostics[]`，在 **Stage 2 `MOPS-S2-COMPILE-001`** 报 `FAIL`（退出码 `1`，Fail-Fast）。

---

## 2. 6 域规范 JSON 统一事实中间表示（Fact IR）Schema

Fact IR 采用确定性规范 JSON（与 `mops-verify dump-ir` 输出完全同构），版本号 `ir_schema_version` 遵循 `MAJOR.MINOR`（同主版本仅向后兼容新增可选字段）：

```json
{
  "metadata": {
    "ir_schema_version": "1.0",
    "tool_version": "1.0.0",
    "clang_version": "18.1.8",
    "cann_headers_digest": "sha256:...",
    "chip_profile_id": "arch5102",
    "op_name": "AddCustom",
    "variant_explosion": false,
    "variant_total_count": 3,
    "max_variants": 64,
    "variants": [
      {
        "variant_id": "v00_bf16_nd",
        "dispatch_mode": "template",
        "template_args": { "T": "bfloat16_t", "FORMAT": "ND" },
        "tiling_key": null,
        "dtype_binding": { "x": "bfloat16", "y": "bfloat16", "z": "bfloat16" }
      }
    ],
    "discovered_files": [
      { "path": "...", "role": "kernel_entry", "ownership": "OP_OWNED", "sha256": "..." }
    ]
  },
  "tu_units": [
    {
      "tu_id": "tu_000",
      "file": "ops/add_custom/op_kernel/add_custom.cpp",
      "role": "kernel_entry",
      "variant_id": "v00_bf16_nd",
      "compile_args_sha256": "sha256:...",
      "includes": [
        { "from": "...", "to": "@cann/include/ascendc/kernel_operator.h", "line": 1, "is_system": true }
      ],
      "has_include_guard": true,
      "active_macro_branches": [
        { "expr": "__NPU_ARCH__ == 5102", "taken": true, "location": { "path": "...", "start_line": 12 } }
      ],
      "compile_diagnostics": []
    }
  ],
  "ast_summary": {
    "records": [
      {
        "name": "AddCustomTilingData",
        "qualified_name": "optiling::AddCustomTilingData",
        "tu_id": "tu_001",
        "is_standard_layout": true,
        "is_trivially_copyable": true,
        "size_bytes": 32,
        "align_bytes": 8,
        "fields": [
          { "name": "totalLength", "type": "uint64_t", "offset_bytes": 0, "size_bytes": 8, "is_pointer": false }
        ],
        "location": { "path": "...", "start_line": 5 }
      }
    ],
    "functions": [
      {
        "function_id": "fn_001",
        "qualified_name": "KernelAdd::Process",
        "cce_attrs": ["aicore"],
        "is_kernel_entry": false,
        "params": [],
        "return_type": "void",
        "stack_local_arrays": [{ "name": "tmp", "bytes": 64, "location": {} }],
        "callees": ["AscendC::DataCopy", "AscendC::Add"],
        "location": {}
      }
    ]
  },
  "contracts_and_bindings": {
    "op_defs": [],
    "reg_ops": [],
    "infer_registrations": [],
    "fusion_passes": [],
    "aclnn_apis": [],
    "tiling_structs": [],
    "dispatch_variants": []
  },
  "cfg_and_ir": {
    "functions": [
      {
        "variant_id": "v00_bf16_nd",
        "function_id": "fn_001",
        "entry_block": "B0",
        "exit_blocks": ["B5"],
        "blocks": [
          {
            "block_id": "B0",
            "succs": [{ "target": "B1", "cond_expr_id": "e_10" }],
            "stmts": []
          }
        ],
        "loops": [
          { "header": "B1", "body_blocks": ["B1", "B2"], "bound_expr_id": "e_12", "is_bounded": true }
        ],
        "exprs": {
          "e_10": { "kind": "binary", "op": "<", "type": "bool", "const_val": null, "lhs": "e_8", "rhs": "e_9" }
        }
      }
    ]
  },
  "ascendc_facts": {
    "pipe_buffers": [
      {
        "buffer_id": "buf_0",
        "variant_id": "v00_bf16_nd",
        "var_name": "inQueueX",
        "kind": "TQue",
        "mem_space": "UB",
        "que_pos": "VECIN",
        "dst_que_pos": null,
        "depth_template": 2,
        "init_num_expr_id": "e_20",
        "init_len_expr_id": "e_21",
        "share_group_id": null,
        "uses_bufid_sync": true,
        "location": {}
      }
    ],
    "tensor_ops": [],
    "api_calls": [],
    "sync_and_atomic_ops": []
  }
}
```

- **全局只读不变性**：Fact IR 加载进 Python 运行时后深层冻结（`MappingProxyType` + `tuple`），所有规则严禁修改 Fact IR 状态。

---

## 3. 双层规则扩展机制与确定性沙箱

### 3.1 声明式规则（YAML 层，覆盖约 60%~75% 规则）

受限无脚本查询 DSL，严禁任意代码或 `eval`，由统一元数据头 + `target` 选择器 + `match` 条件树 + `report` 模板构成：

```yaml
rule_id: "MOPS-S2-DBG-001"
stage: 2
category: "DBG"
layer: "yaml"
chips: ["*"]
min_ir_version: "1.0"
can_emit_unknown: false
title: "禁止生产源码残留调试 API"
description: "生产算子源码不得包含 printf / DumpTensor / __trap / asc_dump 等调试调用。"
rationale: "残留调试接口会引入额外同步与打印开销或导致芯片端异常中止。"
hardware_basis: "asc-devkit/impl/basic_api/dav_m510/kernel_operator_dump_tensor_impl.h"
doc_ref: "docs/spec/05-verification-stages-and-rules.md#stage-2"
remediation_template:
  summary: "Remove debug API call '{callee}' from production operator source."
  steps:
    - "Delete or guard debug calls strictly inside test-only files."

target:
  domain: "ascendc_facts.api_calls"
  filter:
    all:
      - { field: "file_ownership", eq: "OP_OWNED" }
      - { field: "canonical_name", in: ["printf", "AscendC::printf", "ASCENDC_PRINTF", "AscendC::DumpTensor", "AscendC::DumpAccChkPoint", "asc_dump", "__trap", "assert", "clock", "asc_time_stamp"] }

report:
  status: "FAIL"
  message: "Forbidden debug API '{canonical_name}' found in production code."
  location_field: "location"
  evidence_fields: ["canonical_name", "variant_id"]
```

- **支持的谓词算子**：逻辑组合 `all` / `any` / `not`；字段比较 `eq` / `ne` / `in` / `not_in` / `lt` / `le` / `gt` / `ge` / `regex` / `exists`；跨引用 `chip.<path>`、`contract.<path>`、`api_semantics.<name>.<field>`；以及基于固定主键的简单单步 `join`。

### 3.2 规则插件（Python 层，覆盖约 25%~40% 复杂规则）

面向 CFG 数据流、跨基本块状态机、图拓扑与 Z3 符号等价证明：

```python
@register_rule(
    RuleMeta(
        rule_id="MOPS-S6-PREC-002",
        stage=6,
        category="PREC",
        layer="python",
        chips=("arch5102",),
        min_ir_version="1.0",
        can_emit_unknown=True,
        title="Cast RoundMode 合法三元组核查",
        description="Verify AscendC::Cast (SrcT, DstT, RoundMode) against chip API semantics.",
        rationale="Illegal combinations fail with runtime ASCENDC_ASSERT(false) on dav_m510.",
        hardware_basis="dav_m510/kernel_operator_vec_vconv_impl.h:325-415",
        doc_ref="docs/spec/06-arch5102-chip-profile-and-api-semantics.md#cast-roundmode",
    )
)
def check_cast_round_mode(ctx: RuleContext) -> Iterable[DiagnosticDraft]:
    ...
```

- **只读上下文与官方确定性辅助库**：`ctx.ir`、`ctx.contract`、`ctx.chip`、`ctx.api_semantics` 全部深层冻结；内置提供 `ctx.cfg`（确定性拓扑/支配树/不动点求解器）、`ctx.expr`（类型化表达式常量折叠与归一化）与 `ctx.smt`（进程内 `z3-solver` 门面，强制注入 `rlimit`、`random_seed=0`、`threads=1`，支持导出等价 SMT-LIB2 复现脚本）。
- **加载期 Python AST 确定性守卫**：对所有仓级扩展插件执行静态 AST 检查，严禁导入或调用 `random`、`time`、`datetime`、`uuid`、`os.environ`、`subprocess`、`socket`、`urllib`、`http`、`requests`、`open(..., 'w'/'a')`、`pathlib.Path.write_*`、`eval`/`exec`；违规在加载期直接报**退出码 `3`（`UNSAFE_PLUGIN_IMPORT`）**。
- **运行期异常隔离**：任意插件抛出未捕获异常一律转**退出码 `4`（`INTERNAL ERROR`）**并在 `error.details.rule_id` 中标明出错插件 ID，绝不静默吞错。

---

## 4. 同构规则元数据、ID 命名与两级发现

1. **移除 `severity`（遵循 ADR-0001）**：YAML 与 Python 规则采用完全同构的必填元数据字段：`rule_id`、`stage(1..6)`、`category`、`layer(yaml|python)`、`chips`、`min_ir_version`、`can_emit_unknown`、`title`、`description`、`rationale`、`hardware_basis`（可选）、`doc_ref`、`remediation_template`。同一份元数据直接驱动 `mops-verify rules list` 与 `rules explain <rule_id>`。
2. **命名空间编码**：`<SCOPE>-S<1..6>-<CATEGORY>-<NNN>`，全局唯一、废弃 ID 永不复用；`MOPS-*` 为工具受保护保留前缀，仓级扩展规则必须使用自定义前缀（如 `CORP-*` / `REPO-*`）。
3. **两级显式发现**：仅加载 ① 工具内置规则包 与 ② `.mops-verify.yaml` `extensions.rules_dirs[]` 中显式声明的相对路径目录（**严禁读取环境变量隐式路径**）。
4. **防覆盖裁决**：仓级扩展规则若声明 `MOPS-*` 前缀或与任意已加载 `rule_id` 重名，或元数据校验失败，启动期直接以**退出码 `3`（`RULE_CONFLICT` / `INVALID_RULE_META`）**阻断。
