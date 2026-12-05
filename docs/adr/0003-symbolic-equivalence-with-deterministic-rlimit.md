# ADR-0003：算子契约采用闭式公式强符号等价证明、确定性 `rlimit` 与三层辅助函数消解

- **Status**: accepted

我们决定在**算子契约（Op Contract）**中要求 Shape/Dtype 推导与 Tiling 数学不变量以受限一阶整数/布尔/维度代数 DSL 给出完整闭式公式，并在 Stage 4 中对 C++ `InferShape`、`InferDataType` 与 `TilingFunc` 执行**双向完备（Fail-Closed）的强符号等价证明**：合法输入必证返回 `GRAPH_SUCCESS` 且输出等价，非法输入必证返回 `GRAPH_FAILED` 且不改写输出描述符；SMT 求解禁用墙钟超时，统一采用固定确定性步数上限（`rlimit`），并结合“同算子纯函数自动内联 + 内置 CANN 标准 API 与仓级 `.mops-verify.yaml` **模型摘要** + 有限 Rank 循环展开”三层消解策略，仍不可证者确定性输出 `UNKNOWN`（退出码 `2`）及结构化 `unknown_reason`。同时，每份**算子契约**按 `1 OpType × 1 目标芯片画像` 独立成文，芯片间零耦合。

## Considered Options

- **分层受限模式枚举 + `custom` 逃生舱（弱对齐）**：能降低静态求解复杂度并减少 `UNKNOWN` 阻断，但允许复杂推导逻辑逃逸出契约等价校验，破坏“**算子契约**作为需求对齐唯一真值源”的强保证。
- **纯接口签名契约（放弃公式与 Tiling 不变量校验）**：实现最简单、零求解成本，但无法在静态阶段拦截 `InferShape` 广播错位、`InferDataType` 非法类型放行或 Host Tiling 计算违反 UB/对齐不变量等高发语义缺陷。
- **墙钟超时 + 零辅助函数摘要**：墙钟超时会破坏跨机器字节级 `sha256` 可复现性；不提供 CANN 标准 API 摘要会导致调用 `BroadcastShape` / `CeilAlign` / `PlatformAscendC` 的常规算子普遍陷入 `UNKNOWN` 死锁。
- **单算子文件内嵌 `base + chip_overrides` 多芯片覆盖**：可减少多芯片间重复配置，但引入列表合并与芯片继承耦合风险，修改基线易意外波及已验证芯片的契约语义。

## Consequences

- Stage 4 对契约与 Host 推导/Tiling 实现形成强数学门禁，与 ADR-0001 的纯三态 `UNKNOWN`（退出码 `2`）硬阻断形成闭环，杜绝“静默放行不可证推导”。
- 固定 `rlimit` 保障 SMT 求解结果 100% 确定且与宿主机算力无关，严格守住输出字节级 `sha256` 可复现契约。
- `mops-verify` 需维护内置 CANN/AscendC 标准 API **模型摘要**库，并在 `.mops-verify.yaml` 适配器 Schema 中开放仓级纯函数摘要扩展入口，同时支持含 `{op}` 与 `{chip}` 占位符的契约路径模板。
- **算子契约**默认仅锁定需求与硬件级不变量，不强制镜像底层 C++ `TilingData` 字段名与 `TilingKey` 编码（Host ↔ Device 间通过代码自洽双射校验），使 Agent 重构内部 Tiling 拆分策略时无需频繁修改契约。
