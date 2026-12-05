# 第 7 章：黄金回归套件（Golden Test Suite）与规则快照测试契约

> **对应决策**：[#11](https://github.com/xmm-prio/mops-verify/issues/11)、[ADR-0006](../adr/0006-two-tier-golden-regression-and-byte-determinism-gate.md)

---

## 1. 双层回归测试架构

为在不拖慢日常规则迭代的前提下端到端守护 Clang 前端、CANN 头文件对齐与输出字节级 `sha256` 确定性，测试体系划分为严格解耦的两层：

| 层级 | 运行环境要求 | 触发时机 | 覆盖对象 |
| --- | --- | --- | --- |
| **Tier 1：离线确定性快照层** | 纯 Python + `z3-solver`（**零 CANN、零 Clang 依赖**） | 本地开发秒级运行；每次 PR 必过门禁 | 全部 101 条内置规则（YAML + Python）的三态 Fact IR Fixture 快照、规则元测试、芯片画像与 API 语义表回归、Native JSON & SARIF 投影与 `sha256` 确定性。 |
| **Tier 2：CANN 端到端全链路层** | 含真实 CANN Toolkit（带 `dav_m510` 头文件）与 `mops-ir-extractor` 的受控容器 | CANN CI 流水线、前端/Schema/芯片画像变更 PR | 最小可解析 AscendC 黄金算子语料库、`mops-ir-extractor` Fact IR 快照、退出码 `0..4` 异常与崩溃隔离、跨目录/时区字节级零漂移验证。 |

---

## 2. 标准目录布局与 Fixture 契约

```text
tests/golden/
├── chips/
│   └── arch5102/
│       ├── profile_assertions.yaml               # 硬件容量/对齐/7流水/Event/Mutex/BufId 黄金断言
│       └── api_semantics_matrix.yaml             # dav_m510 BF16 / Cast RoundMode / NOOP_SILENT / 禁用 Cube 矩阵
├── rules/
│   └── <RULE_ID>/                                # 如 MOPS-S6-PREC-002
│       ├── pass/                                 # 必选：至少 1 个正例（exit_code=0）
│       │   ├── contract.yaml
│       │   ├── ir.json                           # 规范 Fact IR Fixture
│       │   ├── expected.json
│       │   └── expected.sha256
│       ├── fail/                                 # 必选：至少 1 个确定性反例（exit_code=1）
│       │   ├── contract.yaml
│       │   ├── ir.json
│       │   ├── expected.json
│       │   ├── expected.sarif
│       │   └── expected.sha256
│       └── unknown/                              # 条件必选：can_emit_unknown=true 的规则必配（exit_code=2）
│           ├── contract.yaml
│           ├── ir.json
│           ├── expected.json                     # 校验 unknown_reason 与消解指引
│           └── expected.sha256
└── e2e/                                          # Tier 2：有 CANN 最小 AscendC 算子语料库
    ├── arch5102_vec_add_pass/
    ├── arch5102_bf16_cast_none_fail/
    ├── arch5102_crosscore_noop_fail/
    ├── arch5102_ub_overflow_symbolic_fail/
    ├── arch5102_opaque_helper_unknown/
    ├── arch5102_variant_explosion_unknown/
    └── ...
        ├── .mops-verify.yaml
        ├── compile_commands.json.tmpl            # 运行时渲染至随机绝对路径以检验路径剥离
        ├── contract.yaml
        ├── op_host/...
        ├── op_kernel/...
        ├── expected_ir.json                      # 规范 Fact IR 黄金快照
        └── expected_report.json                  # 最终诊断黄金快照
```

---

## 3. 规则变更强制元测试门禁（Tier 1 Meta-Tests）

任何新增或修改内置规则（YAML 或 Python）的变更必须自动通过以下 6 项元测试：

1. **三态 Fixture 完备门禁**：
   - 每条注册的 `MOPS-*` 规则在 `tests/golden/rules/<RULE_ID>/` 下必须具备至少 1 个 `pass/` 与 1 个 `fail/` 用例；
   - 元数据声明 `can_emit_unknown: true` 的规则必须额外具备至少 1 个 `unknown/` 用例且断言合法 `unknown_reason`。
2. **元数据同构与无 `severity` 门禁**：
   - 校验全部规则元数据通过统一 JSON Schema；
   - 严禁出现 `severity` 字段（守护 ADR-0001）；
   - 校验 `rule_id` 符合 `MOPS-S<1..6>-<CAT>-<NNN>`、全局无重复、`min_ir_version <= current_ir_schema_version`。
3. **Python 插件确定性守卫自测**：
   - 对全部内置 Python 插件及测试仓插件执行 AST 非确定性导入守卫测试；
   - 构造恶意原地修改 `ctx.ir` / `ctx.contract` / `ctx.chip` 的测试插件，验证深层冻结代理抛出 `TypeError` 并被隔离为退出码 `4`。
4. **执行顺序无关性（Order-Independence）门禁**：
   - 在测试脚手架内用固定种子对同阶段规则注册顺序执行正序、逆序与 3 次置换运行，断言输出 Native JSON 与 SARIF 字节序列 `sha256` 100% 相等。
5. **Fail-Fast 短路与全退出码 `0..4` Schema 门禁**：
   - 构造多阶段并发故障 Fixture，断言 Stage `k` 触发 `FAIL`（`1`）或 `UNKNOWN`（`2`）后 Stage `k+1..6` 均标记 `SKIPPED`；
   - 覆盖退出码 `0`、`1`、`2`、`3`（缺失契约/发现歧义/规则冲突）与 `4`（模拟子进程 SIGSEGV/畸形 IR/插件异常），断言 `stdout` 100% 通过 Native Agent JSON 顶层 Schema 校验。
6. **`arch5102` 芯片画像与 API 语义表防退化门禁**：
   - 锁定关键硬件基线断言（UB `253,952 B`、L1 `1,048,576 B`、L0A/B `65,536 B`、L0C `262,144 B`、`QBUF_MAX_LEN=64`、`MAX_MUTEXID=27`、`CrossCoreSetFlag`/`NotifyEvent` 为 `NOOP_SILENT`、`Cast<bfloat16_t, float>(CAST_NONE)` 非法、BF16 `Div`/一元/`Reduce` 非法）。

---

## 4. 跨环境字节级 `sha256` 防退化与快照更新纪律

1. **跨目录 / 跨时区零漂移验证（Tier 1 & Tier 2 必跑）**：
   - 将同一测试工程分别拷贝至两个长度不同的临时目录（如 `/tmp/mops_t1/repo` 与 `/tmp/mops_longer_path_t2/repo`），在 `TZ=UTC` 与 `TZ=Asia/Shanghai`、不同 `LANG` 与随机无关环境变量下分别运行 `check` 与 `dump-ir`；
   - 断言两次 `stdout` 的 `sha256` 逐字节完全相等，且输出文本中零出现临时目录绝对路径、时间戳或耗时字段。
2. **Fact IR Schema 版本演进纪律**：
   - `ir_schema_version` `MINOR` 升级：全部既有 Tier 1 Fixture 必须无需修改直接向后兼容通过；
   - `ir_schema_version` `MAJOR` 升级：必须配套确定性 Fixture 迁移脚本，并在 Tier 2 CANN 容器中重新生成并人工审校 `expected_ir.json`。
3. **受控快照刷新纪律**：
   - 仅提供显式按规则局部更新命令 `pytest --mops-update-golden <RULE_ID>`（禁止一键全局无条件覆盖）；
   - CI 严禁开启更新模式；任何 `expected.json` / `expected.sarif` / `expected.sha256` 变更必须在 PR 描述中说明变更原因并人工复核 diff。
