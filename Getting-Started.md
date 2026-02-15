# Getting Started

## Prerequisites

- **Python 3.11+** (for the MCP bridge server)
- **Node.js 18+** (only if installing MCP servers that use `npx`)
- **VS Code / Cursor** (for the extension UI)

## Install the Python Package

```bash
pip install mcp-grid
```

Or install from source:

```bash
git clone https://github.com/IB-QA/mcp-grid-ws.git
cd mcp-grid-ws
pip install -e ".[dev]"
```

## Add to Your AI Agent

Add MCP Grid to your agent's MCP configuration.

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "mcp-grid": {
      "command": "mcp-grid",
      "args": []
    }
  }
}
```

**Claude Desktop** (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "mcp-grid": {
      "command": "mcp-grid",
      "args": []
    }
  }
}
```

## Install the VS Code Extension

1. Download the latest `.vsix` from [Releases](https://github.com/IB-QA/mcp-marketplace-grid-studio/releases)
2. Install:

```bash
code --install-extension mcp-grid.vsix
```

Or in Cursor:

```bash
cursor --install-extension mcp-grid.vsix
```

3. Reload the window (Cmd+Shift+P -> "Developer: Reload Window")

## First Run

After installing, the extension will:

1. Auto-detect the `mcp-grid` command on your PATH
2. Register it in your MCP config if not already present
3. Start the bridge server
4. Display the sidebar with Servers, Active Instances, Metrics, and Marketplace panels

## Basic Agent Workflow

Once MCP Grid is running, your AI agent can:

```
1. discover_servers()                              --> Browse the catalog
2. configure_server("playwright-mcp")              --> Set config options
3. activate_server("inst-abc123")                   --> Start & discover tools
4. call_tool("inst-abc123", "browser_navigate", {   --> Use a tool
     "url": "https://example.com"
   })
5. deactivate_server("inst-abc123")                 --> Free resources
```

## Next Steps

- [Agent Tools Reference](Agent-Tools-Reference) -- All 21 tools with full parameter docs
- [Server Catalog](Server-Catalog) -- Browse available servers
- [VS Code Extension](VS-Code-Extension) -- Visual management UI
- [Configuration](Configuration) -- Environment variables and tuning
