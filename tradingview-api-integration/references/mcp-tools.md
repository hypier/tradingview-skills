# Hosted TradingView MCP tools

The hosted endpoint `https://mcp.tradingviewapi.com/mcp` registers 38 `tradingview_*` tools. Use the names and input schemas returned by `tools/list` for your connection. REST equivalents below can use different parameter names, date formats and response shapes.

Public install guide: https://www.tradingviewapi.com/mcp/. Client configs, OAuth, JWT, and RapidAPI local setup: `examples/10-mcp.md`.

All tools accept optional `response_format` with `json` (default) or `markdown`. Read the tool payload in `result.structuredContent`. An upstream timeout from a price, OHLCV, quote or market-data tool can appear there as `success=false` and `errorType="timeout"`. Check each row’s `success` on batch price, OHLCV and quote responses.

## When to use REST instead

Use REST for the `/api/symbols` catalog, logo lookup, health checks and streaming credentials. Open WebSocket and SSE connections on the streaming host. Before calling a tool, compare the required arguments with its input schema.

| Request | Hosted MCP | Use REST for |
| --- | --- | --- |
| Market search | `query`, `filter`, `lang`, `limit`, `offset` | `start`, `country`, `sector`, `industry`, `hl`, `exchange`, `sort_by_country`, `enable_grouping` |
| Quotes | `all`, `price` and `enhanced` presets | Exact field selections such as `bid` or `lp,lp_time` |
| Candles | `splits` or `dividends`, regular or extended sessions, chart `inputs` as an object | `adjustment=none`, `strictTo`, `currency`, `backadjustment`, `replay`, named sessions, OHLCV `unit_id` and `settlement_as_close` |
| Technical analysis | `interval`, `minute_aliases`, `include_indicators` | A subset of indicator `fields` |
| Screening | Stock filters including `index` and `is_primary` | Nested `filter2` groups and `price_conversion` |
| Related ETFs | `category=related_etfs` | `sort_by=HoldingWeight` and pagination via `start` and `count` |
| Company calendars | Calendar type and date window, plus dedicated research tools below | `columns`, `sort_by`, `sort_order`, `lang`, earnings/dividend `offset` or IPO `preset` |
| News, ideas and discussions | News `symbol`, idea page numbers and the first Minds page | News `provider` or `sector`, idea `sort`, `type` and `is_video`, or the Minds cursor `c` |

Use [the REST parameter tables](endpoint-catalog.md) for request shapes. If the installed CLI lacks a flag, use `tvapi request` with the REST path.

Local `npx -y @ivotoby/openapi-mcp-server` is OpenAPI REST tools, not this table.

## Tool map

