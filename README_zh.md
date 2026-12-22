> [!WARNING]
> **开发中，尚未达到生产就绪状态。**
>
> 本项目仍在积极开发中，功能和架构尚未完全定型。目前仅供开发与参考使用，
> **请勿在生产环境中使用，也不要将其用于实际业务负载。**
>
> [!NOTE]
> **从 [agent-playbook](https://github.com/lhp0630/agent-playbook) 演进而来**
>
> `rcopilot` 是 `agent-playbook` 的后续项目。从最初的探索性实现出发，
> 本项目重新设计了整体架构，并转向构建完整 Agent 应用的新方向。
>
> 两个项目的架构已存在较大差异，数据和配置并不直接兼容。
> 旧项目的架构不应被视为本项目的实现蓝图。

[English](README.md)

## Overview

RubiksCopilot（`rcopilot`）是一个以 Agent 为核心的应用项目，旨在将 AI 对话、
智能体、个人工作空间与资料管理整合到统一的工作环境中。

Agent 不仅能够通过对话理解和处理任务，还可以借助 Workspace 访问用户文件、
执行脚本和代码，并将任务产物保存到用户自己的数据空间。

项目目前仍处于积极开发阶段，具体功能和实现细节可能继续调整。

## Features

项目围绕以下能力展开，具体可用程度以当前代码实现为准：

- **Agent 对话与任务执行**：通过对话与智能体交互，由 Agent 编排工具完成任务。
- **自定义 Subagents**：通过 Markdown 格式的 Subagent Spec 定义专用智能体。
- **个人工作空间**：为 Agent 提供统一的用户文件访问与工作空间操作入口。
- **脚本与代码执行**：通过隔离的 Sandbox 环境运行命令、脚本和代码。
- **资料与文件管理**：集中管理用户资料、Subagent Specs、个性化配置和会话产物。

## Architecture

RubiksCopilot 的架构分为应用视图、技术视图和脚本执行视图。
应用视图介绍主要组成部分及其关系；技术视图说明前后端与 Agent 层如何协作；
脚本执行视图进一步展开 Agent 使用 Workspace 执行技能脚本的过程。

### Application Overview

应用由对话、智能体、用户工作空间和资料库组成，并依赖 S3 Storage 与 OpenSandbox 提供持久化存储和隔离执行能力。

Workspace 是 Agent 操作用户数据和执行任务的统一入口：它通过 S3 Storage 访问用户文件，
并使用 OpenSandbox 执行脚本、代码和文件处理任务。Sandbox 挂载用户目录后，
可以在隔离环境中访问已有文件，并将生成的文件写回持久化存储。

```mermaid
flowchart TB
    subgraph APP["RubiksCopilot"]
        direction LR
        CHAT["对话"]
        AGENT["智能体"]
        WORKSPACE["用户工作空间"]
        LIBRARY["资料库"]
    end

    subgraph INFRA["基础设施"]
        direction LR
        SANDBOX["OpenSandbox"]
        STORAGE["S3 Storage"]
    end

    CHAT <-->|"任务交互"| AGENT
    AGENT <-->|"工作空间操作"| WORKSPACE

    WORKSPACE <-->|"文件读写"| STORAGE
    WORKSPACE -->|"脚本执行 · 代码执行 · 文件处理"| SANDBOX

    LIBRARY <-->|"资料管理"| STORAGE
    STORAGE -->|"挂载用户目录"| SANDBOX
```

### Technical Architecture

前端基于 React 和 CopilotKit React SDK 构建，负责应用界面、Agent 状态和工具交互。
后端基于 FastAPI，提供 CopilotKit 协议适配，并通过 Pydantic AI 执行 Agent 任务。

CopilotKit Protocol Adapter 负责接收和分发前端请求；AgentChat 管理执行编排与运行生命周期；
AGUIAdapter 将 Agent 执行过程转换为 AG-UI 事件，并通过 SSE 输出。

```mermaid
flowchart TB
    subgraph FE["Frontend · React"]
        UI["Application UI<br/>Sidebar · Chat · Workspace · Files"]
        CK["CopilotKit React SDK<br/>Hooks · Agent State · Tool Interaction"]
        UI <--> CK
    end

    subgraph BE["Backend · FastAPI"]
        API["CopilotKit Protocol Adapter<br/>POST /copilotkit"]

        INFO["GET /copilotkit/info<br/>Agent Metadata"]
        RUN["agent/run<br/>Start / Continue"]
        CONNECT["agent/connect<br/>History Snapshot / Follow Runs"]
        STOP["agent/stop<br/>Cancel Running Task"]

        API --> INFO
        API --> RUN
        API --> CONNECT
        API --> STOP

        CHAT["AgentChat<br/>Execution Orchestration<br/>Run · Connect · Stop"]
        AGUI["AGUIAdapter<br/>Protocol Translation<br/>AG-UI Events · SSE"]

        RUN --> CHAT
        CONNECT --> CHAT
        STOP --> CHAT
        CHAT --> AGUI
    end

    subgraph AGENT["Agent Layer · Pydantic AI"]
        AGENT_CORE["Pydantic AI Agent"]
        MODEL["LLM Models"]
        TOOLS["Agent Tools"]
        DEPS["Dependencies & Business Logic"]

        AGENT_CORE --> MODEL
        AGENT_CORE --> TOOLS
        AGENT_CORE --> DEPS
    end

    CK <-->|"HTTP · JSON · SSE"| API
    AGUI <--> AGENT_CORE
```

职责与边界：

- **CopilotKit Protocol Adapter**：处理 CopilotKit HTTP 接口、请求解析、协议分发与兼容性。
- **AgentChat**：负责 Agent 执行编排、Run / Connect / Stop，以及运行和流的生命周期管理。
- **AGUIAdapter**：将 Agent 执行过程转换为 AG-UI 事件，并通过 SSE 输出。
- **Pydantic AI**：负责 Agent 定义、模型调用、工具执行、依赖注入与业务逻辑。

### Skill Script Execution

Agent 通过 Shell Capability 使用 `run_command` Tool 执行命令。
该工具调用 `ctx.workspace.run()`，由 Workspace Backend 将命令提交给底层执行环境。
这样，技能脚本可以通过统一的 Workspace 接口执行，而不需要直接依赖 Sandbox 的具体实现。

```mermaid
flowchart TD
    A["Pydantic AI Agent"]
    B["Shell Capability"]
    C["run_command Tool"]
    D["ctx.workspace.run()"]
    E["Workspace Backend"]
    F["OpenSandbox"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|"Command Execution"| F
```

## Getting Started

本项目目前仍在开发中，尚未提供稳定的安装与启动流程。请先阅读项目架构和配置说明，
并留意仓库后续更新；在项目提供经过验证的启动步骤之前，不建议将其用于实际工作负载。

## Guides

### Create Custom Subagents

Subagent Spec 是用于定义专用智能体的 Markdown 文件，采用 YAML Frontmatter 描述基本信息，
并在正文中编写该智能体的行为指令。其组织形式与
[Claude Code Subagents](https://code.claude.com/docs/en/sub-agents) 相似。

#### Quickstart: Create Your First Subagent

在用户资料目录下创建 `/agents/code-improver.md`，并根据任务需求修改名称、
描述和正文指令。例如：

```markdown
---
name: code-improver
description: 分析代码并提出可读性、性能和最佳实践方面的改进建议。在编写或修改代码后使用。
---

你是一名代码改进助手。对于发现的每个问题：
1. 解释问题及其影响。
2. 展示当前代码。
3. 提供改进后的代码，并说明改进原因。
```

其中：

- `name`：Subagent 的唯一名称。
- `description`：说明 Subagent 的职责，以及适合调用它的场景。
- Markdown 正文：定义 Subagent 的角色、工作流程和输出要求。

### Workspace & Files

Workspace 为 Agent 提供访问用户文件和执行任务的统一入口。

用户目录由 S3 Storage 持久化保存，其中可以包含 Subagent Specs、会话生成的文件和个性化配置。
执行任务时，Sandbox 可以挂载该用户目录，以便在隔离环境中读取输入文件并保存执行产物。

## Configuration

### Workspace Storage

Workspace Storage 使用 URL Scheme 描述存储位置及可选的访问凭据：

```text
<protocol>://[<user>[:<password>]@]<hostname>[:<port>][:][/]<path>[#<commit-ish> | #semver:<semver>]
```

各部分含义：

- `protocol`：存储协议。
- `user`、`password`：可选的认证信息。
- `hostname`、`port`：存储服务地址及端口。
- `path`：存储路径。
- `#<commit-ish>`：可选的版本或提交引用。
- `#semver:<semver>`：可选的语义化版本约束。

具体支持的协议、认证方式和配置项以项目实际实现为准。

## Development

项目仍在积极开发中。当前架构和接口可能发生变化，欢迎通过 Issue 讨论问题、
提出建议或跟踪开发进展。

在提交代码或提出修改前，请先检查相关模块的现有实现和职责边界，
尽量保持改动聚焦，并避免引入与当前架构无关的额外抽象。
