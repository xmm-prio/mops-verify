# `ops-nn` 算子仓目录规范、构建方式与 `arch5102` 代码范式调研

> **调研目标**：针对昇腾开源神经网络高阶算子仓 `cann/ops-nn` 的一级源码、PR/Issue 与官方文档，厘清单个算子的标准目录组织、Host/Graph/Device 代码形态、CMake/构建体系与 `compile_commands.json` 获取路径、现有代码规范与 CI 门禁，以及 `arch5102` 芯片在仓内的真实标识、条件编译与适配范式，为 `mops-verify` 的**系统规格**与**算子契约**设计提供一手依据。
>
> **一手来源范围**：主仓 `https://gitcode.com/cann/ops-nn`（GitHub 镜像 `https://github.com/hicann/ops-nn`，Gitee 链接已停用并迁移至 GitCode，见 [ops-nn!8061](https://gitcode.com/cann/ops-nn/pull/8061)）。

---

## 1. 核心结论摘要

1. **标准算子交付形态已形成清晰分层与近期整改规范**：
   - `ops-nn` 标准 AI Core 算子按 `${op_class}/${op_name}/` 组织，核心子目录为 `op_host/`、`op_kernel/`、`op_api/`（已从 `op_host/op_api/` 迁至算子根目录）、`op_graph/`（含 `*_proto.h`、`*_graph_infer.cpp` 与 `fusion_pass/`）、`tests/ut/`、`examples/`、`docs/`。
   - 近期仓内强制推行四项结构化合规整改：**① Kernel 入口统一为 `${op_name}.cpp`** 且通过 `add_kernel_sources()` 替代旧式 `ascendc_config.json` 与 `*_simplified_key.ini`；**② TilingKey 模板化**（`ASCENDC_TPL_ARGS_DECL` + 模板核函数 + `if constexpr` 编译期分发，禁用硬编码宏 + `TILING_KEY_IS()`）；**③ `InferDataType` 独立迁移至 `op_graph/*_graph_infer.cpp`** 使用 `IMPL_OP(X).InferDataType(...)`，与 `op_host/` 的 `IMPL_OP_INFERSHAPE(X).InferShape(...)` 解耦防重复注册；**④ Fusion Pass 迁移至新版 GE 框架**（`FusionBasePass` + `REG_FUSION_PASS`，取代旧 `REG_PASS`）。
2. **构建系统与 `compile_commands.json` 存在 Host/Device 两条异构链路**：
   - 仓内以 `build.sh` + 根目录 `CMakeLists.txt` + `cmake/func.cmake` / `cmake/variables.cmake` 驱动构建；`build.sh` **默认未开启** `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`，需显式注入该选项才能在 `build/compile_commands.json` 生成编译数据库。
   - **关键架构事实**：`build/compile_commands.json` 仅原生覆盖 Host 侧目标（`ophost` / `opapi` / `opgraph` / `onnxplugin` / `tfplugin` 及 UT）；Device 侧 Kernel 并非标准 CMake C++ 目标，而是由 `add_kernel_sources()` 汇总配置后，经 `ascendc_impl_gen` / `gen_bin_scripts` 调起 `asc_opc`（底层调用 `bisheng` 编译器）完成二进制构建。因此 `mops-verify` 的**系统规格**必须将 Host 侧 Clang/AST 编译数据库与 Device 侧 Kernel 编译参数提取/合成机制解耦设计。
3. **`arch5102` 在公开仓中的真实身份与重要演进（严格基于一手源码）**：
   - 公开仓 `cann/ops-nn` 中**不存在名为 `arch5102/` 的目录**，但**明确存在架构号 `5102`（`NpuArch::DAV_5102` / `__NPU_ARCH__ == 5102`）**。
   - **真实映射**：`NPU_ARCH = 5102`（`NpuArch::DAV_5102`）对应的 SoC 短名原为 `mc62cm12a`（后经 PG 特性整改统一为 `mc62` / `MC62`，长名 `mc62cm12aa`），在 `cmake/func.cmake` 的 `get_target_dir()` 中映射至 **`arch35`** 目录——与 `Ascend 950`（`ascend950` / 历史名 `ascend910_95`，`NPU_ARCH = 3510`，`NpuArch::DAV_3510`）**共享 `arch35/` 代码目录**，但架构号不同。
   - **开源 `npu_arch` 整改（正在演进）**：仓内已开展 `npu_arch` 开源整改（[Issue #3520](https://gitcode.com/cann/ops-nn/issues/3520)、[Issue #4590](https://gitcode.com/cann/ops-nn/issues/4590)、[PR #6048](https://gitcode.com/cann/ops-nn/pull/6048)、[PR #7678](https://gitcode.com/cann/ops-nn/pull/7678)），要求逐步消除硬编码的 `__NPU_ARCH__ == 5102` / `NpuArch::DAV_5102`：Host 侧改为查询 `cube_vector_combine` 是否为 `fuse`（如 `IsCubeVectorFuseSoc`），Kernel 侧改为包含 `common/inc/op_kernel/macro.h` 并使用正交语义特性宏（`__CUBE_VECTOR_FUSION_ONLY__`、`__FIXED_POINT_ONLY_CUBE_TO_L0C__`、`__LUT_SUPPORT__`、`__CUBE_S8S4_S4S4__`）；但部分存量或近期合入特性（如 L2 Cache 禁用 [PR #7496](https://gitcode.com/cann/ops-nn/pull/7496)）仍保留 `__NPU_ARCH__ == 5102` 判断。

---

## 2. `ops-nn` 仓库顶层结构与单算子标准目录组织

### 2.1 仓库顶层目录结构

据 [ops-nn 顶层目录树](https://gitcode.com/cann/ops-nn/tree/897686554c1e9f12c2262aebb624df0a15032ef7/docs/zh/develop) 与 [README](https://github.com/hicann/ops-nn) 核实，仓库顶层按“算子分类 + 公共基础 + 构建脚本 + 文档/门禁配置”组织：

| 顶层目录 / 文件 | 职责说明 |
| --- | --- |
| `activation/`、`control/`、`conv/`、`foreach/`、`hash/`、`index/`、`loss/`、`matmul/`、`norm/`、`optim/`、`pooling/`、`quant/`、`rnn/`、`vfusion/` | 14 个神经网络标准算子分类目录，分类下按 `${op_name}` 放置单算子工程，另可在分类下设 `common/` 放同类公共代码（CMake 中以 `${op_category}.common` 标识，见 `cmake/func.cmake`）。 |
| `experimental/` | 社区/生态贡献算子入口（含最简生态算子与 PyTorch `torch_extension` 算子，见 [CONTRIBUTING.md](https://gitcode.com/cann/ops-nn/blob/f1c5aa3d6f6ef6defab33e4fe6addfab1c0683cb/CONTRIBUTING.md)）。 |
| `common/` | 跨算子公共头文件与实现（如 `common/inc/op_host/`、`common/inc/op_api/`、`common/inc/op_graph/`、`common/inc/op_kernel/macro.h`、`common/src/`）。 |
| `cmake/` | CMake 构建模块（`func.cmake`、`variables.cmake`、`ut.cmake`、`intf_pub_linux.cmake` 等）。 |
| `scripts/` | 辅助工具与门禁脚本（`format_cpp.sh`、`oat_check.sh`、`ci/pre_push_build.sh`、`util/const_var.py`、`util/ascendc_gen_options.py` 等）。 |
| `examples/` | 官方开发与调用样例（`add_example`、`add_example_aicpu`、`fast_kernel_launch_example`，见 [ops-nn/examples](https://gitcode.com/cann/ops-nn/tree/dd9eec7be8279873b2d1a55b368a61725b70c217/examples)）。 |
| `tests/` | 公共 UT 框架与基础桩代码（`tests/ut/common`）。 |
| `docs/zh/` | 官方中文文档体系（`develop/`、`context/`、`debug/`、`install/`、`invocation/`、`op_list.md`、`op_api_list.md` 等）。 |
| 根目录配置文件 | `build.sh`、`CMakeLists.txt`、`version.cmake`、`install_deps.sh`、`requirements.txt`、`.clang-format`、`.pre-commit-config.yaml`、`codearts_check_rule_config.md`、`classify_rule.yaml`、`OAT.xml`、`CONTRIBUTING.md`。 |

### 2.2 单个标准 AI Core 算子的目录组织

综合 [CONTRIBUTING.md](https://gitcode.com/cann/ops-nn/blob/f1c5aa3d6f6ef6defab33e4fe6addfab1c0683cb/CONTRIBUTING.md)、[docs/zh/develop/aicore_develop_guide.md](https://gitcode.com/cann/ops-nn/blob/5f7181497a04cbae3eddbe3e0fa87d5ae0be5cb5/docs/zh/develop/aicore_develop_guide.md)、[ops-nn/examples](https://gitcode.com/cann/ops-nn/tree/dd9eec7be8279873b2d1a55b368a61725b70c217/examples)、[算子 kernel 配置项指南 Wiki](https://gitcode.com/cann/ops-nn/wiki/%E7%AE%97%E5%AD%90kernel%E9%85%8D%E7%BD%AE%E9%A1%B9%E6%8C%87%E5%8D%97) 与 [Issue #2969](https://gitcode.com/cann/ops-nn/issues/2969)，单个生产级标准 AI Core 算子的推荐目录组织如下（可通过 `bash build.sh --genop=${op_class}/${op_name}` 生成脚手架）：

```text
${op_class}/${op_name}/
├── CMakeLists.txt                              # 算子顶层构建配置：调用 add_modules_sources(...)；不再需要旧式遍历子目录模板
├── README.md                                   # 必选算子说明文档
├── docs/                                       # 可选对外 API 文档（如 aclnn*.md）
├── op_api/                                     # aclnn C API 适配层（已从 op_host/op_api/ 迁至算子根目录）
│   ├── aclnn_${op_name}.h                      # 对外 aclnn 接口头文件
│   └── ${op_name}.cpp / aclnn_${op_name}.cpp   # 手写或 L0/L2 aclnn 适配实现
├── op_host/                                    # Host 侧 OpDef、InferShape、Tiling 与配置
│   ├── ${op_name}_def.cpp                      # 算子原型与信息库定义（OpDef + OP_ADD）
│   ├── ${op_name}_infershape.cpp               # 形状推导（IMPL_OP_INFERSHAPE，图模式与 runtime 2.0）
│   ├── ${op_name}_tiling.cpp                   # 默认 Tiling 实现（IMPL_OP_OPTILING）
│   ├── arch35/ 或 op_tiling/arch35/            # arch35（含 Ascend950 / DAV_5102）专用 Tiling 源码目录
│   │   ├── ${op_name}_tiling_arch35.h
│   │   └── ${op_name}_tiling_arch35.cpp
│   └── config/${soc_version}/                  # 算子二进制配置（如 ${op_name}_binary.json；simplified_key.ini 已废弃）
├── op_kernel/                                  # Device 侧 AscendC Kernel 实现
│   ├── CMakeLists.txt                          # 新规范：使用 add_kernel_sources(...) 配置各 SoC 入口与编译选项
│   ├── ${op_name}.cpp                          # Kernel 入口核函数（统一命名为 ${op_name}.cpp，不推荐 *_apt.cpp）
│   ├── ${op_name}.h                            # Kernel 算子类实现
│   ├── ${op_name}_tiling_data.h                # TilingData 纯 C++ 结构体（供 op_host 相对路径引用）
│   ├── ${op_name}_tiling_key.h                 # TilingKey 模板参数声明与组合选择（ASCENDC_TPL_*）
│   └── arch35/                                 # arch35 专用 Kernel 入口及实现头文件
│       ├── ${op_name}.cpp                      # 当 arch35 有独立入口时通过 KERNEL_SRC arch35/${op_name}.cpp 指定
│       └── ...
├── op_graph/                                   # 图模式交付件（GE/RT2.0 原型、InferDataType、融合规则、Fallback）
│   ├── CMakeLists.txt                          # 必须调用 add_graph_plugin_sources()，否则不会编译入 libopgraph_nn.so
│   ├── ${op_name}_proto.h                      # REG_OP 算子图原型（带防重定义宏 OPS_PROTO_DEF_*）
│   ├── ${op_name}_graph_infer.cpp              # 新规范：InferDataType 独立注册链 IMPL_OP(X).InferDataType(...)
│   ├── ${op_name}_fallback.cpp                 # 可选：Host Fallback（IMPL_OP(X).OpExecuteFunc(...)）
│   └── fusion_pass/                            # 图融合规则目录（CMake 按 *_pass.cpp 收集）
│       ├── ${op_name}_fusion_pass.h
│       └── ${op_name}_fusion_pass.cpp
├── examples/                                   # 算子调用样例（test_aclnn_*.cpp / test_geir_*.cpp）
└── tests/
    └── ut/                                     # 单元测试（对应 --ophost / --opapi / --opgraph / --opkernel -u）
        ├── op_host/                            # InferShape UT 与 Tiling UT（含 arch35/ 子目录）
        ├── op_graph/                           # InferDataType UT 与 Fusion Pass UT
        ├── op_api/                             # aclnn 接口 UT
        └── op_kernel/                          # Kernel UT
```

> **对比：生态最简算子交付件**（放置于 `experimental/${op_class}/${op_name}/`）：仅要求 `${op_name}.cpp`、`tests/test_${op_name}.py`、`CMakeLists.txt`、`README.md`（见 [CONTRIBUTING.md](https://gitcode.com/cann/ops-nn/blob/f1c5aa3d6f6ef6defab33e4fe6addfab1c0683cb/CONTRIBUTING.md)）。`mops-verify` 的**系统规格**应主要瞄准上述标准算子结构，并兼容 `op_host/arch35/` 与 `op_host/op_tiling/arch35/` 两种 Tiling 组织方式。

### 2.3 各模块核心代码形态（一手核实）

#### 1) Host 侧 `OpDef`（`op_host/${op_name}_def.cpp`）

基于 `ops::OpDef` 子类声明输入、输出、属性及芯片配置，末尾使用 `OP_ADD(OpName)` 注册（见 [aicore_develop_guide.md](https://gitcode.com/cann/ops-nn/blob/5f7181497a04cbae3eddbe3e0fa87d5ae0be5cb5/docs/zh/develop/aicore_develop_guide.md) 与 [PR #497](https://gitcode.com/cann/ops-nn/pull/497/diffs)）：

- 使用 `this->Input(...)` / `this->Output(...)` 声明 `.ParamType(REQUIRED/OPTIONAL)`、`.DataType(...)`、`.Format(...)`；使用 `this->Attr(...)` 声明属性，私有属性使用 `.PrivateAttr(...)`（见 [PR #7496](https://gitcode.com/cann/ops-nn/pull/7496)）。
- 通过 `OpAICoreConfig` 配置动态 Shape/Rank 支持（`DynamicCompileStaticFlag`、`DynamicRankSupportFlag`、`DynamicShapeSupportFlag`），并挂载到 `this->AICore().AddConfig("${soc}", aicoreConfig)`。
- **新规范约束**：禁止再在 `OpAICoreConfig` 中通过 `.ExtendCfgInfo("opFile.value", "..._apt")` 指定 Kernel 入口文件，须改为在 `op_kernel/CMakeLists.txt` 的 `add_kernel_sources(KERNEL_SRC ...)` 中配置（见 [Wiki 算子 kernel 配置项指南](https://gitcode.com/cann/ops-nn/wiki/%E7%AE%97%E5%AD%90kernel%E9%85%8D%E7%BD%AE%E9%A1%B9%E6%8C%87%E5%8D%97) 与 [Issue #2969](https://gitcode.com/cann/ops-nn/issues/2969)）。

#### 2) Host 侧 `InferShape` 与 Graph 侧 `InferDataType`（防重复注册规范）

近期 `ops-nn` 完成了大规模 Infershape/InferDataType 整改（[Issue #7149](https://gitcode.com/cann/ops-nn/issues/7149)、[PR #10951](https://gitcode.com/cann/ops-nn/pull/10951)、[PR #11929](https://gitcode.com/cann/ops-nn/pull/11929)、[PR #12342](https://gitcode.com/cann/ops-nn/pull/12342)、[PR #13757](https://gitcode.com/cann/ops-nn/pull/13757)）：

- **`InferShape`（位于 `op_host/${op_name}_infershape.cpp`）**：
  - 实现 `ge::graphStatus InferShape4X(gert::InferShapeContext* context)`，可复用 `Ops::Base::BroadcastShape` / `Ops::Base::InferShape4Broadcast` 等公共推导接口。
  - 通过 `IMPL_OP_INFERSHAPE(OpType).InferShape(InferShape4X);` 注册。
- **`InferDataType`（新规范位于 `op_graph/${op_name}_graph_infer.cpp`）**：
  - 实现 `ge::graphStatus InferDataType4X(gert::InferDataTypeContext* context)`，调用 `context->GetInputDataType(...)` / `context->SetOutputDataType(...)` 或读取 `context->GetAttrs()` 白名单校验（非法 dtype 返回 `ge::GRAPH_FAILED` 且不改写输出描述符）。
  - 通过 **`IMPL_OP(OpType).InferDataType(InferDataType4X);`** 独立链注册（注意：不存在 `IMPL_OP_INFER_DATA_TYPE` 宏）。
  - **关键去重规则**：若 `op_graph/*_graph_infer.cpp` 已存在 `IMPL_OP(X).InferDataType(...)`，则 `op_host/*_infershape.cpp` 的 `IMPL_OP_INFERSHAPE(X)` 链上**不得**再挂载 `.InferDataType(...)` 或 `.InferOutDataTypeSameWithFirstInput()`，否则会导致重复注册（[PR #13757](https://gitcode.com/cann/ops-nn/pull/13757)）。这正是 `mops-verify` 静态规则可精准拦截的高价值缺陷。

#### 3) Host 侧 `Tiling` 与 `TilingData` / `TilingKey`

据 [aicore_develop_guide.md](https://gitcode.com/cann/ops-nn/blob/5f7181497a04cbae3eddbe3e0fa87d5ae0be5cb5/docs/zh/develop/aicore_develop_guide.md) 核实：

- `op_host/${op_name}_tiling.cpp`：实现 `TilingParse(gert::TilingParseContext*)` 与 `TilingFunc(gert::TilingContext*)`，末尾通过 `IMPL_OP_OPTILING(OpType).Tiling(TilingFunc).TilingParse<CompileInfo>(TilingParse);` 注册；复杂算子常继承 `Ops::NN::Optiling::TilingBaseClass`（见 `index_tiling_common.h`）或自定义 `TilingBase` 模板策略注册表（见 `conv_tiling_templates_registry.h`）。
- `op_kernel/${op_name}_tiling_data.h`：现行 `ops-nn` 要求使用**标准 C++ 结构体**定义 `TilingData`（取代旧式 `BEGIN_TILING_DATA_DEF` / `tiling.set_xxx()`），`op_host` 中通过相对路径 `#include "../op_kernel/${op_name}_tiling_data.h"` 引用，并以 `context->GetTilingData<XxxTilingData>()` 获取指针、`memset_s` 清零后直接给成员赋值。
- `op_kernel/${op_name}_tiling_key.h`：强制采用模板化声明 `ASCENDC_TPL_ARGS_DECL(...)` + `ASCENDC_TPL_SEL(ASCENDC_TPL_ARGS_SEL(...))`（头文件 `"ascendc/host_api/tiling/template_argument.h"`），禁止使用硬编码宏值与运行时 `TILING_KEY_IS()` 分发（[Issue #2969](https://gitcode.com/cann/ops-nn/issues/2969)）。

#### 4) Device 侧 Kernel 入口与算子类（`op_kernel/${op_name}.cpp` & `.h`）

- 核函数为模板函数，带有 `__global__ __aicore__` 修饰：
  - 调用 `REGISTER_TILING_DEFAULT(XxxTilingData);` 与 `GET_TILING_DATA_WITH_STRUCT(XxxTilingData, tilingData, tiling);` 解析 TilingData。
  - 使用 `if constexpr (...)` 在编译期根据模板参数实例化对应 Kernel 算子类，依次执行 `op.Init(...)` 与 `op.Process()`。
- Kernel 算子类典型成员包括：`AscendC::TPipe pipe_`、`AscendC::TQue<QuePosition::VECIN/VECOUT, BUFFER_NUM>`（或 `TBuf`）、`AscendC::GlobalTensor<T>`，标准流水为 `Init` → `Process`（循环调用 `CopyIn` / `Compute` / `CopyOut`）。

#### 5) Graph 侧 `Fusion Pass`（`op_graph/fusion_pass/*_pass.cpp`）

据 [index_put_v2_fusion_pass.cpp](https://gitcode.com/cann/ops-nn/blob/4cde432e145fdf605cffbfa6d859fe5b267ec730/index/index_put_v2/op_graph/fusion_pass/index_put_v2_fusion_pass.cpp)、[Issue #3895](https://gitcode.com/cann/ops-nn/issues/3895)、[PR #6880](https://gitcode.com/cann/ops-nn/pull/6880/diffs)、[PR #8089](https://gitcode.com/cann/ops-nn/pull/8089)、[PR #8765](https://gitcode.com/cann/ops-nn/pull/8765) 核实：

- **新版 GE 融合框架**：继承 `FusionBasePass`（或 `PatternFusionPass`），重写 `Run(GraphPtr&, CustomPassContext&)`，通过 `SubgraphRewriter::Replace(*boundary, *replacement)` 或 `ReplaceGraphBuilder` 改图，并使用 **`REG_FUSION_PASS(MyFusionPass).Stage(CustomPassStage::kAfterInferShape)`** 注册（部分 3510 兼容场景使用 `CustomPassStage::kCompatibleInherited`）。旧式 `DefinePatterns()` + `Fusion()` + `REG_PASS` 已被替代。
- **构建接入强制要求**：`op_graph/CMakeLists.txt` 必须包含 `add_graph_plugin_sources()`（或由父目录 `add_modules_sources()` 间接调用），且源码文件必须符合 `op_graph/*_graph*.cpp` 或 `op_graph/fusion_pass/*_pass.cpp` 的通配规则（见 `cmake/func.cmake:744-750`），否则文件会被静默漏编成为死代码（[PR #8765](https://gitcode.com/cann/ops-nn/pull/8765)）。

---

## 3. `ops-nn` 构建系统、`compile_commands.json` 与 CANN 编译环境

### 3.1 `build.sh` 与 CMake 分层构建架构

根目录 [`build.sh`](https://gitcode.com/cann/ops-nn/blob/16e4f74d1c1b51fbc7a79193e0a44cf9b075222a/build.sh) 是唯一顶层构建入口，在 `${BASE_PATH}/build` 执行 CMake 配置与编译，并将产物输出到 `${BASE_PATH}/build_out`。常用目标如下：

| 命令示例 | CMake 核心开关 | 构建产物 / 作用 |
| --- | --- | --- |
| `bash build.sh --ophost` | `RELEASE_TARGETS` | 编译 Host 侧共享库 `libophost_nn.so`（含 OpDef / InferShape / Tiling）。 |
| `bash build.sh --opapi` | `RELEASE_TARGETS` | 编译 ACLNN 接口库 `libopapi_nn.so`。 |
| `bash build.sh --opgraph` | `RELEASE_TARGETS` | 编译图插件库 `libopgraph_nn.so`（含 `op_graph/*_graph*.cpp` 与 `fusion_pass/*_pass.cpp`）。 |
| `bash build.sh --onnxplugin` / `--tfplugin` | `RELEASE_TARGETS` | 编译 ONNX/TF 图适配插件库。 |
| `bash build.sh --opkernel --soc=<soc> --ops=<op>` | `ENABLE_BINARY=TRUE`, `ASCEND_COMPUTE_UNIT=<soc>` | 调用 `ascendc_impl_gen` → `gen_bin_scripts` → `prepare_binary_compile_<unit>` → `binary`（经 `asc_opc` / `bisheng` 编译 AI Core 核函数二进制）。 |
| `bash build.sh --pkg --soc=<soc> [--ops=...] [--vendor_name=...] [--experimental]` | `ENABLE_PACKAGE=TRUE`, `ENABLE_BINARY=TRUE` | 打包完整自解压 `.run` 安装包（含 Host 库 + Kernel 二进制）；`--jit` 模式则置 `ENABLE_BINARY=FALSE`。 |
| `bash build.sh -u [--ophost\|--opapi\|--opgraph\|--opkernel] [--ops=...]` | `ENABLE_TEST=TRUE`, `OP_*_UT=TRUE` | 编译并执行对应层级的单元测试（支持 `--asan`、`--cov`、`--noexec`）。 |
| `bash build.sh --bisheng_flags=...` | `-DBISHENG_FLAGS=...` | 向毕昇编译器透传附加标志（不可与 `--mssanitizer`、`--oom`、`--dump_cce` 联用，见 [PR #1985](https://gitcode.com/cann/ops-nn/pull/1985/diffs)）。 |

### 3.2 单算子 CMake 注册宏（`cmake/func.cmake`）

根据 [`cmake/func.cmake`](https://gitcode.com/cann/ops-nn/blob/b7243eb3ae62b083ca632ec359145dcfd665b83f/cmake/func.cmake) 一手源码：

1. **`add_modules_sources(...)`**（置于算子根目录 `CMakeLists.txt`）：
   - 参数：`DIR`、`OPTYPE`、`ACLNNTYPE`（`aclnn` / `aclnn_inner` / `aclnn_exclude` / `no_need_aclnn`，与 `OPTYPE` 一一对应）、`DEPENDENCIES`、`COMPUTE_UNIT`、`TILING_DIR`（与 `COMPUTE_UNIT` 一一对应，如 `ascend910b ascend950` ↔ `arch32 arch35`）、`DISABLE_IN_OPP`。
   - 自动收编：`op_api/*.cpp` → `${OPHOST_NAME}_opapi_obj`；`op_host/*_infershape*.cpp` → `${OPHOST_NAME}_infer_obj`；`op_host/*_tiling*.cpp` + `op_host/${tiling_dir}/*_tiling*.cpp` + `op_host/op_tiling/**/*.cpp` → `${OPHOST_NAME}_tiling_obj`；`op_host/${OpType}_def*.cpp` → `${OPHOST_NAME}_opdef_${AclnnType}_obj`；并调用 `add_graph_plugin_sources()`、`add_onnx_plugin_sources()`、`add_tf_plugin_sources()`。
2. **`add_graph_plugin_sources()`**（置于 `op_graph/CMakeLists.txt`）：
   - 当使用已安装 CANN 包构建（`BUILD_WITH_INSTALLED_DEPENDENCY_CANN_PKG`）时，收编 `${SOURCE_DIR}/*_graph*.cpp` 与 `${SOURCE_DIR}/fusion_pass/*_pass.cpp` 至 `${GRAPH_PLUGIN_NAME}_obj`，以及 `*_proto*.h`。
3. **`add_kernel_sources(...)`**（置于 `op_kernel/CMakeLists.txt`，见 [Wiki](https://gitcode.com/cann/ops-nn/wiki/%E7%AE%97%E5%AD%90kernel%E9%85%8D%E7%BD%AE%E9%A1%B9%E6%8C%87%E5%8D%97) 与 `cmake/func.cmake:630-730`）：
   - 参数：`KERNEL_SRC`（缺省 `${op_name}.cpp`）、`COMPUTE_UNITS`（缺省全部 SoC，单 SoC 配置优先级更高）、`SIMPLIFIED_KEY`（缺省 `0`，设为 `None` 则不传 `--simplified_key_mode`）、`AUTO_SYNC`（缺省 `true`，极致性能手动同步时设 `false`）、`IMPL_MODE`（缺省 `high_performance,optional`）、`OPTIONS`（透传给编译器/asc_opc，如 `"--cce-no-dcache-flush"`、`"-DENABLE_CV_COMM_VIA_SSBUF=true"`）。
   - 该宏**不创建 CMake 原生编译目标**，而是将参数写入 CMake 内部缓存列表（`kernel_src_list`、`simplified_key_list`、`impl_mode_list`、`auto_sync_list`、`option_list`），后续由 `scripts/util/const_var.py` / `ascendc_gen_options.py` 生成 `asc_opc` 编译脚本。

### 3.3 CANN 头文件路径与编译宏汇总

构建前需先 `source /usr/local/Ascend/cann/set_env.sh` 注入 `ASCEND_HOME_PATH`（及 `ASCEND_OPP_PATH`）。根据 [`build.sh:131-142`](https://gitcode.com/cann/ops-nn/blob/16e4f74d1c1b51fbc7a79193e0a44cf9b075222a/build.sh) 与 [`cmake/variables.cmake`](https://gitcode.com/cann/ops-nn/blob/816d5d0278fb774c3745afde48436d51824fa455/cmake/variables.cmake)、[`cmake/func.cmake`](https://gitcode.com/cann/ops-nn/blob/a8a023853ddb384aca1beaf10c1da23e3acc7b82/cmake/func.cmake) 核实：

- **关键头文件搜索列表**（优先级经过 [PR #6853](https://gitcode.com/cann/ops-nn/pull/6853) 调整，`${OPBASE_INC_DIRS}` 置顶）：
  - `OP_TILING_INCLUDE`：`${OPBASE_INC_DIRS}`、`${C_SEC_INCLUDE}`、`${PLATFORM_INC_DIRS}`、`${JSON_INCLUDE}`、`${METADEF_INCLUDE_DIRS}`、`${TILINGAPI_INC_DIRS}`、`${NPURUNTIME_INCLUDE_DIRS}`、`${OPS_NN_DIR}`、`${OPS_NN_DIR}/common/inc`、`${OPS_NN_DIR}/common/inc/op_host`、`${ASCEND_DIR}/include`、`${TOP_DIR}/runtime/include/dfx`。
  - `OP_PROTO_INCLUDE`：`${OPBASE_INC_DIRS}`、`${C_SEC_INCLUDE}`、`${PLATFORM_INC_DIRS}`、`${METADEF_INCLUDE_DIRS}`、`${NPURUNTIME_INCLUDE_DIRS}`、`${OPS_NN_DIR}`、`${OPS_NN_DIR}/{matmul,conv,vfusion}`、`${OPS_NN_DIR}/common/inc`、`${ASCEND_DIR}/include`。
  - `GRAPH_PLUGIN` 额外包含：`${OPS_NN_DIR}/common/inc/op_graph`、`${ASCEND_DIR}/include/{external,exe_graph,base/context_builder,ge}`。
  - `build.sh` 导出的基础 CANN 路径：`${ASCEND_HOME_PATH}/include`（含 `/aclnn`、`/graph`、`/external`、`/ge`）、`${ASCEND_HOME_PATH}/${ARCH_INFO}-linux/include`、`${ASCEND_OPP_PATH}/built-in/op_proto/inc`。
- **Host / Graph 侧核心编译宏与选项**（C++17，ONNX 插件为 C++14）：
  - `InferShape`（`${OPHOST_NAME}_infer_obj`）：`-DOPS_UTILS_LOG_SUB_MOD_NAME="OP_PROTO"`、`-DOP_SUBMOD_NAME="OPS_NN"`、`-DLOG_CPP`、`-Dgoogle=ascend_private`、`-fvisibility=hidden`；非测试时加 `-DDISABLE_COMPILE_V1`，测试时加 `-DASCEND_OPSPROTO_UT`。
  - `Tiling`（`${OPHOST_NAME}_tiling_obj`）：`-DOPS_UTILS_LOG_SUB_MOD_NAME="OP_TILING"`、`-DOP_SUBMOD_NAME="OPS_NN"`、`-DLOG_CPP`、`-Dgoogle=ascend_private`、`-fvisibility=hidden`、`-fno-strict-aliasing`；非测试时 `-DDISABLE_COMPILE_V1`，测试时 `-DASCEND_OPTILING_UT`，动态加载 legacy 时 `-DNN_ENABLE_DLOPEN_LEGACY`。
  - `Graph Plugin`（`${GRAPH_PLUGIN_NAME}_obj`）：`-DOPS_UTILS_LOG_SUB_MOD_NAME="GRAPH_PLUGIN"`、`-DLOG_CPP`、`-Dgoogle=ascend_private`、`-fvisibility=hidden`。
- **Device 侧（Kernel）编译器宏与选项**：
  - 由 `asc_opc` 调起 `bisheng`（CCE/AscendC 前端），根据 `--soc_version` 自动注入架构宏 `__NPU_ARCH__`（如 `3510`、`5102`、`2201`）与 `__CCE_AICORE__`、AscendC 类型宏（如 `DTYPE_X1`、`ORIG_DTYPE_X1`、`FORMAT_*`）及 `add_kernel_sources(OPTIONS ...)` 中指定的宏/选项（如 `-DENABLE_CV_COMM_VIA_SSBUF=true`、`-mllvm -cce-aicore-dcci-before-kernel-end=false`、`--cce-no-dcache-flush` 等，见 [PR #1042](https://gitcode.com/cann/ops-nn/pull/1042)、[PR #1043](https://gitcode.com/cann/ops-nn/pull/1043)、[Wiki](https://gitcode.com/cann/ops-nn/wiki/%E7%AE%97%E5%AD%90kernel%E9%85%8D%E7%BD%AE%E9%A1%B9%E6%8C%87%E5%8D%97)）。

### 3.4 `compile_commands.json` 生成方式与局限

1. **现状核实**：检索 [`build.sh`](https://gitcode.com/cann/ops-nn/blob/16e4f74d1c1b51fbc7a79193e0a44cf9b075222a/build.sh) 与 [`cmake/func.cmake`](https://gitcode.com/cann/ops-nn/blob/b7243eb3ae62b083ca632ec359145dcfd665b83f/cmake/func.cmake) 全文，仓库默认**未开启** `CMAKE_EXPORT_COMPILE_COMMANDS`。
2. **生成 Host/Graph/API 编译数据库的方法**：
   - **方法 A（推荐，无侵入环境变量）**：CMake 3.5+ 支持环境变量 `CMAKE_EXPORT_COMPILE_COMMANDS=1`（或直接对 `${BASE_PATH}/build` 执行 `cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON <args> ..`），执行 `CMAKE_EXPORT_COMPILE_COMMANDS=1 bash build.sh --ophost --opapi --opgraph`（或配合 `--ops=<op>`）后，CMake 会在 `build/compile_commands.json` 生成完整 Host 侧编译命令。
   - **方法 B（脚本注入）**：在 `build.sh` 的 `assemble_cmake_args()` 中追加 `CMAKE_ARGS="$CMAKE_ARGS -DCMAKE_EXPORT_COMPILE_COMMANDS=ON"`。
3. **关键局限（Device 侧 Kernel 覆盖缺口）**：
   - 由于 `op_kernel/*.cpp` 不作为 CMake C++ Target 编译，而是通过自定义 target `ascendc_impl_gen` / `gen_bin_scripts` / `binary` 调 `asc_opc` 间接执行 `bisheng`，**`build/compile_commands.json` 中不会包含 `op_kernel/` 源文件的条目**。
   - 针对 `mops-verify` 的静态解析，Kernel 侧需采取组合策略：① 解析 `op_kernel/CMakeLists.txt` 的 `add_kernel_sources(...)` 及 `build/` 下 `gen_bin_scripts` 生成的 `asc_opc` / 选项文件获取 `OPTIONS` 与目标 `soc`；② 合成标准 Clang 兼容编译参数（注入 AscendC 头文件目录、stub/builtin 属性宏如 `__global__`/`__aicore__`/`__gm__`、以及目标 `__NPU_ARCH__` / 特性宏与模拟 `DTYPE_*` 宏）。

---

## 4. `ops-nn` 现有代码规范检查、Lint 脚本与 CI 门禁体系

`ops-nn` 已建立较完备的“本地 pre-commit / pre-push + 远端 CI 门禁 + 文档与规则清单”三层质量体系：

### 4.1 本地格式化与 Pre-commit / Pre-push 钩子

1. **C++ 格式化（[`.clang-format`](https://gitcode.com/cann/ops-nn/blob/5584bb218e954395757a38cd8cf39df8781b1db8/.gitcode/PULL_REQUEST_TEMPLATE.zh-CN.md) & [`scripts/format_cpp.sh`](https://gitcode.com/cann/ops-nn/blob/7b75bfff67a275c7129cc2f30e6e1ca8bb89ae63/scripts/format_cpp.sh)）**：
   - 基于 Google 风格定制：`ColumnLimit: 120`、`IndentWidth: 4`、`UseTab: Never`、`PointerAlignment: Left`、`AfterFunction: true`（函数大括号换行，控制流/类/结构体/枚举同行的 K&R 变体）、`SortIncludes: false`。
   - **专有 AscendC `AttributeMacros` 列表**：`__global__`、`__aicore__`、`__cube__`、`__vector__`、`__mix__`、`__host__`、`__aicpu__`、`__simd_vf__`、`__simt_vf__`、`__gm__`、`__ubuf__`、`__kfc_workspace__`（该清单可直接作为 `mops-verify` 解析 AscendC Kernel 时的宏/属性识别参考）。
   - 执行命令：`bash scripts/format_cpp.sh [目录]` 或 `clang-format -i --style=file <files>`。
2. **Pre-commit 门禁（[`.pre-commit-config.yaml`](https://gitcode.com/cann/ops-nn/blob/1d06c3e09fc8defd42d8e700d9039ebcea7b73aa/.pre-commit-config.yaml)）**：
   - 基础文本/结构检查：`trailing-whitespace`、`end-of-file-fixer`、`check-yaml`、`check-added-large-files`、`check-merge-conflict`、`detect-private-key`、`check-json`（排除 `*_runtime_kb.json`）。
   - 代码与文档 Lint：`clang-format`（v18.1.8，覆盖 `.c/.h/.cpp/.hpp/.asc`）、`ruff-check` / `ruff-format`（Python）、`codespell`（内置 CANN 领域白名单如 `EnQue,CopyIn,tbe,alog` 等）。
   - 开源合规扫描：[`scripts/oat_check.sh`](https://gitcode.com/cann/ops-nn/blob/4f8360f45a5022b33ec2675cb5b1b3dea7d742fe/scripts/oat_check.sh)（基于 `oat-py` 与 `OAT.xml`，仅因非法文件类型和缺失 License 头阻断提交）。
3. **Pre-push 本地编译门禁（[PR #8563](https://gitcode.com/cann/ops-nn/pull/8563)，`scripts/ci/pre_push_build.sh`）**：
   - 根据变更路径智能映射受影响模块（`op_host` / `op_kernel` / `op_api` / `op_graph` / `arch35` / `experimental`），默认快速增量模式，`PRE_PUSH_FULL=1` 100% 复刻 CI 门禁。

### 4.2 静态检查规则库与远端 CI 门禁

1. **CodeArts Check / CodeCheck 规则配置（[`codearts_check_rule_config.md`](https://gitcode.com/cann/ops-nn/blob/3c604f2bda5bbd26178ebfd7fe216383f79eb62b/codearts_check_rule_config.md)）**：
   - 明确列出 22 项 C++ 门禁级/版本级格式与注释规则（`G.CMT.01~04`、`G.FMT.01~17`、`G.NAM.02`），包括版权头（Huawei/Hisilicon）、UTF-8、4 空格缩进、每行单变量声明、行宽 ≤120、预处理 `#` 放行首、类成员顺序、K&R 大括号、文件名与类名一致等。
   - 另配语义静态检查规则（见 [PR #5907](https://gitcode.com/cann/ops-nn/pull/5907)），如 `G.EXP.27-CPP`（操作数类型恰当）、`G.EXP.36-CPP`（控制表达式应为布尔值）、`G.INC.03-CPP`（头文件自包含）等。
2. **模块分类与路由规则（[`classify_rule.yaml`](https://gitcode.com/cann/ops-nn/blob/031423e22cb980843d0e28acbf560acf373084cb/classify_rule.yaml)）**：
   - 登记各算子分类的源码路径、UT 过滤路径及架构子目录（如精确区分 `op_kernel/arch35/` 与 `op_host/op_tiling/arch35/`，见 [PR #6906](https://gitcode.com/cann/ops-nn/pull/6906/discuss)）。
3. **远端 CI 门禁流水线项**（见 [PR #3405](https://gitcode.com/cann/ops-nn/pull/3405)、[PR #4136](https://gitcode.com/cann/ops-nn/pull/4136) 实际流水线回执）：
   - 静态与文档门禁：`codecheck`、`codecheck_style`、`anti_virus`、`Check_Pr`、`StaticCheck_codespell_check`、`StaticCheck_link_validity_check`、`StaticCheck_resource_existence_check`、`StaticCheck_tag_closed_check`、`StaticCheck_markdownlint`。
   - 多平台编译门禁：`Compile_Ascend_X86`、`Compile_Ascend_ARM`、`Compile_Ascend_X86_950`、`Compile_Ascend_ARM_950`、`Compile_Ascend_single`、`Compile_Ascend_experimental` 等。
   - 测试门禁：`UT_Test_ophost`、`UT_Test_opapi`、`UT_Test_kernel`、`UT_Test_opgraph`、`Smoke_*`、`ATK_Test_A2`。
4. **文档与合规约定**：
   - `docs/zh/develop/` 提供 `aicore_develop_guide.md`、`aicpu_develop_guide.md`、`graph_develop_guide.md`、`cross_platform_migration_guide.md`、`torch_extension_develop_guide.md`；
   - 仓库内尚未发现机器可读的“单算子**算子契约**”文件（仅有自然语言 `README.md`、`docs/aclnn*.md`、C++ `*_def.cpp` 与 `*_binary.json`），这正好构成 `mops-verify` 引入显式结构化**算子契约**并进行代码-契约一致性校验的核心价值空白。

---

## 5. `arch5102` 芯片在 `ops-nn` 中的真实体现与代码范式

### 5.1 SoC / `NPU_ARCH` / 目录命名映射（一手源码核实）

综合 [`build.sh:17-20`](https://gitcode.com/cann/ops-nn/blob/16e4f74d1c1b51fbc7a79193e0a44cf9b075222a/build.sh)、[`cmake/func.cmake:1283-1305`](https://gitcode.com/cann/ops-nn/blob/a8a023853ddb384aca1beaf10c1da23e3acc7b82/cmake/func.cmake)、[Wiki 产品与 AI 处理器映射关系](https://gitcode.com/cann/ops-nn/wiki/%E4%BA%A7%E5%93%81%E4%B8%8EAI%E5%A4%84%E7%90%86%E5%99%A8%E6%98%A0%E5%B0%84%E5%85%B3%E7%B3%BB)、[PR #1030](https://gitcode.com/cann/ops-nn/pull/1030/diffs)、[PR #1543](https://gitcode.com/cann/ops-nn/pull/1543/diffs)、[Issue #2991](https://gitcode.com/cann/ops-nn/issues/2991) 与 [PR #4999](https://gitcode.com/cann/ops-nn/pull/4999) 交叉核实：

| `NPU_ARCH` / 枚举 | 编译器宏 `__NPU_ARCH__` | Short SoC (`--soc`) | Long SoC (`map_compute_unit`) | 源码目标目录 (`get_target_dir`) | 对应产品 / 说明 |
| --- | --- | --- | --- | --- | --- |
| **`5102`** (`NpuArch::DAV_5102`) | **`5102`** | **`mc62`**（历史为 `mc62cm12a`，PR #4999 PG 适配改为 `mc62`） | **`mc62cm12aa`** | **`arch35`**（无 `arch5102/` 目录） | **本文核心目标芯片**；Cube-Vector 融合（1:1）+ 定点 Cube→L0C 架构 |
| `3510` (`NpuArch::DAV_3510`) | `3510` | `ascend950`（历史曾用 `ascend910_95`）/ `ascend350` | `ascend950pr_9599` / `ascend350_355e` | `arch35` | Ascend 950PR / 950DT（A5 系列，RegBase 架构） |
| `2201` | `2201` | `ascend910b` / `ascend910_93` | `ascend910b1` / `ascend910_9391` | `arch22` | Atlas A2 / Atlas A3 系列 |
| `2002` | `2002` | `ascend310p` | `ascend310p1` | `arch22` | Atlas 推理系列（Ascend 310P） |
| `3002` | `3002` | `ascend310b` | - | - | Atlas 200I/500 A2（Ascend 310B） |
| `1001` | `1001` | `ascend910` | - | - | Atlas 训练系列（Ascend 910） |

> **关键勘误与澄清**：
> 1. 公开仓中**没有 `arch5102/` 子目录**，亦未直接出现 `arch5102` 字符串作为 CMake/目录标识；实际架构号为 **`5102`**，枚举为 **`NpuArch::DAV_5102`**，编译器宏为 **`__NPU_ARCH__ == 5102`**，SoC 代号为 **`mc62` / `mc62cm12a(a)`**，代码物理存放在 **`arch35/`** 目录体系下（`op_host/arch35/`、`op_host/op_tiling/arch35/`、`op_kernel/arch35/`）。
> 2. `ascend910_95` 是 `Ascend950`（`NpuArch::DAV_3510`）的早期命名（已在 [PR #1543](https://gitcode.com/cann/ops-nn/pull/1543/diffs) 等 PR 中清理），**不等同于 `5102`**，但两者共享 `arch35` 目录与 RegBase 基础设施。

### 5.2 开源 `npu_arch` 整改：从 `5102` 硬编码向语义化能力抽象演进

由于开源合规要求从代码中去除 `5102` 芯片代号暴露（[Issue #3520](https://gitcode.com/cann/ops-nn/issues/3520)、[Issue #4590](https://gitcode.com/cann/ops-nn/issues/4590)），`ops-nn` 正在将 `5102` 的条件分支系统性重构为**能力查询（Host）+ 语义特性宏（Kernel）**，当前仓内处于“新旧并存、向新迁移”的状态：

| 层次 | 存量 / 过渡写法 | 开源整改后推荐范式 | 一手来源 |
| --- | --- | --- | --- |
| **Host 侧 Tiling** | `ascendcPlatform.GetCurNpuArch() == NpuArch::DAV_5102` | 通过平台配置 `cube_vector_combine` 是否为 `fuse` 判断（如 `IsCubeVectorFuseSoc(*platformInfoPtr)`、`opInfo_->isCubeVectorFuse`） | [Issue #4590](https://gitcode.com/cann/ops-nn/issues/4590)、[PR #6506](https://gitcode.com/cann/ops-nn/pull/6506)、[PR #9743](https://gitcode.com/cann/ops-nn/pull/9743) |
| **Kernel 侧条件编译** | `#if defined(__NPU_ARCH__) && (__NPU_ARCH__ == 5102)`（或 `#if (__NPU_ARCH__ == 5102)`） | 引入 `common/inc/op_kernel/macro.h`（或模块局部 `inc/macro.h`），使用正交特性宏（打包阶段定义）：<br>- `__CUBE_VECTOR_FUSION_ONLY__`（Cube/Vector 融合架构）<br>- `__FIXED_POINT_ONLY_CUBE_TO_L0C__`（Cube→L0C 仅定点通路）<br>- `__LUT_SUPPORT__`（查找表指令支持）<br>- `__CUBE_S8S4_S4S4__`（Cube 低比特量化能力） | [PR #6048](https://gitcode.com/cann/ops-nn/pull/6048)、[PR #7678](https://gitcode.com/cann/ops-nn/pull/7678)、[PR #8467](https://gitcode.com/cann/ops-nn/pull/8467) |
| **尚未完全替换的 `5102` 宏点** | L2 Cache 禁用 `SetL2CacheHint`、部分 `tiling_key.h`（如 `IS_A4W4I` 禁用）仍直接使用 `__NPU_ARCH__ == 5102` | 待后续统一收口至特性宏 | [PR #3978](https://gitcode.com/cann/ops-nn/pull/3978/diffs)、[PR #7496](https://gitcode.com/cann/ops-nn/pull/7496) |

### 5.3 Host 侧 `PlatformAscendC` 标准用法与防御性范式

根据 [PR #1680](https://gitcode.com/cann/ops-nn/pull/1680/diffs)、[PR #6506](https://gitcode.com/cann/ops-nn/pull/6506/diffs)、[PR #7339](https://gitcode.com/cann/ops-nn/pull/7339/diffs)、[PR #9143](https://gitcode.com/cann/ops-nn/pull/9143/diffs) 与 [`index_tiling_common.h`](https://gitcode.com/cann/ops-nn/blob/53c7d75a623943e234ec9f01050c7774171fb191/index/index/op_host/arch35/index_tiling_common.h)，在 `arch35`（含 `DAV_5102`）中 `PlatformAscendC` 的标准写法为：

1. **架构识别从 `GetSocVersion()` 迁移到 `GetCurNpuArch()`**（或能力查询）：
   - 旧式 `GetSocVersion()` + `socConvertMap` 字符串表无法区分 `DAV_5102` 等新架构，已废弃（[PR #1680](https://gitcode.com/cann/ops-nn/pull/1680/diffs)、[PR #6506](https://gitcode.com/cann/ops-nn/pull/6506)）。
   - 标准查询：`auto ascendcPlatform = platform_ascendc::PlatformAscendC(platformInfo);` → `auto arch = ascendcPlatform.GetCurNpuArch();`（若等于 `NpuArch::DAV_RESV` 需报错返回 `ge::GRAPH_FAILED`）。
2. **硬件资源动态查询与强校验（禁止硬编码核数/UB 大小）**：
   - 核数：`ascendcPlatform.GetCoreNumAiv()`、`ascendcPlatform.GetCoreNumAic()`。
   - 多级片上/片外存储：`ascendcPlatform.GetCoreMemSize(platform_ascendc::CoreMemType::UB / L1 / L2 / L0_A / L0_B / L0_C, size)`。
   - **必做防御校验**：对 `platformInfo` 使用 `OP_CHECK_NULL_WITH_CONTEXT`；对 `numBlocks <= 0`、`ubSize <= 0` 立即报错返回 `ge::GRAPH_FAILED`；且当 `GetCompileInfo()` 在 PTA 等路径下可能为空时，应实现 `GetPlatformInfoFallback` 兜底从 `context->GetPlatformInfo()` 获取（[PR #7339](https://gitcode.com/cann/ops-nn/pull/7339/diffs)）。
3. **UB 容量扣减 DCache 与向上对齐**：
   - `arch35` 下 Tiling 计算可用 UB 时需校验 `ubSize > DCACHE_SIZE` 并扣减：`int64_t ubSizeActual = ubSize - DCACHE_SIZE;`（[PR #7339](https://gitcode.com/cann/ops-nn/pull/7339/diffs)）。
   - UB 缓冲区尺寸计算须使用向上对齐 `Ops::Base::CeilAlign` 而非向下对齐 `FloorAlign`，防止缓冲区不足引发越界（[PR #1043](https://gitcode.com/cann/ops-nn/pull/1043)）。
4. **融合核 Workspace 裁剪**：
   - 在 Cube-Vector 融合场景（`opInfo_->isCubeVectorFuse` 或 `IsCubeVectorFuseSoc(*platformInfoPtr)`），Host 侧 `GetWorkspaceSize()` 将 `workspaces[0]` 置为 `0`，省去传统分离核最小 16MB 的 GM workspace 申请（[PR #9743](https://gitcode.com/cann/ops-nn/pull/9743)）。

### 5.4 Device 侧 `5102` 典型算子类、同步、UB、L0C 与 L2 写法差异

基于 [PR #1247](https://gitcode.com/cann/ops-nn/pull/1247/diffs)、[PR #2396](https://gitcode.com/cann/ops-nn/pull/2396/diffs)、[PR #3978](https://gitcode.com/cann/ops-nn/pull/3978/diffs)、[PR #7496](https://gitcode.com/cann/ops-nn/pull/7496)、[PR #7678](https://gitcode.com/cann/ops-nn/pull/7678) 与 [PR #9743](https://gitcode.com/cann/ops-nn/pull/9743) 的真实源码 diff，归纳 `5102` 与 `DAV_3510` / A2 / A3 在 Kernel 层的六大核心范式差异：

| 维度 | 常规分离核（A2/A3 / `DAV_3510`） | `5102`（`__CUBE_VECTOR_FUSION_ONLY__` / `__FIXED_POINT_ONLY_CUBE_TO_L0C__`） | 典型静态校验关注点 |
| --- | --- | --- | --- |
| **核配比与角色宏** | AIV:AIC = 2:1（`MULTIPLE_AIV_TO_AIC = 2`）；用 `if ASCEND_IS_AIC` / `if ASCEND_IS_AIV` | **1:1 Cube-Vector 融合核**（`MULTIPLE_AIV_TO_AIC = 1`）；使用 `ASCEND_IS_AIC_SCALAR`、`ASCEND_IS_AIV_SHOULD_RETURN` | 融合核中错误沿用 2:1 核索引切分或未做 `ASCEND_IS_AIV` 兼容 |
| **Cube-Vector 同步原语** | `CrossCoreSetFlag<SYNC_MODE0/2, PIPE_MTE3>(...)` / `CrossCoreWaitFlag<SYNC_MODE2, PIPE_MTE2>(...)` 及 `AIC_SYNC_AIV_MODE_4` | **不支持 `AIC_SYNC_AIV_MODE_4` 与常规分离核 `SYNC_MODE2` 跨核同步**；核间用 `ffts_cross_core_sync(PIPE_MTE3, ...)` + `wait_flag_dev(PIPE_MTE3, ...)`，核内 Cube/Vector 流水用 **`AscendC::TQueSync<PIPE_MTE3, PIPE_MTE2>`**（`sync.SetFlag((event_t)flag)` / `sync.WaitFlag((event_t)flag)`） | 5102 路径误用未定义的 `AIC_SYNC_AIV_MODE_4` 或漏配 `SetFlag`/`WaitFlag` |
| **Cube→L0C 数据类型与 Fixpipe** | L0C 累加/清零缓冲区支持 `float`，调用 `AscendC::Fixpipe<yType, float, CFG_NZ/CFG_ROW_MAJOR>` | **定点 L0C 通路**：`LocalTensor<int32_t>`、`AscendC::Fixpipe<yType, int32_t, CFG_NZ/CFG_ROW_MAJOR>`、`DTYPE_BIAS = int32_t`、配置 `fixShiftVal` / `SetFixPipeQuantVal` | 5102 分支遗漏 `int32_t` 特化或将无条件字段（如 `reluEn`）误放入 `#if __FIXED_POINT_ONLY_CUBE_TO_L0C__` 内（见 PR #7678 修复案例） |
| **低比特 TilingKey 裁剪** | 支持 `ORIG_DTYPE_X1 == DT_INT4 && ORIG_DTYPE_X2 == DT_INT4`（`IS_A4W4I`）等组合 | `quant_batch_matmul_v3_apt_tiling_key.h` 在 `5102` 下显式排除 `IS_A4W4I`（避免写溢出，PR #3978）；另由 `__CUBE_S8S4_S4S4__` 控制 S8S4/S4S4 路径 | TilingKey 模板实例化组合与目标架构能力不匹配 |
| **L2 Cache 策略控制** | 默认走 L2 缓存 | 矩阵乘系列算子在 `#if defined(__NPU_ARCH__) && (__NPU_ARCH__ == 5102)` 下根据 Tiling 写入的 `L2CacheMode`，在 `UpdateGlobalAddr` 中调用 `aGlobal_.SetL2CacheHint(AscendC::CacheMode::CACHE_MODE_DISABLE)` / `bGlobal_.SetL2CacheHint(...)`（PR #7496） | `SetL2CacheHint` 未受架构宏保护或与 Tiling 私有属性 `enable_uncache` 不一致 |
| **Workspace 初始化** | 早期常显式检查 `workspace == nullptr` 并调 `SetSysWorkspace`/`GetUserWorkspace` | AscendC 框架新规范指出 kernel 侧无需显式申请/初始化系统 workspace（直接使用 `workspace` 即可），融合核去掉无效空指针早退可省 500~600 cycle scalar 开销（PR #9743） | Host 侧置 `workspaces[0] = 0` 而 Kernel 侧仍强制 `if (workspace == nullptr) return;` 导致算子静默不执行 |

---

## 6. 对 `mops-verify` 系统规格与算子契约的设计启示

结合上述一手调研事实，直接映射到 `mops-verify` 后续架构设计：

1. **目录与构建结构规则（无编译依赖的轻量确定性检查）**：
   - 校验标准目录规范：`op_api/` 位于算子根目录而非 `op_host/op_api/`；`op_kernel/CMakeLists.txt` 使用 `add_kernel_sources` 且禁用废弃的 `ascendc_config.json` / `*_simplified_key.ini` / `ExtendCfgInfo("opFile.value", ...)`；存在 `op_graph/*.cpp` 时必须确保 `op_graph/CMakeLists.txt` 调用 `add_graph_plugin_sources()` 且文件名满足 `*_graph*.cpp` / `fusion_pass/*_pass.cpp` 通配，防止静默漏编。
2. **契约驱动的跨层一致性校验（面向算子契约）**：
   - 将**算子契约**中的输入/输出名称、必选/可选性、支持 dtype/format、属性名及默认值、融合模式与 `op_host/*_def.cpp`（`OpDef`）、`op_host/*_infershape.cpp`（`IMPL_OP_INFERSHAPE`）、`op_graph/*_graph_infer.cpp`（`IMPL_OP(...).InferDataType`）、`op_graph/*_proto.h`（`REG_OP`）及 `op_graph/fusion_pass/*_pass.cpp`（`REG_FUSION_PASS`）进行静态比对。
   - 特别增加**`InferDataType` 重复注册检测**（`op_graph` 与 `op_host` 不可同时注册）与 **TilingKey 模板化合规检测**（禁止 `TILING_KEY_IS` 硬编码宏，要求 `ASCENDC_TPL_ARGS_DECL` + `if constexpr`）。
3. **Host / Device 异构静态分析管线（面向系统规格）**：
   - Host/Graph/API 侧支持直接消费 `CMAKE_EXPORT_COMPILE_COMMANDS=1` 产出的 `build/compile_commands.json`；
   - Device 侧（`op_kernel/`）不依赖 `compile_commands.json` 原生条目，而由 `mops-verify` 结合 `add_kernel_sources()` 配置与 CANN 头文件/AscendC 属性宏清单合成虚拟编译单元参数，并支持按目标架构多配置展开预处理（例如 `5102` 需同时支持旧宏 `-D__NPU_ARCH__=5102` 与整改后特性宏 `-D__CUBE_VECTOR_FUSION_ONLY__=1 -D__FIXED_POINT_ONLY_CUBE_TO_L0C__=1`）。
4. **`5102` / `arch35` 专属静态缺陷模式**：
   - Host 侧：`PlatformAscendC` 替代硬编码核数/UB 尺寸、`platformInfo` 判空、`numBlocks`/`ubSize > 0` 校验、`DCACHE_SIZE` 扣减、避免 `DAV_5102` 路径遗漏或硬编码 `SocVersion`、`workspaces[0] = 0` 与 Kernel 侧 `workspace == nullptr` 提前返回的跨层冲突。
   - Device 侧：禁止在 `5102` / `__CUBE_VECTOR_FUSION_ONLY__` 分支使用 `AIC_SYNC_AIV_MODE_4` 等分离核同步原语；检查 `TQueSync` 的 `SetFlag`/`WaitFlag` 配对；检查 `__FIXED_POINT_ONLY_CUBE_TO_L0C__` 分支下 `Fixpipe` 累加类型（`int32_t`）及公共赋值不被误包在宏分支内；提示将裸 `__NPU_ARCH__ == 5102` 迁移为 `common/inc/op_kernel/macro.h` 语义宏。

---

## 7. 一手来源索引

- 仓库与总览：`https://gitcode.com/cann/ops-nn`（镜像 `https://github.com/hicann/ops-nn`）、[docs/zh/context/quick_install.md](https://gitcode.com/cann/ops-nn/blob/9.0.0-beta.2/docs/zh/context/quick_install.md)、[examples/](https://gitcode.com/cann/ops-nn/tree/dd9eec7be8279873b2d1a55b368a61725b70c217/examples)
- 开发指南与规范：[CONTRIBUTING.md](https://gitcode.com/cann/ops-nn/blob/f1c5aa3d6f6ef6defab33e4fe6addfab1c0683cb/CONTRIBUTING.md)、[docs/zh/develop/aicore_develop_guide.md](https://gitcode.com/cann/ops-nn/blob/5f7181497a04cbae3eddbe3e0fa87d5ae0be5cb5/docs/zh/develop/aicore_develop_guide.md)、[docs/zh/develop/cross_platform_migration_guide.md](https://gitcode.com/cann/ops-nn/pull/3405)、[Wiki: 算子 kernel 配置项指南](https://gitcode.com/cann/ops-nn/wiki/%E7%AE%97%E5%AD%90kernel%E9%85%8D%E7%BD%AE%E9%A1%B9%E6%8C%87%E5%8D%97)、[Wiki: 产品与 AI 处理器映射关系](https://gitcode.com/cann/ops-nn/wiki/%E4%BA%A7%E5%93%81%E4%B8%8EAI%E5%A4%84%E7%90%86%E5%99%A8%E6%98%A0%E5%B0%84%E5%85%B3%E7%B3%BB)
- 构建系统源码：[build.sh](https://gitcode.com/cann/ops-nn/blob/16e4f74d1c1b51fbc7a79193e0a44cf9b075222a/build.sh)、[cmake/func.cmake](https://gitcode.com/cann/ops-nn/blob/a8a023853ddb384aca1beaf10c1da23e3acc7b82/cmake/func.cmake)、[cmake/variables.cmake](https://gitcode.com/cann/ops-nn/blob/816d5d0278fb774c3745afde48436d51824fa455/cmake/variables.cmake)、[cmake/ut.cmake](https://gitcode.com/cann/ops-nn/blob/da5f1c326c873b4814b5d231b3e94a5c50b9dc09/cmake/ut.cmake)、[scripts/util/const_var.py](https://gitcode.com/cann/ops-nn/blob/279a9e20131311d447a35529af79507861b4e650/scripts/util/const_var.py)、[PR #1985](https://gitcode.com/cann/ops-nn/pull/1985/diffs)、[PR #6853](https://gitcode.com/cann/ops-nn/pull/6853)
- 规范与 CI 门禁：[codearts_check_rule_config.md](https://gitcode.com/cann/ops-nn/blob/3c604f2bda5bbd26178ebfd7fe216383f79eb62b/codearts_check_rule_config.md)、[.pre-commit-config.yaml](https://gitcode.com/cann/ops-nn/blob/1d06c3e09fc8defd42d8e700d9039ebcea7b73aa/.pre-commit-config.yaml)、[scripts/format_cpp.sh](https://gitcode.com/cann/ops-nn/blob/7b75bfff67a275c7129cc2f30e6e1ca8bb89ae63/scripts/format_cpp.sh)、[scripts/oat_check.sh](https://gitcode.com/cann/ops-nn/blob/4f8360f45a5022b33ec2675cb5b1b3dea7d742fe/scripts/oat_check.sh)、[classify_rule.yaml](https://gitcode.com/cann/ops-nn/blob/031423e22cb980843d0e28acbf560acf373084cb/classify_rule.yaml)、[PR #8563](https://gitcode.com/cann/ops-nn/pull/8563)、[Issue #2969](https://gitcode.com/cann/ops-nn/issues/2969)
- 图模式 / InferDataType / Fusion Pass：[index_put_v2_fusion_pass.cpp](https://gitcode.com/cann/ops-nn/blob/4cde432e145fdf605cffbfa6d859fe5b267ec730/index/index_put_v2/op_graph/fusion_pass/index_put_v2_fusion_pass.cpp)、[Issue #3895](https://gitcode.com/cann/ops-nn/issues/3895)、[Issue #7149](https://gitcode.com/cann/ops-nn/issues/7149)、[PR #6880](https://gitcode.com/cann/ops-nn/pull/6880/diffs)、[PR #8089](https://gitcode.com/cann/ops-nn/pull/8089)、[PR #8765](https://gitcode.com/cann/ops-nn/pull/8765)、[PR #10951](https://gitcode.com/cann/ops-nn/pull/10951)、[PR #11929](https://gitcode.com/cann/ops-nn/pull/11929)、[PR #12342](https://gitcode.com/cann/ops-nn/pull/12342)、[PR #13757](https://gitcode.com/cann/ops-nn/pull/13757)
- `5102` / `DAV_5102` / `mc62` 与 `arch35` 适配：[PR #883](https://gitcode.com/cann/ops-nn/pull/883)、[PR #1030](https://gitcode.com/cann/ops-nn/pull/1030/diffs)、[PR #1042](https://gitcode.com/cann/ops-nn/pull/1042)、[PR #1043](https://gitcode.com/cann/ops-nn/pull/1043)、[PR #1247](https://gitcode.com/cann/ops-nn/pull/1247/diffs)、[PR #1543](https://gitcode.com/cann/ops-nn/pull/1543/diffs)、[PR #1680](https://gitcode.com/cann/ops-nn/pull/1680/diffs)、[PR #2396](https://gitcode.com/cann/ops-nn/pull/2396/diffs)、[Issue #2991](https://gitcode.com/cann/ops-nn/issues/2991)、[PR #3978](https://gitcode.com/cann/ops-nn/pull/3978/diffs)、[Issue #4590](https://gitcode.com/cann/ops-nn/issues/4590)、[PR #4999](https://gitcode.com/cann/ops-nn/pull/4999)、[PR #6048](https://gitcode.com/cann/ops-nn/pull/6048)、[PR #6506](https://gitcode.com/cann/ops-nn/pull/6506/diffs)、[PR #7339](https://gitcode.com/cann/ops-nn/pull/7339/diffs)、[PR #7496](https://gitcode.com/cann/ops-nn/pull/7496)、[PR #7678](https://gitcode.com/cann/ops-nn/pull/7678)、[PR #8467](https://gitcode.com/cann/ops-nn/pull/8467)、[PR #9143](https://gitcode.com/cann/ops-nn/pull/9143/diffs)、[PR #9743](https://gitcode.com/cann/ops-nn/pull/9743)
