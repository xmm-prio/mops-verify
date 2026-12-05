# ADR-0005：采用多存储域 7 流水抽象解释、声明式 API 语义表与 Host 后置条件驱动的有界符号求解

- **Status**: accepted

面向 `arch5102`（Cube+Vector 耦合架构）的 Stage 5（片上存储与生命周期）与 Stage 6（硬件流水同步、指令安全与数值精度）静态分析中，我们决定：
1. **统一多存储域与全 7 流水建模（含耦合 Cube/Fixpipe 首版边界）**：Stage 5 基于 `ascendc_facts` 原生建模 `UB`/`L1`/`L0A`/`L0B`/`L0C`/`BT` 的容量、槽位与对齐上限（UB 实施全量生命周期、Double Buffer 与 `workLocal` 冲突深分析；L1/L0/BT 在 v1 落地容量、槽位、`TShareBuf`/共享区段、64B/128B/512B 对齐及不支持接口拦截，复杂矩阵分形切分符号证明留作扩展规则包）；Stage 6 基于 7 条硬件流水（`PIPE_S`/`V`/`M`/`MTE1`/`MTE2`/`MTE3`/`FIX`）执行 CFG 抽象内存区域数据流分析，将 `arch5102` Vector `TQue` 硬件 BufId 隐式同步池纳入统一状态机。
2. **声明式芯片级 API 语义表（`ascendc_api_semantics.yaml`）**：将 AscendC API 的硬件流水归属、支持类型矩阵、`Cast RoundMode` 合法三元组、对齐/Mask/Repeat 约束、In-place 别名策略以及 `dav_m510` 源码中**运行期才会触发的 `ASCENDC_ASSERT(false)` 与静默空实现 `{}`**（如 `CrossCoreSetFlag`/`NotifyEvent`）全部外置为按芯片版本化的声明式 YAML 事实表，作为 Stage 5/6 规则的唯一硬件语义真值源并计入 `provenance`。
3. **Host 后置条件回绑 + 固定 `rlimit` 有界符号求解**：对依赖运行时 `TilingData` 成员的动态片上分配尺寸、循环迭代下标、GM 偏移溢出与多核越界条件，统一将 Stage 4 已验证的 Host `TilingFunc` 符号后置条件与**算子契约**前置/Tiling 不变量回绑至 Kernel 表达式树，交由进程内确定性 `z3-solver`（固定 `rlimit`、`random_seed=0`）判定；凡涉及动态循环内未知次数累加分配、非纯外调或超 `rlimit` 的情形，一律确定性返回 `UNKNOWN`（退出码 `2`）及规范 `unknown_reason`，绝不以启发式猜测放行。

## Considered Options

- **仅覆盖纯 Vector UB 通路，完全忽略 L1/L0/Fixpipe 与 `PIPE_M`/`PIPE_FIX`**：实现更轻，但 `arch5102` 是 Cube+Vector 1:1 耦合架构，融合核普遍共享 `PIPE_FIX`（`L0C -> UB/L1/GM`）与 `HardEvent::FIX_V`/`V_FIX` 同步，忽略矩阵通路将无法检测真实 `arch5102` 算子的同步与定点 L0C 缺陷。
- **在 Python 插件代码中硬编码所有 AscendC API 的 Pipe/Dtype/RoundMode 约束**：首版编写快，但 CANN/AscendC API 随芯片与版本持续演进，硬编码会导致每次新增芯片画像都需修改核心数据流引擎。
- **对动态 Tiling 长度采用保守常量上界估算或忽略动态分配**：可避免调用 SMT 求解器，但几乎所有生产级 AscendC 算子的 `InitBuffer` 与 GM 偏移均由 `TilingData` 参数化，放弃符号回绑会使 Stage 5/6 对真实算子形同虚设，或产生大量无意义 `UNKNOWN`。

## Consequences

- `arch5102` 专属的隐蔽运行期陷阱（`Cast<bfloat16_t, float>(CAST_NONE)`、`CrossCoreSetFlag` 空实现、BF16 不支持 `Div`/一元/`Reduce`、`dav_m510` 禁用 Cube API）全部前置为 100% 确定性的 Stage 6 `FAIL`。
- 扩展新芯片（如 `arch3510` / `arch2201`）时，绝大部分指令、类型与对齐差异仅需维护对应的**芯片画像**与 **API 语义表**，无需重写 Stage 5/6 核心数据流引擎。
- Stage 4 的 Host 符号建模成为 Stage 5/6 精确性的上游杠杆，与 ADR-0001 的严格 Fail-Fast（先过 Stage 4 再入 Stage 5/6）天然契合。
