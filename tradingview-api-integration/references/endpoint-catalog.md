# TradingView Data API — Endpoint Catalog

Complete reference of every endpoint: parameters, defaults, enums, and where parameter values come from.

- Recommended base URL: `https://api.tradingviewapi.com`
- Recommended auth: `Authorization: Bearer <KEY>` (equivalent: `X-API-Key: <KEY>`)
- Alternate RapidAPI host: `https://tradingview-data1.p.rapidapi.com` with `x-rapidapi-host` + `x-rapidapi-key`
- Response envelope (most endpoints): `{ "success": true|false, "data": ..., "msg": "Success" }`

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

Hosted MCP (27 `tradingview_*` tools): [mcp-tools.md](mcp-tools.md). Install / OAuth / JWT: [examples/10-mcp.md](examples/10-mcp.md) and https://www.tradingviewapi.com/mcp/.

---

## Conventions

### Symbol format

- Standard: `EXCHANGE:TICKER` — e.g. `NASDAQ:AAPL`, `BINANCE:BTCUSDT`, `HKEX:9988`, `ECONOMICS:USGDP`
- The server also accepts `EXCHANGE-TICKER` (first `-` is converted to `:`), useful when `:` is awkward in URLs
- Find valid symbols with `GET /api/search/market/{query}`

### Common enums

| Name | Values |
|------|--------|
| `timeframe` | `1`, `5`, `15`, `30`, `60`, `240`, `D`, `W`, `M` (minutes / Day / Week / Month) |
| TA `interval` | `1`, `5`, `15`, `60`, `120`, `240`, `1D`, `1W`, `1M` (aliases `1h`/`2h`/`4h`) |
| chart `type` | `HeikinAshi` (**default on `/api/price`**), `Japanese`, `Range` |
| price `adjustment` | `splits` (default), `dividends` |
| quote `session` | `regular` (default), `extended`, `premarket`, `postmarket` |
| quote `fields` | `all` (default), `price`, `enhanced`, or a comma-separated field list |
| search `filter` | `stock`, `crypto`, `forex`, `futures`, `index`, `funds`, `bond`, `options` (empty = all) |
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

**Chart-type trap:** `GET /api/price/{symbol}` defaults to **HeikinAshi**, not Japanese candles. For real OHLC (returns, stops, backtests, pattern levels) use `/api/price/ohlcv/{symbol}` or pass `type=Japanese`. MCP: `tradingview_get_ohlcv` vs `tradingview_get_price`.

### `GET /api/price/ohlcv/{symbol}` — Japanese candles (preferred)

Always Japanese OHLCV. No `type` parameter.

| Param | In | Required | Default | Notes |
|-------|----|----------|---------|-------|
| `symbol` | path | yes | — | `EXCHANGE:TICKER` |
| `timeframe` | query | no | `5` | see timeframe enum |
| `range` | query | no | `10` | Supports requesting 5,000 candles, subject to available history. `to` looks backward and `from` looks forward. |
| `from` | query | no | — | Unix seconds; start time (forward page). **Wins over `to` if both set** |
| `to` | query | no | — | Unix seconds; end time (backward page) |
| `adjustment` | query | no | `splits` | `splits` or `dividends` |
| `strictTo` | query | no | `false` | REST only; not on MCP |

Price and OHLCV REST requests also accept `currency` for supported currencies, `backadjustment` for continuous futures, and `replay` for a historical candle snapshot. Replay uses Unix seconds and a positive `range`. Omit `from` and `to` in replay mode.

MCP: `tradingview_get_ohlcv`.

### `POST /api/price/ohlcv/batch`

1–10 requests. Same fields per item as the GET (`symbol` required).

```json
{ "requests": [ { "symbol": "BINANCE:BTCUSDT", "timeframe": "60", "range": 20, "adjustment": "splits" } ] }
```

MCP: `tradingview_get_ohlcv_batch`.

### `GET /api/price/{symbol}` — chart styles (HeikinAshi default)

