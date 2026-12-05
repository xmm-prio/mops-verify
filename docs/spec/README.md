# `mops-verify` 系统规格（System Spec）

> **状态**：已定稿（基线版本 `v1.0`）  
> **目标芯片首版焦点**：`arch5102`（`NpuArch::DAV_5102` / SoC `mc62` / `MC62CM12A` / `asc-devkit` `dav_m510`）  
> **定位**：面向 AI Agent 在现有 AscendC 算子仓中**新增算子**与**重构算子**场景的纯静态、100% 确定性质量门禁与结构化诊断 CLI 工具。

---

## 1. 设计目标与边界

### 1.1 核心设计原则

1. **100% 确定性与字节级可复现**：核心校验链路零 LLM 介入、零墙钟超时（SMT 统一锁定确定性 `rlimit` 与 `random_seed=0`）；默认 `stdout` 输出剥离时间戳、耗时、PID 与宿主机绝对路径，跨目录与跨时区保持字节级 `sha256` 一致。
2. **纯三态严格 Fail-Fast 门禁（ADR-0001）**：取消 `WARN` 与 `severity` 分级，激活规则仅输出 `PASS` / `FAIL` / `UNKNOWN`；按 Stage 1 → 6 顺序执行，任一阶段出现 `FAIL`（退出码 `1`）或 `UNKNOWN`（退出码 `2`）即刻阻断后续阶段，CLI 不提供 `--disable-rule` 绕过开关。
3. **布局无关内核 + 仓级声明式适配器（ADR-0002）**：内核不硬编码 `ops-nn` 目录层级或 CMake 宏，通过仓根 `.mops-verify.yaml` 适配器支持任意自定义多目录算子仓。
4. **算子契约作为需求对齐唯一真值源（ADR-0003）**：严格按 `1 OpType × 1 目标芯片画像 = 1 独立文件`（芯片间零耦合）编写，基于受限一阶闭式公式执行双向完备（Fail-Closed）符号等价证明。
5. **稳定双进程与双层规则扩展（ADR-0004）**：独立 C++ Clang LibTooling 子进程（`mops-ir-extractor`）产出 6 域规范 JSON **统一事实中间表示（Fact IR）**；纯 Python 运行时承载受限声明式 YAML 查询 DSL 与受 AST 确定性守卫约束的 Python **规则插件**。
6. **数据驱动的硬件与 API 建模（ADR-0005）**：以不可变**芯片画像**（`arch5102.yaml`）与 **API 语义表**（`ascendc_api_semantics.yaml`）作为唯一硬件事实源，将 `dav_m510` 运行期 `ASCENDC_ASSERT(false)` 与静默空实现 `{}` 全面前置为静态 `FAIL`。

### 1.2 明确范围外（Out of Scope）

- **Stage 7（Host / Fusion Pass CPU 编译单元测试）**与 **Stage 8（Kernel CPU 孪生执行、Golden 精度回归与 NPU 上板 / `msSanitizer`）**：属于动态编译与运行期验证，不在本工具职责内。
- **MCP Server 形态**：仅提供 CLI 工具。
- **无 CANN 头文件环境下的降级解析模式**（Tree-sitter / 假 Stub 兜底）：运行环境须具备 CANN Toolkit 头文件（且针对 `arch5102` 须含 `dav_m510` 实现）。
- **重构算子的历史违规豁免 / 基线 Diff 过滤**：新增与重构算子统一执行严格全量校验。

---

## 2. 总体架构与端到端执行流水线

