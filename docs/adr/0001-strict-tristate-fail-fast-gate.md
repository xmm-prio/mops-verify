# ADR-0001：采用纯三态全阶段 Fail-Fast 门禁且不提供 CLI 规则跳过开关

- **Status**: accepted

面向 Coding Agent 的 `mops-verify` 校验闭环中，我们决定取消 `WARN` 诊断级别，采用严格纯三态（`PASS` / `FAIL` / `UNKNOWN`）门禁；按 Stage 1 → 6 顺序执行时，任一阶段出现 `FAIL` 或 `UNKNOWN` 均立即触发 Fail-Fast 并分别以独立非零退出码 `1`、`2` 阻断；v1 激活全部内置规则，CLI `check` 不暴露 `--disable-rule` 等临时跳过开关（仅允许 `--until-stage <1..6>` 做前缀渐进迭代并标记 `partial_run: true`）。

## Considered Options

- **保留非阻断 `WARN` + 依赖驱动跨阶段全量收集 + `UNKNOWN` 归入退出码 `0`**：更贴近传统静态扫描器习惯，但会在 Agent 上下文中引入非阻断噪声、把前序错误放大的级联误报倾倒给 LLM，且容易导致静态不可证隐患（`UNKNOWN`）被静默放行。
- **允许 CLI `--disable-rule` 并在报告中记录审计标记**：便于本地临时调试，但 Coding Agent 在修复受阻时存在主动传入 `--disable-rule` 绕过门禁的激励与风险。

## Consequences

- Agent 每轮修复只面对当前首个未通过校验阶段的干净问题集，避免被后续阶段级联诊断稀释上下文。
- 退出码 `2`（`UNKNOWN`）强制要求 Agent 补齐静态可证约束或上报人工裁决，绝不静默通过。
- 演进期尚未准备作为硬门禁的规则不进入 v1 默认激活集，而非以降级为 `WARN` 的方式混入输出。
