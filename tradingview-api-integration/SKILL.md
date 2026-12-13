---
name: tradingview-api-integration
description: Use when integrating with, troubleshooting, or querying the TradingView Data API through hosted MCP, the tvapi CLI, Console REST, or RapidAPI. Covers quote fields, unadjusted OHLCV, futures settlement, commodity units, chart inputs, extended hours, replay, search filters, technical indicators, options, ETFs, financials, screeners, calendars, news, ideas, economic observations, metadata and streaming. Also use for endpoint selection, parameter validation, or setting up hosted MCP with Console OAuth in Cursor, VS Code, Claude Code, Claude Desktop, Codex, Gemini CLI, or Windsurf.
---

# TradingView API Integration

Help developers integrate the TradingView Data API and answer data questions by calling it live.

## Choose how to call the API

Honor an explicitly requested transport or backend. Otherwise:

1. Call the matching hosted `tradingview_*` tool when it is connected and supports the request. Tool names and arguments are in [mcp-tools.md](references/mcp-tools.md).
2. Use authenticated `tvapi` for supported Console REST requests when no matching MCP tool is available or the request needs REST parameters.
3. Use `scripts/tv_api.py` for RapidAPI or an existing Console API-key setup when the CLI is unavailable or unauthenticated. Use the direct API examples for streaming, manual token minting, and public paths outside `/api/` such as `/logo`.

Prefer Console for new REST integrations. Use RapidAPI when requested or when RapidAPI is the user's configured REST access. Console and RapidAPI have separate billing. Console OAuth and API keys share the account's REST quota. Report HTTP 402 (`monthly_quota_exhausted`) and honor `Retry-After` on HTTP 429 (`rate_limit_exceeded`). Do not switch backends after a quota or permission error.

Use REST for candle `adjustment=none`, `settlement_as_close`, `unit_id`, `replay`, `currency`, `backadjustment` and `strictTo`. Both transports support `session=extended` on intraday candles where available. MCP OHLCV accepts up to 5,000 bars and optional `summary`. MCP chart-style Price accepts up to 500 bars.

To reconstruct what a strategy could see mid-candle, pass `replay` in Unix seconds with a positive `range` and omit `from` and `to`. Replay returns standard Japanese candles. To page backward through ordinary history, use `to` and add `strictTo=true` when the cutoff is close to the current time.

Other REST-only operations include `GET /api/symbols`, logo, streaming tokens, SSE, WebSocket, health, news `sector` filters, search `hl` / `exchange` / `enable_grouping`, and related-asset `start` / `count`.

## Choose parameters for v1.2.0

Check the connected tool schema before sending new fields. If the user needs a REST-only option, keep it in the request and use an authorized REST client. Never silently substitute a differently adjusted series.

| Intent | Request and check |
| --- | --- |
| Reconcile a historical trade | Use `adjustment=none` for the as-traded price. For a split comparison, repeat with `adjustment=splits` (default), fixing the time window and matching `history[].time`. [Candle examples](references/examples/01-price-data.md) |
| Futures or commodity chart | On daily, weekly or monthly OHLCV with `info.has_settlement=true`, choose `settlement_as_close=true` for settlement or `false` for the last trade. For a unit conversion, check `info.unit_id`. Omit `unit_id` for replay. |
| Resolve a listing | Use `country`, `sector` and `industry`. Page REST market search with `start` plus the returned `count` while `symbols_remaining` is positive. Disable grouping. The symbol catalog uses `limit` and `offset`. [Search](references/examples/03-market-search.md) |
| Select fields | REST `fields` accepts one or more case-sensitive names on quotes and TA indicators. URL-encode `+` as `%2B`. For one minute use `interval=1` or `1m` with `minute_aliases=true`. [TA](references/examples/04-technical-analysis.md) |
| Compare listings or funds | Combine `filters` with `filter2` on supported scans, verify `fundamental_currency_code` on stock/ETF conversions, or rank related ETFs by `sort_by=HoldingWeight`. [Scans](references/examples/16-screener.md) · [ETF rankings](references/examples/19-etf.md) |
| Page results | Earnings and dividends use `limit` and `offset`. IPO has `preset` instead of paging. News accepts `provider`. Symbol ideas use `sort`, `type`, `is_video` and page numbers. Minds uses `next_cursor` as `c`. [Calendars](references/examples/08-calendar.md) · [News](references/examples/06-news.md) · [Ideas](references/examples/13-ideas.md) |

## Hosted MCP with Console OAuth