```text
                        ┌────────────────────────────────────┐
                        │  CLI 入口 (mops-verify check ...)  │
                        │  参数解析 · 仓级适配器 · 契约定位  │
                        │  芯片画像 & API语义表 & 规则包加载 │
                        └─────────────────┬──────────────────┘
                                          │ (环境/配置/发现错误 → 退出码 3)
                                          ▼
                        ┌────────────────────────────────────┐
                        │ Stage 1：算子契约自检与可满足性    │
                        │ Schema · 引用 · TCM · 芯片上限 ·Z3 │
                        └─────────────────┬──────────────────┘
                                          │ (PASS 后懒触发前端抽取；FAIL→1 / UNKNOWN→2)
                                          ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 独立子进程：mops-ir-extractor (C++ Clang LibTooling)         │
   │  · Host/Graph/API ← compile_commands.json                    │
   │  · Device Kernel  ← 仓级适配器 + CANN头文件 + CCE语义保留宏  │
   │  · 分发变体 × TCM 去重受控实例化 (max_variants = 64)         │
   │  · 输出 6 域规范 JSON Fact IR (Schema 自检；崩溃 → 退出码 4) │
   └──────────────────────────────┬───────────────────────────────┘
                                  ▼
   ┌──────────────────────────────────────────────────────────────┐
   │ 纯 Python 统一规则运行时 (只读冻结 Fact IR + 确定性 Z3 门面) │
   │  · 声明式 YAML 规则解释器 (无脚本)                           │
   │  · AST 确定性守卫保护的 Python 规则插件                      │
   │  ┌────────────────────────────────────────────────────────┐  │
   │  │ Stage 2：编译合规、格式化、头隔离、调试残留、OpType    │  │
   │  │   ↓ (严格 Fail-Fast)                                   │  │
   │  │ Stage 3：AST 结构、模块合理性、arch5102治理、性能反模式│  │
   │  │   ↓ (严格 Fail-Fast)                                   │  │
   │  │ Stage 4：契约对齐、双向符号等价、Host↔Device 五维对齐  │  │
   │  │   ↓ (严格 Fail-Fast)                                   │  │
   │  │ Stage 5：UB/L1/L0/BT 容量对齐、生命周期、DBuf、workLocal│ │
   │  │   ↓ (严格 Fail-Fast)                                   │  │
   │  │ Stage 6：7流水同步/死锁、GM/原子、指令别名、BF16/Cast  │  │
   │  └────────────────────────────────────────────────────────┘  │
   └──────────────────────────────┬───────────────────────────────┘
                                  ▼
              Native Agent JSON (默认) / SARIF 2.1.0 / Text
              (字节级 sha256 可复现 + 全量 provenance + 退出码 0..4)
```

---

## 3. 规格章节导航

