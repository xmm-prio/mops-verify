# 第 1 章：CLI 命令模型、退出码与 Agent 结构化输出协议

> **对应决策**：[#4](https://github.com/xmm-prio/mops-verify/issues/4)、[ADR-0001](../adr/0001-strict-tristate-fail-fast-gate.md)、[ADR-0002](../adr/0002-layout-agnostic-repo-adapter.md)

---

## 1. CLI 子命令体系

`mops-verify` 仅以 CLI 形态交付，v1 冻结为 **5 个顶层子命令**（均支持 `--format json`，不内置 `fix` 自动改码命令）：

| 子命令 | 典型调用 | 职责 |
| --- | --- | --- |
| `check` | `mops-verify check --op <OpType> [--chip <id>] [--contract <path>] [--config <path>] [--compile-commands <path>] [--cann-home <path>] [--until-stage <1..6>] [--format json\|sarif\|text] [--output <file>] [--max-diagnostics <N>]` | 对单个算子执行 Stage 1 → 6 纯静态校验，输出面向 Agent 的结构化诊断与五档退出码。 |
| `rules` | `mops-verify rules list [--stage <1..6>] [--chip <id>] [--format json\|text]`<br>`mops-verify rules explain <rule_id> [--format json\|text]` | 列出当前生效**规则包**中的全部规则，或输出单条规则的完整元数据（原理、硬件依据、文档链接与修复指引模板）。 |
| `doctor` | `mops-verify doctor [--config <path>] [--chip <id>] [--compile-commands <path>] [--cann-home <path>] [--format json\|text]` | 环境体检：检查 `mops-ir-extractor` 与 Clang 版本、CANN 头文件及目标芯片实现目录（如 `dav_m510`）、**芯片画像**、仓级 `.mops-verify.yaml` 合法性与 `compile_commands.json` 可用性。 |
| `dump-ir` | `mops-verify dump-ir --op <OpType> [--chip <id>] [--contract <path>] [--config <path>] [--compile-commands <path>] [--cann-home <path>] [--output <file>]` | 在通过退出码 `3` 级目标定位与环境校验后，直接调用 `mops-ir-extractor` 输出规范 JSON **统一事实中间表示（Fact IR）**。 |
| `version` | `mops-verify version [--format json\|text]` | 输出工具版本、`output_schema_version`、`ir_schema_version`、Clang 版本、`cann_headers_digest`、内置**芯片画像**与**规则包**哈希清单。 |

### 1.1 目标与环境参数解析优先级

1. **仓级适配器**：优先使用 `--config <path>`；未传时从当前工作目录向上探测含 `.mops-verify.yaml` 的仓根；缺失或非法则报退出码 `3`。
2. **芯片画像**：优先使用 `--chip <id>`（支持别名归一化：`mc62` / `mc62cm12a` / `dav_5102` / `5102` → `arch5102`）；未传时依次回退至**算子契约** `target_chip` → `.mops-verify.yaml` `repo.default_chip`。若 `--chip` 与契约内 `target_chip` 冲突，直接报退出码 `3`（`CHIP_MISMATCH`）。
3. **算子契约**：优先使用 `--contract <path>`；未传时使用 `.mops-verify.yaml` 的 `contract.path_template` 按规范 `{op}` 与 `{chip}` 解析；缺失或多候选歧义报退出码 `3`。
4. **CANN 头文件根路径**：优先 `--cann-home <path>`，其次环境变量 `$ASCEND_HOME_PATH`；缺失或不含目标芯片实现（`arch5102` 强制检查 `dav_m510` 实现头存在性）报退出码 `3`。
5. **Host 编译数据库**：优先 `--compile-commands <path>`，其次 `.mops-verify.yaml` `repo.compile_commands`，再次 `<repo-root>/build/compile_commands.json`；缺失或缺少目标算子 Host/Graph 条目报退出码 `3`。

---

## 2. 纯三态 Fail-Fast 门禁与五档退出码

### 2.1 三态与 Fail-Fast 语义（ADR-0001）

- **纯三态、无 `WARN`**：每条激活规则对每个目标仅返回 `PASS`（不生成诊断条目）、`FAIL`（确定性违规）或 `UNKNOWN`（静态不可判定）。
- **逐阶段 Fail-Fast**：按 Stage 1 → 6 严格串行执行；某阶段内全量运行该阶段所有适用规则后汇总判定：
  - 若该阶段 `fail_count > 0` 或 `unknown_count > 0`，立即中止流水线；
  - 后续未执行阶段在 `stages[]` 中记录 `status: "SKIPPED"` 与 `halted_reason: "HALTED_BY_STAGE_<k>"`；
  - 若同一阶段同时存在 `FAIL` 与 `UNKNOWN`，顶层 `verdict` 为 `"FAIL"`，退出码为 `1`（先修确定性错误，再消解未知边界）。
- **渐进迭代控制**：
  - 仅允许 `--until-stage <1..6>` 做前缀校验（如 `--until-stage 4`）；传入小于 `6` 的值时，顶层 `partial_run: true`，未执行阶段标为 `SKIPPED`（`halted_reason: "UNTIL_STAGE_LIMIT"`）。
  - **严禁** `--only-stage`（跳过前置阶段）与 `--disable-rule` / `--enable-rule`（防止 Coding Agent 绕过门禁）。

### 2.2 五档确定性退出码

| 退出码 | `verdict` | 语义 | 典型场景 |
| :---: | --- | --- | --- |
| `0` | `"PASS"` | 已执行的所有**校验阶段**全部通过 | 全量 Stage 1~6（或 `--until-stage` 前缀）零 `FAIL` 且零 `UNKNOWN`。 |
| `1` | `"FAIL"` | 存在至少一条确定性违规 | 任意阶段产生 `FAIL`（无论同阶段是否伴随 `UNKNOWN`）。 |
| `2` | `"UNKNOWN"` | 无 `FAIL`，但存在静态无法判定的阻断项 | SMT 超 `rlimit`、未建模外部调用 `OPAQUE_CALL`、变体数超 `max_variants`、无界动态分配等。 |
| `3` | `"ERROR"` | `INPUT / ENV / CONFIG ERROR` | 参数错误、`.mops-verify.yaml` 或契约缺失/YAML 语法错、文件发现空/歧义、`compile_commands.json` 缺失、CANN 头文件缺失 `dav_m510`、未知芯片、扩展规则覆盖内置 ID 等。 |
| `4` | `"ERROR"` | `INTERNAL ERROR` | `mops-ir-extractor` 崩溃（SIGSEGV/abort）、Fact IR 未通过 Schema 自检、内置或仓级 Python 插件未捕获运行期异常。 |

---

## 3. 输出通道与 Native Agent JSON Schema

### 3.1 通道分离与全退出码一致性

- `stdout`：唯一承载结构化结果（默认 `--format json`，可选 `sarif` / `text`）；若指定 `--output <file>`，结构化结果写入该文件且 `stdout` 保持安静。
- `stderr`：承载人类诊断日志、阶段耗时 `duration_ms`、调试跟踪与异常堆栈。
- **全退出码一致性**：在 `--format json` 下，无论退出码是 `0`、`1`、`2`、`3` 还是 `4`，`stdout` **必须始终输出符合同一顶层 Schema 的合法 JSON**。

### 3.2 Native Agent JSON 顶层结构（`output_schema_version: "1.0"`）

```json
{
  "output_schema_version": "1.0",
  "verdict": "FAIL",
  "exit_code": 1,
  "partial_run": false,
  "target": {
    "op_name": "AddCustom",
    "chip_profile": "arch5102",
    "contract_path": "contracts/add_custom/arch5102.yaml",
    "discovered_files": [
      {
        "path": "ops/add_custom/op_host/add_custom_tiling.cpp",
        "role": "host_tiling",
        "ownership": "OP_OWNED",
        "sha256": "..."
      }
    ]
  },
  "provenance": {
    "tool_version": "1.0.0",
    "output_schema_version": "1.0",
    "ir_schema_version": "1.0",
    "clang_version": "18.1.8",
    "cann_headers_digest": "sha256:...",
    "chip_profile_id": "arch5102",
    "chip_profile_sha256": "sha256:...",
    "rule_pack_sha256": "sha256:..."
  },
  "stages": [
    {
      "id": 1,
      "name": "contract_self_check",
      "status": "PASS",
      "fail_count": 0,
      "unknown_count": 0,
      "halted_reason": null
    }
  ],
  "summary": {
    "total_diagnostics": 1,
    "emitted_diagnostics": 1,
    "truncated": false,
    "by_rule_counts": {
      "MOPS-S6-PREC-002": { "fail": 1, "unknown": 0 }
    }
  },
  "diagnostics": [
    {
      "rule_id": "MOPS-S6-PREC-002",
      "stage": 6,
      "status": "FAIL",
      "fingerprint": "sha256:...",
      "variant_id": "v00_bf16_nd",
      "message": "Cast<bfloat16_t, float> with RoundMode::CAST_NONE is illegal on arch5102.",
      "location": {
        "path": "ops/add_custom/op_kernel/add_custom.h",
        "start_line": 84,
        "start_col": 9,
        "end_line": 84,
        "end_col": 67
      },
      "related_locations": [
        {
          "role": "contract_clause",
          "path": "contracts/add_custom/arch5102.yaml",
          "start_line": 22,
          "start_col": 5,
          "message": "Contract declares bfloat16 output for target chip arch5102."
        }
      ],
      "evidence": {
        "api": "AscendC::Cast",
        "src_dtype": "float",
        "dst_dtype": "bfloat16_t",
        "round_mode": "CAST_NONE",
        "allowed_round_modes": ["CAST_RINT", "CAST_FLOOR", "CAST_CEIL", "CAST_ROUND", "CAST_TRUNC"],
        "unknown_reason": null
      },
      "remediation": {
        "summary": "Specify an explicit rounding mode such as RoundMode::CAST_RINT or RoundMode::CAST_ROUND.",
        "steps": [
          "Replace RoundMode::CAST_NONE with RoundMode::CAST_RINT (or contract-required rounding mode) in Cast<bfloat16_t, float>."
        ],
        "doc_ref": "docs/spec/06-arch5102-chip-profile-and-api-semantics.md#cast-roundmode",
        "contract_ref": null
      }
    }
  ],
  "error": null
}
```

- **退出码 `3`/`4` 时**：`verdict` 为 `"ERROR"`，`diagnostics` 为 `[]`，`error` 填充为：
  ```json
  {
    "code": "DISCOVERY_AMBIGUITY",
    "message": "Multiple kernel_entry candidates found for op 'AddCustom'.",
    "details": { "candidates": ["a/op_kernel/add.cpp", "b/op_kernel/add.cpp"] },
    "remediation": "Declare discovery.explicit_overrides.AddCustom in .mops-verify.yaml."
  }
  ```
- **诊断截断控制**：默认全量输出；传入 `--max-diagnostics <N>` 时按规范全序截断 `diagnostics[]`，置 `summary.truncated: true`，但 `summary.total_diagnostics` 与 `summary.by_rule_counts` 始终保持完整计数。

### 3.3 SARIF 2.1.0 无损投影（`--format sarif`）

| Native Agent JSON 概念 | SARIF 2.1.0 投影映射 |
| --- | --- |
| `status: "FAIL"` | `result.kind = "fail"`, `result.level = "error"`, `properties.mops_status = "FAIL"` |
| `status: "UNKNOWN"` | `result.kind = "open"`, `result.level = "warning"`, `properties.mops_status = "UNKNOWN"`, `properties.unknown_reason = <reason>` |
| `location` / `related_locations[]` | `locations[].physicalLocation`（相对仓根 POSIX URI） / `relatedLocations[]` |
| `fingerprint` | `partialFingerprints["mops/v1"]` |
| `evidence` / `remediation` / `provenance` | 完整保真嵌入 `result.properties` 与 `run.properties.provenance` |

---

## 4. 字节级 `sha256` 确定性规范

为保证任意机器、任意目录位置与任意时区运行产生逐字节一致的输出，规范输出强制遵守：

1. **剥离一切非确定性元信息**：`stdout` JSON 与 SARIF 严禁包含时间戳、墙钟耗时 `duration_ms`、进程 PID、宿主机名与绝对文件系统路径。
2. **路径规范化**：仓内所有路径一律表示为相对仓根的 POSIX 路径（`/` 分隔、无 `./` 前缀）；CANN Toolkit 头文件统一重写为 `@cann/<relative_posix_path>` 虚拟前缀。
3. **规范 JSON 序列化**：UTF-8（无 BOM）、LF 换行、字典键按 Unicode 码点升序排列、固定缩进（2 空格）且末尾带单个 `\n`。
4. **诊断确定性全序**：所有诊断在输出与截断前按七元组字典序排序：
   `(stage, status_rank[FAIL=0, UNKNOWN=1], location.path, location.start_line, location.start_col, rule_id, fingerprint)`。
5. **内容指纹计算**：单条诊断 `fingerprint` 为 `sha256(rule_id | variant_id | normalized_path | start_line | start_col | canonical_evidence_json)`；`provenance.chip_profile_sha256` 为 `arch5102.yaml` 与 `ascendc_api_semantics.yaml` 联合规范哈希；`provenance.rule_pack_sha256` 为按 `rule_id` 排序的全部生效内置与仓级扩展规则源码联合哈希。