Add `https://mcp.tradingviewapi.com/mcp` as a remote HTTP server and complete Console authorization in the browser. The MCP client handles tokens and refresh. The configuration needs only the server URL and the client's transport setting. Basic supports testing. Ultra and Mega include MCP for production. Pro is REST-only.

For setup requests, give only the section for the user's client in [mcp-install.md](references/mcp-install.md). Use the [JWT or local RapidAPI MCP instructions](references/examples/10-mcp.md) for clients that need a manual fallback.

## Console REST with tvapi

`tvapi` sends REST requests to `https://api.tradingviewapi.com`. Use `tvapi status` to check the installed CLI's local credential state. For local setup, use Node.js 22 or newer, install the CLI, and have the user authorize it in Console:

```bash
npm install -g @tradingviewapi/cli
tvapi login
tvapi status
```

A data request verifies online access. For CI or SSH, set `TRADINGVIEW_API_KEY` in the environment or secret store. It takes precedence over a saved CLI login. CLI OAuth grants `market:read` for supported Console REST operations. Use the MCP client's own sign-in for hosted MCP.

Prefer the dedicated commands in `tvapi` 0.2.0 or later. Use `tvapi <command> --help` to check its flags. For older installations or when copying a REST path from the endpoint catalog, use `tvapi request METHOD '/api/…'` with the same query string and `--body`. CLI stdout contains the REST JSON, including API error and partial-failure responses. Check the exit code and read stderr for diagnostics.

```bash
tvapi search Apple --filter stock
tvapi quote NASDAQ:AAPL
tvapi candles NASDAQ:AAPL --timeframe 5 --session extended --range 100 --summary true
tvapi candles BINANCE:BTCUSDT --timeframe 1 --replay 1795065570 --range 3
tvapi screener scan --body '{"symbols":["NASDAQ:AAPL","BINANCE:BTCUSDT"],"fields":["close","RSI|60"]}'
```

If the installed command lacks a new flag, pass a quoted path to `tvapi request`. For example, compare the August 28, 2020 AAPL close before and after split adjustment. Match the candle at `1598621400` in both responses.

```bash
for mode in none splits; do
  tvapi request GET "/api/price/ohlcv/NASDAQ:AAPL?timeframe=1D&range=7&to=1599004800&adjustment=$mode"
done
```