| 章节 | 文件 | 核心内容 | 关联 ADR / 工单 |
| --- | --- | --- | --- |
| 第 1 章 | [`01-cli-and-output-protocol.md`](./01-cli-and-output-protocol.md) | 5 个子命令、五档退出码、三态 Fail-Fast、Native Agent JSON & SARIF 2.1.0 Schema、确定性与 `provenance` | ADR-0001、ADR-0002、[#4](https://github.com/xmm-prio/mops-verify/issues/4) |
| 第 2 章 | [`02-repo-adapter-and-discovery.md`](./02-repo-adapter-and-discovery.md) | `.mops-verify.yaml` 完整 Schema、12 逻辑角色与三阶发现/歧义消解、Device Kernel 参数合成、文件归属边界 | ADR-0002、ADR-0003、ADR-0004、[#10](https://github.com/xmm-prio/mops-verify/issues/10) |
| 第 3 章 | [`03-op-contract-schema.md`](./03-op-contract-schema.md) | `1 OpType × 1 Chip` 契约 Schema、类型组合矩阵、受限一阶闭式公式 DSL、退出码 `3` vs Stage 1 边界 | ADR-0003、[#5](https://github.com/xmm-prio/mops-verify/issues/5) |
| 第 4 章 | [`04-fact-ir-and-rule-engine.md`](./04-fact-ir-and-rule-engine.md) | 双进程边界、6 域规范 JSON Fact IR Schema、YAML 查询 DSL、Python 插件 SDK 与 AST 确定性守卫、规则元数据与发现 | ADR-0004、[#6](https://github.com/xmm-prio/mops-verify/issues/6) |
| 第 5 章 | [`05-verification-stages-and-rules.md`](./05-verification-stages-and-rules.md) | Stage 1~6 全量内置规则 ID 注册表、符号等价/多存储域/7 流水状态机算法规范与 `unknown_reason` 完整词表 | ADR-0001、ADR-0003、ADR-0005、[#5](https://github.com/xmm-prio/mops-verify/issues/5)、[#7](https://github.com/xmm-prio/mops-verify/issues/7)、[#8](https://github.com/xmm-prio/mops-verify/issues/8)、[#9](https://github.com/xmm-prio/mops-verify/issues/9) |
| 第 6 章 | [`06-arch5102-chip-profile-and-api-semantics.md`](./06-arch5102-chip-profile-and-api-semantics.md) | `arch5102.yaml` 芯片画像、`ascendc_api_semantics.yaml` Schema、BF16/`Cast RoundMode`/原子/Cube/同步一手硬件事实表 | ADR-0005、[#2](https://github.com/xmm-prio/mops-verify/issues/2)、[#3](https://github.com/xmm-prio/mops-verify/issues/3)、[#7](https://github.com/xmm-prio/mops-verify/issues/7)、[#8](https://github.com/xmm-prio/mops-verify/issues/8) |
| 第 7 章 | [`07-golden-test-suite-and-determinism.md`](./07-golden-test-suite-and-determinism.md) | 双层黄金回归套件（无 CANN 离线层 + 有 CANN 端到端层）、三态 Fixture 契约、元测试门禁与跨环境 `sha256` 验证 | ADR-0006、[#11](https://github.com/xmm-prio/mops-verify/issues/11) |

---

## 4. 配套领域文档与架构决策索引

- **领域术语表**：[`GLOSSARY.md`](../../GLOSSARY.md)
- **架构决策记录（ADR）**：
  - [`ADR-0001`](../adr/0001-strict-tristate-fail-fast-gate.md)：纯三态全阶段 Fail-Fast 门禁且不提供 CLI 规则跳过开关
  - [`ADR-0002`](../adr/0002-layout-agnostic-repo-adapter.md)：布局无关内核与仓级 `.mops-verify.yaml` 适配器
  - [`ADR-0003`](../adr/0003-symbolic-equivalence-with-deterministic-rlimit.md)：闭式公式强符号等价证明、确定性 `rlimit` 与三层辅助函数消解
  - [`ADR-0004`](../adr/0004-subprocess-clang-extractor-and-python-dual-layer-runtime.md)：独立子进程 C++ Clang 抽取器、规范 JSON Fact IR 与纯 Python 双层规则运行时
  - [`ADR-0005`](../adr/0005-coupled-multispace-dataflow-and-api-semantics-table.md)：多存储域 7 流水抽象解释、声明式 API 语义表与 Host 后置条件驱动的有界符号求解
  - [`ADR-0006`](../adr/0006-two-tier-golden-regression-and-byte-determinism-gate.md)：双层黄金回归套件与跨环境字节级确定性门禁

---

## 5. 全阶段内置规则总量与分布概览

| 校验阶段 | 阶段名称 | 规则类别前缀 | 内置规则数 | 核心职责 |
| --- | --- | --- | :---: | --- |
| Stage 1 | 算子契约自检与可满足性 | `MOPS-S1-{SCHEMA,REF,TCM,CHIP,SMT,FUS}` | 10 | 契约结构、引用类型、类型组合矩阵、芯片硬件上限、SMT 自满足性、融合图 DAG |
| Stage 2 | 编译合规与基础静态卫生 | `MOPS-S2-{COMPILE,FMT,TIDY,INC,DBG,OPTYPE}` | 14 | Clang 语法/`static_assert`、格式化、确定性 Tidy、头隔离、调试残留、OpType 命名/冲突 |
| Stage 3 | AST 结构、架构治理与性能反模式 | `MOPS-S3-{STRUCT,ARCH,PERF}` | 19 | 算子类/Tiling/Fusion/构建完整性、CCE 调用层级、`arch5102` API 治理、确定性性能反模式 |
| Stage 4 | 跨模块契约对齐与 Host↔Device 等价 | `MOPS-S4-{PROTO,INFER,FUS,API,TILING}` | 14 | `OpDef`/`REG_OP` 精确对齐、`InferDataType` 唯一性、双向符号等价、Host↔Device 五维硬对齐 |
| Stage 5 | 片上存储分配与生命周期分析 | `MOPS-S5-{DEAD,LIFE,CAP,ALIGN,DBUF,WORK}` | 21 | Dead UB/Tensor、CFG 生命周期、`arch5102` 多域容量/槽位、对齐、Double Buffer、`workLocal` |
| Stage 6 | 硬件流水同步、访存安全与数值精度 | `MOPS-S6-{SYNC,GM,INST,PREC}` | 23 | 7 流水同步与死锁、GM 32 位溢出/越界/原子、Mask/Repeat/别名/`dav_m510` 禁用接口、BF16/`Cast RoundMode` |
| **合计** | **Stage 1~6 全量门禁** | **`MOPS-S<1..6>-*`** | **101** | **全部遵循纯三态硬门禁（无 `severity` / 无 `WARN`）** |
