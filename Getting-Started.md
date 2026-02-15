# Getting Started

## Prerequisites

| Requirement | Purpose |
|-------------|---------|
| **Python 3.11+** | MCP Grid bridge server |
| **Node.js 18+** | For MCP servers that use `npx` |
| **VS Code / Cursor** | Extension UI (optional) |

---

## Install

### Recommended: uvx

```bash
uvx mcp-grid
```

No global install required. Uses [uv](https://docs.astral.sh/uv/) to run the latest version on demand.

### Alternative: pip

```bash
pip install mcp-grid
```

---

## Add to Your AI Agent

### Cursor

Edit `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mcp-grid": {
      "command": "uvx",
      "args": ["mcp-grid"]
    }
  }
}
```

### Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) or equivalent on your OS:

```json
{
  "mcpServers": {
    "mcp-grid": {
      "command": "uvx",
      "args": ["mcp-grid"]
    }
  }
}
```

---

## Install VS Code Extension

1. Download the latest `.vsix` from [GitHub Releases](https://github.com/IB-QA/MCPServerGridStudio/releases)
2. Install:

   ```bash
   code --install-extension mcp-grid.vsix
   ```

   Or in Cursor:

   ```bash
   cursor --install-extension mcp-grid.vsix
   ```

3. Reload the window (Cmd+Shift+P → "Developer: Reload Window")

---

## First Workflow

Your agent uses MCP Grid's 21 management tools to discover, configure, activate, use, and deactivate servers on demand.

```mermaid
sequenceDiagram
    participant Agent
    participant MCPGrid
    participant Server

    Agent->>MCPGrid: discover_servers()
    MCPGrid-->>Agent: Catalog of available servers

    Agent->>MCPGrid: configure_server("playwright-mcp")
    MCPGrid-->>Agent: Config applied

    Agent->>MCPGrid: activate_server("inst-abc123")
    MCPGrid->>Server: Start instance
    Server-->>MCPGrid: Ready + tools list
    MCPGrid-->>Agent: Tools available

    Agent->>MCPGrid: call_tool("inst-abc123", "browser_navigate", {...})
    MCPGrid->>Server: Execute tool
    Server-->>MCPGrid: Result
    MCPGrid-->>Agent: Tool result

    Agent->>MCPGrid: deactivate_server("inst-abc123")
    MCPGrid->>Server: Stop instance
    MCPGrid-->>Agent: Instance stopped
```

| Step | Tool | Purpose |
|------|------|---------|
| 1 | `discover_servers` | Browse the catalog |
| 2 | `configure_server` | Set config options |
| 3 | `activate_server` | Start instance, discover tools |
| 4 | `call_tool` | Execute a tool on active instance |
| 5 | `deactivate_server` | Stop instance, free resources |

---

## Next Steps

- [Agent Tools Reference](Agent-Tools-Reference) — All 21 tools with full parameter docs
- [Server Catalog](Server-Catalog) — Browse available servers
- [VS Code Extension](VS-Code-Extension) — Visual management UI
- [Configuration](Configuration) — Extension settings and tuning
