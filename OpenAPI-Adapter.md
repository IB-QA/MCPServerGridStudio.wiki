# OpenAPI-to-MCP Adapter

Turn any REST API with an OpenAPI or Swagger spec into callable MCP tools. Your AI agent can browse endpoints, set credentials, and execute operations without writing integration code.

---

## How It Works

```mermaid
flowchart LR
    subgraph Input["Spec Input"]
        URL[URL]
        File[File Path]
        Raw[Raw JSON/YAML]
    end

    subgraph Parser["Parser"]
        Parse[Parse Spec]
    end

    subgraph Registry["Tool Registry"]
        Ops[Operations]
        Auth[Auth Schemes]
    end

    subgraph Executor["Executor"]
        Route[Route Params]
        Call[HTTP Request]
    end

    subgraph API["REST API"]
        Endpoint[Endpoint]
    end

    Input --> Parser
    Parser --> Registry
    Registry --> Executor
    Executor --> API
```

**Flow:** Spec → Parser extracts operations and auth → Tool Registry exposes them as MCP tools → Executor routes parameters and makes HTTP requests → API returns response.

---

## Supported Formats

| Format | Extensions |
|--------|------------|
| **OpenAPI 3.0 / 3.1** | JSON, YAML |
| **Swagger 2.0** | JSON, YAML |

---

## Input Sources

| Source | Example |
|--------|---------|
| **URL** | `https://api.example.com/openapi.json` |
| **File path** | `/path/to/spec.yaml` |
| **Raw string** | Paste JSON or YAML directly |

---

## Authentication

| Type | Config Format |
|------|---------------|
| **API Key** | Header, query, or cookie |
| **Bearer Token** | `{"BearerAuth": "eyJ..."}` |
| **Basic Auth** | `{"BasicAuth": "username:password"}` |
| **OAuth2** | Provide access token directly |

Credentials are held **in memory only** and never written to disk.

---

## Workflow Example

```mermaid
sequenceDiagram
    participant Agent
    participant MCP Grid
    participant API

    Agent->>MCP Grid: import_openapi_spec("https://api.example.com/openapi.json", "my-api")
    MCP Grid->>MCP Grid: Parse spec, extract operations
    MCP Grid-->>Agent: 12 operations, BearerAuth scheme

    Agent->>MCP Grid: configure_api_auth("my-api", '{"BearerAuth":"token"}')
    MCP Grid-->>Agent: Auth configured

    Agent->>MCP Grid: list_api_tools("my-api")
    MCP Grid-->>Agent: getWorkItem, listProjects, ...

    Agent->>MCP Grid: call_api_tool("my-api", "getWorkItem", '{"id":"123"}')
    MCP Grid->>API: GET /workitems/123
    API-->>MCP Grid: 200 OK, body
    MCP Grid-->>Agent: Work item JSON
```

---

## Tool Customization

Use `customize_api_tool` to tailor how operations appear to the agent:

| Change | Parameter | Example |
|--------|------------|---------|
| **Rename** | `tool_name` | `get_item` → `fetch_work_item` |
| **Re-describe** | `tool_description` | Add clearer instructions |
| **Disable** | `enabled: false` | Hide endpoints the agent shouldn't use |

---

## Parameter Routing

The adapter reads your spec to route parameters automatically:

| Location | Destination |
|----------|-------------|
| Path params | URL path substitution |
| Query params | Query string |
| Header params | Request headers |
| Request body | JSON body |

---

## Error Handling

API errors are returned as structured tool results:

| Field | Description |
|-------|-------------|
| `error` | Human-readable message |
| `status_code` | HTTP status (e.g. 404, 500) |
| `body` | Response body (if any) |
| `latency_ms` | Request duration |

The agent can inspect these fields and retry, fallback, or report to the user.
