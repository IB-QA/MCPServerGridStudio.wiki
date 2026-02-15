# Server Catalog

MCP Grid Studio ships with **11 pre-built servers** across **5 categories**. Browse the full catalog at **[grid.mcpstudio.qabots.diy](https://grid.mcpstudio.qabots.diy)**.

---

## Catalog Table

| Category | Server | Transport | Key Config | Description |
|----------|--------|-----------|------------|-------------|
| **Browser Automation** | Playwright MCP | stdio | `browser`, `headless`, `vision` | Browser automation — navigate, click, screenshot |
| **Browser Automation** | Puppeteer MCP | stdio | `headless` | Chrome/Chromium automation |
| **Data & Analytics** | SQLite MCP | stdio | `db-path` (required) | Query and manage SQLite databases |
| **Data & Analytics** | PostgreSQL MCP | stdio | `POSTGRES_CONNECTION_STRING` (env) | Query and manage PostgreSQL |
| **Development** | GitHub MCP | stdio | `GITHUB_PERSONAL_ACCESS_TOKEN` (env) | Repos, issues, PRs, code search |
| **Development** | Filesystem MCP | stdio | `allowed_directories` (required) | Read and write local files |
| **Development** | Git MCP | stdio | — | Clone, commit, push, branch, log |
| **Search & Web** | Brave Search MCP | stdio | `BRAVE_API_KEY` (env) | Web search via Brave API |
| **Search & Web** | Fetch MCP | stdio | — | Fetch and parse web content |
| **Utilities** | Time MCP | stdio | — | Current time, timezone, date calculations |
| **Utilities** | Memory MCP | stdio | — | Persistent key-value storage |

---

## Adding Custom Servers

### 1. YAML Catalog

Add a YAML file to the catalog directory (structure matches the built-in entries). Servers appear in the same categories and marketplace.

### 2. Import via Agent

Use the `import_mcp_config` tool with standard mcp.json format:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["my-mcp-server"]
    }
  }
}
```

### 3. VS Code Extension

1. Open the MCP Grid sidebar
2. Click **+** in the Servers or Marketplace view
3. Choose **Add Server Manually** or **Add Server from OpenAPI Spec**

---

## Marketplace

Browse, install, and configure servers at **[grid.mcpstudio.qabots.diy](https://grid.mcpstudio.qabots.diy)**. The marketplace shows descriptions, config options, and install actions.
