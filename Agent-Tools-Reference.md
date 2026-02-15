# Agent Tools Reference

MCP Grid exposes **21 tools** organized into three adapters.

---

## Local MCP Server Management (9 tools)

### `discover_servers`
Browse servers by category, search, or tag.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `category` | string | No | Filter by category (e.g., 'browser-automation') |
| `search` | string | No | Search servers by name or description |
| `tag` | string | No | Filter by tag (e.g., 'browser', 'database') |

### `configure_server`
Create an instance with specific configuration options.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `server_id` | string | Yes | The server ID from discover_servers |
| `config` | string | No | JSON string with configuration options |
| `session_id` | string | No | Agent session identifier (auto-detected) |

### `activate_server`
Start a configured server instance and discover its tools.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `instance_id` | string | Yes | The instance ID from configure_server |

### `call_tool`
Execute a tool on an active server instance.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `instance_id` | string | Yes | Target server instance |
| `tool_name` | string | Yes | Name of the tool to call |
| `arguments` | string | No | JSON string with tool arguments |

### `deactivate_server`
Stop an instance and free resources.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `instance_id` | string | Yes | The instance to stop |

### `get_server_status`
Check instance status and call statistics.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `instance_id` | string | No | Specific instance to check |
| `session_id` | string | No | Agent session identifier |

### `list_active_tools`
List all tools available on active instances.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `instance_id` | string | No | Filter to a specific instance |
| `session_id` | string | No | Agent session identifier |

### `parallel_call`
Execute multiple tool calls across different instances in parallel.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `calls_json` | string | Yes | JSON array of call objects: `[{"instance_id": "...", "tool_name": "...", "arguments": {...}}]` |
| `session_id` | string | No | Agent session identifier |

### `import_mcp_config`
Import servers from standard mcp.json format.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `config_json` | string | Yes | JSON string in mcp.json format |
| `source_name` | string | No | Label for this import source |

---

## OpenAPI-to-MCP Adapter (6 tools)

### `import_openapi_spec`
Import an OpenAPI/Swagger spec and auto-discover endpoints as tools.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `source` | string | Yes | URL, file path, or raw JSON/YAML string |
| `source_type` | string | No | Hint: 'url', 'file', 'string', or 'auto' |
| `plugin_name` | string | No | Custom name for this API plugin |

### `list_api_tools`
List all discovered API operations from an imported spec.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `plugin_name` | string | Yes | The plugin name from import_openapi_spec |
| `search` | string | No | Search operations by name/path/description |
| `tag` | string | No | Filter by OpenAPI tag |
| `show_disabled` | boolean | No | Include disabled operations |

### `configure_api_auth`
Set authentication credentials for an imported API.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `plugin_name` | string | Yes | The plugin name |
| `credentials` | string | Yes | JSON: `{"BearerAuth": "eyJ...", "ApiKeyAuth": "sk-..."}` |

### `customize_api_tool`
Rename, re-describe, or enable/disable an API tool.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `plugin_name` | string | Yes | The plugin name |
| `operation_id` | string | Yes | The operation ID to customize |
| `tool_name` | string | No | New tool name |
| `tool_description` | string | No | New description |
| `enabled` | boolean | No | Enable or disable |

### `call_api_tool`
Execute an API operation as an MCP tool call.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `plugin_name` | string | Yes | The plugin name |
| `tool_name` | string | Yes | The tool name from list_api_tools |
| `arguments` | string | No | JSON string with parameters |

### `get_api_tool_schema`
Get the full JSON Schema for an API tool's input parameters.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `plugin_name` | string | Yes | The plugin name |
| `tool_name` | string | Yes | The tool name |

---

## Enterprise Platform Integration (6 tools)

### `connect_platform`
Connect to an enterprise AI workflow platform with a JWT token.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `platform_id` | string | Yes | Unique identifier for this connection |
| `name` | string | Yes | Display name |
| `base_url` | string | Yes | Platform frontend URL |
| `api_base_url` | string | Yes | REST API base URL |
| `websocket_url` | string | Yes | WebSocket gateway URL |
| `platform_token` | string | Yes | JWT token (stored in memory only) |
| `heartbeat_interval` | integer | No | Seconds between heartbeats (default: 25) |

### `list_workflows`
List available workflow chains on a connected platform.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `platform_id` | string | Yes | The platform connection ID |
| `search` | string | No | Filter by title keyword |
| `owned_by_me` | boolean | No | Only show user's own workflows |

### `get_workflow_details`
Get the full definition of a workflow chain.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `platform_id` | string | Yes | The platform connection ID |
| `workflow_id` | string | Yes | UUID of the workflow |

### `execute_workflow`
Execute a workflow chain via WebSocket.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `platform_id` | string | Yes | The platform connection ID |
| `workflow_id` | string | Yes | UUID of the workflow |
| `query` | string | Yes | The user's prompt/instruction |
| `input_variables` | string | No | JSON string with template variable values |
| `modelparams` | string | No | JSON string with per-component config |
| `conversation_id` | string | No | Continue a previous conversation |

### `get_platform_status`
Check connection status and token validity.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `platform_id` | string | No | Specific platform to check |

### `disconnect_platform`
Disconnect from a platform and clear all tokens from memory.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `platform_id` | string | Yes | The platform to disconnect |