| Need | MCP tool | REST |
|------|----------|------|
| Search instruments | `tradingview_search_market` | `GET /api/search/market/{query}` |
| Metadata dictionaries | `tradingview_get_metadata` | `GET /api/metadata/*` and screener filter-options |
| News list | `tradingview_get_news` | `GET /api/news?paginate=true` |
| News article | `tradingview_get_news_detail` | `GET /api/news/{newsId}` |
| Calendar | `tradingview_get_calendar` | `GET /api/calendar/{type}` |
| Earnings for selected symbols | `tradingview_get_earnings_calendar` | `GET /api/calendar/earnings` with `symbols` |
| Dividend events by symbol or market | `tradingview_get_dividends_calendar` | `GET /api/calendar/revenue` with `symbols` or `market` |
| Filtered economic releases | `tradingview_get_economic_calendar` | `GET /api/calendar/economic` with `countries`, `currencies`, `category` or `min_importance` |
| TA summary / indicators | `tradingview_get_ta` | `GET /api/ta/{symbol}` + optional `/indicators` |
| Leaderboard | `tradingview_get_leaderboard` | `GET /api/leaderboard/{asset}` or `GET /api/leaderboard/data` |
| Heikin-Ashi / Range candles | `tradingview_get_price` / `tradingview_get_price_batch` | `GET /api/price/{symbol}` / `POST /api/price/batch` |
| Chart event markers | `tradingview_get_price_events` | `GET /api/price/{symbol}/events` |
| Japanese OHLCV | `tradingview_get_ohlcv` / `tradingview_get_ohlcv_batch` | `GET /api/price/ohlcv/{symbol}` / `POST /api/price/ohlcv/batch` |
| Quote | `tradingview_get_quote` / `tradingview_get_quote_batch` | `GET /api/quote/{symbol}` / `POST /api/quote/batch` |
| Option chain | `tradingview_get_options` | `GET /api/options/{symbol}` |
| ETF AUM / holdings | `tradingview_get_etf` | `GET /api/etf/{symbol}` |
| Fundamentals | `tradingview_get_market_data` | `GET /api/market-data/{symbol}/...` |
| Selected financial metrics | `tradingview_get_financials` | `GET /api/market-data/{symbol}?view=financials` |
| Fiscal history and YoY change | `tradingview_get_financial_history` | `GET /api/market-data/{symbol}/history-quarterly?format=rows` or `history-annual?format=rows` |
| Analyst consensus, targets and estimates | `tradingview_get_forecasts` | `GET /api/market-data/{symbol}/forecast?format=normalized` |
| Hot ideas | `tradingview_get_ideas_hot` | `GET /api/ideas/hot` |
| Editors' picks | `tradingview_get_ideas_editors_picks` | `GET /api/ideas/editors-picks` |
| Symbol ideas | `tradingview_get_ideas_by_symbol` | `GET /api/ideas/list/{symbol}` |
| Community minds | `tradingview_get_minds` | `GET /api/ideas/{symbol}/minds` |
| Idea detail | `tradingview_get_idea_detail` | `GET /api/ideas/{imageUrl}` |
| WE indicator list | `tradingview_get_world_economy_indicator_metadata` | `GET /api/metadata/world-economy/indicators` |
| WE rankings | `tradingview_get_world_economy_indicators` | `GET /api/world-economy/indicators/{slug}` |
| Discover economic tickers | `tradingview_get_economic_symbols` | `GET /api/metadata/world-economy/indicators?view=symbols` |
| Economic observation history | `tradingview_get_economic_data` | `GET /api/price/ohlcv/{symbol}?format=observations` |
| Screener scan | `tradingview_screen_assets` | `POST /api/screener/scan` (stocks) or asset-specific scan |
| Discover raw scanner columns | `tradingview_get_screener_columns` | `GET /api/screener/presets?format=columns` |
| Raw fields for selected symbols | `tradingview_get_symbol_data` / `tradingview_get_symbol_data_batch` | `POST /api/screener/scan` with `symbols` and `fields` |
| Screener presets | `tradingview_get_screener_presets` | `GET /api/screener/presets` |
| Screener filters | `tradingview_get_screener_filter_options` | `GET /api/screener/filter-options` |

## Arguments that differ from REST

### Search — `tradingview_search_market`

`query` (max 200), `filter` (`stock`/`crypto`/`forex`/`futures`/`index`/`funds`/`bond`/`options`), `lang` (default `en`), `limit` (default 20, max 100) and `offset` (default 0). A qualified query such as `NASDAQ:AAPL` scopes the search to an exchange.

### Metadata — `tradingview_get_metadata`

`type`: `markets`, `tabs`, `columnsets`, `languages`, `exchanges`, `screener_filters`, `world_economy_indicators`. For `tabs`, pass `asset_type` (`stocks`/`indices`/`crypto`/`futures`/`forex`/`bonds`/`corporate_bonds`/`etfs`). `screener_filters` also uses `lang`.

### Price vs OHLCV