| Param | In | Required | Default | Notes |
|-------|----|----------|---------|-------|
| `symbol` | path | yes | — | `EXCHANGE:TICKER` |
| `timeframe` | query | no | `5` | see timeframe enum |
| `range` | query | no | `10` | Supports requesting 5,000 candles, subject to available history. |
| `from` | query | no | — | Unix seconds; wins over `to` |
| `to` | query | no | — | Unix seconds |
| `type` | query | no | `HeikinAshi` | `HeikinAshi`, `Japanese`, or `Range` |
| `adjustment` | query | no | `splits` | `splits` or `dividends` |
| `strictTo` | query | no | `false` | Preserve `to` as a historical cutoff near the current time. |

MCP: `tradingview_get_price`.

### `POST /api/price/batch`

Up to 10 symbols per request. Same fields as GET `/api/price/{symbol}` (`symbol` required). Default `type` is still HeikinAshi.

```json
{ "requests": [ { "symbol": "BINANCE:BTCUSDT", "timeframe": "60", "range": 20, "type": "Japanese" } ] }
```

MCP: `tradingview_get_price_batch`.

### `GET /api/price/{symbol}/events`

Earnings, dividend, and split markers aligned to candles.

| Param | In | Required | Default | Notes |
|-------|----|----------|---------|-------|
| `symbol` | path | yes | — | |
| `timeframe` | query | no | `D` | |
| `range` | query | no | `100` | max 500 |

MCP: `tradingview_get_price_events`.

---

## 2. Real-time Quote

Examples: `examples/02-quote-data.md`

### `GET /api/quote/{symbol}`

Real-time quote with 100+ fields (price, change, volume, fundamentals snapshot).

| Param | Required | Default | Notes |
|-------|----------|---------|-------|
| `symbol` (path) | yes | — | |
| `session` | no | `regular` | `regular`/`extended`/`premarket`/`postmarket` |
| `fields` | no | `all` | `all` (includes `first_bar_time_1d`, `ntc`/`nch`/`nchp`), `price`, `enhanced` (adds option-contract, bond, DEX identity, ETF scalars), or comma-separated field names. Option chains and ETF holdings are **not** on this endpoint. |

`fields=enhanced` on an OPRA contract fills `strike`, `expiration`, `option-type`, `option-style`, `lotsize`, `underlying-symbol`. On an ETF it fills `aum`, `nav`, `expense_ratio` — still not the holdings list. Quote never returns implied volatility, Greeks, or open interest.

### `POST /api/quote/batch`

```json
{ "symbols": ["NASDAQ:AAPL", "NASDAQ:MSFT"], "session": "regular", "fields": "all" }
```

`symbols` required, max 10. Mix underlyings with OPRA contract ids.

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
| `limit` | no | `20` | max 100 holdings returned; `holdings_count` is the full count |

Non-ETFs return HTTP 200 with `is_etf: false` and an empty holdings list.

---

## 3. Market Data

Fundamentals split by category. Examples: `examples/12-market-data.md`. MCP: `tradingview_get_market_data` with `category` (underscores, e.g. `financials_quarterly`, `related_bonds`).

Most endpoints take only path `symbol`. Related-asset routes also take `lang`, `start`, `count` (REST only; MCP has no pagination for related).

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
| `.../related/etfs` | related ETF **tickers**; `count` default 100, max 150. For that fund’s AUM/holdings use `GET /api/etf/{symbol}` | `related_etfs` |
| `.../enterprise-value` | EV metrics | `enterprise_value` |
| `.../credit-ratings` | credit ratings | `credit_ratings` |
| `.../cash-flow` | cash flow analysis | `cash_flow` |

---

## 4. Market Search

Examples: `examples/03-market-search.md`

### `GET /api/search/market/{query}`

| Param | Required | Default | Notes |
|-------|----------|---------|-------|
| `query` (path) | yes | — | keyword, ISIN, CUSIP, or `EXCHANGE:TICKER` (auto-split into symbol + exchange) |
| `filter` | no | all types | `stock`, `crypto`, `forex`, `futures`, `index`, `funds`, `bond`, `options` |
| `lang` | no | empty | |
| `hl` | no | `0` | `0` or `1`; highlight matches. REST only |
| `exchange` | no | — | ignored if query is already `EXCHANGE:SYMBOL`. REST only |
| `sort_by_country` | no | — | REST only |
| `enable_grouping` | no | `false` | REST only |

