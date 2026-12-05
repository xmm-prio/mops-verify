# ADR-0004：采用独立子进程 C++ Clang 抽取器、规范 JSON Fact IR 与纯 Python 双层规则运行时

- **Status**: accepted

我们决定将 `mops-verify` 划分为双进程边界：由独立的 C++ Clang LibTooling 可执行文件（`mops-ir-extractor`）直连真实 CANN 头文件并注入最小 CCE 语义保留宏，完成 Host/Device 异构解析与受控**分发变体**实例化，输出带严格 JSON Schema 校验的规范 JSON **统一事实中间表示（Fact IR）**；全部 Stage 1~6 校验、受限声明式 YAML 查询 DSL、Python **规则插件**及进程内确定性 `z3-solver`（锁定 `rlimit` 与 `random_seed=0`）统一运行在纯 Python 规则引擎中，并对仓级 Python 插件施加只读冻结视图与加载期 AST 非确定性导入守卫。

## Considered Options

- **通过 `pybind11` 将 Clang LibTooling 进程内嵌入 Python**：可省去一次 JSON 序列化，但 LLVM/Clang 在解析畸形模板或异常头文件时的内部崩溃（SIGSEGV/abort）会直接击穿主进程，破坏“全退出码 `0..4` 始终输出合法结构化 JSON”的 CLI 契约。
- **采用 `libclang`（Python C API 绑定）替代 C++ Clang LibTooling**：无需维护独立 C++ 前端，但 `libclang` 缺失完整模板实例化 AST、Clang CFG 基本块与结构体逐字段字节布局，无法支撑 Stage 4~6 静态证明。
- **使用 Rust 重写规则主引擎（配 WASM/Starlark 插件）或将 Stage 4~6 重分析下沉至 C++ 内核**：在全仓并发批量扫描场景吞吐更高，但会引入三语言技术栈或多端 Schema 同步负担，并提高算子开发者基于 AscendC Python 生态扩展自定义规则的门槛；单算子门禁的主要耗时集中在 Clang 解析与 Z3 C++ 求解本身。
- **允许声明式 YAML 内嵌通用脚本/`eval` 或放开 Python 插件自由 I/O**：能略微提升写法自由度，但极易引入时间、随机性、环境变量或原地修改 Fact IR 等副作用，破坏字节级 `sha256` 可复现性与规则顺序无关性。

## Consequences

- Clang 前端崩溃或抽取器输出不合 `ir_schema_version` Schema 时，Python 主控层可 100% 捕获并输出带结构化 `error` 的退出码 `4`（`INTERNAL ERROR`）JSON。
- 规范 JSON **统一事实中间表示**同时作为双层规则引擎的唯一只读输入与 `mops-verify dump-ir` 的原生输出，零转换开销且具备版本化演进边界（`MAJOR.MINOR`）。
- 团队仅需维护 C++（稳定解析内核）与 Python（规则引擎、Z3 建模与插件 SDK）两套语言，约 60%~75% 的静态结构与合规规则可通过无脚本 YAML 声明式新增，剩余复杂数据流与符号规则通过确定性受控 Python 插件扩展，均无需重编 C++。