- For price and OHLCV, `timeframe` accepts `1`, `5`, `15`, `30`, `60`, `240`, `D`, `W` or `M`. Defaults are `timeframe="5"`, `range=10`, `adjustment="splits"` and `session="regular"`. Use `adjustment="dividends"` for splits and cash dividends or `session="extended"` to include pre- and post-market bars on supported intraday symbols. Page forward with `from` or backward with `to` in Unix seconds. If both are set, `from` takes precedence. Batch calls take a `requests` array of 1–10 objects, with candle options on each object.
- `tradingview_get_ohlcv` and its batch tool return Japanese candles. Use them for returns, stops and backtests. Each request accepts `range` 1–5000. Set `summary=true` for aggregate OHLC, volume and price change in place of the `history` array.
- `tradingview_get_price` and its batch tool accept `range` 1–500. The default chart type is **HeikinAshi**. Use `type="Range"` with chart-specific `inputs` for range bars or `type="Japanese"` for standard candles.
- A `to` near the current time can yield `targetTimeMode="near_live_cache"` and latest bars. For a strict near-live cutoff, use REST with `strictTo=true`.
- `tradingview_get_price_events`: earnings/dividend/split markers. `timeframe` default `D`, `range` default 100, max 500.

### Quote

`session`: `regular` (default) / `extended` / `premarket` / `postmarket`. `fields` default `all`. `enhanced` adds contract scalars on an OPRA id and ETF scalars on a fund — not the chain or holdings list. Batch `symbols` 1–10.

### Options — `tradingview_get_options`

`symbol` is the **underlying** (`NASDAQ:AAPL`), not an OPRA contract. Optional `expiration` (`YYYY-MM-DD` or `YYYYMMDD`). Returns `has_options` and `families` (strikes, `calls`, `puts`). No bid/ask; quote the contract next (`OPRA:AAPL261218C330.0`). No IV, Greeks, or open interest.

### ETF — `tradingview_get_etf`

`symbol` e.g. `AMEX:SPY` (`NASDAQ:QQQ` for QQQ). Optional `limit` default 20, max 100. Returns `is_etf`, AUM/NAV/expense, `holdings_count`, and a truncated holdings list. Not `tradingview_get_market_data` `category=related_etfs`.

### Market data — `tradingview_get_market_data`

`category` default `all`: `company`, `ipo`, `indicators`, `ttm`, `current`, `overview`, `financials_quarterly`, `financials_annual`, `history_quarterly`, `history_annual`, `dividend`, `analyst_recommendations`, `forecast`, `enterprise_value`, `credit_ratings`, `cash_flow`, `related_bonds`, `related_etfs`. MCP does not expose related `start`/`count` (REST defaults: bonds 24, ETFs 100, max 150).

`all` returns classified quote fields. Select `related_bonds` or `related_etfs` explicitly to fetch the related-instrument list.

- `tradingview_get_financials` takes `symbol`, optional `metric` (an array of 1–99 aliases or raw columns, e.g. `["pe","roe","revenue"]`) and `period` (`ttm` by default, also `fq`, `fy`, `fh`, `current`). Read `fields` alongside `metrics` for the source period of each value. If an alias has no mapping for the selected period, its metric is null and `unavailable` lists the reason `unsupported_period`. Raw column names are used verbatim.
- `tradingview_get_financial_history` takes `symbol`, `period` (`fq` by default or `fy`) and optional inclusive `date_from` / `date_to` in `YYYY-MM-DD` format. Rows are selected by fiscal period end.
- `tradingview_get_forecasts` takes `symbol`. Read ratings under `recommendation.distribution`, targets under `price_targets` (including `upside_pct`), and estimates under `eps` and `revenue`. The normalized tool returns these fields directly in `structuredContent`.

### TA — `tradingview_get_ta`

Omit `interval` for the nine-period summary. With `include_indicators=true` the default indicator slice is `1D`. Set `interval` to select one period for both the summary and indicators, e.g. `"30"` for 30 minutes or `"1M"` for one month. Hour aliases include `1h`, `2h` and `4h`. Lowercase `1m` means monthly by default. Set `minute_aliases=true` to read `1m`, `5m`, `15m` and `30m` as minutes.