Returns matching symbols with exchange, type, description, logo ids (usable with `/logo`).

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

Prefer `/api/search/market/{query}` for interactive "what's the ticker" lookups. Use `/api/symbols` for catalog filters (sector, primary listing, type).

---

## 6. Technical Analysis

Examples: `examples/04-technical-analysis.md`

### `GET /api/ta/{symbol}`

Multi-timeframe Buy/Sell/Neutral summary. Response keyed by timeframe: `1`, `5`, `15`, `60`, `240`, `1D`, `1W`, `1M`.

### `GET /api/ta/{symbol}/indicators`

Detailed indicator values (RSI, MACD, SMA/EMA, Stochastic, pivot points, etc.).

| Param | Required | Default | Notes |
|-------|----------|---------|-------|
| `interval` | no | `1D` | `1`, `5`, `15`, `60`, `120`, `240`, `1D`, `1W`, `1M` (aliases `1h`, `2h`, `4h`) |

MCP: `tradingview_get_ta` with `include_indicators=true` and optional `interval`.

---

## 7. News

Examples: `examples/06-news.md`

Common query params for all list endpoints:

| Param | Required | Default | Notes |
|-------|----------|---------|-------|
| `symbol` | no | — | filter by `EXCHANGE:TICKER` |
| `lang` | no | `en` | from `/api/metadata/languages` |
| `market_country` | no | — | country code e.g. `US`, `CN` |
| `sector` | no | — | REST only; extra query keys are forwarded as filters. MCP news has no `sector`. |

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
| `GET /api/ideas/{symbol}/minds` | symbol in path, `lang` |
| `GET /api/ideas/list/{symbol}` | `page`, `per_page` (default 20), `lang` |
| `GET /api/ideas/{imageUrl}` | idea detail; `imageUrl` is the `image_url` id from list results (e.g. `LfKFTY2N`) |

`per_page` max 100. MCP: `tradingview_get_ideas_hot`, `tradingview_get_ideas_editors_picks`, `tradingview_get_minds`, `tradingview_get_ideas_by_symbol`, `tradingview_get_idea_detail` (`image_url`).

---

## 9. Leaderboards

Examples: `examples/05-leaderboards.md`

### Common query parameters

| Param | Required | Default | Source |
|-------|----------|---------|--------|
| `tab` | yes | — | short path (e.g. `gainers`) or full id; see enums below or `GET /api/metadata/tabs?type=...` |
| `market_code` | stocks only: yes | — | `GET /api/metadata/markets` (e.g. `america`, `china`, `japan`) |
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

### Scan endpoints (POST, JSON body optional)

| Endpoint | asset_type | Default market | Default lang | Default sort |
|----------|------------|----------------|--------------|--------------|
| `POST /api/screener/scan` | stock | `china` | `zh` | `market_cap_basic` desc |
| `POST /api/screener/crypto/scan` | crypto | — | `zh` | `crypto_total_rank` asc |
| `POST /api/screener/etf/scan` | etf | `global` | `en` | `aum` desc |
| `POST /api/screener/bond/scan` | bond | `global` | `en` | `yield_to_maturity` desc |
| `POST /api/screener/cex/scan` | cex | — | `en` | `24h_vol_cmc` desc |
| `POST /api/screener/dex/scan` | dex | — | `en` | `dex_trading_volume_24h` desc |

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
| `filters` | `{}` | see syntax below |
| `sort` | per-route | `{ sortBy, sortOrder: "asc"|"desc" }` |

Filter value forms:

1. Array → multi-select / in-range (e.g. `"exchange": ["NASDAQ","NYSE"]`, `"technical_rating": ["Buy","StrongBuy"]`)
2. Object `{ "operation": "...", "value": ... }` — operations include `greater`, `less`, `greater_or_equal`, `less_or_equal`, `equal`, `in_range`
3. Scalar → equality

