# VS Code Extension

The MCP Grid extension provides a visual interface to manage servers, monitor instances, and browse the marketplace — all inside VS Code.

---

## Sidebar Layout

```
┌─────────────────────────────────────┐
│  MCP Grid                    [▶][▢] │
├─────────────────────────────────────┤
│  SERVERS                            │
│  ├─ browser-automation              │
│  │   ├─ Playwright MCP    [▶][⚙]   │
│  │   └─ Puppeteer MCP     [▶][⚙]   │
│  ├─ data-analytics                  │
│  │   ├─ SQLite MCP        [▶][⚙]   │
│  │   └─ PostgreSQL MCP   [▶][⚙]   │
│  └─ ...                             │
├─────────────────────────────────────┤
│  ACTIVE INSTANCES                   │
│  ├─ playwright-mcp (abc123) [Stop]  │
│  │   └─ navigate, click, ...       │
│  └─ sqlite-mcp (def456)    [Stop]   │
├─────────────────────────────────────┤
│  METRICS                            │
│  ├─ Total calls: 42                 │
│  ├─ Success rate: 98%               │
│  └─ Recent calls...                 │
├─────────────────────────────────────┤
│  MARKETPLACE                        │
│  ├─ Browser Automation             │
│  │   └─ Playwright MCP [Install]    │
│  └─ ...                             │
└─────────────────────────────────────┘
```

---

## Sidebar Panels

| Panel | Purpose |
|-------|---------|
| **Servers** | Browse registered servers by category. Activate, configure, enable/disable. |
| **Active Instances** | Monitor running instances. Expand to see tools. Stop when done. |
| **Metrics** | Real-time stats: call count, success rate, latency, recent history. |
| **Marketplace** | Browse catalog. Install and configure servers. |

---

## Dashboard

Open via the toolbar icon or **MCP Grid: Open Dashboard**.

| Section | Content |
|---------|---------|
| **Connection** | Status badge (connected / disconnected) |
| **Metric cards** | Calls, success rate, latency, active instances |
| **Active instances** | Table with Stop buttons |
| **Registered servers** | All configured servers |
| **Recent calls** | Per-call status and latency |

The dashboard auto-refreshes at the configured polling interval.

---

## Add Server Wizard

Three ways to add a server:

| Tab | Use Case |
|-----|----------|
| **Manual** | Enter command, args, and config for a custom MCP server |
| **OpenAPI** | Paste a spec URL or file path to import a REST API |
| **WebSocket** | Add a WebSocket-based MCP server |

---

## Marketplace Panel

- Servers grouped by category
- Each entry shows transport and config options
- Expand for description and details
- **Install** and **Configure** actions per server

---

## Commands

| Command | Description |
|---------|-------------|
| MCP Grid: Start Bridge | Start the Python bridge server |
| MCP Grid: Stop Bridge | Stop the bridge |
| MCP Grid: Open Dashboard | Open the dashboard |
| MCP Grid: Refresh Servers | Refresh the servers list |
| MCP Grid: Activate Server | Start a server instance |
| MCP Grid: Deactivate Server | Stop a server instance |
| MCP Grid: Configure Server | Set config options |
| MCP Grid: Import MCP Config | Import from file or clipboard |
| MCP Grid: Add Server from OpenAPI Spec | Import a REST API spec |
| MCP Grid: Add Server Manually | Register a custom server |
| MCP Grid: Install from Marketplace | Install a marketplace server |
| MCP Grid: Register as MCP Server | Add MCP Grid to mcp.json |
| MCP Grid: Unregister MCP Server | Remove from mcp.json |
| MCP Grid: Enable Server | Enable a disabled server |
| MCP Grid: Disable Server | Disable a server |
| MCP Grid: View Server Details | Show server details |
| MCP Grid: Refresh Metrics | Refresh metrics view |
| MCP Grid: Refresh Marketplace | Refresh marketplace catalog |

---

## Status Bar

Shows at the bottom of VS Code:

- **MCP Grid: N instances** when connected
- Click to open the dashboard

---

## Auto-Setup

When the extension activates:

1. If **Auto Start** is enabled, the bridge starts automatically
2. The extension connects to the bridge via HTTP/WebSocket
3. Sidebar panels populate with servers and instances

Configure `mcpGrid.autoStart`, `mcpGrid.bridgeHost`, and `mcpGrid.bridgePort` in VS Code settings.