For a 30-minute request with indicators enabled, read the rating at `ta["30"]`, normalized fields such as `indicators.RSI`, and original suffixed fields such as `raw_indicators["RSI|30"]` when supplied.

### Leaderboard — `tradingview_get_leaderboard`

`mode` `by_asset` (default) or `by_config`. For `by_asset`: `asset_type`, `tab`, `market_code` (required for stocks), `columnset`. `count` max 150. `columnset` is camelCase (`incomeStatement`, `balanceSheet`, `cashFlow`, `technicals`). Bonds / corporate bonds have no columnset. Fetch `tab` / `market_code` / `columnset` from metadata when unsure. Tabs accept kebab-case or underscore (`all-stocks` / `all_stocks`).

### Screener

`asset_type` `stock`/`crypto`/`etf`/`bond`/`cex`/`dex`. Scan `range` is `[start, endExclusive]`, page size ≤ 500. Stock `market` from metadata (default on REST if omitted is `china` / `zh` — always set `market` and `lang` explicitly). Preset ids are snake_case (`income_statement`, `balance_sheet`, `cash_flow`).

For known tickers, use `tradingview_get_screener_columns` to discover configured fields by `market` (an asset type or `all`, the default), `group` or `search`. Pass `columns` (1–100 raw column names) to `tradingview_get_symbol_data` with `symbol`, or to `tradingview_get_symbol_data_batch` with `symbols` (1–50). Raw keys such as `RSI|60` and null values are preserved. Check `missing` for unresolved tickers.

### Calendar — `tradingview_get_calendar`

`type` accepts `economic`, `earnings`, `revenue` (dividends) or `ipo`. Supply Unix-seconds integers in `from` / `to`, at most 40 days apart. The hosted tool defaults `market` to `america`, including for economic events. Pass comma-separated market codes for other regions.

The dedicated research calendar tools accept inclusive `date_from` / `date_to` as ISO dates or RFC3339 timestamps.

- `tradingview_get_earnings_calendar` takes 1–50 `symbols`. It filters the latest and next known reports, with a default window of today through 180 days ahead.
- `tradingview_get_dividends_calendar` takes 1–50 `symbols` for recent/next ex-dates, or a `market` (default `america`) and `limit` (default 50, maximum 200 events) for a market dividend calendar. The default window runs 30 days ahead. When supplied, `symbols` takes precedence over `market` and `limit`.
- `tradingview_get_economic_calendar` defaults to today UTC and `countries="US"`. Pass comma-separated `countries` / `currencies`, a `category` such as `prices` or `labor`, and `min_importance` from −1 (all) to 1 (high), with 0 selecting medium and high.

### News

`lang` examples include `en`, `zh-Hans` and `ja`. `market` accepts `stock`, `crypto`, `forex`, `futures`, `bond`, `etf`, `index` and `economic`. Page through the latest 200 headlines with `limit` (1–200, default 20) and `offset` (default 0). Read rows under `structuredContent.news` and use `next_offset` when `has_more` is true. Pass an item's `id` as `news_id` for article detail.

### Ideas

`tradingview_get_idea_detail` takes `image_url` from list results (e.g. `LfKFTY2N`). `tradingview_get_ideas_by_symbol` `per_page` max 100.

### World economy

`region`: `g20` (default), `world`, `north-america`, `europe`, `middle-east-africa`, `latin-america`, `asia-pacific`. Discover slugs with `tradingview_get_world_economy_indicator_metadata` (or metadata `type='world_economy_indicators'`).

For a time series, use `tradingview_get_economic_symbols` with `country` (e.g. `US`), optionally a directory `category` such as `prce` or a `search` term, to find a verified `ECONOMICS:` ticker. Pass it to `tradingview_get_economic_data` with optional inclusive ISO `date_from` / `date_to`. It returns up to 5000 observations in ascending order, with native units. Dates identify observation periods. Use an earlier `date_to` if `partial` is true.
