# Streaming (SSE & WebSocket)

- Source: product docs + handlers
- Live Requests: `disabled` (streaming needs a persistent connection)

Mint a JWT on the REST host, then connect to the returned `sseUrl` or `wsUrl`. The examples below use the TradingView API public hosts.

```text
POST https://api.tradingviewapi.com/api/token/generate   →  token, wsUrl, sseUrl
GET  https://ws.tradingviewapi.com/sse/stream?token=JWT&symbols=...
WS   wss://ws.tradingviewapi.com/ws?token=JWT
```

Use `tvapi`, `tv_api.py` or hosted MCP tools for snapshots. For live updates, open an SSE or WebSocket connection on the stream host. Do not send RapidAPI headers to `api.tradingviewapi.com` or `ws.tradingviewapi.com`.

## 1. Mint a stream JWT

Call [`POST /api/token/generate`](15-token.md) from your server with a Console API key. Lifetime follows the Console plan.

```bash
curl --request POST \
  --url 'https://api.tradingviewapi.com/api/token/generate' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --data '{}'
```

Use the top-level `token`, `sseUrl` and `wsUrl` from the response. Keep your API key on the server. Treat the stream JWT and URLs containing it as secrets.

## Market options shared by SSE and WebSocket

Pass these as SSE query parameters or top-level fields on a WebSocket subscription message. Omit price-only options on quote subscriptions and `fields` on price subscriptions. The server ignores them in those cases.

| Option | Applies to | Values |
|--------|------------|--------|
| `session` | Both | `regular` (default) or `extended` where supported. Use [REST quotes](02-quote-data.md) for separate `premarket` or `postmarket` snapshots. |
| `fields` | Quote | `all` (default), `price` (`lp` only), `enhanced`, a single supported field like `bid`, or one comma-separated string like `lp,lp_time,bid,ask`. |
| `timeframe` | Price | `1`, `5` (default), `15`, `30`, `60`, `240`, `D`, `W`, `M`. |
| `adjustment` | Price | `splits` (default), `dividends` for splits and cash dividends, or `none` for unadjusted prices. |
| `currency` | Price | Target code such as `EUR` if the instrument supports conversion. |
| `backadjustment` | Price | `true` to adjust continuous futures across rolls, `false` to preserve gaps. If omitted, only `adjustment=dividends` enables it. |

Field names are case-sensitive. Blank or unsupported selections fall back to `all`. Use [standard REST OHLCV](01-price-data.md) for `1D`/`1W`/`1M` aliases, `settlement_as_close` or `unit_id`.

## 2. SSE

`GET https://ws.tradingviewapi.com/sse/stream`

Use one set of market options for all symbols on the SSE connection. Open a separate connection for each additional timeframe or session.

| Param | Required | Notes |
|-------|----------|--------|
| `token` | for `EventSource` | Stream JWT. Clients that support request headers can send it as an Authorization bearer token. |
| `symbols` | yes | Comma-separated `EXCHANGE:TICKER` |
| `type` | no | `quote` (default) or `price` |

Send `fields` once. Repeated `fields` parameters fall back to `all`. The initial `connected.fields` reports the effective preset string or a sorted, deduplicated array of field names. With a custom selection, a change to any selected field can trigger a quote update.

```bash
curl --request GET \
  --url 'https://ws.tradingviewapi.com/sse/stream?symbols=NASDAQ:AAPL,NASDAQ:MSFT&type=quote&session=extended&fields=lp,lp_time' \
  --header 'Authorization: Bearer YOUR_STREAM_JWT' \
  --header 'Accept: text/event-stream' \
  --no-buffer
```

For hourly candles on both symbols, request unadjusted extended-hours prices in euros.

```bash
curl --no-buffer --header 'Authorization: Bearer YOUR_STREAM_JWT' \
  'https://ws.tradingviewapi.com/sse/stream?type=price&symbols=NASDAQ:AAPL,NASDAQ:MSFT&timeframe=60&session=extended&adjustment=none&currency=EUR&backadjustment=false'
```

In a browser, pass the short-lived JWT and SSE URL from your backend to `openQuoteStream`. Call `close()` on the returned stream when finished.

