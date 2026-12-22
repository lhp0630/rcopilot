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
> `rcopilot` is the successor to `agent-playbook`. Building on the initial
> exploration, this project introduces a redesigned architecture and a new
> direction for building agent applications.
>
> The two projects have diverged substantially. Their data and configurations
> are not directly compatible, and the legacy architecture should not be
> treated as a blueprint for this project.

[简体中文](README_zh.md)

## Overview

RubiksCopilot (`rcopilot`) is an agent-centric application project that brings
AI conversations, agents, a personal workspace, and information management
together in a unified working environment.

Agents can understand and handle tasks through conversations, access user files
through the Workspace, run scripts and code, and save task artifacts to the
user's own data space.

The project is under active development, and its features and implementation
details may continue to evolve.

## Features

The project is built around the following capabilities. Their availability
depends on the current implementation:

- **Agent Conversations and Task Execution**: Interact with agents through
  conversations and let agents orchestrate tools to complete tasks.
- **Custom Subagents**: Define specialized agents using Markdown-based
  Subagent Specs.
- **Personal Workspace**: Provide agents with a unified entry point for user
  file access and workspace operations.
- **Script and Code Execution**: Run commands, scripts, and code in an isolated
  Sandbox environment.
- **Information and File Management**: Manage user resources, Subagent Specs,
  personalized configurations, and session artifacts.

## Architecture

RubiksCopilot's architecture is presented through three views: the application
overview, the technical architecture, and the skill script execution flow.
The application overview introduces the main components and their
relationships. The technical architecture explains how the frontend, backend,
and Agent layer work together. The execution flow details how an agent runs
skill scripts through the Workspace.

### Application Overview

The application consists of conversations, agents, a user workspace, and a
library. It relies on S3 Storage for persistent data and OpenSandbox for
isolated execution.

The Workspace provides a unified entry point for agents to work with user data
and execute tasks. It accesses user files through S3 Storage and uses
OpenSandbox to run scripts, code, and file-processing tasks. By mounting the
user directory, the Sandbox can access existing files in an isolated
environment and persist generated artifacts back to storage.

```mermaid
flowchart TB
    subgraph APP["RubiksCopilot"]
        direction LR
        CHAT["Chat"]
        AGENT["Agent"]
        WORKSPACE["User Workspace"]
        LIBRARY["Library"]
    end

    subgraph INFRA["Infrastructure"]
        direction LR
        SANDBOX["OpenSandbox"]
        STORAGE["S3 Storage"]
    end

    CHAT <-->|"Task Interaction"| AGENT
    AGENT <-->|"Workspace Operations"| WORKSPACE

    WORKSPACE <-->|"File Read / Write"| STORAGE
    WORKSPACE -->|"Script Execution · Code Execution · File Processing"| SANDBOX

    LIBRARY <-->|"Resource Management"| STORAGE
    STORAGE -->|"User Directory Mount"| SANDBOX
```

### Technical Architecture

The frontend is built with React and the CopilotKit React SDK. It handles the
application UI, agent state, and tool interactions. The backend is built with
FastAPI, provides the CopilotKit protocol adapter, and runs agent tasks through
Pydantic AI.

The CopilotKit Protocol Adapter receives and dispatches frontend requests.
AgentChat manages execution orchestration and run lifecycles. AGUIAdapter
translates agent execution into AG-UI events and streams them over SSE.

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

Responsibilities and boundaries:

- **CopilotKit Protocol Adapter**: Handles CopilotKit HTTP endpoints, request
  parsing, protocol dispatch, and compatibility.
- **AgentChat**: Manages agent execution orchestration, Run / Connect / Stop,
  and the lifecycle of runs and streams.
- **AGUIAdapter**: Converts agent execution into AG-UI events and streams them
  over SSE.
- **Pydantic AI**: Handles agent definitions, model calls, tool execution,
  dependency injection, and business logic.

### Skill Script Execution

Agents execute commands through the Shell Capability and its
`run_command` tool. The tool calls `ctx.workspace.run()`, and the Workspace
Backend submits the command to the underlying execution environment.

This allows skill scripts to use a consistent Workspace interface without
depending directly on the specific Sandbox implementation.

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

The project is currently under development and does not yet provide a stable
installation and startup process. Please review the architecture and
configuration sections and follow repository updates. Until verified setup
instructions are available, the project is not recommended for actual
workloads.

## Guides

### Create Custom Subagents

A Subagent Spec is a Markdown file used to define a specialized agent. It uses
YAML Frontmatter for metadata and the Markdown body for behavioral
instructions. Its structure is similar to
[Claude Code Subagents](https://code.claude.com/docs/en/sub-agents).

#### Quickstart: Create Your First Subagent

Create `/agents/code-improver.md` in the user resource directory and adjust
its name, description, and instructions to fit your task. For example:

```markdown
---
name: code-improver
description: Reviews code and suggests improvements to readability, performance, and best practices. Use after writing or modifying code.
---

You are a code improvement assistant. For every issue you find:
1. Explain the problem and its impact.
2. Show the current code.
3. Provide an improved version and explain why it is better.
```

Fields:

- `name`: The unique name of the Subagent.
- `description`: Describes the Subagent's responsibilities and when it
  should be invoked.
- Markdown body: Defines the Subagent's role, workflow, and output
  requirements.

### Workspace & Files

The Workspace provides agents with a unified entry point for accessing user
files and executing tasks.

The user directory is persisted in S3 Storage and can contain Subagent Specs,
files generated during sessions, and personalized configurations. When a task
is executed, the Sandbox can mount this directory so it can read input files
and save execution artifacts in an isolated environment.

## Configuration

### Workspace Storage

Workspace Storage uses a URL scheme to describe the storage location and
optional access credentials:

```text
<protocol>://[<user>[:<password>]@]<hostname>[:<port>][:][/]<path>[#<commit-ish> | #semver:<semver>]
```

Components:

- `protocol`: The storage protocol.
- `user`, `password`: Optional authentication credentials.
- `hostname`, `port`: The storage service host and port.
- `path`: The storage path.
- `#<commit-ish>`: An optional version or commit reference.
- `#semver:<semver>`: An optional semantic version constraint.

Supported protocols, authentication methods, and configuration options depend
on the current implementation.

## Development

The project is under active development, and its architecture and interfaces
may change. Feel free to use Issues to discuss problems, suggest improvements,
or follow development progress.

Before submitting code or proposing changes, review the existing
implementation and module boundaries. Keep changes focused and avoid
introducing abstractions unrelated to the current architecture.
