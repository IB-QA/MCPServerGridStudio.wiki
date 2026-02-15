# Agent Tools Reference

MCP Grid exposes **21 tools** organized into three groups. Your AI agent uses these to discover, configure, and run MCP servers, OpenAPI-backed APIs, and enterprise workflows.

---

## Key Workflows

### Local Server Lifecycle

```mermaid
sequenceDiagram
    participant Agent
    participant MCP Grid
    participant Local Server

    Agent->>MCP Grid: discover_servers(category)
    MCP Grid-->>Agent: Server list
    Agent->>MCP Grid: configure_server(server_id, config)
    MCP Grid-->>Agent: instance_id
    Agent->>MCP Grid: activate_server(instance_id)
    MCP Grid->>Local Server: Start subprocess
    Local Server-->>MCP Grid: Tools list
    MCP Grid-->>Agent: Tools discovered
    Agent->>MCP Grid: call_tool(instance_id, tool_name, arguments)
    MCP Grid->>Local Server: Execute tool
    Local Server-->>MCP Grid: Result
    MCP Grid-->>Agent: Result
    Agent->>MCP Grid: deactivate_server(instance_id)
    MCP Grid->>Local Server: Stop
```

### OpenAPI Flow

```mermaid
sequenceDiagram
    participant Agent
    participant MCP Grid
    participant REST API

    Agent->>MCP Grid: import_openapi_spec(source, plugin_name?)
    MCP Grid-->>Agent: Operations discovered
    Agent->>MCP Grid: configure_api_auth(plugin_name, credentials)
    MCP Grid-->>Agent: Auth configured
    Agent->>MCP Grid: list_api_tools(plugin_name)
    MCP Grid-->>Agent: Endpoint list
    Agent->>MCP Grid: call_api_tool(plugin_name, tool_name, arguments)
    MCP Grid->>REST API: HTTP request
    REST API-->>MCP Grid: Response
    MCP Grid-->>Agent: Result
```

### Enterprise Flow

```mermaid
sequenceDiagram
    participant Agent
    participant MCP Grid
    participant Platform

    Agent->>MCP Grid: connect_platform(platform_id, urls, token)
    MCP Grid-->>Agent: Connected
    Agent->>MCP Grid: list_workflows(platform_id)
    MCP Grid->>Platform: REST API
    Platform-->>MCP Grid: Workflow list
    MCP Grid-->>Agent: Workflows
    Agent->>MCP Grid: execute_workflow(platform_id, workflow_id, query)
    MCP Grid->>Platform: WebSocket execution
    Platform-->>MCP Grid: Results
    MCP Grid-->>Agent: Execution result
    Agent->>MCP Grid: disconnect_platform(platform_id)
```

---

## Local MCP Server Management (9 tools)

| Tool | Parameters | Returns |
|------|------------|---------|
| **discover_servers** | `category?` (string), `search?` (string), `tag?` (string) | JSON: servers list or categories overview |
| **configure_server** | `server_id` (string), `config?` (string), `session_id?` (string) | JSON: instance_id, config, hint |
| **activate_server** | `instance_id` (string) | JSON: tools list, state |
| **call_tool** | `instance_id` (string), `tool_name` (string), `arguments?` (string) | Tool result (varies) |
| **deactivate_server** | `instance_id` (string) | JSON: confirmation |
| **get_server_status** | `instance_id?` (string), `session_id?` (string) | JSON: status, uptime, stats |
| **list_active_tools** | `instance_id?` (string), `session_id?` (string) | JSON: tools by instance |
| **parallel_call** | `calls_json` (string), `session_id?` (string) | JSON: results array with success/error per call |
| **import_mcp_config** | `config_json` (string), `source_name?` (string) | JSON: imported servers list |

### Parameter Details

