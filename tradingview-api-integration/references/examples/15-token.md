# Token

- Source: `openapi.json`
- Live Requests: `disabled`

Use a Console API key on your server to mint a JWT for [SSE and WebSocket](11-websocket.md). Keep the mint request body empty (`{}`). Choose `session`, `fields` and price settings in the SSE query or WebSocket subscription message. Never send a stream JWT as a REST credential.

## Generate JWT Token

`POST /api/token/generate`

### Request

```bash
curl --request POST \
	--url 'https://api.tradingviewapi.com/api/token/generate' \
	--header 'Content-Type: application/json' \
	--header 'Authorization: Bearer YOUR_API_KEY' \
	--data '{}'
```

### Response

Read the top-level `token`, `wsUrl` and `sseUrl`. The lifetime depends on your plan. Use `expiresAt` (Unix milliseconds) to refresh before expiry. Keep `token` and `sseExample` out of logs. The example uses a placeholder JWT.

```json
{
  "success": true,
  "token": "YOUR_STREAM_JWT",
  "expiresIn": "30 minutes",
  "expiresAt": 1776769473000,
  "wsUrl": "wss://ws.tradingviewapi.com/ws",
  "sseUrl": "https://ws.tradingviewapi.com/sse/stream",
  "sseExample": "curl --location 'https://ws.tradingviewapi.com/sse/stream?token=YOUR_STREAM_JWT&symbols=BINANCE:BTCUSDT,BINANCE:ETHUSDT'"
}
```