```javascript
function openQuoteStream({ token, sseUrl }) {
  const url = new URL(sseUrl);
  url.search = new URLSearchParams({
    token, symbols: 'NASDAQ:AAPL,NASDAQ:MSFT', type: 'quote',
    session: 'extended', fields: 'lp,lp_time'
  });
  const stream = new EventSource(url);
  stream.onmessage = (event) => {
    const update = JSON.parse(event.data);
    if (update.type === 'connected') {
      console.log('Subscribed fields', update.fields);
    } else if (update.type === 'quote_update') {
      console.log(update.symbol, update.data?.lp, update.data?.lp_time);
    }
  };
  return stream;
}
```

For quotes, `data.lp_time` is the trade time in Unix seconds and `receivedAt` is the server receipt time in milliseconds. `sentAt` records when the server attempts the write. Periodic snapshot replays carry `replayed: true` and retain their original `receivedAt`. Read `snapshotIntervalMs` in the initial `connected` message to get the configured interval. A replay or a new `sentAt` alone is insufficient evidence of a new trade.

An invalid session, price option or repeated price timeframe can cause HTTP 400 before streaming starts. A conversion failure can arrive later as `type=error`. Read the JSON `type` on each SSE message. Possible values include `connected`, `quote_update`, `price_update`, `error`, `auth_expiring` and `auth_expired`. Heartbeats are SSE comments (`: heartbeat`).

On `subscriptions_reset` with `autoRestore: true`, keep the SSE connection open while the server restores the symbols. If restoration fails, the server sends `subscriptions_restore_failed` and closes the stream. On token expiry, open the replacement stream with a freshly minted JWT.

## 3. WebSocket

`wss://ws.tradingviewapi.com/ws?token=YOUR_JWT`

Once connected, send a JSON message with an `action`.

| action | fields | server `type` |
|--------|--------|----------------|
| `subscribe` | `symbol`, optional `timeframe`, `session`, `adjustment`, `currency`, `backadjustment`, `range`, `type`, `inputs` | `history` when requested, `update` |
| `subscribe_quote` | `symbols` (one string or an array of up to 10 symbols), optional `session` and `fields` | `quote_subscribed`, `quote_update` |
| `ping` | — | `pong` |
| `status` | — | `status` |
| `unsubscribe` | `id` (omit to remove all subscriptions) | `unsubscribed` |
| `unsubscribe_quote` | `id` | `quote_unsubscribed` |

Use distinct `id` values for simultaneous subscriptions, including two sessions on the same symbol. Match replies by `subscriptionId`. Invalid market options can produce an `error` with code `INVALID_PARAMETER`. The separate `subscribe_quote_fast` action does not take these market options.

On `subscribe`, `type` selects a chart style. For example, use `"type":"Range","inputs":{"range":10,"phantomBars":false}` for range bars. In an SSE query, `type` selects the stream kind.

This Node.js example uses the `ws` package and a server-side Console key.

```javascript
import WebSocket from 'ws';

const tokenRes = await fetch('https://api.tradingviewapi.com/api/token/generate', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${process.env.TRADINGVIEW_API_KEY}`
  },
  body: JSON.stringify({})
});
if (!tokenRes.ok) throw new Error(`Token request failed (${tokenRes.status})`);
const { token, wsUrl } = await tokenRes.json();
const streamUrl = new URL(wsUrl);
streamUrl.searchParams.set('token', token);
const ws = new WebSocket(streamUrl);

ws.on('open', () => {
  ws.send(JSON.stringify({
    action: 'subscribe',
    id: 'price_aapl',
    symbol: 'NASDAQ:AAPL',
    timeframe: '5',
    session: 'extended',
    adjustment: 'none',
    currency: 'EUR',
    backadjustment: false
  }));
  ws.send(JSON.stringify({
    action: 'subscribe_quote',
    id: 'quote_us',
    symbols: ['NASDAQ:AAPL', 'NASDAQ:MSFT'],
    session: 'extended',
    fields: 'lp,lp_time'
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
# {"action":"subscribe_quote","id":"quote_bid","symbols":["NASDAQ:AAPL"],"session":"regular","fields":"bid"}
```

Each connection accepts up to 10 subscriptions. Each quote subscription accepts up to 10 symbols.

Try the [WebSocket tester](https://www.tradingviewapi.com/ws-test/) or the [SSE tester](https://www.tradingviewapi.com/sse-test/).
