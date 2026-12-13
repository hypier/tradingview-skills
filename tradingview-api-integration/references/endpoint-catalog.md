# TradingView Data API — Endpoint Catalog

Parameters for TradingView Data API v1.2.0. [OpenAPI snapshot](openapi.json) includes operation-specific enums and examples. Its `info.version` is 2.4.0.

- Recommended base URL: `https://api.tradingviewapi.com`
- Console authentication uses `Authorization: Bearer <API_KEY>`. A REST OAuth access token with `market:read` also grants access to the supported market-data operations. Use an entitled API key to mint a stream or MCP JWT.
- Alternate RapidAPI host: `https://tradingview-data1.p.rapidapi.com` with `x-rapidapi-host` + `x-rapidapi-key`
- Check the HTTP status and the JSON `success` flag. Some data routes return HTTP 200 with `success: false` for invalid symbols or parameters. Price and quote batches report each item’s `success` in `data.data[]`.

## Table of Contents

1. [Conventions (symbol format, enums, metadata cross-reference)](#conventions)
2. [Price Data `/api/price`](#1-price-data)
3. [Real-time Quote `/api/quote`](#2-real-time-quote)
4. [Options `/api/options`](#options)
5. [ETF `/api/etf`](#etf)
6. [Market Data (fundamentals) `/api/market-data`](#3-market-data)
7. [Market Search `/api/search`](#4-market-search)
8. [Symbol Catalog `/api/symbols`](#5-symbol-catalog)
9. [Technical Analysis `/api/ta`](#6-technical-analysis)
10. [News `/api/news`](#7-news)
11. [Community Ideas `/api/ideas`](#8-community-ideas)
12. [Leaderboards `/api/leaderboard`](#9-leaderboards)
13. [Screener `/api/screener`](#10-screener)
14. [Metadata `/api/metadata`](#11-metadata)
15. [World Economy `/api/world-economy`](#12-world-economy)
16. [Economic Calendar `/api/calendar`](#13-economic-calendar)
17. [Logo Proxy `/logo`](#14-logo-proxy)
18. [Token & MCP](#15-token--mcp)
19. [Realtime: SSE & WebSocket](#16-realtime-sse--websocket)

Hosted MCP (38 `tradingview_*` tools): [mcp-tools.md](mcp-tools.md). Install / OAuth / JWT: [examples/10-mcp.md](examples/10-mcp.md) and https://www.tradingviewapi.com/mcp/.

---

## Conventions

### Symbol format

- Standard: `EXCHANGE:TICKER` — e.g. `NASDAQ:AAPL`, `BINANCE:BTCUSDT`, `HKEX:9988`, `ECONOMICS:USGDP`
- The server also accepts `EXCHANGE-TICKER` (first `-` is converted to `:`), useful when `:` is awkward in URLs
- Find valid symbols with `GET /api/search/market/{query}`

### Common enums

| Name | Values |
|------|--------|
| `timeframe` | `1`, `5`, `15`, `30`, `60`, `240`, `D`, `W`, `M`. Standard OHLCV also accepts `1D`, `1W`, `1M`. |
| TA `interval` | `1`, `5`, `15`, `30`, `60`, `120`, `240`, `1D`, `1W`, `1M` (aliases `1h`/`2h`/`4h`) |
| chart `type` | `HeikinAshi` (**default on `/api/price`**), `Japanese`, `Range`, `Renko`, `LineBreak`, `Kagi`, `PointAndFigure` |
| price `adjustment` | `splits` (default), `dividends`, `none` |
| REST quote `session` | `regular` (default), `extended`, `premarket`, `postmarket` |
| quote `fields` | `all` (default), `price`, `enhanced`, a single field or a comma-separated field list |
| search `filter` | `stock`, `crypto`, `forex`, `futures`, `index`, `funds`, `bond`, `options`, `economic`, `undefined` (empty = all) |
| symbols catalog `type` | `stock`, `fund`, `dr`, `bond`, `futures`, `forex`, `spot`, `swap`, `structured` |
| world-economy `region` | `g20` (default), `world`, `north-america`, `europe`, `middle-east-africa`, `latin-america`, `asia-pacific` |
| screener `asset_type` | `stock`, `crypto`, `etf`, `bond`, `cex`, `dex` |
| `lang` | REST metadata: `en`, `zh_CN`, `zh_TW`, `de`, `fr`, `es`, `it`, `pl`, `tr`, `ru`, `pt`, `id`, `ms`, `th`, `vi`, `ja`, `ko`, `ar`, `he`. News/MCP also accept `zh-Hans`. |

### Metadata cross-reference (where parameter values come from)

| Parameter | Used by | Source endpoint |
|-----------|---------|-----------------|
| `market` / `market_code` | leaderboard (stocks), calendar, screener (stock) | `GET /api/metadata/markets` |
| `tab` | leaderboard | `GET /api/metadata/tabs?type=<assetType>` (use `path` short id or full `id`) |
| `columnset` | leaderboard | `GET /api/metadata/columnsets` |
| `lang` | news, ideas, leaderboard, screener, calendar | `GET /api/metadata/languages` |
| `exchange` (filter value) | screener filters | `GET /api/metadata/exchanges` |
| `indicator` (slug) | world-economy | `GET /api/metadata/world-economy/indicators` |
| `preset_fields` | screener scan | `GET /api/screener/presets?asset_type=<type>` |
| filter field ids & enum values | screener scan | `GET /api/screener/filter-options?asset_type=<type>&lang=<lang>` |
| `id` | `GET /api/leaderboard/data` | `id` from `GET /api/metadata/tabs` (e.g. `stocks_market_movers.gainers`) |

> Note: metadata `/tabs` uses `currencies` as the type for forex; the leaderboard route is `/forex`.

---

## 1. Price Data

Examples: `examples/01-price-data.md`

For returns, stops and backtests, request Japanese candles with `/api/price/ohlcv/{symbol}` or `type=Japanese` on Price. Ordinary Price requests default to HeikinAshi. Replay always uses Japanese candles.

### Candle parameters

Both GET routes take `symbol` in the path and the following options in the query. Both batch routes take 1–10 objects in `requests`. Each item has its own `symbol` and options.

| Parameter | Default | Meaning |
|-----------|---------|---------|
| `timeframe` | `5` | Use a candle resolution from the timeframe enum above. |
| `range` | `10` | Number of candles. Requests for 5,000 candles depend on the symbol and available history. |
| `from`, `to` | latest | Unix seconds. `from` pages forward and takes precedence when both are present. Use `to` with a positive range to page backward. |
| `strictTo` | `false` | Preserve a near-live `to` as a historical cutoff. For the previous page, use the oldest returned `history[].time` as the next `to` with `strictTo=true`. |
| `session` | `regular` | `extended` includes available pre-market, regular and post-market intraday bars. Availability varies by symbol. |
| `adjustment` | `splits` | `dividends` adjusts for both splits and cash dividends. `none` returns unadjusted prices. |
| `currency` | symbol currency | Convert prices where supported, e.g. `EUR`. Read the resulting currency from `info.currency_id` or `info.currency_code`. |
| `backadjustment` | enabled if `adjustment=dividends` | Set `true` or `false` explicitly to control roll adjustment on continuous futures. |
| `replay` | omitted | Positive Unix-second timestamp for a one-time historical snapshot. Use a positive range and omit `from` and `to`. A candle in progress reflects its value at replay time. |

### `GET /api/price/ohlcv/{symbol}` and `POST /api/price/ohlcv/batch`

Standard Japanese candles. Within `data`, `history[]` and the latest `current` candle use `max` for the high and `min` for the low. `info` describes the instrument. Optional `summary=true` replaces `history` with `summary`. Its fields are `count`, `from`, `to`, `open`, `high`, `low`, `close`, `volume`, `change` and `change_pct`. `volume` is null if a bar lacks volume. In a batch, set `summary` per item. The single-symbol GET also supports economic history through [the observations view](#12-world-economy).

```json
{ "requests": [ { "symbol": "NASDAQ:NVDA", "timeframe": "5", "session": "extended", "summary": true } ] }
```

| Standard OHLCV option | When to send it |
| --- | --- |
| `settlement_as_close` | For futures with `info.has_settlement=true`, select settlement (`true`) or last trade (`false`) on daily, weekly or monthly bars. Omit to keep the default. |
| `unit_id` | Request a supported commodity unit such as `GRM` and check `info.unit_id`. Leave blank options out of the request. Incompatible with `replay`. |
| `session` | In addition to `regular` and `extended`, supported intraday symbols accept named sessions such as `23h`, `24h`, `premarket`, `postmarket` and `night`. |

Keep both `settlement_as_close` and `unit_id` out of `format=observations` requests. Use literal booleans in JSON batch items.

MCP: `tradingview_get_ohlcv` and `tradingview_get_ohlcv_batch` support 1–5,000 bars and optional `summary`.

### `GET /api/price/{symbol}` and `POST /api/price/batch`

`type` defaults to `HeikinAshi`. Other values are `Japanese`, `Range`, `Renko`, `LineBreak`, `Kagi` and `PointAndFigure`. Some chart types require provider access. Pass `inputs` as URL-encoded JSON on GET or an object per batch item. For `type=Range`, `inputs={"range":10,"phantomBars":false}` configures the bars, while the outer `range` counts them. [Chart settings](examples/01-price-data.md) For `replay`, omit `type` or select `Japanese`. A replay response includes the requested `replay` timestamp. Batch results are in `data.data[]`. Check `success` on each item.

```json
{ "requests": [ { "symbol": "BINANCE:BTCUSDT", "timeframe": "1", "range": 3, "replay": 1795065570 } ] }
```

MCP: `tradingview_get_price` and `tradingview_get_price_batch` support 1–500 bars. All four MCP candle tools accept `session`. Use REST for `adjustment=none`, `settlement_as_close`, `unit_id`, `strictTo`, `currency`, `backadjustment` and `replay`.

### `GET /api/price/{symbol}/events`

Earnings, dividend, and split markers aligned to candles.

| Param | In | Required | Default | Notes |
|-------|----|----------|---------|-------|
| `symbol` | path | yes | — | |
| `timeframe` | query | no | `D` | |
| `range` | query | no | `100` | Number of candles used to align events. |

Read the markers from `data.events[]`. Each marker has a `type` and a Unix-second `time`. The MCP tool `tradingview_get_price_events` caps `range` at 500.

---

## 2. Real-time Quote

Examples: `examples/02-quote-data.md`

### `GET /api/quote/{symbol}`

Single-symbol quotes put the symbol in `data.symbol` and quote fields in `data.data`, e.g. `data.data.lp` for the last price. The `fields=price` preset selects `lp`.

| Param | Required | Default | Notes |
|-------|----------|---------|-------|
| `symbol` (path) | yes | — | |
| `session` | no | `regular` | `regular`/`extended`/`premarket`/`postmarket` |
| `fields` | no | `all` | `all` (includes `first_bar_time_1d`, `ntc`/`nch`/`nchp`), `price`, `enhanced` (adds option-contract, bond, DEX identity, ETF scalars), a single name like `bid`, or a comma-separated list like `lp,lp_time`. Unknown field names can trigger the full preset. Option chains and ETF holdings are **not** on this endpoint. |

`fields=enhanced` on an OPRA contract fills `strike`, `expiration`, `option-type`, `option-style`, `lotsize`, `underlying-symbol`. On an ETF it fills `aum`, `nav`, `expense_ratio` — still not the holdings list. Quote never returns implied volatility, Greeks, or open interest.

### `POST /api/quote/batch`

```json
{ "symbols": ["NASDAQ:AAPL", "NASDAQ:MSFT"], "session": "regular", "fields": "all" }
```

Supply 1–10 symbols, including OPRA contract ids when needed. For a successful item in `data.data[]`, the price is in `item.data.lp`.

MCP: `tradingview_get_quote` / `tradingview_get_quote_batch`.

---

## Options

Examples: `examples/18-options.md`. MCP: `tradingview_get_options`.

### `GET /api/options/{symbol}`

Listed option chain for an underlying (expirations, strikes, OPRA-style contract codes). Directory only — not live bid/ask. Quote a contract with `GET /api/quote/OPRA:AAPL261218C330.0`.

| Param | Required | Default | Notes |
|-------|----------|---------|-------|
| `symbol` (path) | yes | — | Underlying, e.g. `NASDAQ:AAPL` — not an OPRA id |
| `expiration` | no | all expiries | `YYYY-MM-DD` or `YYYYMMDD` |

Contract code: `{prefix}:{root}{YYMMDD}{C\|P}{strike}` — `OPRA:AAPL261218C330.0` is the Apple 18 Dec 2026 330 call. Integer strikes keep `.0`.

No-chain underlyings return HTTP 200 with `has_options: false` and `families: []`. Filter to an expiry that is not listed → `has_options: true` and `families: []`. Bad `expiration` → HTTP 400.

---

## ETF

Examples: `examples/19-etf.md`. MCP: `tradingview_get_etf`.

### `GET /api/etf/{symbol}`

ETF AUM, NAV, expense ratio, and top holdings. **Not** `GET /api/market-data/{symbol}/related/etfs` (that lists related ETF tickers).

| Param | Required | Default | Notes |
|-------|----------|---------|-------|
| `symbol` (path) | yes | — | e.g. `AMEX:SPY`; QQQ is `NASDAQ:QQQ` |
| `limit` | no | `20` | max 100 holdings returned. `holdings_count` uses the provider’s total when available and otherwise counts the supplied holdings before applying the limit. |

Non-ETFs return HTTP 200 with `is_etf: false` and an empty holdings list.

---

## 3. Market Data

Fundamentals split by category. Examples: `examples/12-market-data.md`. MCP: `tradingview_get_market_data` with `category` (underscores, e.g. `financials_quarterly`, `related_bonds`).

Related-asset routes accept `lang` (default `zh`), `start` (default 0) and `count`. Read the matching page from `data.items` and its total from `data.totalCount`. Use REST for related-asset pagination.

| Endpoint | Returns | MCP `category` |
|----------|---------|----------------|
| `GET /api/market-data/{symbol}` | everything, categorized | `all` (default) |
| `.../company` | company profile (sector, industry, employees, website) | `company` |
| `.../ipo` | IPO info | `ipo` |
| `.../indicators` | valuation/fundamental indicators (PE, PB, EPS...) | `indicators` |
| `.../ttm` | trailing-twelve-month metrics (`*_ttm`) | `ttm` |
| `.../current` | live price/volume (lp, ch, bid, ask...) | `current` |
| `.../overview` | overview snapshot | `overview` |
| `.../financials-quarterly` | quarterly financials (`*_fq`) | `financials_quarterly` |
| `.../financials-annual` | annual financials (`*_fy`) | `financials_annual` |
| `.../history-quarterly` | quarterly history arrays (`*_fq_h`) | `history_quarterly` |
| `.../history-annual` | annual history arrays (`*_fy_h`) | `history_annual` |
| `.../dividend` | dividend data | `dividend` |
| `.../analyst-recommendations` | analyst ratings & price targets | `analyst_recommendations` |
| `.../forecast` | analyst / fundamental forecasts | `forecast` |
| `.../related/bonds` | related bonds; `count` default 24, max 150 | `related_bonds` |
| `.../related/etfs` | rank `data.items` by `sort_by=MarketValue` (default) or `HoldingWeight`. Use `start` and `count` (default 100, max 150). For the fund’s holdings use `GET /api/etf/{symbol}` | `related_etfs` |
| `.../enterprise-value` | EV metrics | `enterprise_value` |
| `.../credit-ratings` | credit ratings | `credit_ratings` |
| `.../cash-flow` | cash flow analysis | `cash_flow` |

Research queries use explicit modes on these routes.

| REST query | Result | MCP tool |
|------------|--------|----------|
| `GET /api/market-data/{symbol}?view=financials&metric=pe,roe,revenue&period=ttm` | Scanner snapshot. `metric` accepts up to 99 comma-separated aliases or raw columns. `period` accepts `ttm` (default), `fq`, `fy`, `fh`, `current`. Read `data.metrics`, `data.fields`, `data.unavailable` and `data.missing` for the values, underlying columns and gaps. | `tradingview_get_financials` |
| `.../history-quarterly?format=rows` or `.../history-annual?format=rows` | Fiscal-period rows with year-over-year changes. Optional `date_from` and `date_to` are inclusive fiscal period-end dates in `YYYY-MM-DD`. Rows are in `data.history_quarterly.data` or `data.history_annual.data`. Omit the format or use `raw` for the original arrays. | `tradingview_get_financial_history` |
| `.../forecast?format=normalized` | `data.forecast` contains analyst ratings, price targets, upside and EPS/revenue forecasts. Missing values remain null. Omit the format or use `legacy` for the original object. | `tradingview_get_forecasts` |

---

## 4. Market Search

Examples: `examples/03-market-search.md`

### `GET /api/search/market/{query}`

| Param | Required | Default | Notes |
|-------|----------|---------|-------|
| `query` (path) | yes | — | keyword, ISIN, CUSIP, or `EXCHANGE:TICKER` (auto-split into symbol + exchange) |
| `filter` | no | all types | `stock`, `crypto`, `forex`, `futures`, `index`, `funds`, `bond`, `options`, `economic`, `undefined` |
| `start` | no | `0` | Nonnegative result offset. Use `enable_grouping=false` when paging. |
| `country` | no | — | Restrict to a two-letter code. `sort_by_country` changes priority only. |
| `sector`, `industry` | no | — | Exact names such as `Electronic Technology` and `Telecommunications Equipment`. |
| `lang` | no | empty | |
| `hl` | no | `0` | `0` or `1`; highlight matches. REST only |
| `exchange` | no | — | ignored if query is already `EXCHANGE:SYMBOL`. REST only |
| `sort_by_country` | no | — | REST only |
| `enable_grouping` | no | `false` | REST only |

Read matches from `data.markets[]`, e.g. `id` for the qualified identifier and `logoid` for the logo proxy. While `data.symbols_remaining` and `data.count` are positive, increase `start` by `data.count`. Keep the filters fixed.

MCP: `tradingview_search_market` (`query`, `filter`, `lang`, pagination). No `hl` / `exchange` / grouping.

---

## 5. Symbol Catalog

REST only. No MCP tool. Proxied to the Postgres catalog; returns 503 if the catalog is down.

### `GET /api/symbols`

| Param | Required | Default | Notes |
|-------|----------|---------|-------|
| `q` | no | — | id, ticker, or company name (case-insensitive) |
| `exchange` | no | — | e.g. `NASDAQ` |
| `type` | no | — | `stock`, `fund`, `dr`, `bond`, `futures`, `forex`, `spot`, `swap`, `structured` |
| `market` | no | — | e.g. `america` |
| `sector` | no | — | e.g. `Transportation` |
| `is_primary` | no | all | `1`/`true` primary only; `0`/`false` secondary only |
| `limit` | no | `50` | max 1000 |
| `offset` | no | `0` | |

Read the filtered page from `data.symbols[]`. Each row includes `id` (e.g. `NASDAQ:AAPL`), `ticker`, `exchange`, `type` and `is_primary`. `data.total` counts matching rows. When `data.has_more` is true, add `data.limit` to `data.offset` for the next page. [Search and catalog requests](examples/03-market-search.md)

---

## 6. Technical Analysis

Examples: `examples/04-technical-analysis.md`

### `GET /api/ta/{symbol}`

Omit `interval` for the nine default ratings or send one interval such as `30`. Both TA routes accept `minute_aliases` as described below. Default keys under `data` are `1`, `5`, `15`, `60`, `120`, `240`, `1D`, `1W`, `1M`.

### `GET /api/ta/{symbol}/indicators`

Detailed indicator values (RSI, MACD, SMA/EMA, Stochastic, pivot points, etc.).

| Param | Required | Default | Notes |
|-------|----------|---------|-------|
| `fields` | no | all 81 | Exact comma-separated names such as `RSI,MACD.macd,ADX+DI`. Encode `+` as `%2B`. Leave out interval suffixes such as `\|60`. |
| `interval` | no | `1D` | Numeric minutes including `30`, hour aliases `1h`, `2h`, `4h`, or `1D`, `1W`, `1M`. |
| `minute_aliases` | no | `false` | With `true`, lowercase `1m`, `5m`, `15m` and `30m` mean minutes. With the default, `1m` means monthly. Uppercase `1M` always means monthly. |

MCP: `tradingview_get_ta` accepts `interval` and `minute_aliases` for a single rating interval. Add `include_indicators=true` to include detailed indicators.

---

## 7. News

Examples: `examples/06-news.md`

Common query params for all list endpoints:

| Param | Required | Default | Notes |
|-------|----------|---------|-------|
| `symbol` | no | — | One or more qualified symbols. Repeat the key or use a comma-separated list. |
| `provider` | no | — | One or more provider IDs such as `reuters,marketbeat`. Read `provider.id` in headline rows. |
| `lang` | no | `en` | from `/api/metadata/languages` |
| `market_country` | no | — | country code e.g. `US`, `CN` |
| `sector` | no | — | General `/api/news` route. Use REST. |

| Endpoint | Category |
|----------|----------|
| `GET /api/news` | general (optional `market` query) |
| `GET /api/news/stock` | stocks |
| `GET /api/news/crypto` | crypto |
| `GET /api/news/forex` | forex |
| `GET /api/news/futures` | futures |
| `GET /api/news/index` | indices |
| `GET /api/news/bond` | bonds |
| `GET /api/news/etf` | ETFs |
| `GET /api/news/economic` | macro/economic |

On the general `GET /api/news` route, set `paginate=true` to page through the latest 200 articles using `limit` (1–200, default 20) and `offset` (nonnegative, default 0). Read articles from `data.items`, then use `data.next_offset` when `data.has_more` is true. New articles can shift that window between requests. Omitting `paginate` preserves upstream handling of the query.

### `GET /api/news/{newsId}`

Full article detail. `newsId` comes from the `id` field of list results. Query: `lang` (default `en`).

MCP: `tradingview_get_news` / `tradingview_get_news_detail`. News `lang` also accepts `zh-Hans`.

---

## 8. Community Ideas

Examples: `examples/13-ideas.md`

| Endpoint | Params |
|----------|--------|
| `GET /api/ideas/hot` | `page` (default 1), `lang` (default `en`) |
| `GET /api/ideas/editors-picks` | `page`, `lang` |
| `GET /api/ideas/{symbol}/minds` | `lang`, `c`. Omit `c` at first. Pass top-level `next_cursor` unchanged on the next page for this symbol and language. Stop at `null`. |
| `GET /api/ideas/list/{symbol}` | `page`, `per_page` (default 20), `lang`, `sort` (`recent`, `latest_popular`, `week_popular`, `picked_time`), `type` (`trade`, `education`, `all`), `is_video` (`true` or `false`, omit for both) |
| `GET /api/ideas/{imageUrl}` | idea detail; `imageUrl` is the `image_url` id from list results (e.g. `LfKFTY2N`) |

The MCP tool for symbol ideas caps `per_page` at 100. MCP: `tradingview_get_ideas_hot`, `tradingview_get_ideas_editors_picks`, `tradingview_get_minds`, `tradingview_get_ideas_by_symbol`, `tradingview_get_idea_detail` (`image_url`).

---

## 9. Leaderboards

Examples: `examples/05-leaderboards.md`

### Common query parameters

| Param | Required | Default | Source |
|-------|----------|---------|--------|
| `tab` | yes | — | short path (e.g. `gainers`) or full id; see enums below or `GET /api/metadata/tabs?type=...` |
| `market_code` | required by the stock OpenAPI operation | `america` in the handler | `GET /api/metadata/markets` (e.g. `america`, `china`, `japan`) |
| `columnset` | no | `overview` | `GET /api/metadata/columnsets` |
| `start` | no | `0` | pagination offset |
| `count` | no | `20` | max 150 |
| `lang` | no | `en` | |

### Per-asset routes and tab enums

- `GET /api/leaderboard/stocks` — tabs: `all_stocks`, `gainers`, `losers`, `large_cap`, `small_cap`, `largest_employers`, `high_dividend`, `highest_net_income`, `highest_cash`, `highest_profit_per_employee`, `highest_revenue_per_employee`, `active` (alias `most-active`), `unusual_volume`, `most_volatile`, `high_beta`, `best_performing`, `highest_revenue`, `most_expensive`, `penny_stocks`, `overbought`, `oversold`, `ath`, `atl`, `52wk_high`, `52wk_low`. Columnsets: `overview`, `performance`, `valuation`, `dividends`, `profitability`, `incomeStatement`, `balanceSheet`, `cashFlow`, `technicals`.
- `GET /api/leaderboard/indices` — tabs: `all`, `major`, `us`, `snp`, `currency`, `americas`, `europe`, `asia`, `pacific`, `middle_east`, `africa`. Columnsets: `overview`, `performance`, `technicals`.
- `GET /api/leaderboard/crypto` — tabs: `all`, `highest_total_value_locked`, `defi`, `gainers`, `losers`, `large_cap`, `small_cap`, `most_traded`, `most_addresses_with_balance`, `most_addresses_active`, `most_transactions`, `highest_transaction_volume`, `lowest_supply`, `highest_supply`, `most_expensive`, `most_volatile`, `all_time_high`, `all_time_low`, `52_week_high`, `52_week_low`. Columnsets: `overview`, `performance`, `valuation`, `addresses`, `transactions`, `sentiment`, `technicals`.
- `GET /api/leaderboard/futures` — tabs: `all`, `agricultural`, `energy`, `currencies`, `metals`, `world_indices`, `interest_rates`. Columnsets: `overview`, `performance`, `technicals`.
- `GET /api/leaderboard/forex` — tabs: `all`, `major`, `minor`, `exotic`, `americas`, `europe`, `asia`, `pacific`, `middle_east`, `africa`. Columnsets: `overview`, `performance`, `technicals`.
- `GET /api/leaderboard/bonds` — tabs: `all`, `all_10_year`, `major`, `americas`, `europe`, `asia`, `pacific`, `middle_east`, `africa`, `usa`, `uk`, `eu`, `germany`, `france`, `china`, `india`, `japan`. No columnset.
- `GET /api/leaderboard/corporate-bonds` — tabs: `highest_yield`, `long_term`, `short_term`, `floating_rate`, `fixed_coupon`, `zero_coupon`. No columnset.
- `GET /api/leaderboard/etfs` — tabs: `largest`, `highest_aum_growth`, `highest_returns`, `biggest_losers`, `equity`, `bitcoin`, `ethereum`, `gold`, `fixed_income`, `real_estate`, `total_market`, `commodities`, `asset_allocation`, `inverse_etfs`, `leveraged_etfs`, `most_traded`, `largest_inflows`, `largest_outflows`, `highest_discount`, `highest_premium`, `highest_yield`, `dividend`, `monthly_distributions`, `highest_diversification`, `actively_managed`, `sector_etfs`, `highest_beta`, `lowest_beta`, `negative_beta`, `highest_expense_ratio`, `all_time_high`, `all_time_low`, `52_week_high`, `52_week_low`, `usa`, `canada`, `uk`, `germany`, `japan`, `australia`. Columnsets: `overview`, `performance`, `extendedHours`, `fundFlows`, `dividends`, `navPerformance`, `holdings`, `risk`, `technicals`.

### `GET /api/leaderboard/data` (generic)

Use a full config `id` from `GET /api/metadata/tabs` (e.g. `stocks_market_movers.gainers`). Params: `id` (required), `market_code` (for stocks), `columnset`, `start`, `count`, `lang`.

MCP: `tradingview_get_leaderboard` (`mode` `by_asset` or `by_config`).

---

## 10. Screener

Examples: `examples/16-screener.md`

### Helper endpoints (call these first)

- `GET /api/screener/presets?asset_type={stock|crypto|etf|bond|cex|dex}` — preset field groups. Stock preset ids: `overview`, `performance`, `extended_hours`, `valuation`, `dividends`, `profitability`, `income_statement`, `balance_sheet`, `cash_flow`, `per_share`, `technicals`.
- `GET /api/screener/filter-options?asset_type=...&lang=en[&id=field1,field2]` — filter field definitions, operations, and enum value dictionaries.

To discover raw columns, call `GET /api/screener/presets?format=columns`. Set `asset_type=all` to span asset types, or omit it for the default `stock`. Add `group` or `search` to retrieve column descriptions and supported interval variants. The configured catalog reports `complete: false`. MCP uses `tradingview_get_screener_columns`.

### Scan endpoints (POST, JSON body optional)

| Endpoint | asset_type | Default market | Default lang | Default sort |
|----------|------------|----------------|--------------|--------------|
| `POST /api/screener/scan` | stock | `china` | `zh` | `market_cap_basic` desc |
| `POST /api/screener/crypto/scan` | crypto | — | `zh` | `crypto_total_rank` asc |
| `POST /api/screener/etf/scan` | etf | `global` | `en` | `aum` desc |
| `POST /api/screener/bond/scan` | bond | `global` | `en` | `yield_to_maturity` desc |
| `POST /api/screener/cex/scan` | cex | — | `en` | `24h_vol_cmc` desc |
| `POST /api/screener/dex/scan` | dex | — | `en` | `dex_trading_volume_24h` desc |

### Look up specific symbols and fields

On `POST /api/screener/scan`, supply `symbols` (1–50) to query across asset classes. `fields` selects up to 100 raw columns, including interval suffixes such as `RSI|60`. Market filters, sorting, range and presets apply only to ordinary scans. Each entry in `data.data` contains `symbol` and `values` in request order after deduplication. `data.totalCount` counts matched symbols. For partial matches, `data.partial` is true and `data.missing[]` gives each absent symbol and reason. If every symbol is missing, `success` is false. An available row can have null field values.

```json
{ "symbols": ["NASDAQ:AAPL", "BINANCE:BTCUSDT"], "fields": ["close", "RSI|60"] }
```

For exact-symbol scans, the financial snapshot, the economic symbol directory and economic observations, check HTTP 400 for invalid input, 429 for an upstream rate limit, 502 for other upstream failures and 504 for a timeout.

MCP: `tradingview_get_symbol_data` and `tradingview_get_symbol_data_batch` take `columns`.

### Scan body structure

```json
{
  "market": "america",
  "lang": "en",
  "range": [0, 50],
  "preset_fields": ["overview", "technicals"],
  "fields": ["change_abs", "Perf.1W"],
  "extra_fields": ["RSI", "SMA50"],
  "filters": {
    "market_cap_basic": { "operation": "greater_or_equal", "value": 10000000000 },
    "volume": { "operation": "greater_or_equal", "value": 1000000 },
    "technical_rating": ["Buy", "StrongBuy"],
    "exchange": ["NASDAQ"]
  },
  "sort": { "sortBy": "market_cap_basic", "sortOrder": "desc" }
}
```

| Field | Default | Notes |
|-------|---------|-------|
| `market` | per-route | stock only; values from `/api/metadata/markets` plus `global` |
| `range` | `[0, 100]` | `[start, endExclusive]`, max 500 per page |
| `preset_fields` | — | string or array, ids from `/presets` |
| `fields` / `extra_fields` | — | extra column ids |
| `filters` | `{}` | For stocks, `index` accepts one ID or an array, e.g. `["SYML:SP;SPX","SYML:NASDAQ;NDX"]`. Preserve `is_primary: false` for secondary listings. |
| `filter2` | — | Additional `and` or `or` group for stock, ETF, crypto, CEX and DEX. Use `operands` with `expression` or nested `operation`, up to four levels and 50 expressions. Keep stock index membership under `filters.index`. |
| `price_conversion` | — | Stock or ETF financials, e.g. `{"to_currency":"eur"}`. Verify `fundamental_currency_code`. The quote currency remains unchanged. Also supported for exact stock-scan symbol lookups, where `filter2` is unavailable. |
| `sort` | per-route | Example: `{"sortBy":"volume","sortOrder":"asc"}`. Use `desc` for descending order. |

Filter value forms:

1. Array → multi-select / in-range (e.g. `"exchange": ["NASDAQ","NYSE"]`, `"technical_rating": ["Buy","StrongBuy"]`)
2. Object `{ "operation": "...", "value": ... }` — operations include `greater`, `less`, `greater_or_equal`, `less_or_equal`, `equal`, `in_range`
3. Scalar → equality

Field ids, valid operations, and enum values all come from `GET /api/screener/filter-options`.

Recommended flow: presets → filter-options → scan. Always set stock `market` and `lang` explicitly (REST defaults are `china` / `zh`).

MCP: `tradingview_get_screener_presets`, `tradingview_get_screener_filter_options`, `tradingview_screen_assets`.

---

## 11. Metadata

The default metadata views are public. The economic symbol directory requires authentication. Examples: `examples/07-metadata.md`

| Endpoint | Returns |
|----------|---------|
| `GET /api/metadata/markets` | market codes (`america`, `china`, `japan`, ...) |
| `GET /api/metadata/tabs?type={stocks\|indices\|crypto\|futures\|currencies\|bonds\|corporate_bonds\|etfs\|all}` | leaderboard tab configs `{ id, path, url, title, type }` |
| `GET /api/metadata/columnsets` | columnset ids per asset type |
| `GET /api/metadata/languages` | 19 language codes |
| `GET /api/metadata/exchanges` | 350+ exchanges `{ name, value, group, country }` |
| `GET /api/metadata/world-economy/indicators[?category=gdp,...]` | indicator slugs + categories |

MCP: `tradingview_get_metadata` (`type` includes `screener_filters` and `world_economy_indicators`).

---

## 12. World Economy

Examples: `examples/14-world-economy.md`

### `GET /api/world-economy/indicators/{indicator}`

Country rankings for a macro indicator. `data.rows[]` includes `latest`, `previous`, `unit` and the qualified `full_symbol` for each row. Use `full_symbol` for observation history. `data.total` counts the returned rows.

| Param | Required | Default | Source |
|-------|----------|---------|--------|
| `indicator` (path) | yes | — | slug from `/api/metadata/world-economy/indicators` (e.g. `gdp`, `inflation-rate`, `unemployment-rate`, `interest-rate`, `balance-of-trade`, `full-year-gdp-growth`) |
| `region` | no | `g20` | `g20`, `world`, `north-america`, `europe`, `middle-east-africa`, `latin-america`, `asia-pacific` |

MCP: `tradingview_get_world_economy_indicators` / `tradingview_get_world_economy_indicator_metadata`.

### Discover economic series and fetch observations

1. Use an API key with `GET /api/metadata/world-economy/indicators?view=symbols`. With no filters, read `data.categories` and `data.countries`. With only `category` or `search`, `data.data[]` lists configured codes. Supply `country=US` for verified `ECONOMICS:*` identifiers in `data.data[].symbol`. This view accepts one category code, e.g. `prce` for prices.
2. Request `GET /api/price/ohlcv/{symbol}?format=observations` for an `ECONOMICS:*` symbol. Optional `from` and `to` are inclusive Unix-second bounds. The end defaults to now. The `range` is 1–5,000 observations, default 5,000. Omit `timeframe` or use `D`/`1D`. Omit `summary`, `replay`, `currency` and `backadjustment`.
3. Read ascending `{date,value}` observations from `data.data` and units from `data.unit`. Dates identify observation periods. Check `data.partial` for a truncated window and use an earlier `to` to continue. `data.scale` is 1 and values are already in their native units.

MCP: `tradingview_get_economic_symbols` and `tradingview_get_economic_data`. The history tool accepts `date_from` and `date_to` as ISO dates or RFC 3339 timestamps.

---

## 13. Economic Calendar

Examples: `examples/08-calendar.md`

All four routes require `from` and `to` in Unix **seconds**, with `to >= from` and a maximum window of 40 days. Invalid time bounds return HTTP 200 with `success: false`. Invalid new filters on the earnings, revenue or economic route return HTTP 400.

| Endpoint | Purpose | `market` param |
|----------|---------|----------------|
| `GET /api/calendar/economic?from=&to=[&market=]` | macro events (rates, CPI, NFP...) | optional, comma-separated market codes; default all |
| `GET /api/calendar/earnings?from=&to=[&market=]` | earnings calendar | default `america` |
| `GET /api/calendar/revenue?from=&to=[&market=]` | dividend calendar (named "revenue") | default `america` |
| `GET /api/calendar/ipo?from=&to=[&market=]` | IPO calendar | default `america` |

`market` values from `GET /api/metadata/markets`.

On the earnings and revenue routes, `symbols` accepts up to 50 comma-separated identifiers across markets and takes precedence over `market`. For pagination, set `limit` to 1–200 and `offset` to the number of rows already read. Advance by `data.data.length` until reaching `data.totalCount`. Stop on an empty page. An explicit offset requires a limit.

Earnings, dividends and IPOs support `sort_by`, `sort_order` (`asc` or `desc`), `lang` and `columns`. The default sort is ascending by `logoid` for earnings and dividends or `ipo_offer_time` for IPOs. Check each calendar’s response row schema in [OpenAPI](openapi.json) and the [calendar examples](examples/08-calendar.md). Omit `rank` and `symbol` because both are always included. For translated sectors use `lang=zh_CN&columns=name,sector.tr`. IPOs accept `preset=ipo_calendar` (default) or `preset=none` and have no offset pagination.

On the economic route, `countries` takes comma-separated two-letter codes (e.g. `US,JP`) and overrides `market`. Filter by `currencies` (e.g. `USD,JPY`), `category` (e.g. `prices` or `labor`), and `min_importance` (`-1` all, `0` medium and high, `1` high). Events are in `data.result` when supplied by the provider.

MCP: `tradingview_get_calendar` covers all four calendars. `tradingview_get_earnings_calendar`, `tradingview_get_dividends_calendar` and `tradingview_get_economic_calendar` return event-level results and accept `date_from` / `date_to`. REST requires the Unix-second bounds above.

---

## 14. Logo Proxy

Public (no key required). Examples: `examples/09-logo.md`

- `GET /logo?url={logoPath}[&big=true]` — proxy a TradingView logo; auto-appends `.svg` when no extension
- `GET /logo/{path}` — same via path

Logo ids come from search results / quote fields (e.g. `logoid`, `currency-logoid`).

---

## 15. Token & MCP

Examples: `examples/15-token.md`, `examples/10-mcp.md`

### `POST /api/token/generate`

JWT for WebSocket/SSE. Console body can be `{}`; lifetime follows the plan (`token-jwt-type` is for Rapid/static keys: `1`=30min, `2`=6h, `3`=24h). Returns `token`, `wsUrl` (`wss://ws.tradingviewapi.com/ws`), `sseUrl` (`https://ws.tradingviewapi.com/sse/stream`).

### `POST /api/mcp/generate`

Use this endpoint when an MCP client needs a JWT. A Console API key accepts an empty JSON object. To bind the token to the hosted TradingView MCP, send `{"resource":"https://mcp.tradingviewapi.com/mcp"}`. An unsupported resource returns HTTP 400 with `code: "invalid_resource"`. Connect to the returned `mcpUrl` using `exampleConfig` or `exampleConfigStreamableHttp`. The top-level `expiresAt` is a Unix timestamp in milliseconds. See the [client setup and request examples](examples/10-mcp.md).

---

## 16. Realtime: SSE & WebSocket

Examples: `examples/11-websocket.md`

Both transports run on `ws.tradingviewapi.com`. Standard quote and candle subscriptions take `session=regular` (default) or `extended`. Use different subscription IDs for different settings. Check actual updates after subscribing.

For candle streams, pass `adjustment` (`splits` by default, `dividends` or `none`), `currency` and `backadjustment`. The rollover flag defaults to true with dividend adjustment and false otherwise. WebSocket uses a JSON boolean. SSE uses query strings. Keep `unit_id` and `settlement_as_close` on REST OHLCV.

### SSE: `GET https://ws.tradingviewapi.com/sse/stream?token=<jwt>&symbols=SYM1,SYM2&type={quote|price}`

- Auth: JWT from `/api/token/generate` as `?token=` (required for `EventSource`)
- `type=quote` (default) accepts `fields=all` (default), `price`, `enhanced`, one field or a case-sensitive list such as `lp,lp_time`. Unsupported lists fall back to `all`. Check `fields` in the `connected` event. Quote streams ignore `timeframe`.
- `type=price` accepts one `timeframe` per connection (`1`, `5`, `15`, `30`, `60`, `240`, `D`, `W`, `M`). The default is `5`. All symbols on the connection share that resolution. The price stream has no fixed symbol-count cap. Price streams ignore `fields`.
- Subscribe to `fields=volume` for volume-only changes. After the initial snapshot, presets watch changes to `lp`, `lp_time`, `bid` or `ask` among their returned fields. Custom field lists watch every selected field. The stream may coalesce intermediate updates.
- For quote freshness, read upstream trade time from `data.lp_time` (seconds, when selected) and server receipt time from `receivedAt` (milliseconds). `sentAt` is the server write time. Periodic replays set `replayed: true` and keep the original `receivedAt`. The initial `connected.snapshotIntervalMs` gives the configured replay cadence.
- Read each JSON payload in `EventSource.onmessage` and switch on its `type` field (`connected`, `quote_update`, `price_update`, `error`, `auth_expiring`, `auth_expired`). Heartbeats are SSE comments (`: heartbeat`).

### WebSocket: `wss://ws.tradingviewapi.com/ws?token=<jwt>`

Client → server messages (JSON `{ "action": ... }`):

| action | fields | purpose |
|--------|--------|---------|
| `ping` | — | heartbeat |
| `status` | — | list subscriptions |
| `subscribe` | `symbol`, `id?`, `timeframe?` (default `5`), `range?`, `type?`, `inputs?`, `indicators?`, `session?`, `adjustment?`, `currency?`, `backadjustment?` | candle/indicator stream |
| `unsubscribe` | `id?` | cancel |
| `subscribe_quote` | `symbols` (≤10), `id?`, `session?`, `fields?` (preset, single field or comma-separated list) | quote stream |
| `unsubscribe_quote` | `id` | cancel a quote subscription and receive `quote_unsubscribed` |
| `subscribe_quote_fast` | `symbol` | fast quote |

Server messages include these `type` values: `connected`, `pong`, `status`, `subscribed`, `update`, `history`, `quote_subscribed`, `quote_update`, `quote_unsubscribed`, `quote_fast_subscribed`, `quote_fast_update`, `unsubscribed`, `subscriptions_reset`, `error`.

Limits: ≤10 subscriptions per connection, ≤10 symbols per quote subscription, 100 msgs/min.
