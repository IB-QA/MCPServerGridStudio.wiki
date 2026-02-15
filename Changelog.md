# Changelog

## 1.0.0-beta-rc (2026-02-15)

**Initial beta release.**

### Core Bridge
- 21 meta-tools: 9 local server management, 6 OpenAPI adapter, 6 enterprise platform
- Dynamic server lifecycle with auto-start and auto-shutdown
- Parallel tool execution across multiple server instances
- Multi-agent session isolation
- System resource guards (CPU, memory limits)
- SQLite-based metrics collection (tool calls, latency, success rates)
- In-memory credential store with zero disk persistence

### OpenAPI-to-MCP Adapter
- Import OpenAPI 3.x and Swagger 2.0 specs (URL, file, or raw)
- Auto-discover endpoints as callable MCP tools
- Auth: API Key, Bearer Token, Basic Auth, OAuth2
- Customize tool names and descriptions

### Enterprise Platform Integration
- JWT + WebSocket authentication
- Real-time workflow chain execution with streaming
- Heartbeat management for long-running workflows
- All tokens in-memory only

### VS Code Extension
- Sidebar: Servers, Active Instances, Metrics, Marketplace panels
- Performance Dashboard webview
- Add Server wizard (Manual, OpenAPI, WebSocket tabs)
- Marketplace catalog sync (hourly)
- Force-update mechanism for critical security patches
- SecretStorage integration for credential encryption

### Pre-Built Catalog
- 11 servers across 5 categories
- Browser: Playwright, Puppeteer
- Data: SQLite, PostgreSQL
- Development: GitHub, Git, Filesystem
- Search: Brave Search, Fetch
- Utilities: Time, Memory

### Security
- XSS prevention in all webviews (HTML escaping + CSP)
- Generic error messages in API responses (no internal detail leakage)
- Management API binds to localhost only
- Verified marketplace with automated security checks
