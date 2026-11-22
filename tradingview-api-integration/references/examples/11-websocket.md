# Streaming (SSE & WebSocket)

- Source: product docs + handlers
- Live Requests: `disabled` (`tv_api.py` is REST-only; streaming needs a persistent connection)

Mint a JWT on the REST host, then connect to the returned `sseUrl` or `wsUrl`. The examples below use the TradingView API public hosts.

```text
POST https://api.tradingviewapi.com/api/token/generate   →  token, wsUrl, sseUrl
GET  https://ws.tradingviewapi.com/sse/stream?token=JWT&symbols=...
WS   wss://ws.tradingviewapi.com/ws?token=JWT
```

Do not call `/sse/stream` on the REST host. Do not send RapidAPI headers to `api.tradingviewapi.com` or `ws.tradingviewapi.com`.

## 1. Mint a stream JWT

`POST /api/token/generate` — see `15-token.md`. Console: `Authorization: Bearer YOUR_API_KEY`, body `{}`. Lifetime follows the Console plan.

```bash
curl --request POST \
  --url 'https://api.tradingviewapi.com/api/token/generate' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --data '{}'
```

Use the top-level `token`, `sseUrl` and `wsUrl` from the response.

## 2. SSE

`GET https://ws.tradingviewapi.com/sse/stream`

Query:

| Param | Required | Notes |
|-------|----------|--------|
| `token` | for `EventSource` | Stream JWT. Clients that support request headers can send it as an Authorization bearer token. |
| `symbols` | yes | Comma-separated `EXCHANGE:TICKER` |
| `type` | no | `quote` (default) or `price` |
| `fields` | no | Quote only. Choose `all` (default), `price`, `enhanced`, or a comma-separated list such as `lp,lp_time`. Check `connected.fields` for the effective selection. |
| `timeframe` | no | Price only. Select one of `1`, `5` (default), `15`, `30`, `60`, `240`, `D`, `W`, `M` per connection. Open separate connections for different resolutions. |

```bash
curl --request GET \
  --url 'https://ws.tradingviewapi.com/sse/stream?token=YOUR_JWT&symbols=BINANCE:BTCUSDT,NASDAQ:AAPL&type=quote&fields=lp,lp_time' \
  --header 'Accept: text/event-stream' \
  --no-buffer
```

For hourly candles on both symbols, use one price stream.

```bash
curl --no-buffer --header 'Authorization: Bearer YOUR_STREAM_JWT' \
  'https://ws.tradingviewapi.com/sse/stream?type=price&symbols=NASDAQ:AAPL,NASDAQ:MSFT&timeframe=60'
```

```javascript
const tokenRes = await fetch('https://api.tradingviewapi.com/api/token/generate', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_API_KEY'
  },
  body: JSON.stringify({})
});
const { token, sseUrl } = await tokenRes.json();
const streamUrl = sseUrl || 'https://ws.tradingviewapi.com/sse/stream';

const eventSource = new EventSource(
  `${streamUrl}?token=${token}&symbols=BINANCE:BTCUSDT,NASDAQ:AAPL&type=quote&fields=lp,lp_time`
);
eventSource.onmessage = (event) => {
  const update = JSON.parse(event.data);
  if (update.type === 'connected') {
    console.log('Subscribed fields', update.fields);
  } else if (update.type === 'quote_update') {
    console.log(update.symbol, update.data?.lp, update.data?.lp_time);
  }
};
```

For quotes, `data.lp_time` is the trade time in Unix seconds and `receivedAt` is the server receipt time in milliseconds. `sentAt` records when the server attempts the write. Periodic snapshot replays carry `replayed: true` and retain their original `receivedAt`. Read `snapshotIntervalMs` in the initial `connected` message to get the configured interval. A replay or a new `sentAt` alone is insufficient evidence of a new trade.

Read the JSON `type` on each SSE message. Possible values include `connected`, `quote_update`, `price_update`, `error`, `auth_expiring` and `auth_expired`. Heartbeats are SSE comments (`: heartbeat`).

On `subscriptions_reset` with `autoRestore: true`, keep the SSE connection open while the server restores the symbols. If restoration fails, the server sends `subscriptions_restore_failed` and closes the stream. On token expiry, open the replacement stream with a freshly minted JWT.

## 3. WebSocket

`wss://ws.tradingviewapi.com/ws?token=YOUR_JWT`

After connect, send JSON `{ "action": ... }`.

| action | fields | server `type` |
|--------|--------|----------------|
| `subscribe` | `symbol`, optional `timeframe` (default `5`) | `update` |
| `subscribe_quote` | `symbols` (one string or an array of up to 10 symbols), optional `fields` preset (`all`, `price`, `enhanced`) | `quote_update` |
| `ping` | — | `pong` |
| `status` | — | `status` |
| `unsubscribe` | `id` (omit to remove all subscriptions) | `unsubscribed` |
| `unsubscribe_quote` | `id` | `quote_unsubscribed` |

```javascript
import WebSocket from 'ws';

const tokenRes = await fetch('https://api.tradingviewapi.com/api/token/generate', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer YOUR_API_KEY'
  },
  body: JSON.stringify({})
});
const { token, wsUrl } = await tokenRes.json();
const streamUrl = wsUrl || 'wss://ws.tradingviewapi.com/ws';

const ws = new WebSocket(`${streamUrl}?token=${token}`);

ws.on('open', () => {
  ws.send(JSON.stringify({
    action: 'subscribe',
    id: 'price_btc',
    symbol: 'BINANCE:BTCUSDT',
    timeframe: '5'
  }));
  ws.send(JSON.stringify({
    action: 'subscribe_quote',
    id: 'quote_btc',
    symbols: ['BINANCE:BTCUSDT']
  }));
});

ws.on('message', (raw) => {
  const message = JSON.parse(raw.toString());
  if (message.type === 'update') {
    console.log('Price update:', message.symbol, message.data);
  } else if (message.type === 'quote_update') {
    console.log('Quote update:', message.symbol, message.data?.lp);
  }
});
```

```bash
# After minting a JWT:
websocat "wss://ws.tradingviewapi.com/ws?token=YOUR_JWT"
# then send:
# {"action":"subscribe_quote","id":"quote_btc","symbols":["BINANCE:BTCUSDT"]}
```

Limits: ≤10 subscriptions per connection, ≤10 symbols per quote subscription.

Interactive testers: https://www.tradingviewapi.com/ws-test/ and https://www.tradingviewapi.com/sse-test/
