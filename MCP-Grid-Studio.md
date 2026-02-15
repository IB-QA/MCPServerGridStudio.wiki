# MCP Grid Studio

> **Redirect:** This page mirrors [Home](Home). For the main wiki landing page, see [Home](Home).

---

**MCP Grid Studio — One MCP server to rule them all.**

> A dynamic MCP server bridge that manages multiple MCP servers on demand without overloading AI agents.

---

## How It Works

```mermaid
flowchart LR
    subgraph Agent["AI Agent"]
        A[Cursor / Claude / MCP Client]
    end
    subgraph Grid["MCP Grid"]
        T[21 Management Tools]
    end
    subgraph Servers["Dynamic Servers"]
        S1[Local MCP]
        S2[OpenAPI]
        S3[Enterprise]
    end
    A -->|MCP Protocol| T
    T -->|On Demand| S1
    T -->|On Demand| S2
    T -->|On Demand| S3
```

---

## Quick Start

```bash
uvx mcp-grid
```

Add to your MCP config (`~/.cursor/mcp.json` or Claude Desktop):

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

## Quick Links

| Page | Description |
|------|--------------|
| [Getting Started](Getting-Started) | Installation, first run, and basic setup |
| [Architecture](Architecture) | High-level system design and concepts |
| [Agent Tools Reference](Agent-Tools-Reference) | All 21 tools with parameters and examples |
| [VS Code Extension](VS-Code-Extension) | Sidebar, marketplace, dashboard, and config |
| [Server Catalog](Server-Catalog) | Pre-built servers and how to add your own |
| [OpenAPI Adapter](OpenAPI-Adapter) | Import any REST API as MCP tools |
| [Enterprise Integration](Enterprise-Integration) | Workflow platforms and enterprise connectivity |
| [Configuration](Configuration) | Extension settings reference |
| [Security](Security) | Security principles and credential handling |
| [Verified Marketplace](VerifiedMCPServerMarketplace) | Certified server catalog and data collection policy |
| [Releases](CI-CD-Releases) | How to install and update |
| [Changelog](Changelog) | Release history |
| [Roadmap](Roadmap) | Upcoming features |
| [Contributing](Contributing) | How to contribute |

---

## Marketplace

Browse the server catalog at **[grid.mcpstudio.qabots.diy](https://grid.mcpstudio.qabots.diy)**
