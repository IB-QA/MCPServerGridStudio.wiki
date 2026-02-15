# Architecture

## Overview

MCP Grid Studio connects your AI agent to multiple MCP servers through a single management layer. The agent receives **21 management tools** instead of hundreds of individual server tools.

```mermaid
flowchart TB
    subgraph Agent["AI Agent"]
        A[Cursor / Claude / MCP Client]
    end
    subgraph Grid["MCP Grid"]
        T[21 Management Tools]
    end
    subgraph Instances["Dynamic Instances"]
        I1[Local MCP]
        I2[OpenAPI]
        I3[Enterprise Platform]
    end
    subgraph Extension["VS Code Extension"]
        UI[Sidebar · Dashboard · Marketplace]
    end

    A <-->|MCP Protocol| T
    T <-->|On Demand| I1
    T <-->|On Demand| I2
    T <-->|On Demand| I3
    T <-.->|Management API| UI
```

---

## Three Adapter Types

| Adapter | Purpose |
|---------|---------|
| **Local MCP** | Start, stop, and call tools on MCP servers (subprocess or HTTP) |
| **OpenAPI** | Import any REST API spec and expose endpoints as MCP tools |
| **Enterprise Platform** | Connect to workflow platforms; browse and execute workflow chains |

---

## Server Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Registered: Server in catalog
    Registered --> Configured: configure_server
    Configured --> Active: activate_server
    Active --> Configured: deactivate_server
    Active --> Active: call_tool
    Configured --> [*]: Remove config
```

---

## Extension Communication

- **Agent ↔ MCP Grid:** Standard MCP protocol (streamable HTTP)
- **MCP Grid ↔ Servers:** Subprocess (stdio) or HTTP, depending on server type
- **Extension ↔ Bridge:** Management API for sidebar data, dashboard, and commands

---

## Technology Highlights

| Layer | Stack |
|-------|-------|
| **MCP Server** | FastMCP, async Python |
| **Metrics** | SQLite (local, optional) |
| **Extension** | TypeScript, VS Code API |
