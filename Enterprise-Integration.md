# Enterprise Integration

MCP Grid Studio connects to enterprise AI workflow platforms that expose REST APIs and WebSocket-based execution. Your AI agent can browse workflow chains and execute them on demand.

---

## Architecture

```mermaid
flowchart LR
    subgraph IDE["IDE / Agent"]
        A[AI Agent]
    end

    subgraph Grid["MCP Grid"]
        T[21 Tools]
        WS[WebSocket Client]
    end

    subgraph Platform["Enterprise Platform"]
        API[REST API]
        GW[WebSocket Gateway]
        WF[Workflow Engine]
    end

    A -->|MCP Protocol| T
    T -->|REST| API
    T -->|WebSocket| WS
    WS --> GW
    GW --> WF
```

**Flow:** IDE → MCP Grid (tools) → REST API (browse) + WebSocket (execute) → Enterprise Platform.

---

## Connect → Browse → Execute → Disconnect

```mermaid
sequenceDiagram
    participant Agent
    participant MCP Grid
    participant Platform

    Agent->>MCP Grid: connect_platform(platform_id, urls, jwt_token)
    MCP Grid-->>Agent: Connected

    Agent->>MCP Grid: list_workflows(platform_id, search?)
    MCP Grid->>Platform: GET /workflows
    Platform-->>Agent: Workflow list

    Agent->>MCP Grid: get_workflow_details(platform_id, workflow_id)
    MCP Grid->>Platform: GET /workflows/{id}
    Platform-->>Agent: Chain definition

    Agent->>MCP Grid: execute_workflow(platform_id, workflow_id, query, params?)
    MCP Grid->>Platform: WebSocket execution
    Platform-->>Agent: Results

    Agent->>MCP Grid: disconnect_platform(platform_id)
    MCP Grid-->>Agent: Tokens cleared
```

---

## Platform Configuration

When connecting, provide:

| Field | Purpose |
|-------|---------|
| `platform_id` | Unique label for this connection |
| `name` | Display name |
| `base_url` | Platform frontend URL |
| `api_base_url` | REST API base URL |
| `websocket_url` | WebSocket gateway URL |
| `platform_token` | JWT from your platform's SSO |

---

## Security Guarantees

| Principle | Description |
|-----------|-------------|
| **Zero persistence** | No platform data cached or stored on disk |
| **In-memory tokens** | JWT held in memory only, never written to disk |
| **No telemetry** | No usage data sent to MCP Grid or third parties |
| **Clean disconnect** | Disconnecting clears all connection state and tokens |
| **Extension isolation** | VS Code extension UI never has direct access to tokens |

---

## Compliance

| Area | Support |
|------|---------|
| **SOC 2** | No persistent storage of credentials or platform data |
| **GDPR** | No personal data collected or retained |
| **Firewall-friendly** | Outbound connections only; no inbound listeners |
| **Air-gap** | Can run in isolated environments with controlled egress |

---

## Custom Integration

Need to connect a different enterprise platform? Contact **enterprise@qabots.diy** to discuss integration options.
