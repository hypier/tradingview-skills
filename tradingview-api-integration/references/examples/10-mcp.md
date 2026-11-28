# MCP setup

Public guide: https://www.tradingviewapi.com/mcp/

After connecting, use `tools/list` to inspect the hosted tools and their input schemas. The [MCP tool map](../mcp-tools.md) lists the 38 tools, including financial snapshots and history, per-symbol calendars, raw scanner fields and macro observation history.

Add the hosted URL and **sign in with Console OAuth** for the standard setup. The MCP client stores and refreshes the credentials. Manual JWT and local RapidAPI OpenAPI MCP instructions are below.

Plans that include MCP: **Basic** (testing), **Ultra** / **Mega** (production). **Pro does not include MCP**. Get a Console account at https://console.tvapis.com/start.

Use an API key with the REST host only when minting a manual MCP JWT. Send an MCP access token to `https://mcp.tradingviewapi.com/mcp`. For OAuth, the MCP client sets the authorization header.

## Install (OAuth)

Per-IDE one-click links, CLI commands, and JSON configs (Cursor, VS Code, Claude Code, Claude Desktop, Codex, Gemini, Windsurf): **[mcp-install.md](../mcp-install.md)**.

After install, the first connection opens Console in the browser. The client stores refresh credentials. Older clients may use `"type": "streamable-http"` instead of `"http"`. Use POST for JSON-RPC methods such as `initialize`, `tools/list` and `tools/call`. GET on `/mcp` returns an HTTP 401 OAuth challenge without credentials. An authenticated GET returns JSON describing the stateless HTTP service.

For example, this `tools/call` request compares two named symbols using the same raw scanner columns. Read each returned row's `symbol` and `values` in `result.structuredContent.data`. Check `result.structuredContent.missing` for unresolved symbols.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "tradingview_get_symbol_data_batch",
    "arguments": {"symbols": ["NASDAQ:AAPL", "NASDAQ:MSFT"], "columns": ["close", "market_cap_basic"]}
  }
}
```

## JWT fallback

Use when the client cannot complete OAuth, when testing at https://www.tradingviewapi.com/mcp-test/, or when a RapidAPI subscriber wants the hosted `tradingview_*` tools.

`POST /api/mcp/generate`

Console:

```bash
curl --request POST \
	--url 'https://api.tradingviewapi.com/api/mcp/generate' \
	--header 'Content-Type: application/json' \
	--header 'Authorization: Bearer YOUR_API_KEY' \
	--data '{}'
```

RapidAPI:

```bash
curl -X POST https://tradingview-data1.p.rapidapi.com/api/mcp/generate \
  -H "x-rapidapi-host: tradingview-data1.p.rapidapi.com" \
  -H "x-rapidapi-key: YOUR_RAPIDAPI_KEY"
```

For Console, an empty object uses the default MCP URL. To bind the token to the hosted URL explicitly, include `"resource":"https://mcp.tradingviewapi.com/mcp"` in the request body. The service checks the resource against its configured URLs. Token lifetime follows your plan. Read the issued lifetime and expiry from `expiresIn` and `expiresAt` (Unix milliseconds). The response also includes `token`, `mcpUrl`, `exampleConfig` and `exampleConfigStreamableHttp`.

Put the JWT on the **hosted** URL. OAuth clients set headers for you. Manual JWT headers:

```
Content-Type: application/json
Accept: application/json, text/event-stream
mcp-protocol-version: 2025-03-26
Authorization: Bearer YOUR_TOKEN
```

```json
{
  "mcpServers": {
    "tradingview": {
      "type": "http",
      "url": "https://mcp.tradingviewapi.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN_HERE",
        "Accept": "application/json, text/event-stream"
      }
    }
  }
}
```

OAuth clients refresh their credentials automatically. Regenerate a manual JWT before `expiresAt`. Token generation is subject to the active plan’s monthly limit. Hosted MCP tool calls are excluded from monthly REST request usage.

## Local OpenAPI MCP (RapidAPI only)

For RapidAPI subscribers without Console. Local `npx` process, RapidAPI quota, OpenAPI tool names — **not** hosted `tradingview_*`. Cursor / VS Code / Claude should use the hosted install above instead.

```json
{
  "mcpServers": {
    "tradingview-data": {
      "command": "npx",
      "args": ["-y", "@ivotoby/openapi-mcp-server"],
      "env": {
        "API_BASE_URL": "https://tradingview-data1.p.rapidapi.com",
        "OPENAPI_SPEC_PATH": "https://www.tradingviewapi.com/openapi.json",
        "API_HEADERS": "x-rapidapi-host:tradingview-data1.p.rapidapi.com,x-rapidapi-key: YOUR_RAPIDAPI_KEY"
      }
    }
  }
}
```