| Tool | Parameter | Type | Required | Description |
|------|-----------|------|----------|-------------|
| discover_servers | category | string | No | Filter by category (e.g. `browser-automation`, `data-analytics`) |
| discover_servers | search | string | No | Search by name or description |
| discover_servers | tag | string | No | Filter by tag (e.g. `browser`, `database`) |
| configure_server | server_id | string | Yes | Server ID from discover_servers |
| configure_server | config | string | No | JSON with options (e.g. `{"headless": true}`) |
| configure_server | session_id | string | No | Agent session (auto-detected) |
| activate_server | instance_id | string | Yes | Instance ID from configure_server |
| call_tool | instance_id | string | Yes | Target server instance |
| call_tool | tool_name | string | Yes | Tool to execute |
| call_tool | arguments | string | No | JSON string with tool arguments |
| parallel_call | calls_json | string | Yes | JSON array: `[{"instance_id","tool_name","arguments"}]` |

---

## OpenAPI-to-MCP Adapter (6 tools)

| Tool | Parameters | Returns |
|------|------------|---------|
| **import_openapi_spec** | `source` (string), `plugin_name?` (string), `source_type?` (string) | JSON: operations count, auth schemes, tags |
| **list_api_tools** | `plugin_name` (string), `search?` (string), `tag?` (string), `show_disabled?` (boolean) | JSON: operations list |
| **configure_api_auth** | `plugin_name` (string), `credentials` (string) | JSON: configured auth schemes |
| **customize_api_tool** | `plugin_name` (string), `operation_id` (string), `tool_name?` (string), `tool_description?` (string), `enabled?` (boolean) | JSON: updated operation |
| **call_api_tool** | `plugin_name` (string), `tool_name` (string), `arguments?` (string) | API response or error JSON |
| **get_api_tool_schema** | `plugin_name` (string), `tool_name` (string) | JSON: input schema, method, path |

### Parameter Details

| Tool | Parameter | Type | Required | Description |
|------|-----------|------|----------|-------------|
| import_openapi_spec | source | string | Yes | URL, file path, or raw JSON/YAML |
| import_openapi_spec | plugin_name | string | No | Custom name (default: API title) |
| import_openapi_spec | source_type | string | No | `url`, `file`, `string`, or `auto` |
| configure_api_auth | credentials | string | Yes | JSON: `{"BearerAuth":"token","ApiKeyAuth":"key"}` |
| customize_api_tool | operation_id | string | Yes | Operation ID to customize |
| customize_api_tool | tool_name | string | No | New tool name |
| customize_api_tool | tool_description | string | No | New description |
| customize_api_tool | enabled | boolean | No | Enable or disable operation |

---

## Enterprise Platform Integration (6 tools)

| Tool | Parameters | Returns |
|------|------------|---------|
| **connect_platform** | `platform_id` (string), `name` (string), `base_url` (string), `api_base_url` (string), `websocket_url` (string), `platform_token` (string), `heartbeat_interval?` (int) | JSON: connection confirmation |
| **list_workflows** | `platform_id` (string), `search?` (string), `owned_by_me?` (boolean) | JSON: workflow list |
| **get_workflow_details** | `platform_id` (string), `workflow_id` (string) | JSON: chain definition, components, variables |
| **execute_workflow** | `platform_id` (string), `workflow_id` (string), `query` (string), `input_variables?` (string), `modelparams?` (string), `conversation_id?` (string) | Execution result |
| **get_platform_status** | `platform_id?` (string) | JSON: connection status |
| **disconnect_platform** | `platform_id` (string) | JSON: confirmation |

### Parameter Details

| Tool | Parameter | Type | Required | Description |
|------|-----------|------|----------|-------------|
| connect_platform | platform_id | string | Yes | Unique connection label |
| connect_platform | name | string | Yes | Display name |
| connect_platform | base_url | string | Yes | Platform frontend URL |
| connect_platform | api_base_url | string | Yes | REST API base URL |
| connect_platform | websocket_url | string | Yes | WebSocket gateway URL |
| connect_platform | platform_token | string | Yes | JWT (stored in memory only) |
| connect_platform | heartbeat_interval | int | No | Seconds between heartbeats (default: 25) |
| execute_workflow | query | string | Yes | User prompt/instruction |
| execute_workflow | input_variables | string | No | JSON with template variable values |
| execute_workflow | modelparams | string | No | JSON with per-component config |
