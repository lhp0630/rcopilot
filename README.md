> [!WARNING]
> **WORK IN PROGRESS — NOT READY FOR PRODUCTION USE.**
>
> This repository is under active development and is not yet complete.
> It is provided for development and reference purposes only. **Do not use
> it in production or rely on it for actual workloads.**
>
> [!NOTE]
> **EVOLVED FROM [agent-playbook](https://github.com/lhp0630/agent-playbook)**
>
> `rcopilot` is the successor to `agent-playbook`, evolving from its
> initial exploration into a redesigned architecture and a new direction
> for building agent applications.
>
> The architecture has diverged substantially: data and configurations are
> not directly compatible, and the legacy architecture should not be treated
> as a blueprint for this project.



## Overview

## Architecture

### Application Overview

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
        SANDBOX[OpenSandbox]
        STORAGE["S3 Storage"]
    end

    LIBRARY -->|"Subagent Specs · 个性化配置 · User Library"| STORAGE
    WORKSPACE ==>|"共享文件访问"| STORAGE
    WORKSPACE ==>|"脚本执行 · 代码执行 · 文件处理"| SANDBOX

    CHAT <-->|"业务编排"| AGENT
    AGENT <--> WORKSPACE

    classDef app fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef agent fill:#7c3aed,color:#fff,stroke:#6d28d9
    classDef sandbox fill:#b45309,color:#fff,stroke:#92400e

    class CHAT,LIBRARY app
    class AGENT agent
    class SANDBOX sandbox
```

### Technical Architecture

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

    classDef frontend fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef adapter fill:#15803d,color:#fff,stroke:#166534
    classDef core fill:#475569,color:#fff,stroke:#334155
    classDef agent fill:#7c3aed,color:#fff,stroke:#6d28d9

    class UI,CK frontend
    class API,INFO,RUN,CONNECT,STOP adapter
    class CHAT,AGUI core
    class AGENT_CORE,MODEL,TOOLS,DEPS agent
```

职责与边界：

- CopilotKit Protocol Adapter：负责 CopilotKit HTTP 接口、请求解析、协议分发及兼容性处理。
- AgentChat：执行编排、Run / Connect / Stop、流生命周期，以及调用 AGUIAdapter。
- Pydantic AI：事件转换、模型调用、工具执行、业务逻辑。

## Features

## Getting Started


## Create custom subagents

Subagent Spec 和 Claude Code Subagent 非常相似，是带有 YAML 前置件的 Markdown 文件。

- [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents)

### Quickstart: create your first subagent

打开 `/agents/code-improver.md` 并确认前言内容与你要求的匹配。结果如下：

```
---
name: code-improver
description: Scans files and suggests improvements for readability, performance, and best practices. Use after writing or modifying code.
---

You are a code improvement specialist. For each issue you find, explain
the problem, show the current code, and provide an improved version.
```


## Configuration

### Workspace Storage

Storage URL Scheme `<protocol>://[<user>[:<password>]@]<hostname>[:<port>][:][/]<path>[#<commit-ish> | #semver:<semver>]`.



## Development

