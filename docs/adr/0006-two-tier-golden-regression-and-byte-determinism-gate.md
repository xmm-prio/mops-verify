# ADR-0006：采用双层黄金回归套件（无 CANN 离线快照层 + 有 CANN 端到端层）与跨环境字节级确定性门禁

- **Status**: accepted

为确保 `mops-verify` 在规则持续扩展与前端演进过程中不发生规则误报/漏报、三态边界漂移或 `sha256` 确定性退化，我们决定建立**双层黄金回归套件（Golden Test Suite）**：
1. **Tier 1（无 CANN 离线确定性层）**：直接以版本化规范 JSON **统一事实中间表示（Fact IR）**、**算子契约**与**芯片画像**作为静态 Fixture，不依赖 CANN Toolkit 或 Clang 即可秒级运行全部 Python 规则运行时（YAML 声明式规则、Python 规则插件与 Z3 符号求解），强制校验每条规则的正例（`PASS`）、反例（`FAIL`）及符号边界例（`UNKNOWN`）输出快照与字节级 `sha256`，同时执行规则元数据合规、Python AST 确定性守卫与乱序执行不变性测试。
2. **Tier 2（有 CANN 端到端全链路层）**：在具备真实 CANN Toolkit 头文件（含 `dav_m510`）的容器 CI 中，对最小可解析 AscendC 黄金算子语料库执行 `mops-ir-extractor` + Python 规则引擎全链路测试，锁定规范 Fact IR 快照、退出码 `0..4` 异常隔离以及跨工作目录/时区/环境变量的字节级 `sha256` 零漂移门禁。

## Considered Options

- **仅维护端到端真实 AscendC C++ 测试（强依赖 CANN 环境）**：最贴近真实运行，但绝大多数规则迭代开发者与通用 CI 节点缺乏 `dav_m510` CANN 环境，会导致本地无法秒级运行回归、规则变更失去快速反馈。
- **仅维护 Python 单元测试（Mock 内部数据结构，不测规范 Fact IR 与真实抽取器）**：离线速度快，但难以捕捉 `mops-ir-extractor` 序列化漂移、Clang 版本升级引起的 AST 细节变化及真实 CANN 头文件宏展开回归。
- **允许通过自动化脚本无条件覆盖全部黄金快照**：降低维护成本，但极易将误报或非确定性输出静默写入新基线。

## Consequences

- 任何新增或修改内置规则（含 YAML 与 Python）在合并前必须在 Tier 1 补齐对应三态 Fixture 与预期诊断快照，实现毫秒级本地自检与零 CANN 门槛的 CI 必过门禁。
- Tier 2 在 CANN 容器中独立守护 Clang 前端抽取契约、`ir_schema_version` 兼容性与 `arch5102` 真实头文件对齐，与 Tier 1 形成清晰解耦。
- 快照更新工具仅作为显式开发辅助，CI 严格校验预期 `sha256` 与结构化字段，任何黄金快照变更必须伴随规则/Schema 变更说明接受人工评审。
