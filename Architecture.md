# Architecture

## System Overview

```
+----------+     +-------------------+     +--------------------+
| AI Agent | --> | MCP Grid Server   | --> | MCP Server Instances|
| (Cursor, |     | (FastMCP, 21 tools)|    | (Playwright, Git..)|
|  Claude) |     +-------------------+     +--------------------+
+----------+           |
                       |  Management REST API (port 19420)
                       v
              +-------------------+
              | VS Code Extension |
              | - Servers panel   |
              | - Instances panel |
              | - Metrics panel   |
              | - Marketplace     |
              | - Dashboard       |
              +-------------------+
                       |
                       v  (hourly sync)
              +-------------------+
              | Marketplace Site  |
              | gh-pages catalog  |
              | grid.mcpstudio.   |
              |   qabots.diy     |
              +-------------------+
```

## Components

### Python Backend (`src/mcp_bridge/`)

| Module | Purpose |
|--------|---------|
| `server.py` | FastMCP entry point, registers all 21 tools, starts management API |
| `meta_tools.py` | 9 local server management tools |
| `openapi/tools.py` | 6 OpenAPI-to-MCP adapter tools |
| `platforms/platform_tools.py` | 6 enterprise platform tools |
| `registry/catalog.py` | Server catalog (SQLite + YAML) |
| `registry/models.py` | Data models (ServerEntry, ToolInfo, ServerInstance) |
| `instances/manager.py` | Instance lifecycle, health checks, idle timeout |
| `instances/connector.py` | MCP subprocess connector (stdio/HTTP) |
| `metrics/collector.py` | Tool call metrics (SQLite) |
| `api/management.py` | Starlette REST API + WebSocket for extension |
| `config/settings.py` | Pydantic BaseSettings with env overrides |
| `credentials/store.py` | In-memory credential store |

### VS Code Extension (`extension/src/`)

| Module | Purpose |
|--------|---------|
| `extension.ts` | Activation, provider registration, health polling |
| `bridge/client.ts` | HTTP client to management API |
| `bridge/websocket.ts` | WebSocket for real-time updates |
| `bridge/autoSetup.ts` | Auto-register MCP Grid in mcp.json |
| `providers/serversTreeProvider.ts` | Servers sidebar panel |
| `providers/instancesTreeProvider.ts` | Active instances panel |
| `providers/metricsTreeProvider.ts` | Metrics panel |
| `providers/marketplaceTreeProvider.ts` | Marketplace panel |
| `panels/dashboardPanel.ts` | WebView dashboard |
| `commands/index.ts` | All command handlers |
| `utils/statusBar.ts` | Status bar manager |

## Data Flow

### Tool Call Flow

```
Agent calls call_tool(instance_id, tool_name, args)
  --> InstanceManager.call_tool()
    --> MCPConnection.call_tool()
      --> MCP subprocess (stdio)
    <-- Tool result
  --> MetricsCollector.record_tool_call()
<-- Return result to agent
```

### Catalog Sync Flow

```
GitHub Actions updates catalog/servers.json
  --> Deploy to gh-pages (grid.mcpstudio.qabots.diy/api/v1/catalog.json)
    --> Extension polls manifest.json hourly
      --> If checksum changed, fetch new catalog
        --> Update local ServerCatalog
```

## Storage

| Store | Engine | Location | Purpose |
|-------|--------|----------|---------|
| Server catalog | SQLite | `~/.mcp-bridge/catalog.db` | Registered servers |
| Metrics | SQLite | `~/.mcp-bridge/metrics.db` | Tool call history |
| Credentials | In-memory | (none) | Tokens, API keys -- zero persistence |
| Config | Pydantic | Environment vars | All settings |

## Transport

- **Agent <-> MCP Grid**: Streamable HTTP (MCP protocol via FastMCP)
- **MCP Grid <-> Servers**: stdio subprocess (primary) or HTTP
- **Extension <-> Bridge**: HTTP REST API + WebSocket on port 19420
- **Enterprise Platforms**: WebSocket with JWT auth