[CLI guide](https://www.tradingviewapi.com/cli/) · [v1.2.0 usage guide](https://www.tradingviewapi.com/blog/tradingview-data-api-v1-2-0-guide/)

## API-key REST with Python

`scripts/tv_api.py` uses only the Python standard library. Select RapidAPI with `--rapid` and `RAPIDAPI_KEY` or the skill's `.rapidapi-key` file:

```bash
python3 scripts/tv_api.py --rapid GET '/api/quote/NASDAQ:AAPL'
```

Use `--backend console` with `TRADINGVIEW_API_KEY` or `.api-key` for an existing Console setup. An explicit `--key` overrides credential lookup for the selected backend. With no backend or base URL override, the helper resolves the key in this order and infers the backend from the source:

1. `--key` CLI argument
2. `TRADINGVIEW_API_KEY` environment variable
3. `RAPIDAPI_KEY` environment variable
4. `.api-key` file in this skill's root directory
5. `.rapidapi-key` file in this skill's root directory

With no configured credential, offer Console OAuth for supported market-data requests. For explicit RapidAPI or an operation that requires an API key, have the user configure the matching key. Save a Console key to `.api-key` only with explicit consent:

```bash
python3 scripts/tv_api.py --save-key 'THE_KEY'
```

This writes `.api-key` with mode 0600.

## Choosing the right endpoint

Map the user's need to an endpoint family. MCP names in parentheses.

| User wants | Endpoint(s) | Example file |
|------------|-------------|--------------|
| Find a symbol / "what's the ticker for X" | `GET /api/search/market/{query}` (`tradingview_search_market`) | `03-market-search.md` |
| Browse the symbol catalog | `GET /api/symbols?q=&exchange=&type=` (REST only) | catalog |
| Current price, change, volume | `GET /api/quote/{symbol}` or `POST /api/quote/batch` (≤10) (`tradingview_get_quote` / `_batch`) | `02-quote-data.md` |
| Option chain (expiries, strikes, OPRA codes) | `GET /api/options/{symbol}?expiration=` (`tradingview_get_options`) — then quote the contract | `18-options.md` |
| ETF AUM, NAV, holdings | `GET /api/etf/{symbol}?limit=` (`tradingview_get_etf`) — not `market-data/.../related/etfs` | `19-etf.md` |
| Real Japanese OHLCV | `GET /api/price/ohlcv/{symbol}` or `POST /api/price/ohlcv/batch` (`tradingview_get_ohlcv` / `_batch`) | `01-price-data.md` |
| Chart candles | `GET /api/price/{symbol}` (`tradingview_get_price`). Default `HeikinAshi`. Send chart `inputs` as JSON text in the query or an object per batch item. | `01-price-data.md` |
| Earnings / dividend / split markers | `GET /api/price/{symbol}/events` (`tradingview_get_price_events`) | catalog |
| Buy/Sell signals, RSI, MACD | `GET /api/ta/{symbol}` or `/api/ta/{symbol}/indicators?interval=` (`tradingview_get_ta`) | `04-technical-analysis.md` |
| Company profile, PE, financials, forecast, related bonds/ETFs | `GET /api/market-data/{symbol}/...` (`tradingview_get_market_data` `category`) | `12-market-data.md` |
| Financial metrics, fiscal-period rows, analyst consensus | `GET /api/market-data/{symbol}?view=financials`, `/history-quarterly` or `/history-annual` with `format=rows`, `/forecast?format=normalized` (`tradingview_get_financials`, `tradingview_get_financial_history`, `tradingview_get_forecasts`) | `12-market-data.md` |
| Top gainers/losers, rankings | `GET /api/leaderboard/{stocks\|crypto\|etfs\|forex\|futures\|indices\|bonds\|corporate-bonds}` (`tradingview_get_leaderboard`) | `05-leaderboards.md` |
| Custom filtering | `POST /api/screener/.../scan` (`tradingview_screen_assets`) | `16-screener.md` |
| Raw fields for known symbols | `POST /api/screener/scan` with `symbols` and `fields` (`tradingview_get_symbol_data` or `tradingview_get_symbol_data_batch` with `columns`) | `16-screener.md` |
| News | `GET /api/news?paginate=true&limit=20&offset=0` pages through up to 200 recent headlines. Detail via `GET /api/news/{newsId}` (`tradingview_get_news` / `_detail`). | `06-news.md` |
| Trading ideas / community sentiment | `GET /api/ideas/hot`, `/editors-picks`, `/list/{symbol}`, `/{symbol}/minds` (`tradingview_get_ideas_*` / `_minds`) | `13-ideas.md` |
| Earnings / IPO / dividend / macro dates | `GET /api/calendar/{earnings\|ipo\|revenue\|economic}?from=&to=` (Unix seconds, ≤40-day window) (`tradingview_get_calendar`) | `08-calendar.md` |
| Events for a watchlist or filtered economic releases | Add `symbols` to earnings/revenue, or `countries`, `currencies`, `category`, `min_importance` to economic. Dedicated MCP tools `tradingview_get_earnings_calendar`, `tradingview_get_dividends_calendar`, and `tradingview_get_economic_calendar` accept ISO dates. | `08-calendar.md` |
| GDP, inflation, interest rates | `GET /api/world-economy/indicators/{slug}?region=` (`tradingview_get_world_economy_indicators`) | `14-world-economy.md` |
| Historical economic observations | Discover tickers with `GET /api/metadata/world-economy/indicators?view=symbols&country=US`, then query `GET /api/price/ohlcv/{symbol}?format=observations` (`tradingview_get_economic_symbols`, `tradingview_get_economic_data`) | `14-world-economy.md` |
| Symbol logo image | `GET /logo?url={logoid}` (public, no key; REST only) | `09-logo.md` |
| Live streaming updates | `POST /api/token/generate` → SSE/WS on `ws.tradingviewapi.com` (REST only) | `15-token.md`, `11-websocket.md` |
| MCP for Cursor / VS Code / Claude / Codex / Gemini / Windsurf | Hosted `https://mcp.tradingviewapi.com/mcp` with Console OAuth | `mcp-install.md` |
| Valid parameter values | `GET /api/metadata/...` (`tradingview_get_metadata`) | `07-metadata.md` |

Full parameter tables, enums, and request/response shapes: **[references/endpoint-catalog.md](references/endpoint-catalog.md)**.

When updating an older research integration, match its former route to the current method, parameters and response fields in the [November research migration table](references/research-route-migration.md).

A machine-readable OpenAPI 3.0 spec snapshot is at `references/openapi.json` (too large to read whole; query it instead):

```bash
python3 -c "import json; print('\n'.join(json.load(open('references/openapi.json'))['paths']))"
python3 -c "import json; print(json.dumps(json.load(open('references/openapi.json'))['paths']['/api/quote/{symbol}'], indent=2))"
```

The bundled v1.2.0 REST snapshot reports OpenAPI `info.version=2.4.0`. Compare parameter definitions when checking release support. The public website snapshot may lag the live service during a rollout. Fetch a temporary copy when needed.

```bash
curl -fsSL https://www.tradingviewapi.com/openapi.json -o /tmp/tradingview-openapi.json
```

Captured request/response examples live in `references/examples/` (file names listed in the table above). Consult the example file before parsing a response shape you haven't seen. Repeated result rows and long string values are truncated with `(truncated)` markers. Real responses contain the full data.

## Parameters that come from metadata

The following public metadata endpoints list accepted parameter values. The economic ticker directory (`view=symbols`) requires authentication. A Console API key or RapidAPI credential can access this view. CLI OAuth access depends on the deployed REST scope.

- `market_code` / calendar `market` / screener `market` → `GET /api/metadata/markets`
- leaderboard `tab` → `GET /api/metadata/tabs?type={stocks|indices|crypto|futures|currencies|bonds|corporate_bonds|etfs}`
- leaderboard `columnset` → `GET /api/metadata/columnsets`
- `lang` → `GET /api/metadata/languages` (`zh_CN` / `zh_TW` on REST; news/MCP also accept `zh-Hans`)
- world-economy `indicator` slug → `GET /api/metadata/world-economy/indicators`
- exchange names for screener filters → `GET /api/metadata/exchanges`

When unsure whether a parameter value is valid, fetch the metadata endpoint (or `tradingview_get_metadata`) first instead of guessing.

## Screener workflow

For a market-wide scan:

1. Pick asset type: `stock`, `crypto`, `etf`, `bond`, `cex`, `dex`
2. `GET /api/screener/presets?asset_type=...` → choose `preset_fields` (column groups)
3. `GET /api/screener/filter-options?asset_type=...&lang=en` → discover filter field ids, operations, and enum values
4. `POST /api/screener/{...}/scan` with body `{ market, range, preset_fields, filters, sort }`

Filter syntax: array = multi-select, `{ "operation": "greater_or_equal", "value": n }` = comparison, scalar = equality. Details in the catalog.

For known tickers, discover raw columns with `GET /api/screener/presets?format=columns&asset_type=all&search=RSI` (`tradingview_get_screener_columns`). Send 1–50 symbols and 1–100 fields to `POST /api/screener/scan`. Read the rows under `data.data` and check `data.missing` for absent symbols. This mode preserves raw keys such as `RSI|60`.

## Streaming (WebSocket & SSE)

Mint a streaming JWT with a Console API key, then connect to `ws.tradingviewapi.com`. The streaming host serves `/sse/stream` and `/ws`.

```bash
curl --request POST \
  --url 'https://api.tradingviewapi.com/api/token/generate' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --data '{}'
```

Both streams support `session=regular` (default) or `extended`. For quotes use `fields=lp,lp_time` or a single field like `bid`. For candles choose `timeframe`, `adjustment`, `currency` and `backadjustment`. SSE uses `type=quote` or `type=price` and one interval per price connection.

Open `wss://ws.tradingviewapi.com/ws?token=YOUR_JWT`. Send `subscribe` with `symbol` for candles or `subscribe_quote` with a `symbols` array for quotes. Use separate IDs for different settings. Verify the actual `update` or `quote_update` payload. SSE candle events use `price_update`.

When generating client code for streaming, read **[references/examples/11-websocket.md](references/examples/11-websocket.md)** (and `15-token.md` for the mint response).

## Symbol format

Always `EXCHANGE:TICKER` (e.g. `NASDAQ:AAPL`, `BINANCE:BTCUSDT`, `HKEX:9988`). Option contracts use `OPRA:AAPL261218C330.0`, not `NASDAQ:AAPL261218C330.0`. If the user gives a bare name ("Apple", "比亚迪"), resolve it via `/api/search/market/` or `tradingview_search_market` first.

Quote on the **underlying** never includes the chain (`has_options` / `families`) or ETF holdings. `fields=enhanced` adds contract scalars (`strike`, `expiration`, `option-type`) on an OPRA id and ETF scalars (`aum`, `nav`) on a fund. No implied volatility, Greeks, or open interest.

## Answering data questions

When the user asks a data question (not an integration question):

1. Choose the access method above, then resolve symbols via search and fetch required parameter metadata.
2. Use standard OHLCV (`tradingview_get_ohlcv` / `/api/price/ohlcv/{symbol}`) for real prices, returns, stops, or backtests. Use `/api/price/{symbol}` for Heikin-Ashi or Range when requested.
3. Summarize the result and cite the MCP tool, CLI command, or REST endpoint used.
