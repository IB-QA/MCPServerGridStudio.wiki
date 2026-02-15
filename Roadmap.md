# Roadmap

## Current Release: `1.0.0-beta-rc`

The initial beta release includes the core MCP Grid bridge, 21 meta-tools, VS Code extension, and verified marketplace.

---

## Near-Term

| Feature | Status | Description |
|---------|--------|-------------|
| PyPI Publication | Planned | `pip install mcp-grid` / `uvx mcp-grid` |
| VS Code Marketplace | Planned | One-click install from the Marketplace |
| Dashboard Enhancements | Planned | Per-tool latency charts, historical trends |
| Auth Plugin System | Planned | OAuth2, SSO, PAT flows for enterprise servers |

## Mid-Term

| Feature | Status | Description |
|---------|--------|-------------|
| **MCP Grid Studio Desktop App** | Roadmap | Standalone desktop application for creating, managing, and testing MCP servers -- no IDE required |
| **No-Code MCP Server Creator** | Roadmap | AI-assisted wizard: describe what you want in natural language, and MCP Grid generates a working MCP server for you |
| **Community Marketplace** | Roadmap | Publish and share your own MCP servers with the community |
| Marketplace Admin Panel | Roadmap | Web UI for managing published servers and reviewing submissions |
| Advanced Benchmarking | Roadmap | MCP-Bench inspired automated performance profiling |

## Long-Term

| Feature | Status | Description |
|---------|--------|-------------|
| **JetBrains Plugin** | Roadmap | IntelliJ IDEA, PyCharm, WebStorm, and other JetBrains IDEs |
| **Visual Studio Extension** | Roadmap | Full Visual Studio (not just VS Code) support |
| Chat UI for Workflows | Roadmap | Persistent chat panel in the IDE for interactive workflow chain conversations |
| Multi-Machine Orchestration | Roadmap | Distribute MCP server instances across machines |
| npm Package | Roadmap | Node.js/TypeScript agent support |

---

## Desktop App Vision

The MCP Grid Studio Desktop App will bring MCP server management to everyone -- not just IDE users:

```mermaid
flowchart TB
    subgraph Desktop["MCP Grid Studio Desktop"]
        CREATE["Create MCP Server<br/>(No-Code Wizard)"]
        MANAGE["Manage Servers<br/>(Start / Stop / Configure)"]
        TEST["Test Tools<br/>(Interactive Playground)"]
        PUBLISH["Publish to Marketplace<br/>(Share with Community)"]
    end

    subgraph AI["AI-Assisted Creation"]
        NL["Describe in Natural Language"]
        GEN["Generate Server Code"]
        VALIDATE["Auto-Test + Validate"]
    end

    CREATE --> AI
    NL --> GEN --> VALIDATE
    VALIDATE --> PUBLISH

    style Desktop fill:#f3e8ff,stroke:#7c3aed
    style AI fill:#e8f4f8,stroke:#1a73e8
```

Instead of writing boilerplate code to create an MCP server, users will:
1. Describe what their server should do in plain English
2. MCP Grid Studio generates the server code
3. Test it interactively in the built-in playground
4. Publish it to the marketplace or install it locally

---

## IDE Support Expansion

```mermaid
graph LR
    subgraph Current["Current"]
        VSC["VS Code"]
        CUR["Cursor"]
    end

    subgraph Planned["Planned"]
        VS["Visual Studio"]
        IJ["IntelliJ IDEA"]
        PY["PyCharm"]
        WS["WebStorm"]
    end

    subgraph Future["Future"]
        NV["Neovim"]
        EM["Emacs"]
        CLI["CLI Tool"]
    end

    style Current fill:#e8ffe8,stroke:#16a34a
    style Planned fill:#fff3e0,stroke:#ea580c
    style Future fill:#f0f9ff,stroke:#0284c7
```

---

## For Enterprises

If your organization needs:
- Custom platform integrations
- Private marketplace configurations
- Dedicated authentication flows
- On-premise deployment support

Contact us at **enterprise@qabots.diy** or open a [private discussion](https://github.com/IB-QA/MCPServerGridStudio/discussions).
