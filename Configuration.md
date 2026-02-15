# Configuration

All user-facing configuration is done through the VS Code extension settings. Open Settings (Cmd+, or File → Preferences → Settings) and search for "MCP Grid".

---

## VS Code Extension Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `mcpGrid.bridgeHost` | `127.0.0.1` | Bridge management API host |
| `mcpGrid.bridgePort` | *(default)* | Bridge management API port |
| `mcpGrid.autoStart` | `true` | Auto-start bridge on extension activation |
| `mcpGrid.pythonPath` | `python3` | Python interpreter path |
| `mcpGrid.pollingInterval` | `5000` | Status polling interval (ms) |
| `mcpGrid.metricsEnabled` | `true` | Collect tool call metrics locally |
| `mcpGrid.metricsRetentionDays` | *(default)* | How long to keep metrics data |

---

## Bridge Environment Overrides

The bridge supports environment variable overrides for advanced setups. See [Getting Started](Getting-Started) for details.

---

## Disable Metrics

To disable metrics collection:

1. Open VS Code Settings
2. Search for "MCP Grid" or "mcpGrid"
3. Set `mcpGrid.metricsEnabled` to `false`

Metrics are stored locally only. No data is transmitted externally.
