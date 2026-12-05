# 第 5 章：Stage 1~6 校验阶段规范与全量内置规则清单

> **对应决策**：[#5](https://github.com/xmm-prio/mops-verify/issues/5)、[#7](https://github.com/xmm-prio/mops-verify/issues/7)、[#8](https://github.com/xmm-prio/mops-verify/issues/8)、[#9](https://github.com/xmm-prio/mops-verify/issues/9)、[ADR-0001](../adr/0001-strict-tristate-fail-fast-gate.md)、[ADR-0003](../adr/0003-symbolic-equivalence-with-deterministic-rlimit.md)、[ADR-0005](../adr/0005-coupled-multispace-dataflow-and-api-semantics-table.md)

本章冻结 `mops-verify v1` 全部 **101 条**内置规则的唯一 `rule_id`、实现层（`yaml`/`python`）、芯片作用域、三态触发边界与核心分析算法。依据 ADR-0001，全部规则均**无 `severity` 字段**，触发 `FAIL` 或 `UNKNOWN` 即在本阶段末 Fail-Fast 阻断后续阶段。

---

## Stage 1：算子契约自检与可满足性（10 条）

在触发 `mops-ir-extractor` 之前执行，直接消费**算子契约**与**芯片画像**。

| `rule_id` | 层 | 芯片 | 可报 `UNKNOWN` | 校验语义与触发条件 |
| --- | :---: | :---: | :---: | --- |
| `MOPS-S1-SCHEMA-001` | python | `*` | 否 | 契约 Schema 必填键缺失、未知额外键（`additionalProperties: false`）或字段类型错误。 |
| `MOPS-S1-REF-001` | yaml | `*` | 否 | `inputs`/`outputs`/`attrs`/`private_attrs` 存在重名标识符。 |
| `MOPS-S1-REF-002` | python | `*` | 否 | `preconditions`/`infer_shape`/`infer_datatype`/`tiling`/`fusion` DSL 公式引用未声明端口/属性/芯片常量或静态类型不合法。 |
| `MOPS-S1-TCM-001` | python | `*` | 否 | **类型组合矩阵**规范化展开为空，或存在重复组合行。 |
| `MOPS-S1-TCM-002` | python | `*` | 否 | 组合行漏覆盖 `REQUIRED` 端口，或包含非法 `dtype`/`format` 枚举值。 |
| `MOPS-S1-CHIP-001` | python | `*` | 否 | 契约静态常量/预算直接突破目标**芯片画像**上限（如 `ub_tile_bytes > chip.ub_usable_bytes`、`workspace` 硬常量超限）。 |
| `MOPS-S1-CHIP-002` | yaml | `*` | 否 | 契约引用了目标**芯片画像**中未定义的能力标志或硬件属性。 |
| `MOPS-S1-SMT-001` | python | `*` | 否 | 对 `preconditions` ∧ `infer_shape` ∧ `tiling.invariants` 求解得 UNSAT（契约自相矛盾）。 |
| `MOPS-S1-SMT-002` | python | `*` | 是 | 契约自满足性求解达到固定 `rlimit` 仍未收敛（输出 `UNKNOWN: SOLVER_RLIMIT_EXCEEDED`）。 |
| `MOPS-S1-FUS-001` | python | `*` | 否 | `fusion` 子图存在环、边引用非法节点/端口索引，或融合边界端口与契约输入输出不匹配。 |

---

## Stage 2：编译合规与基础静态卫生（14 条）

Stage 1 通过后触发 `mops-ir-extractor`；若 `metadata.variant_explosion == true`，在 Stage 2 入口确定性返回 `UNKNOWN: VARIANT_EXPLOSION`（退出码 `2`）。

| `rule_id` | 层 | 芯片 | 可报 `UNKNOWN` | 校验语义与触发条件 |
| --- | :---: | :---: | :---: | --- |
| `MOPS-S2-COMPILE-001` | python | `*` | 否 | Host/Graph/API/Device Kernel 任意已实例化编译单元存在 C++ 语法错、类型错或触发 CANN `static_assert`（消费 `tu_units[].compile_diagnostics`）。 |
| `MOPS-S2-COMPILE-002` | yaml | `*` | 否 | 预处理阶段存在未定义目标宏误用或非法 CCE 属性宏修饰。 |
| `MOPS-S2-FMT-001` | python | `*` | 否 | `OP_OWNED` 源码未通过确定性 `clang-format --dry-run --Werror`（使用仓级 `.clang-format` 或内置含 AscendC `AttributeMacros` 模板）。 |
| `MOPS-S2-TIDY-001` | python | `*` | 否 | 确定性读取未初始化局部标量或结构体成员。 |
| `MOPS-S2-TIDY-002` | python | `*` | 否 | 确定性空指针解引用路径。 |
| `MOPS-S2-TIDY-003` | python | `*` | 否 | 有符号/无符号隐式窄化或比较溢出高危缺陷。 |
| `MOPS-S2-TIDY-004` | yaml | `*` | 否 | 无副作用表达式语句或确定性死分支。 |
| `MOPS-S2-INC-001` | yaml | `*` | 否 | Host/Graph/API 角色文件 `#include` 了 Device Kernel 实现头（仅允许共享纯 C++ `tiling_data`/`tiling_key` 头）。 |
| `MOPS-S2-INC-002` | yaml | `*` | 否 | Device Kernel 角色文件 `#include` 了 Host 框架（GE/Runtime）或动态 STL 容器头（`<vector>`/`<string>`/`<iostream>`）。 |
| `MOPS-S2-INC-003` | python | `*` | 否 | `OP_OWNED` 头文件在 `tu_units[].includes` 依赖图中存在循环包含。 |
| `MOPS-S2-INC-004` | yaml | `*` | 否 | `OP_OWNED` 头文件缺失 `#pragma once` 或标准 Include Guard。 |
| `MOPS-S2-DBG-001` | yaml | `*` | 否 | 生产源码残留调试 API（`printf`/`ASCENDC_PRINTF`/`DumpTensor`/`DumpAccChkPoint`/`asc_dump`/`__trap`/`assert`/`clock`/`asc_time_stamp`）。 |
| `MOPS-S2-OPTYPE-001` | yaml | `*` | 否 | `OpType` 不符合 PascalCase 命名规范。 |
| `MOPS-S2-OPTYPE-002` | python | `*` | 否 | 当仓配置提供 `lint.optype_registry_paths` 时，目标 `OpType` 与既有算子包发生重名冲突。 |

---

## Stage 3：AST 结构、模块设计合理性、架构治理与性能反模式（19 条）

全部规则基于**逻辑模块角色**（不绑定 `ops-nn` 物理目录）。主观风格项（如函数行数 ≤50、嵌套 ≤3）不进入内置硬门禁。

| `rule_id` | 层 | 芯片 | 可报 `UNKNOWN` | 校验语义与触发条件 |
| --- | :---: | :---: | :---: | --- |
| `MOPS-S3-STRUCT-001` | yaml | `*` | 否 | Device Kernel 入口缺少 `__global__ __aicore__` 修饰，或未委托至具备 `Init`/`Process` 与成员 `TPipe` 的算子类。 |
| `MOPS-S3-STRUCT-002` | python | `*` | 否 | Host `TilingFunc` 缺少必要防御校验（`context`/`platformInfo` 判空、`blockDim > 0`、`ubSize > 0`、`GetCurNpuArch() != DAV_RESV` 非法返回 `GRAPH_FAILED`）。 |
| `MOPS-S3-STRUCT-003` | yaml | `*` | 否 | 源码违反逻辑角色职责边界（如 `host_infershape` 混入 `IMPL_OP_OPTILING`，或 `kernel_impl` 混入 Host 注册宏）。 |
| `MOPS-S3-STRUCT-004` | yaml | `*` | 否 | `graph_fusion` 未继承 `FusionBasePass`/`PatternFusionPass`、未实现 `Run()` 或仍使用已废弃的 `DefinePatterns()` + `REG_PASS`。 |
| `MOPS-S3-STRUCT-005` | python | `*` | 否 | 已发现的 `OP_OWNED` 源码未正确挂入仓级构建文件（防止漏编死代码）。 |
| `MOPS-S3-STRUCT-006` | yaml | `*` | 否 | 使用已废弃的 `BEGIN_TILING_DATA_DEF`、`ascendc_config.json`、`*_simplified_key.ini` 或 `ExtendCfgInfo("opFile.value", ...)`（除非 `lint.legacy_tiling_mode: true`）。 |
| `MOPS-S3-STRUCT-007` | python | `*` | 否 | 违反 CCE 异构调用层级（`__aicore__` 调用非 `__aicore__` Host 函数，或 `__host__` 直接调用非入口 `__aicore__` 函数）。 |
| `MOPS-S3-ARCH-001` | python | `*` | 否 | Host `TilingFunc` 硬编码芯片核数或 UB/L1/L0 容量常量，未使用 `PlatformAscendC::GetCoreNum*()` / `GetCoreMemSize()`。 |
| `MOPS-S3-ARCH-002` | yaml | `*` | 否 | Host 侧使用已废弃的 `GetSocVersion()` 字符串映射做芯片分发（应使用 `GetCurNpuArch()` 或平台能力查询）。 |
| `MOPS-S3-ARCH-003` | yaml | `arch5102` | 否 | 当 `lint.require_semantic_arch_macros: true` 且不在 `arch_macro_allowlist` 内时，源码裸写 `__NPU_ARCH__ == 5102`（应使用语义特性宏）。 |
| `MOPS-S3-ARCH-004` | python | `arch5102` | 否 | `SetL2CacheHint` 调用未受目标架构宏保护，或未与契约 `private_attrs`（如 `enable_uncache`）一致。 |
| `MOPS-S3-ARCH-005` | yaml | `arch5102` | 否 | 用户算子在 `allow_experimental_reg_simt: false` 下直接包含/调用 `reg_compute` 或 `simt_api`。 |
| `MOPS-S3-ARCH-006` | python | `arch5102` | 否 | 1:1 耦合架构下错误沿用分离核 2:1 配比假设（`MULTIPLE_AIV_TO_AIC = 2` 或互斥 `ASCEND_IS_AIC`/`ASCEND_IS_AIV` 切分）。 |
| `MOPS-S3-PERF-001` | yaml | `*` | 否 | `__aicore__` Kernel 代码包含 `double` 变量、FP64 字面量隐式提升（如缺 `f` 后缀）或 `double` 运算。 |
| `MOPS-S3-PERF-002` | python | `*` | 否 | Kernel 循环体内存在标量级 GM 逐元素访存（`GlobalTensor::GetValue`/`SetValue` 或裸 `__gm__` 解引用）。 |
| `MOPS-S3-PERF-003` | python | `*` | 否 | Kernel 内层循环存在除数为非常量且非 2 的幂次的整型 `/` 或 `%` 运算。 |
| `MOPS-S3-PERF-004` | python | `*` | 否 | Host `TilingFunc` 计算片上 UB 预算误用 `FloorAlign`（应使用 `CeilAlign`），或在芯片画像要求扣减 `DCACHE_SIZE` 时漏扣减。 |
| `MOPS-S3-PERF-005` | yaml | `*` | 否 | `__aicore__` 单函数声明的栈上局部数组超过芯片画像标量/VF 栈单函数安全上限（`arch5102`: `2048 B`）。 |
| `MOPS-S3-PERF-006` | yaml | `*` | 否 | Kernel 入口残留已废弃的 `SetSysWorkspace` / `GetUserWorkspace` 冗余标量初始化调用。 |

---

## Stage 4：跨模块契约对齐与 Host ↔ Device 符号等价证明（14 条）

### 4.1 双向完备（Fail-Closed）符号等价与三层消解算法（ADR-0003）

对 `InferShape`、`InferDataType` 与 `TilingFunc` 的 CFG 符号执行同时验证两条定理（Z3 锁定固定 `rlimit`、`random_seed=0`、单线程）：
- **合法域等价定理**：`∀ inputs ∈ Valid(preconditions, TCM) ⇒ ret == GRAPH_SUCCESS ∧ Out_cpp == Out_contract ∧ TilingInvariants`；
- **非法域拒止定理**：`∀ inputs ∉ Valid(preconditions, TCM) ⇒ ret == GRAPH_FAILED ∧ Out_desc unchanged`。

三层消解策略：① 同算子 `OP_OWNED`/`REPO_SHARED` 纯函数自动内联；② 内置 CANN 标准 API 与 `.mops-verify.yaml` 仓级**模型摘要**替身；③ 受 `rank_range` 最大值约束的有限 Rank 循环展开。仍不可消解者返回确定性 `UNKNOWN`。

### 4.2 Stage 4 规则清单

| `rule_id` | 层 | 芯片 | 可报 `UNKNOWN` | 校验语义与触发条件 |
| --- | :---: | :---: | :---: | --- |
| `MOPS-S4-PROTO-001` | python | `*` | 否 | `OpDef` 输入输出名称、顺序、`REQUIRED`/`OPTIONAL`/`DYNAMIC` 与契约严格集合相等。 |
| `MOPS-S4-PROTO-002` | python | `*` | 否 | `OpDef` `Attr`（类型/默认值）、`PrivateAttr` 及 `OpAICoreConfig` 动态 Shape/Rank 标志与契约完全一致。 |
| `MOPS-S4-PROTO-003` | python | `*` | 否 | `OpDef` 在目标芯片下的有效 `(dtype, format)` 组合集合与契约规范化**类型组合矩阵**严格相等（`==`）。 |
| `MOPS-S4-PROTO-004` | python | `*` | 否 | 当 `graph.reg_op: true` 时，`REG_OP` 原型定义与契约严格一致。 |
| `MOPS-S4-INFER-001` | yaml | `*` | 否 | `InferDataType` 在全仓（Host + Graph）必须**唯一注册**（缺失或 Host 与 Graph 重复注册均报 `FAIL`）。 |
| `MOPS-S4-INFER-002` | python | `*` | 是 | `InferShape` 双向完备强符号等价证明（反例→`FAIL`；`OPAQUE_CALL`/`UNBOUNDED_LOOP`/`SOLVER_RLIMIT_EXCEEDED`→`UNKNOWN`）。 |
| `MOPS-S4-INFER-003` | python | `*` | 是 | `InferDataType` 双向完备强符号等价证明。 |
| `MOPS-S4-FUS-001` | yaml | `*` | 否 | `graph`/`fusion` 契约区块与仓内发现模块双向强制匹配（有模块无契约或有契约无模块均 `FAIL`）。 |
| `MOPS-S4-FUS-002` | python | `*` | 是 | `FusionPass` 注册类名、`Stage`、匹配子图 `OpType` 拓扑与 `forbid_conditions` 前置守卫对齐契约。 |
| `MOPS-S4-API-001` | python | `*` | 否 | 当契约显式声明 `api.aclnn` 时，校验 `aclnnXxxGetWorkspaceSize` / `aclnnXxx` C 函数参数签名与契约严格一致。 |
| `MOPS-S4-TILING-001` | python | `*` | 否 | `TilingData` 为 `standard_layout` + `trivially_copyable`、无指针/非定长成员、Host 与 Device 字段序列/偏移/总大小一致且不超芯片 Tiling Buffer 上限；若契约设 `locked_fields` 同步校验。 |
| `MOPS-S4-TILING-002` | python | `*` | 是 | `TilingData` 字段读写闭环：Device 读取字段在 Host 所有成功路径必已初始化；不存在 Host 写而 Device 全有效变体未读的死字段。 |
| `MOPS-S4-TILING-003` | python | `*` | 是 | Host 可达下发**分发变体**与 Device 实际处理变体严格双射（双模式兼容 `ASCENDC_TPL_*` 与传统 `TilingKey`），且 100% 覆盖契约**类型组合矩阵**与逻辑变体。 |
| `MOPS-S4-TILING-004` | python | `*` | 是 | Host 分配公式满足 `host_workspace >= device_used_workspace` 且契合契约 `workspace` 策略（`workspace: none` 时严禁 Kernel 解引用 workspace 或 `if (workspace == nullptr) return;` 静默早退）；SMT 证明 `TilingFunc` 满足契约全部 `tiling.invariants`。 |

---

## Stage 5：片上存储分配、容量对齐与生命周期静态分析（21 条）

基于 `ascendc_facts.pipe_buffers[]`/`tensor_ops[]` 与 CFG，覆盖多存储域（UB 深度全量；L1/L0A/L0B/L0C/BT 容量、槽位、`TShareBuf` 与对齐），并将 Stage 4 Host `TilingFunc` 符号后置条件回绑至 Kernel 动态长度表达式（ADR-0005）。

| `rule_id` | 层 | 芯片 | 可报 `UNKNOWN` | 校验语义与触发条件 |
| --- | :---: | :---: | :---: | --- |
| `MOPS-S5-DEAD-001` | python | `*` | 否 | `TPipe::InitBuffer` 分配的 `TQue`/`TBuf` 在所有可达路径中均未被 `AllocTensor` 或 `TBuf::Get` 使用（Dead UB/Buffer）。 |
| `MOPS-S5-DEAD-002` | python | `*` | 否 | 已 `AllocTensor`/`DeQue` 的 `LocalTensor` 未被任何计算/搬运/同步 API 消费即被释放或离开作用域。 |
| `MOPS-S5-LIFE-001` | python | `*` | 否 | 未经 `TPipe::InitBuffer` 初始化即对 `TQue`/`TBuf` 执行 `AllocTensor`/`Get`/`EnQue`/`DeQue`。 |
| `MOPS-S5-LIFE-002` | python | `*` | 是 | 任意退出路径或循环回边存在未 `FreeTensor` 或已 `EnQue` 未 `DeQue` 的张量句柄泄漏。 |
| `MOPS-S5-LIFE-003` | python | `*` | 否 | Double-Free 或对未分配/已转移所有权的句柄调用 `FreeTensor`。 |
| `MOPS-S5-LIFE-004` | python | `*` | 否 | Use-After-Free 或在 `EnQue` 移交所有权后继续读写该 `LocalTensor`。 |
| `MOPS-S5-LIFE-005` | python | `*` | 是 | 跨循环迭代 `EnQue`/`DeQue` 计数失衡导致溢出队列 `depth` 或空队列死锁。 |
| `MOPS-S5-LIFE-006` | python | `*` | 是 | `TShareBuf` 互斥共享组内的不同缓冲区在 CFG 活跃生命周期上发生重叠使用。 |
| `MOPS-S5-CAP-001` | python | `*` | 是 | 同存储域峰值字节占用（单槽 `ceil_align(len, 32) * depth`，`TShareBuf` 互斥组取 `max` 其余取 `sum`）超过芯片画像上限（`arch5102`: UB `253,952 B`、L1 `1,048,576 B`、L0A/B `65,536 B`、L0C `262,144 B`、BT `4,096 B`）。 |
| `MOPS-S5-CAP-002` | python | `*` | 是 | 单 `TPipe` 下 `InitBuffer` 总槽位数超 `chip.qbuf_max_len`（`arch5102`: `64`）或队列池超 `chip.qbufpool_max_len`（`16`）。 |
| `MOPS-S5-CAP-003` | python | `arch5102` | 否 | `GlobalManageQue` 块数超限（L1≤16、L0C≤8、L0A≤2、L0B≤2）或单块低于 `32 KB`。 |
| `MOPS-S5-CAP-004` | yaml | `*` | 否 | `InitShareBufStart`/`InitShareBufEnd` 未成对闭合或跨不兼容存储域共享。 |
| `MOPS-S5-ALIGN-001` | python | `*` | 是 | `InitBuffer` 原始请求长度未按 32B 对齐且隐式向上取整后与 Host Tiling 预算不符。 |
| `MOPS-S5-ALIGN-002` | python | `*` | 是 | `LocalTensor` 切片偏移（`tensor[offset]`）不满足目标指令 32B（Vector/DMA）、256B（`Compare`）或 512B（Cube 分形 L0A/L0B/L0C）字节对齐。 |
| `MOPS-S5-ALIGN-003` | python | `*` | 是 | 普通 `DataCopy` 长度或 stride 未满足 32B 对齐要求。 |
| `MOPS-S5-ALIGN-004` | python | `arch5102` | 是 | L1→BT、L1→FBUF 或 Fixpipe `reluPre` 未满足 64B 对齐，或 L1→`C2PIPE2GM`/Fixpipe `quantPre` 未满足 128B 对齐。 |
| `MOPS-S5-DBUF-001` | python | `*` | 否 | `BUFFER_NUM >= 2` 的双缓冲主循环体内包含 `PipeBarrier<PIPE_ALL>()` 强制全流水串行化导致双缓冲失效。 |
| `MOPS-S5-DBUF-002` | python | `*` | 是 | `BUFFER_NUM >= 2` 但单次迭代同时独占全部槽位，或循环静态趟数 `<= 1` 导致一半片上存储闲置浪费。 |
| `MOPS-S5-DBUF-003` | yaml | `*` | 否 | `TQue<pos, BUFFER_NUM>` 模板深度与 `TPipe::InitBuffer(que, num, len)` 传入的 `num` 不一致。 |
| `MOPS-S5-WORK-001` | python | `*` | 是 | 向高阶 API（`Reduce*`/`SoftMax`/`Sort` 等）传入的 `workLocal` 与同调用 `src`/`dst` 源自同一 `TBuf`/`TQue` 且区间重叠。 |
| `MOPS-S5-WORK-002` | python | `*` | 是 | `workLocal` 字节容量静态小于 **API 语义表**中目标 API 的最小工作区公式要求。 |

---

## Stage 6：硬件流水同步、访存安全、指令合法性与数值精度（23 条）

基于 `arch5102` 的 **7 条硬件流水**（`PIPE_S`, `PIPE_V`, `PIPE_M`, `PIPE_MTE1`, `PIPE_MTE2`, `PIPE_MTE3`, `PIPE_FIX`）执行 CFG 抽象内存区前向不动点数据流分析，结合 **API 语义表** 与 Host 后置条件符号求解（ADR-0005）。

| `rule_id` | 层 | 芯片 | 可报 `UNKNOWN` | 校验语义与触发条件 |
| --- | :---: | :---: | :---: | --- |
| `MOPS-S6-SYNC-001` | python | `*` | 是 | 跨不同 Pipe 对相交内存区存在 RAW/WAR/WAW 冒险且缺失支配的 `SetFlag`→`WaitFlag`、`PipeBarrier<PIPE_ALL>` 或 `TQue`/`TQueBind` 隐式同步边。 |
| `MOPS-S6-SYNC-002` | python | `*` | 是 | 同一非标量流水连续读写重叠内存区域且缺少 `PipeBarrier<pipe>()`。 |
| `MOPS-S6-SYNC-003` | yaml | `*` | 否 | 非法调用 `PipeBarrier<PIPE_S>()`（标量流水硬件保序不支持屏障）。 |
| `MOPS-S6-SYNC-004` | python | `*` | 否 | 冗余同步：连续重复 `PipeBarrier`、非全核同步路径无依据使用过重 `PipeBarrier<PIPE_ALL>()`，或与 `TQue`/`TQueBind` 隐式同步重叠的显式 `SetFlag`/`WaitFlag`。 |
| `MOPS-S6-SYNC-005` | python | `*` | 是 | `SetFlag`/`WaitFlag` 路径不配对（泄漏或未设先等死锁）、同一 `event_id` 未等先覆写，或 `event_id >= chip.que_max_event (8)`。 |
| `MOPS-S6-SYNC-006` | python | `arch5102` | 是 | `Mutex::Lock`/`Unlock` 不配对、`MutexID` 超 `[0, 27]`，或并发活跃 Vector `TQue` 隐式 BufId 与 `Mutex` 总槽位超出硬件 BufId 池上限（`28`）。 |
| `MOPS-S6-SYNC-007` | python | `*` | 是 | 无参 `SyncAll()` 位于依赖 `GetBlockIdx()` 等核间分歧条件分支内部导致多核永久死锁。 |
| `MOPS-S6-SYNC-008` | python | `*` | 是 | 软件核间同步 `IBSet`/`IBWait` 的 `ubWorkspace < 32B` 或 `gmWorkspace < blockNum * 32B * (maxEventId + 1)`。 |
| `MOPS-S6-SYNC-009` | yaml | `arch5102` | 否 | 调用 `dav_m510` 静默空实现 `{}` 同步接口（`CrossCoreSetFlag`/`CrossCoreWaitFlag`/`NotifyEvent`/`WaitEvent`）或禁用接口（`SetNextTaskStart`/`WaitPreTaskEnd`/`AIC_SYNC_AIV_MODE_4`）。 |
| `MOPS-S6-GM-001` | python | `*` | 是 | GM 地址偏移表达式中 32 位整型乘法/累加在合法输入域下可发生 32 位溢出而未先宽化至 64 位。 |
| `MOPS-S6-GM-002` | python | `*` | 是 | 结合 `blockIdx ∈ [0, block_dim - 1]` 与循环下标，SMT 证明存在 GM 访存区间越出契约对应张量或 Workspace 边界。 |
| `MOPS-S6-GM-003` | python | `*` | 是 | 普通 `DataCopy` 写回 GM 时非 32B 对齐尾部覆盖相邻核切片或越界，未改用 `DataCopyPad` 或原子操作。 |
| `MOPS-S6-GM-004` | python | `*` | 是 | `SetAtomicAdd/Max/Min/Type` 在退出或后续非原子写 GM 前未配对 `SetAtomicNone()`；或缺少必需的 `PipeBarrier<PIPE_MTE3>()`。 |
| `MOPS-S6-GM-005` | yaml | `arch5102` | 否 | 直接标量原子 `AtomicAdd/Max/Min` 传入不支持的 `half`/`bfloat16_t`，或 `AtomicCas/Exch` 传入非 `uint32_t`/`uint64_t`。 |
| `MOPS-S6-INST-001` | python | `*` | 是 | Vector 指令 `repeatTimes` 超出 `[1, 255]` 或 `mask` 超出 `256B / sizeof(T)` 合法范围。 |
| `MOPS-S6-INST-002` | python | `*` | 是 | 违反 **API 语义表** `inplace_alias_policy` 的 `dst`/`src` 非法重叠别名。 |
| `MOPS-S6-INST-003` | yaml | `arch5102` | 否 | 调用 `dav_m510` 运行期 `ASCENDC_ASSERT(false)` 禁用接口（`GetReduceMaxMinCount`/`GetAccVal`/`LoadData3DV1`/`LoadData3DV2L12UB`/`LoadData2DGM2L0A`/`L0B`/`LoadData2DL12L0ATranspose`/`LoadData2DMxParams`/`LoadData3DParamsV2Pro`/`SetLoadDataBoundary`/`CheckLocalMemoryIA`）。 |
| `MOPS-S6-INST-004` | python | `arch5102` | 是 | `SmallC0Checker` `dValue > 4`，或 `Fixpipe` L0C→UB `dualDstCtl` 违反 `0b01 => mSize % 2 == 0` / `0b10 => calNSize % 32 == 0`。 |
| `MOPS-S6-INST-005` | yaml | `arch5102` | 否 | `SetCtrlSpr`/`GetCtrlSpr`/`ResetCtrlSpr` 访问合法位集 `{[6..10], 45, 48, 50, 53, 59, 60}` 之外的 bit，或 `GetSpr`/`ClearSpr` 传入非 `SpecialPurposeReg::AR`。 |
| `MOPS-S6-PREC-001` | yaml | `arch5102` | 否 | 对 `bfloat16_t` 直接调用不支持的 `Div`、一元指令（`Exp`/`Ln`/`Sqrt`/`Rsqrt`/`Abs`/`Relu`/`Reciprocal`/`Neg`/`Not`）或任意 `Reduce*` 指令。 |
| `MOPS-S6-PREC-002` | python | `arch5102` | 是 | `Cast<DstT, SrcT>(..., roundMode, ...)` 三元组不在 `dav_m510` 合法表中（重点拦截 `Cast<bfloat16_t, float>(CAST_NONE)`、`Cast<float, half\|bf16>(CAST_RINT/ROUND/...)`、`Cast<bfloat16_t, float>(CAST_ODD)`、`CAST_HYBRID` 误用）。 |
| `MOPS-S6-PREC-003` | python | `*` | 否 | 当契约 `precision_policy.fp32_accumulate_for_low_precision: true` 时，`half`/`bfloat16_t` 路径规约或归一化未先升精度至 `float` 累加。 |
| `MOPS-S6-PREC-004` | python | `arch5102` | 否 | `arch5102` 定点 Cube→L0C 通路（`__FIXED_POINT_ONLY_CUBE_TO_L0C__`）下 L0C 累加器/`Fixpipe` 源类型未按 `int32_t` 特化，或无条件配置字段被误包裹在架构宏分支内。 |

---

## 附录：全阶段规范 `unknown_reason` 词表

所有产出 `status: "UNKNOWN"`（退出码 `2`）的诊断必须在 `evidence.unknown_reason` 中使用下述受控枚举之一，并在 `remediation` 中给出明确消解路径：

| `unknown_reason` | 适用阶段 | 含义与推荐消解路径 |
| --- | :---: | --- |
| `VARIANT_EXPLOSION` | Stage 2 入口 | 有效分发变体 × 类型组合去重数超 `max_variants`（默认 64）；收窄无效组合或在 `.mops-verify.yaml` 显式调高上限。 |
| `OPAQUE_CALL` | Stage 4 / 5 / 6 | 表达式或分支调用了既不可内联又无内置/仓级**模型摘要**的外部函数；在 `.mops-verify.yaml` 补充 `helper_summaries`。 |
| `UNBOUNDED_LOOP` | Stage 4 / 5 / 6 | 循环趟数无静态上界且超有限 Rank 展开上限；改写为显式有界循环或补充契约 `rank_range`。 |
| `SOLVER_RLIMIT_EXCEEDED` | Stage 1 / 4 / 5 / 6 | 进程内 Z3 达到固定确定性 `rlimit` 未收敛；简化非线性表达式或补充中间不变量约束。 |
| `UNBOUNDED_DYNAMIC_ALLOC` | Stage 5 | 在未知趟数动态循环内调用 `InitBuffer`；将缓冲初始化移至 `Init()` 阶段一次性定长分配。 |
| `NONLINEAR_OFFSET_ALIAS` | Stage 5 | 依赖非线性/数据相关索引的 `LocalTensor` 切片导致对齐或 `workLocal` 重叠不可判；使用独立 `TBuf` 或显式对齐偏移。 |
| `DYNAMIC_SYNC_CONDITION` | Stage 6 | 同步原语位于不可判定动态分支内导致支配/配对关系无法静态收敛；将同步移出数据相关分支或确保双分支对称配对。 |
| `NONLINEAR_GM_INDEX` | Stage 6 | 间接寻址（如 Gather/Index）依赖运行时索引张量元素值且契约未约束索引值域；在契约补充索引值域前提或前置边界钳位。 |
| `DYNAMIC_ROUND_MODE_OR_MASK` | Stage 6 | `Cast RoundMode`、`repeatTimes`、`EventID` 或 `MutexID` 为非常量且值域无法静态收缩至合法集合；改为编译期常量或受约束枚举分支。 |
