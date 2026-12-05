# 第 6 章：`arch5102` 芯片画像与 AscendC API 语义表规范

> **对应决策**：[#2](https://github.com/xmm-prio/mops-verify/issues/2)、[#3](https://github.com/xmm-prio/mops-verify/issues/3)、[#7](https://github.com/xmm-prio/mops-verify/issues/7)、[#8](https://github.com/xmm-prio/mops-verify/issues/8)、[ADR-0005](../adr/0005-coupled-multispace-dataflow-and-api-semantics-table.md)  
> **一手源码基线**：`cann/asc-devkit` `master`（`impl/basic_api/dav_m510/`）、`cann/ops-nn`、`cann/runtime`、`cann/asc-tools`。

---

## 1. `arch5102` 身份标识与 CANN 头文件前置要求

- **规范芯片画像 ID**：`arch5102`
- **CLI 归一化别名**：`5102`、`dav_5102`、`DAV_5102`、`dav_m510`、`mc62`、`MC62`、`mc62cm12a`、`MC62CM12AA`
- **架构形态**：Cube+Vector **1:1 耦合架构**（`ASCEND_IS_AICORE == true`、`InitCoupledArchSpr()`、`Kernel_FUC_TYPE_SUPP_AICORE`、`MULTIPLE_AIV_TO_AIC = 1`），无独立物理分离 AIC/AIV 跨核事件通道。
- **物理核数披露边界**：公开文档未披露 `MC62CM12AA` 及同族 14 个子型号的实际 SKU 物理核数（仅 `runtime` 注册表存在逻辑常量 `aicNum=25`/`aivNum=50`），因此所有算子 Host Tiling 严禁硬编码核数，强制经 `PlatformAscendC::GetCoreNum*()` 查询。
- **CANN 头文件前置体检（`doctor` 与 `check` 退出码 `3` 门禁）**：鉴于 `asc-devkit` `9.1.0` 发布分支曾裁剪 `dav_m510`，`mops-verify` 面向 `arch5102` 运行前必须验证 `${CANN_HOME}` 下存在 `dav_m510` 实现头文件，否则报退出码 `3`（`CANN_CHIP_HEADERS_MISSING`）。

---

## 2. 不可变芯片画像 Schema（`chips/arch5102/profile.yaml`）

```yaml
chip_profile_schema_version: "1.0"
chip_profile_id: "arch5102"
aliases: ["5102", "dav_5102", "dav_m510", "mc62", "mc62cm12a", "mc62cm12aa"]
npu_arch: 5102
arch_mode: "coupled"                               # coupled | split
cann_impl_dir_marker: "impl/basic_api/dav_m510"
default_macros:
  - "__NPU_ARCH__=5102"
  - "__CCE_AICORE__=1"
semantic_feature_macros:
  - "__CUBE_VECTOR_FUSION_ONLY__"
  - "__FIXED_POINT_ONLY_CUBE_TO_L0C__"
  - "__LUT_SUPPORT__"
  - "__CUBE_S8S4_S4S4__"

memory:
  ub_physical_bytes: 262144                        # 256 KB (64 banks x 4 KB)
  ub_usable_bytes: 253952                          # 248 KB (扣除 2048 B reserved ubuf + 6144 B VF stack)
  ub_reserved_sys_bytes: 2048
  vf_stack_reserved_bytes: 6144
  scalar_func_stack_limit_bytes: 2048              # MOPS-S3-PERF-005 单函数局部数组安全上限
  ub_dcache_deduct_required: true                  # arch35/5102 Host Tiling 扣减 DCACHE_SIZE 要求
  l1_bytes: 1048576                                # 1024 KB (1 MB)
  l0a_bytes: 65536                                 # 64 KB
  l0b_bytes: 65536                                 # 64 KB
  l0c_bytes: 262144                                # 256 KB
  bt_bytes: 4096                                   # ASC_BT_SIZE = 4 KB（备注：asc-tools mc62cm12aa_ini.h 为 1024 B）
  fb_bytes: [2048, 1024, 1024, 2048]               # Fixpipe Buffer FB0~FB3
  reserved_workspace_bytes: 1024                   # 1 KB（远小于 2201/3510 的 16 MB）
  tiling_data_max_bytes: 2048

alignment:
  blk_align_bytes: 32                              # ONE_BLK_SIZE / UB_BLOCK_SIZE / DEFAULT_C0_SIZE
  cache_line_bytes: 64                             # L1->BT, L1->FBUF, Fixpipe reluPre
  fixpipe_deq_align_bytes: 128                     # L1->C2PIPE2GM, Fixpipe quantPre
  repeat_bytes: 256                                # ONE_REPEAT_BYTE_SIZE / Compare 强制对齐
  fractal_bytes: 512                               # BYTE_PER_FRACTAL (16x16x2B) / L0A,L0B,L0C

queues_and_sync:
  pipes: ["PIPE_S", "PIPE_V", "PIPE_M", "PIPE_MTE1", "PIPE_MTE2", "PIPE_MTE3", "PIPE_FIX"]
  barrier_forbidden_pipes: ["PIPE_S"]
  que_max_event: 8                                 # EVENT_ID0..7
  qbuf_max_len: 64                                 # 单 TPipe InitBuffer 最大槽位数
  qbufpool_max_len: 16
  max_msg_count: 64
  max_mutex_id: 27                                 # 合法 MutexID ∈ [0, 27]，共 28 槽位
  vec_tque_uses_bufid_sync: true                   # UseBufIdSync() == true
  global_manage_que:
    min_block_bytes: 32768                         # 32 KB
    max_blocks: { L1: 16, L0C: 8, L0A: 2, L0B: 2 }
  coupled_hard_events: ["FIX_V", "V_FIX", "M_FIX", "FIX_M", "M_V", "V_M", "MTE1_FIX", "FIX_MTE1", "MTE2_FIX", "FIX_MTE2", "FIX_MTE3", "FIX_S"]

vector:
  max_repeat_times: 255
  ctrl_spr_allowed_bits: [6, 7, 8, 9, 10, 45, 48, 50, 53, 59, 60]
  allowed_spr_regs: ["AR"]

cube:
  fixed_point_only_l0c: true                       # L0C 累加/Fixpipe 源类型为 int32_t
  small_c0_max_dvalue: 4
```

---

## 3. API 语义表（`chips/arch5102/ascendc_api_semantics.yaml`）核心矩阵

### 3.1 `NOOP_SILENT` 与 `UNSUPPORTED_ASSERT` 清单（零容忍静态拦截）

| 状态标识 | 对应规则 | 涵盖接口清单 | 一手源码依据 |
| --- | --- | --- | --- |
| `NOOP_SILENT` | `MOPS-S6-SYNC-009` | `CrossCoreSetFlag`、`CrossCoreWaitFlag`、`NotifyEvent`、`WaitEvent` | `dav_m510/kernel_operator_sync_impl.h:129-135`（空函数体 `{}`，编译过但运行期零同步） |
| `UNSUPPORTED_ASSERT`（同步） | `MOPS-S6-SYNC-009` | `SetNextTaskStart`、`WaitPreTaskEnd`、`AIC_SYNC_AIV_MODE_4` | `dav_m510/kernel_operator_sync_impl.h:106-116`；`ops-nn` PR #1247 |
| `UNSUPPORTED_ASSERT`（Cube/Vector/Sys） | `MOPS-S6-INST-003` | `GetReduceMaxMinCount`、`GetAccVal`、`LoadData3DV1`、`LoadData3DV2L12UB`、`LoadData2DGM2L0A`、`LoadData2DGM2L0B`、`LoadData2DL12L0ATranspose`、`LoadData2DMxParams`、`LoadData3DParamsV2Pro`、`SetLoadDataBoundary`、`CheckLocalMemoryIA` | `dav_m510/kernel_operator_vec_reduce_impl.h:1174-1188`、`kernel_operator_mm_impl.h`、`kernel_operator_common_impl.h` |

### 3.2 `fp16`（`half`）与 `bf16`（`bfloat16_t`）Vector 指令支持矩阵（驱动 `MOPS-S6-PREC-001`）

| 指令类别 | 具体 API | `half` | `bfloat16_t` | 其他支持类型 / 备注 |
| --- | --- | :---: | :---: | --- |
| 基础二元算术 | `Add`, `Sub`, `Mul`, `Max`, `Min` | ✅ | ✅ | `float`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t` |
| 融合乘加 | `FusedMulAdd` | ✅ | ✅ | `float` |
| 除法与带 ReLU/累加二元 | `Div` | ✅ | ❌ | `float`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t` |
| | `AddRelu`, `SubRelu`, `FusedMulAddRelu`, `MulAddDst` | ✅ | ❌ | `float`（`AddRelu`/`SubRelu` 另含 `int16_t`） |
| 常用一元计算 | `Exp`, `Ln`, `Sqrt`, `Rsqrt`, `Abs`, `Reciprocal`, `Relu`, `Neg`, `Not` | ✅ | ❌ | `float`（BF16 必须先 `Cast<float, bfloat16_t>(CAST_NONE)` 升精度） |
| 全部规约指令 | `PairReduceSum`, `BlockReduce*`, `RepeatReduceSum`, `WholeReduce*`, `ReduceSum/Max/Min` | ✅ | ❌ | `float` 及部分整数（BF16 全不支持） |

### 3.3 `Cast` 与 `RoundMode` 合法三元组表 {#cast-roundmode}（驱动 `MOPS-S6-PREC-002`）

核验自 `dav_m510/kernel_operator_vec_vconv_impl.h:325-415`：

| `RoundMode` | 合法 `SrcT -> DstT` 组合 | 高危反例（必报 `FAIL`） |
| --- | --- | --- |
| `CAST_NONE` | **原生无损**：`half -> float`、`bfloat16_t -> float`、`int16_t -> float`、整数升降位宽与无符号截断、`{hifloat8_t, fp8_e4m3fn_t, fp8_e5m2_t} -> float`、`hifloat8_t -> half`、`{fp4x2_*, int4x2_t} -> bfloat16_t`、`int4x2_t -> {half, int16_t}`、`complex32 -> complex64`<br>**自动回退 `CAST_RINT`**：`float -> half`、`half -> {int8_t, uint8_t, int4x2_t}`、`int16_t -> half`、`int32_t -> float`、`complex64 -> complex32` | `Cast<bfloat16_t, float>(..., CAST_NONE)`（运行期断言失败！） |
| `CAST_RINT` / `CAST_FLOOR` / `CAST_CEIL` / `CAST_ROUND` / `CAST_TRUNC` | `float -> {half, bfloat16_t, int64_t, int32_t, int16_t, float}`；`half -> {bfloat16_t, int32_t, int16_t, int8_t, uint8_t, int4x2_t}`；`bfloat16_t -> {half, int32_t, fp4x2_e1m2_t, fp4x2_e2m1_t}`；`{int16_t, int32_t} -> half`；`{int32_t, int64_t} -> float`；`complex64 -> {complex64, complex32}` | `Cast<float, half>(..., CAST_RINT)`、`Cast<float, bfloat16_t>(..., CAST_ROUND)`（非法！） |
| `CAST_ODD` | 仅 `float -> half`、`complex64 -> complex32` | `Cast<bfloat16_t, float>(..., CAST_ODD)` |
| 低精度浮点专用 | `float -> {fp8_e5m2_t, fp8_e4m3fn_t}` 仅 `CAST_RINT`；`{float, half} -> hifloat8_t` 仅 `CAST_ROUND` / `CAST_HYBRID` | 非 `hifloat8_t` 目标使用 `CAST_HYBRID` |

### 3.4 原子操作类型支持表（驱动 `MOPS-S6-GM-004..005`）

| 类别 | API | `arch5102` 合法类型 | 强制同步约束 |
| --- | --- | --- | --- |
| 随路 DMA 原子 | `SetAtomicAdd` / `SetAtomicMax` / `SetAtomicMin` / `SetAtomicType` / `SetAtomicNone` | `float`, `half`, `bfloat16_t`, `int8_t`, `int16_t`, `int32_t` | 必须配对 `SetAtomicNone()`；普通写与原子写间、连续浮点原子累加间须 `PipeBarrier<PIPE_MTE3>()`。 |
| GM 直接标量原子 | `AtomicAdd` / `AtomicMax` / `AtomicMin` | `uint32_t`, `int32_t`, `uint64_t`, `int64_t`, `float`（**不含 `half`/`bfloat16_t`**） | 直接作用于 `__gm__ T*`。 |
| GM 原子 CAS/Exch | `AtomicCas` / `AtomicExch` | `uint32_t`, `uint64_t` | 直接作用于 `__gm__ T*`。 |
