# MCP Grid Studio Wiki

> A dynamic MCP server bridge that manages multiple MCP servers on demand without overloading AI agents.

**Version:** `1.0.0-beta-rc` | **License:** MIT | **By [IB-QA](https://github.com/IB-QA)**

---

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, first run, and basic setup |
| [Architecture](Architecture) | System design, component overview, data flow |
| [Agent Tools Reference](Agent-Tools-Reference) | All 21 tools with parameters and examples |
| [VS Code Extension](VS-Code-Extension) | Sidebar, marketplace, dashboard, and config |
| [Server Catalog](Server-Catalog) | Pre-built servers and how to add your own |
| [OpenAPI Adapter](OpenAPI-Adapter) | Import any REST API as MCP tools |
| [Enterprise Integration](Enterprise-Integration) | Workflow platforms, WebSocket, JWT auth |
| [Configuration](Configuration) | Environment variables and settings reference |
| [Security](Security) | Credential handling, encryption, update policy |
| [Marketplace API](Marketplace-API) | Catalog endpoint, sync mechanism, versioning |
| [CI/CD & Releases](CI-CD-Releases) | GitHub Actions, publishing, versioning |
| [Changelog](Changelog) | Release history |
| [Roadmap](Roadmap) | Upcoming features and planned work |
| [Contributing](Contributing) | How to contribute |

---

## What is MCP Grid?

MCP Grid sits between your AI agent and multiple MCP servers. Instead of loading every tool from every server into context, the agent gets **21 management tools** that dynamically discover, start, use, and stop servers on demand.

```
AI Agent  -->  [21 Tools]  -->  MCP Grid  -->  [Dynamic Server Instances]
                                    |              [OpenAPI -> MCP Tools]
                                    |              [Enterprise Workflows]
                              Management API  -->  VS Code Extension UI
```

## Three Adapters

| Adapter | Tools | Purpose |
|---------|-------|---------|
| **Local MCP Servers** | 9 | Start/stop/call MCP servers dynamically |
| **OpenAPI-to-MCP** | 6 | Import any REST API spec as callable tools |
| **Enterprise Platforms** | 6 | Connect to workflow platforms via JWT + WebSocket |

## Marketplace

Browse the server catalog at **[grid.mcpstudio.qabots.diy](https://grid.mcpstudio.qabots.diy)**