Field ids, valid operations, and enum values all come from `GET /api/screener/filter-options`.

Recommended flow: presets → filter-options → scan. Always set stock `market` and `lang` explicitly (REST defaults are `china` / `zh`).

MCP: `tradingview_get_screener_presets`, `tradingview_get_screener_filter_options`, `tradingview_screen_assets`.

---

## 11. Metadata

All public. Examples: `examples/07-metadata.md`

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

Country rankings for a macro indicator.

| Param | Required | Default | Source |
|-------|----------|---------|--------|
| `indicator` (path) | yes | — | slug from `/api/metadata/world-economy/indicators` (e.g. `gdp`, `inflation-rate`, `unemployment-rate`, `interest-rate`, `balance-of-trade`, `full-year-gdp-growth`) |
| `region` | no | `g20` | `g20`, `world`, `north-america`, `europe`, `middle-east-africa`, `latin-america`, `asia-pacific` |

MCP: `tradingview_get_world_economy_indicators` / `tradingview_get_world_economy_indicator_metadata`.

---

## 13. Economic Calendar

Examples: `examples/08-calendar.md`

Time constraints for all: `from` / `to` are Unix **seconds**, `to > from`, and the window must be ≤ 40 days.

| Endpoint | Purpose | `market` param |
|----------|---------|----------------|
| `GET /api/calendar/economic?from=&to=[&market=]` | macro events (rates, CPI, NFP...) | optional, comma-separated market codes; default all |
| `GET /api/calendar/earnings?from=&to=[&market=]` | earnings calendar | default `america` |
| `GET /api/calendar/revenue?from=&to=[&market=]` | dividend calendar (named "revenue") | default `america` |
| `GET /api/calendar/ipo?from=&to=[&market=]` | IPO calendar | default `america` |

`market` values from `GET /api/metadata/markets`.

MCP: `tradingview_get_calendar` (`type` `economic`/`earnings`/`revenue`/`ipo`). `revenue` is dividends.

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

JWT for MCP clients that cannot complete Console OAuth. Console body can be `{}`. Returns `token`, `mcpUrl` (`https://mcp.tradingviewapi.com/mcp`), `exampleConfig` (`type: http`), and `exampleConfigStreamableHttp`. Recommended setup is still the hosted URL plus Console OAuth (no JWT). Public guide: https://www.tradingviewapi.com/mcp/. **Pro does not include MCP.** Do not send an API key to the MCP URL.

---

## 16. Realtime: SSE & WebSocket

Examples: `examples/11-websocket.md`

Streaming host is `ws.tradingviewapi.com`, not the REST host.

### SSE: `GET https://ws.tradingviewapi.com/sse/stream?token=<jwt>&symbols=SYM1,SYM2&type={quote|price}`

- Auth: JWT from `/api/token/generate` as `?token=` (required for `EventSource`)
- `type=quote` (default): quote updates; `type=price`: 5-minute candle updates
- Events: `connected`, `quote_update`, `price_update`, `error`, `auth_expiring`, `auth_expired`; heartbeats are comments (`: heartbeat`)

### WebSocket: `wss://ws.tradingviewapi.com/ws?token=<jwt>`

Client → server messages (JSON `{ "action": ... }`):

| action | fields | purpose |
|--------|--------|---------|
| `ping` | — | heartbeat |
| `status` | — | list subscriptions |
| `subscribe` | `symbol`, `timeframe?` (default `5`), `range?`, `type?`, `inputs?`, `indicators?` | candle/indicator stream |
| `unsubscribe` | `id?` | cancel |
| `subscribe_quote` | `symbols` (≤10), `fields?` | quote stream |
| `unsubscribe_quote` | `id` | cancel |
| `subscribe_quote_fast` | `symbol` | fast quote |

Server → client `type` values: `connected`, `pong`, `status`, `subscribed`, `update`, `history`, `quote_subscribed`, `quote_update`, `quote_fast_update`, `unsubscribed`, `subscriptions_reset`, `error`.

Limits: ≤10 subscriptions per connection, ≤10 symbols per quote subscription, 100 msgs/min.
