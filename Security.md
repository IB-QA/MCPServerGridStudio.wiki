# Security

MCP Grid Studio is designed with enterprise security requirements in mind.

---

## Core Principles

| Principle | Description |
|-----------|-------------|
| **Zero Persistence** | Credentials and tokens are held in memory only. Nothing is written to disk. |
| **Local First** | All processing happens on your machine. No data leaves the system. |
| **No Telemetry** | MCP Grid does not send usage data, analytics, or diagnostics to any external service. |
| **Minimal Surface** | Only 21 meta-tools are exposed; actual server tools appear only when you activate a server. |

---

## Credential Handling

- **In-memory only** — API keys, Bearer tokens, and platform tokens are stored in memory. When the bridge process stops, all credentials are gone.
- **No disk writes** — No credential cache files, no token persistence, no `.env` files created by MCP Grid.
- **Encrypted storage** — The VS Code extension stores user preferences using the editor's built-in secure storage (OS keychain where available).

---

## Update Policy

- The extension periodically checks for catalog updates to ensure you have the latest server definitions.
- Critical security patches may trigger an automatic update to protect users.
- Deprecated or insecure servers are flagged so you can take action.

---

## Network Access

MCP Grid makes network requests only when:

| Case | When |
|------|------|
| **Activating servers** | Launching subprocess MCP servers (local only) |
| **OpenAPI calls** | You or your agent explicitly call an API tool |
| **Enterprise platform** | You or your agent explicitly execute a workflow |
| **Catalog sync** | Periodic check for server catalog updates (read-only) |

No other network access occurs.

---

## Data Collection

MCP Grid Studio collects only anonymous, aggregate performance metrics (tool call counts and latencies) stored locally on your machine. No tool call content, user data, or workspace information is ever collected or transmitted. Metrics collection can be disabled entirely in the extension settings.

For full details, see [Verified MCP Server Marketplace — Data Collection Disclosure](VerifiedMCPServerMarketplace#data-collection-disclosure).

---

## Enterprise Compliance

- **SOC 2** — Designed for audit-friendly credential handling
- **GDPR** — No personal data collection; local-first architecture
- **Firewall-friendly** — No outbound telemetry; only explicit API calls
- **Air-gap capable** — Can run without external network access (catalog sync optional)

---

## Reporting Vulnerabilities

If you discover a security issue, please email **security@qabots.diy** or open a private advisory on GitHub.
