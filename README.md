# TopMatclaw

TopMatclaw 是一个基于 `IronClaw` 演化出来、对接 `TopMatStudio` 专业级材料计算平台的新一代 AI 驱动材料研发工具。它延续了 `IronClaw` 的安全优先、可扩展、多通道与本地优先架构，同时聚焦材料研发流程、本地化部署、离线计算，以及与企业内部研发工具链的集成。

如果把 `OpenClaw` 或 `IronClaw` 理解为通用、安全、可扩展的个人 AI 助手底座，那么 `TopMatclaw` 就是在这套底座上，为材料研发与热力学计算工作流做出的行业化实现。

## 项目定位

TopMatclaw 是构建一个真正可用于材料研发场景的垂直 AI 助手。它应当同时具备以下特征：

- 懂材料计算：围绕 `TopMatStudio` 的专业能力组织输入与结果处理，支持 CALPHAD 数据库、相图计算与相场模拟等核心研发场景。
- 内建了 `topmat` WASM 工具，用于对接 `TopMatStudio` 异步任务接口。目前支持的计算任务包括：二元相图、三元体系、点计算、线计算、热力学性质、Scheil 凝固、沸点计算等。
- 懂研发流程：不仅能发起单次计算，还能串联任务准备、参数确认、结果回读、记录沉淀与后续分析。
- 懂安全边界：继承 `IronClaw` 的沙箱、凭据保护、最小权限与防注入设计。
- 懂企业集成：可以通过 `WASM Tool`、`MCP`、Web Gateway、脚本与服务化方式接入已有系统。


## 核心能力

### 1. 继承自 IronClaw 的底座能力

TopMatclaw 直接复用了 `IronClaw` 的核心架构能力：

- 多通道接入：CLI、HTTP、Web Gateway、WASM Channel。
- 本地优先配置与数据管理。
- MCP 扩展能力，可挂接外部工具服务。
- WASM Tool 沙箱执行与能力声明。
- 任务调度、后台 Routine、心跳执行与日志观测。
- 提示注入防护、凭据隔离、最小权限访问控制。
- 兼容 PostgreSQL 与 libSQL 两种持久化后端。

TopMatclaw 不只是一个“会调用某个材料 API 的脚本”，而是一套可持续扩展的 AI Agent 运行底座。

### 2. 面向 TopMatStudio 的专用能力

当前仓库中的 `tools-src/topmat` 提供了一个专门的 WASM 工具，用于封装 `TopMatStudio` 的异步任务接口。它的特点是：

- 使用统一的 `task_type + task_params` 任务描述方式。
- 支持以下动作：
  - `create_task`
  - `get_task`
  - `get_results`
  - `run_and_wait`
- 已声明对 TopMaqt 接口的访问权限。
- 当前版本已经整合 `TopMatStudio` 服务地址与认证上下文，用户需要使用 `topmatclaw onboard` 命令完成首次配置。

该工具已经覆盖典型材料热力学计算任务，例如：

- 二元相图
- 三元体系计算
- 点计算
- 线计算
- 热力学性质计算
- Scheil 凝固
- 沸点计算


## 适用场景

TopMatclaw 适合以下几类使用方式：

- 作为本地研发助手，帮研究人员组织 TopMatStudio 任务输入与结果读取。
- 作为企业研发中台的一部分，通过 MCP 或 WASM Tool 集成内外部系统。
- 作为自动化流程节点，在 Routine 或后台任务中定时执行材料计算与结果检查。

## 快速开始

### 环境要求

建议至少具备以下环境：

- Rust `1.92` 或更高版本
- Rust 工具链
- Cargo
- `cargo component`
- `wasm32-wasip1` 相关目标与组件构建环境
- 可用的 LLM 配置
- PostgreSQL 或 libSQL 之一
- 如需使用 TopMat 计算能力，还需要编译并安装 `topmat` WASM 工具

建议提前查看：

- `.env.example`
- `topmatclaw onboard`

如果你只是要在本地开发和验证功能，优先使用仓库内脚本或 `cargo run -- ...` 形式，不需要先把 `topmatclaw` 安装到系统 `PATH`。


## 首次配置

TopMatclaw 延续了 `IronClaw` 的 onboarding 机制。首次使用建议运行：

```bash
topmatclaw onboard
```

你可以在向导中完成以下事项：

- 选择数据库后端
- 配置密钥与安全存储
- 选择 LLM Provider 与模型
- 启用网关与其他通道
- 调整基础运行参数

如果只是修改部分配置，也可以使用：

```bash
topmatclaw onboard --provider-only
topmatclaw onboard --channels-only
topmatclaw onboard --quick
```

## TopMat 工具接入

### 1. 构建 TopMat WASM 工具

进入工具目录后执行：

```bash
cd tools-src/topmat
cargo component build --release
```

如果本机尚未安装组件工具链，请先补齐相应环境，例如：

```bash
rustup target add wasm32-wasip1
cargo install cargo-component
```

构建产物通常位于：

```text
tools-src/topmat/target/wasm32-wasip1/release/topmat_tool.wasm
```

### 2. 安装工具到 TopMatclaw

在仓库根目录执行：

```bash
topmatclaw tool install tools-src/topmat/target/wasm32-wasip1/release/topmat_tool.wasm --name topmat --capabilities tools-src/topmat/topmat-tool.capabilities.json
```

安装成功后，可以用以下命令确认：

```bash
topmatclaw tool list
topmatclaw tool info topmat
```

## 命令行能力概览

当前 `topmatclaw` 已支持一批实用子命令：

- `topmatclaw run`
  - 启动 Agent 主循环。
- `topmatclaw onboard`
  - 首次初始化或重新配置。
- `topmatclaw config`
  - 查看与修改配置。
- `topmatclaw tool`
  - 安装、查看、删除和配置 WASM 工具。
- `topmatclaw mcp`
  - 管理 MCP 服务器。
- `topmatclaw channels`
  - 查看通道配置。
- `topmatclaw routines`
  - 管理定时或事件驱动任务。
- `topmatclaw service`
  - 管理系统服务。
- `topmatclaw doctor`
  - 运行诊断。
- `topmatclaw status`
  - 查看健康状态。
- `topmatclaw logs`
  - 查看网关日志。

查看完整帮助：

```bash
topmatclaw --help
topmatclaw tool --help
topmatclaw mcp --help
```

## 推荐工作流

一个面向材料研发的典型本地工作流可以是：

1. 运行 `topmatclaw onboard` 完成基础配置。
2. 构建并安装 `topmat` WASM 工具。
3. 启动 `topmatclaw run` 或 Web Gateway。
4. 通过自然语言或结构化输入描述计算需求。
5. 由 Agent 调用 `topmat` 工具创建任务、轮询状态并回收结果。
6. 结合 Memory、Routine、日志与后续工具完成结果沉淀和分析。

## TopMatclaw 与 IronClaw 的关系

可以把两者理解为“底座”与“行业实现”的关系：

- `IronClaw`
  - 强调安全、可扩展、通用 Agent 架构。
- `TopMatclaw`
  - 在这套架构上聚焦材料科学、热力学计算与企业研发场景。
