# ADR-0002：采用布局无关内核与仓级 `.mops-verify.yaml` 适配器

- **Status**: accepted

我们决定 `mops-verify` 内核不硬编码或预设昇腾开源 `ops-nn` 的目录层级与 CMake 宏约定（如 `${op_class}/${op_name}/`、`add_modules_sources`、`add_kernel_sources`）；改为在目标算子仓根目录通过声明式 `.mops-verify.yaml` 适配器描述跨目录源码发现规则、Device Kernel 通用编译参数合成规则、`compile_commands.json` 路径及**算子契约**位置模板，由 `--op <OpType>` 驱动并结合 `compile_commands.json`、通用 CMake 解析与源码注册符号完成算子文件聚合。

## Considered Options

- **硬编码 `ops-nn` 目录与 CMake 宏规范**：实现最简单，但实际业务算子仓基本为自定义布局且单算子源码常分散在多个目录中，硬编码会导致工具无法在真实业务仓落地。
- **零配置纯符号全仓扫描**：无需维护仓级配置，但面对自定义 CMake 包装宏或特殊 Device Kernel `-I`/`-D` 编译参数时无法确定性合成 Clang 解析上下文。
- **在每个算子契约中手工穷举所有源码文件路径**：确定性高，但每次增删重构文件都需人工同步清单，且难以发现源码未挂入构建系统的静默漏编问题。

## Consequences

- `mops-verify` 需在**系统规格**中定义仓级 `.mops-verify.yaml` 适配器 Schema 与确定性发现/回显语义（在 JSON `target.discovered_files` 中全量回显归属文件，歧义或缺失直接以退出码 `3` 阻断）。
- Host/Graph 侧继续强依赖 `compile_commands.json`；Device Kernel 侧脱离对 `ops-nn` 专有宏的耦合，转而基于 `.mops-verify.yaml` + `$ASCEND_HOME_PATH` + **芯片画像**确定性合成编译参数。
- 后续 Stage 1~3 结构与构建校验规则须基于“逻辑模块角色（Host/Kernel/Graph/API）”而非固定物理路径编写。
