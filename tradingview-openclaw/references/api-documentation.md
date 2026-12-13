# TradingView Data API

Use these REST and streaming request shapes to interpret supplied data in OpenClaw. For live requests, use `tradingview-api-integration`.

## Available Endpoints

### 📊 Price Data
Historical and real-time OHLCV candlestick data.
- **GET /api/price/ohlcv/{symbol}** — Japanese candles for real prices / returns / backtests
- **POST /api/price/ohlcv/batch** — Japanese candles, max 10
- **GET /api/price/{symbol}** — chart styles. Ordinary history defaults to HeikinAshi. Set `type=Japanese` for standard candles.
- **POST /api/price/batch** — same defaults as GET, max 10
- **GET /api/price/{symbol}/events** — earnings/dividend/split markers

Price and OHLCV accept the following options on a single request or on each item in a batch.

| Analysis need | REST parameters | How to interpret the result |
| --- | --- | --- |
| Compare historical candles | `from` or `to` in Unix seconds and `range` in bars | `from` pages forward and takes precedence. `to` pages backward. Add `strictTo=true` to preserve a near-live cutoff. |
| Include pre- and post-market trades | `session=extended` on supported intraday symbols | Extended hours include regular hours. The default is `regular`. |
| Adjust for corporate actions or futures rolls | `adjustment=splits` (default), `dividends` or `none`, and optional boolean `backadjustment` | `none` preserves pre-split prices, so a split can cause a jump. Continuous futures use roll adjustment when `backadjustment=true` or when it is omitted with `adjustment=dividends`. |
| Compare prices in one currency | `currency=EUR`, for example | Check `info.currency_code` on each result before comparing prices. |
| Reconstruct an in-progress candle | `replay=<unix_seconds>` and positive `range` | Omit `from` and `to`. Replay uses Japanese candles. The snapshot close can differ from the completed bar’s close. |

For example, `GET /api/price/ohlcv/NASDAQ:AAPL?timeframe=5&range=30&session=extended&currency=EUR` requests 30 five-minute bars in EUR including extended hours. `history` is newest first and individual bars use `max` and `min`. On OHLCV, `summary=true` replaces `history` with window statistics, including `high` and `low`.

Standard OHLCV supports two additional options per symbol. These do not apply to economic observations.

- `settlement_as_close` selects settlement (`true`) or the last trade (`false`) for futures with `info.has_settlement=true` on `D/1D/W/1W/M/1M` bars. Omission keeps the provider default. Roll adjustment is independent.
- `unit_id` selects a commodity unit, such as `GRM` or `KGM` for `COMEX:GC1!`. Check `info.unit_id`. Unit conversion works with `currency` and excludes `replay`.

On chart-style Price requests, `inputs` is a URL-encoded JSON object on GET or an object in each batch item. For `type=Range`, `{"range":10,"phantomBars":false}` sets a positive integer bar size and a boolean flag. The outer `range` counts bars. Renko, LineBreak, Kagi and PointAndFigure may require additional permissions. Use standard OHLCV to check raw closes.

### 💹 Real-time Quotes
Live market quotes with current prices, bid/ask spreads, volume, and price changes for real-time trading decisions.
- **GET /api/quote/{symbol}** - Get real-time quote data including price, change, volume, bid/ask
- **POST /api/quote/batch** - Get real-time quotes for multiple symbols in one request (max 10)

`fields` accepts `all` (default), `price` (`lp`), `enhanced`, one known field such as `bid`, or a comma-separated list such as `lp,lp_time,currency_code,update_mode`. Field names are case-sensitive. The batch shares one selection. Availability varies by instrument.

### 🔍 Market Search
Search and discover trading instruments across stocks, crypto, forex, and other asset types by keyword or symbol.
- **GET /api/search/market/{query}** - Search by keyword and optional asset `filter`, including `stock`, `economic` and `undefined`.

`GET /api/search/market/APPLE?filter=stock&country=US&sector=Electronic%20Technology&start=0` restricts results to US stocks in the named sector. `country` requires a two-letter code. `sort_by_country` gives a country priority while retaining other results. Use exact sector and industry names for `sector` and `industry`.

While `data.symbols_remaining` is positive, advance the zero-based `start` by `data.count`. Keep `enable_grouping=false` (default) to avoid overlapping pages.

For catalog filters such as exchange, sector or primary listing, use `GET /api/symbols?q=AAPL&exchange=NASDAQ&is_primary=true`. The catalog also supports `type`, `market`, `limit` and `offset`.

### 📈 Technical Analysis
Professional technical analysis signals and indicators to identify buy/sell opportunities across multiple timeframes.
- **GET /api/ta/{symbol}** - Get professional technical analysis signals (Buy/Sell/Neutral) across multiple timeframes
- **GET /api/ta/{symbol}/indicators** - Get detailed technical indicators data (RSI, MACD, Stoch, CCI, ADX, moving averages, pivot points, etc.)

The summary covers nine timeframes by default. Set `interval=30` for only the 30-minute rating. The indicators route defaults to `1D` and accepts a case-sensitive subset of 81 fields, for example `fields=RSI,EMA20,ADX%2BDI`. Omit interval suffixes and encode `+` as `%2B`. Both routes accept numeric minutes such as `5` or lowercase minute aliases with `interval=5m&minute_aliases=true`. Under the default parsing rules, `1m` means monthly.

### Research data

| Data needed | REST request |
| --- | --- |
| Financial snapshot | `GET /api/market-data/{symbol}?view=financials&metric=pe,roe&period=ttm`. The `fields` map identifies each metric’s source column. |
| Quarterly or annual history | `GET /api/market-data/{symbol}/history-quarterly?format=rows` or `GET /api/market-data/{symbol}/history-annual?format=rows`. The parameters `date_from` and `date_to` filter fiscal period-end dates inclusively. |
| Analyst consensus and estimates | `GET /api/market-data/{symbol}/forecast?format=normalized` |
| ETFs holding a stock | `GET /api/market-data/{symbol}/related/etfs?sort_by=HoldingWeight` ranks funds by the stock's weight in each fund, descending. The default is `MarketValue`. For a fund's own holdings, use `GET /api/etf/{symbol}`. |
| Exact-symbol screener fields | Discover columns with `GET /api/screener/presets?asset_type=stock&format=columns&search=close`. Send `{"symbols":["NASDAQ:AAPL"],"fields":["close","volume"]}` to `POST /api/screener/scan` (up to 50 symbols and 100 fields). |
| Economic observations | Find tickers with `GET /api/metadata/world-economy/indicators?view=symbols&country=US`. Request a returned ticker with `GET /api/price/ohlcv/{symbol}?format=observations`. Each row has an observation date and value in native units. Use the economic calendar for release times. |

### Screener parameters

- On `POST /api/screener/scan`, `filters.index` accepts one ID or an array from `GET /api/screener/filter-options?id=index`, such as `SYML:SP;SPX` for `market=america`. Market and other stock filters still apply. `filters.is_primary` defaults to `true`. Boolean `false` selects secondary listings only.
- Stock, ETF, crypto, CEX and DEX scans combine `filter2` with existing filters and asset restrictions. Each group has `operator` (`and` or `or`) and `operands` containing an `expression` or a nested group under `operation`. The limit is four group levels and 50 expressions. Keep index membership in `filters.index`. Bonds and exact-symbol lookups reject `filter2`.
- Stock, ETF and exact-symbol scans accept `price_conversion`, for example `{"to_currency":"eur"}`. Supported targets are USD, EUR, JPY, GBP, AUD, CAD, CHF and CNY. Check `fundamental_currency_code` for the currency of financial values such as market cap and fund assets. `close` and trading `currency` stay unchanged.

### 🔄 Batch API
Efficiently retrieve data for multiple symbols in a single request. Batch Get Price Data for up to 10 symbols to retrieve candlestick data, and Batch Get Quotes for up to 10 symbols to access real-time quotes.
- **POST /api/price/batch** - Fetch candlestick data for multiple symbols in one request (max 10)
- **POST /api/quote/batch** - Get real-time quotes for multiple symbols in one request (max 10)

### 📰 Financial News
Access financial news and market updates filtered by symbol, market type, language, and region to stay informed.
- **GET /api/news** - Get financial news list with optional symbol, language, market type, and market country filtering
- **GET /api/news/bond** - Get bond market news
- **GET /api/news/crypto** - Get cryptocurrency market news
- **GET /api/news/economic** - Get economic news
- **GET /api/news/etf** - Get ETF market news
- **GET /api/news/forex** - Get forex market news
- **GET /api/news/futures** - Get futures market news
- **GET /api/news/index** - Get index market news
- **GET /api/news/stock** - Get stock market news
- **GET /api/news/{newsId}** - Get detailed content of a news article by news ID

**News Parameters:**
- `symbol` and `provider` (optional) - News lists accept repeated keys or comma-separated values such as `symbol=NASDAQ:AAPL,NASDAQ:MSFT&provider=reuters,marketbeat`. Each list is deduplicated and sorted.
- `lang` (optional) - Language code (default: "en", e.g., "en", "zh-Hans", "ja")
- `market` (optional, only for /api/news) - Market type filter (stock, crypto, forex, futures, bond, etf, index, economic)
- `market_country` (optional) - Market country code filter (e.g., "US", "CN")
- For page metadata on `GET /api/news`, set `paginate=true`. Use `limit` (1–200, default 20) and `offset` (default 0). Read `data.items` and follow `data.next_offset` while `data.has_more` within the latest 200 headlines.

### Ideas and discussions

- `GET /api/ideas/list/{symbol}` accepts `sort` (`recent`, `latest_popular`, `week_popular`, `picked_time`), `type` (`trade`, `education`, `all`) and `is_video` alongside `page`, `per_page` and `lang`. Set `is_video=true` for videos only, `false` to exclude videos, or omit it for both.
- `GET /api/ideas/{symbol}/minds` returns posts in `data`. The first page omits `c`. The next page uses the URL-encoded top-level `next_cursor` as `c` for the same symbol. Stop when it is `null`.

### 🏆 Market Leaderboards
Discover top performers, gainers, losers, and trending instruments across different asset types and markets.
- **GET /api/leaderboard/stocks** - Get stock leaderboard data (requires `market_code` parameter)
- **GET /api/leaderboard/indices** - Get indices leaderboard data
- **GET /api/leaderboard/crypto** - Get cryptocurrency leaderboard data
- **GET /api/leaderboard/futures** - Get futures leaderboard data
- **GET /api/leaderboard/forex** - Get forex leaderboard data
- **GET /api/leaderboard/bonds** - Get government bonds leaderboard data
- **GET /api/leaderboard/corporate-bonds** - Get corporate bonds leaderboard data
- **GET /api/leaderboard/etfs** - Get ETF/funds leaderboard data
- **GET /api/leaderboard/data** - Get leaderboard data by config ID (legacy endpoint)

**Leaderboard Parameters:**
- `tab` (required) - Tab identifier (e.g., "gainers", "all", "major")
- `market_code` (required for stocks) - Market code (e.g., "america", "china")
- `columnset` (optional) - Column set name (default: "overview")
- `start` (optional) - Pagination start index (default: 0)
- `count` (optional) - Number of results, max 150 (default: 20)
- `lang` (optional) - Language code (default: "en")

### 📋 Metadata
Retrieve API configuration data including available markets, tabs, column sets, supported languages, and exchanges.
- **GET /api/metadata/markets** - Get all available market codes
- **GET /api/metadata/tabs** - Filter tabs by REST `type`. For FX use `type=currencies` here and request leaderboard data from `/api/leaderboard/forex`.
- **GET /api/metadata/columnsets** - Get column set metadata by asset type
- **GET /api/metadata/languages** - Get supported language list
- **GET /api/metadata/exchanges** - Get all available exchanges list

**Major Exchanges:**

The API supports 353+ exchanges across different asset types. Here are some of the major exchanges:

**Stock Exchanges:**

| Exchange | Code | Country/Region | Description |
|----------|------|----------------|-------------|
| NASDAQ | NASDAQ | US | NASDAQ Stock Market |
| NYSE | NYSE | US | New York Stock Exchange |
| AMEX | AMEX | US | NYSE Arca |
| HKEX | HKEX | Hong Kong | Hong Kong Exchange |
| SSE | SSE | China | Shanghai Stock Exchange |
| SZSE | SZSE | China | Shenzhen Stock Exchange |
| TSE | TSE | Japan | Tokyo Stock Exchange |
| LSE | LSE | UK | London Stock Exchange |
| Euronext | EURONEXT | EU | Euronext NV |
| XETR | XETR | Germany | Xetra |
| B3 | BMFBOVESPA | Brazil | Brasil Bolsa Balcao S.A. |
| TSX | TSX | Canada | Toronto Stock Exchange |
| ASX | ASX | Australia | Australian Securities Exchange |
| NSE | NSE | India | National Stock Exchange of India |
| BSE | BSE | India | Bombay Stock Exchange |

**Cryptocurrency Exchanges:**

| Exchange | Code | Description |
|----------|------|-------------|
| Binance | BINANCE | Binance |
| Coinbase | COINBASE | Coinbase |
| Kraken | KRAKEN | Kraken |
| Bitfinex | BITFINEX | Bitfinex |
| OKX | OKX | OKX |
| Bybit | BYBIT | Bybit |
| Gate | GATE | Gate |
| MEXC | MEXC | MEXC |
| Deribit | DERIBIT | Deribit |
| KuCoin | KUCOIN | KuCoin |
| HTX | HTX | HTX (formerly Huobi) |
| Bitget | BITGET | Bitget |
| Binance.US | BINANCEUS | Binance.US |

**Note:** The complete list of all 353+ exchanges can be retrieved using the `/api/metadata/exchanges` endpoint.

### 📅 Calendar Events
Access economic calendar, earnings calendar, dividends calendar, and IPO calendar data for tracking important market events.
- **GET /api/calendar/economic** - Get economic calendar events (supports multiple countries via market or countries)
- **GET /api/calendar/earnings** - Get earnings calendar with earnings release dates and forecasts
- **GET /api/calendar/revenue** - Get dividends calendar with dividend ex-dates and payment dates
- **GET /api/calendar/ipo** - Get IPO calendar with IPO offer times and details

**Calendar Parameters:**
- `from` (required) - Start time (Unix timestamp in seconds, e.g., 1769356800)
- `to` (required) - End time (Unix timestamp in seconds, e.g., 1769961599)
- `market` (optional) - Comma-separated market codes such as `america,china`. Earnings, dividends and IPO default to `america`.
- The `from` / `to` window spans up to 40 days. On earnings and revenue, `symbols` accepts 1–50 comma-separated tickers and overrides `market`. Optional `limit` (1–200) caps returned symbol rows. `offset` requires `limit`. Ranks start at `offset + 1`. An offset equal to `data.totalCount` gives an empty page and a larger offset gives HTTP 400.
- Earnings, revenue and IPO support `sort_by`, `sort_order=asc` (default) or `desc`, `lang` and distinct comma-separated `columns`. Rows retain `symbol` and `rank`. Language mainly affects translated fields such as `sector.tr`. Earnings and revenue default to `logoid` and support event-specific sorts such as `earnings_release_next_date` and `dividends_yield` respectively.
- IPO defaults to `sort_by=ipo_offer_time` and `preset=ipo_calendar`. `preset=none` removes that preset and can broaden the results. IPO has no `limit` or `offset` paging.
- On economic events, `countries` (such as `US,EU`) overrides `market`. Omit both for global coverage. Use `currencies`, `category` and `min_importance` (−1 all, 0 medium/high, 1 high) to narrow results. REST deduplicates events across follow-up requests and returns an error if it cannot complete the window.

**Response Format:**
The earnings calendar returns ranked symbol rows. Economic releases are under `data.result` in the historical sample. The example shows one row with `columns=earnings_release_date,name,description`. The API includes `symbol` and `rank` automatically.
```json
{
  "success": true,
  "data": {
    "totalCount": 661,
    "data": [
      {
        "symbol": "NASDAQ:FLWS",
        "rank": 1,
        "earnings_release_date": 1761821100,
        "name": "FLWS",
        "description": "1-800-FLOWERS.COM, Inc."
      }
    ]
  },
  "msg": "Success"
}
```

**Examples:**
- `/api/calendar/economic?from=1769356800&to=1769961599&market=america,china` - Get economic events for China and US
- `/api/calendar/earnings?from=1769356800&to=1769961599&market=america,china` - Get earnings calendar for multiple markets
- `/api/calendar/revenue?from=1769356800&to=1769961599&market=china` - Get dividends calendar for China
- `/api/calendar/ipo?from=1769356800&to=1769961599&market=america,china` - Get IPO calendar for multiple markets

### 🖼️ Logo Images
Get TradingView logo images. The logo path should be obtained from currency-logoid, base-currency-logoid, or logoid fields returned by other endpoints. These fields can be retrieved from Quote endpoints (`/api/quote/{symbol}` and `/api/quote/batch`) and Leaderboard endpoints (`/api/leaderboard/*`). If the path does not have an extension, .svg will be automatically added. Use the `big` parameter to get large size versions.

- **GET /logo** - Get TradingView logo images using URL query parameters

**Logo Parameters:**
- `url` (required) - Logo path (e.g., "apple.svg" or "crypto/XTVCMIDLE"). If no extension is provided, .svg will be automatically added
- `big` (optional) - Set to true to get large size version

**Examples:**
- `/logo?url=apple.svg` - Get Apple logo
- `/logo?url=apple&big=true` - Get Apple logo (big version)
- `/logo?url=crypto/XTVCMIDLE&big=true` - Get cryptocurrency logo (big version)

**Logo Path Examples by Category:**

| Category | Example Paths |
|----------|---------------|
| **Exchange Providers** | `provider/binance`, `provider/coinbase`, `provider/kraken`, `provider/bitfinex`, `provider/bybit`, `provider/okx`, `provider/huobi`, `provider/okex`, `provider/bitmex`, `provider/deribit`, `provider/ftx`, `provider/gateio`, `provider/kucoin`, `provider/bitstamp`, `provider/gemini` |
| **Exchange Sources** | `source/NASDAQ`, `source/NYSE`, `source/SSE`, `source/HKEX`, `source/LSE`, `source/TSX`, `source/ASX`, `source/FWB`, `source/EURONEXT`, `source/TSE`, `source/BSE`, `source/NSE`, `source/SGX`, `source/KRX` |
| **Cryptocurrencies** | `crypto/XTVCBTC`, `crypto/XTVCETH`, `crypto/XTVCSOL`, `crypto/XTVCDOGE`, `crypto/XTVCADA`, `crypto/XTVCDOT`, `crypto/XTVCLINK`, `crypto/XTVCMATIC`, `crypto/XTVCAVAX`, `crypto/XTVCLUNA` |
| **Stock Companies** | `apple`, `microsoft`, `alphabet`, `tesla`, `amazon`, `meta-platforms`, `nvidia`, `jpmorgan-chase`, `visa`, `johnson-and-johnson`, `berkshire-hathaway`, `unitedhealth-group`, `mastercard`, `home-depot`, `bank-of-america` |
| **Countries/Regions** | `country/EU`, `country/US`, `country/GB`, `country/JP`, `country/CN`, `country/CA`, `country/AU`, `country/DE`, `country/FR`, `country/IN`, `country/KR`, `country/SG`, `country/HK`, `country/CH`, `country/NL` |

### ⚡ Streaming snapshots

`POST /api/token/generate` returns a JWT and the `wsUrl` and `sseUrl` for the caller’s entry point. For SSE, supply `token` and comma-separated `symbols` on `sseUrl`. Use `type=price&timeframe=15` for 15-minute candles. All symbols on that connection share one timeframe (default `5`). For quotes, use `type=quote&fields=lp,lp_time`. Snapshot replays preserve `receivedAt`. Use `data.lp_time` for the upstream trade time.

WebSocket messages use JSON and SSE uses query parameters. Both standard subscription types accept `session=regular` (default) or `extended` where available. WebSocket `subscribe_quote_fast` keeps its existing protocol.

- WS `subscribe_quote` and SSE `type=quote` accept the quote `fields` presets and custom selections above. Invalid field lists fall back to the full quote.
- WS `subscribe` and SSE `type=price` accept `adjustment` (`splits` by default, `dividends` or `none`), `currency` and `backadjustment`. Omitted `backadjustment` is true only for `dividends`. `unit_id` and `settlement_as_close` apply only to standard REST OHLCV.


## Key Features

- **Real-time Data**: Live price updates and market information
- **Global Coverage**: Access data from major worldwide exchanges
- **Batch Operations**: Efficiently fetch data for multiple symbols
- **Multiple Timeframes**: Support for various chart intervals
- **Professional Analysis**: Built-in technical analysis indicators
- **Market Leaderboards**: Discover trending stocks and market opportunities through comprehensive leaderboards

## Supported Markets

The API supports 8 different asset types:

- **Stocks**: 68+ markets across North America, Europe, Middle East & Africa, South America, and Asia & Oceania
- **Indices**: Global stock indices including major, regional, and sector indices
- **Cryptocurrency**: All major exchanges and trading pairs
- **Futures**: Commodities, energy, metals, currencies, world indices, and interest rates
- **Forex**: All major, minor, and exotic currency pairs
- **Government Bonds**: Government bonds from global markets
- **Corporate Bonds**: Corporate bonds with various terms and coupon types
- **ETFs/Funds**: Comprehensive ETF and fund coverage worldwide

## Asset Types and Tabs

The following tables show all available asset types, their tabs, and column sets:

### Stocks (25 tabs, 9 column sets)

| Tab ID | Title | Market Code Required |
|--------|-------|---------------------|
| all-stocks | All Stocks | Yes |
| gainers | Top Gainers | Yes |
| losers | Top Losers | Yes |
| large-cap | Large Cap | Yes |
| small-cap | Small Cap | Yes |
| largest-employers | Largest Employers | Yes |
| high-dividend | High Dividend | Yes |
| highest-net-income | Highest Net Income | Yes |
| highest-cash | Most Cash | Yes |
| highest-profit-per-employee | Highest Profit Per Employee | Yes |
| highest-revenue-per-employee | Highest Revenue Per Employee | Yes |
| active | Most Active | Yes |
| unusual-volume | Unusual Volume | Yes |
| most-volatile | Most Volatile | Yes |
| high-beta | High Beta | Yes |
| best-performing | Best Performing | Yes |
| highest-revenue | Highest Revenue | Yes |
| most-expensive | Most Expensive | Yes |
| penny-stocks | Penny Stocks | Yes |
| overbought | Overbought | Yes |
| oversold | Oversold | Yes |
| ath | All-Time High | Yes |
| atl | All-Time Low | Yes |
| 52wk-high | 52 Week High | Yes |
| 52wk-low | 52 Week Low | Yes |

**Column Sets:**

| Column Set ID | Title | Column Count |
|---------------|-------|--------------|
| overview | Overview | 12 |
| performance | Performance | 13 |
| valuation | Valuation | 10 |
| dividends | Dividends | 9 |
| profitability | Profitability | 12 |
| incomeStatement | Income Statement | 10 |
| balanceSheet | Balance Sheet | 10 |
| cashFlow | Cash Flow | 9 |
| technicals | Technicals | 14 |

Use these exact IDs. `income_statement`, `balance_sheet`, `cash_flow`, and `technical` are invalid for leaderboard. Screener preset ids stay snake_case (`income_statement`, `technicals`).

### Indices (11 tabs, 3 column sets)

| Tab ID | Title | Market Code Required |
|--------|-------|---------------------|
| all | All | No |
| major | Major | No |
| us | US | No |
| snp | S&P | No |
| currency | Currency | No |
| americas | Americas | No |
| europe | Europe | No |
| asia | Asia | No |
| pacific | Pacific | No |
| middle-east | Middle East | No |
| africa | Africa | No |

**Column Sets:**

| Column Set ID | Title |
|---------------|-------|
| overview | Overview |
| performance | Performance |
| technicals | Technicals |

### Cryptocurrencies (20 tabs, 7 column sets)

| Tab ID | Title | Market Code Required |
|--------|-------|---------------------|
| all | All | No |
| highest-total-value-locked | Highest Total Value Locked | No |
| defi | Defi | No |
| gainers | Gainers | No |
| losers | Losers | No |
| large-cap | Large Cap | No |
| small-cap | Small Cap | No |
| most-traded | Most Traded | No |
| most-addresses-with-balance | Most Addresses With Balance | No |
| most-addresses-active | Most Addresses Active | No |
| most-transactions | Most Transactions | No |
| highest-transaction-volume | Highest Transaction Volume | No |
| lowest-supply | Lowest Supply | No |
| highest-supply | Highest Supply | No |
| most-expensive | Most Expensive | No |
| most-volatile | Most Volatile | No |
| all-time-high | All-Time High | No |
| all-time-low | All-Time Low | No |
| 52-week-high | 52 Week High | No |
| 52-week-low | 52 Week Low | No |

**Column Sets:**

| Column Set ID | Title |
|---------------|-------|
| overview | Overview |
| performance | Performance |
| valuation | Valuation |
| addresses | Addresses |
| transactions | Transactions |
| sentiment | Sentiment |
| technicals | Technicals |

### Futures (7 tabs, 3 column sets)

| Tab ID | Title | Market Code Required |
|--------|-------|---------------------|
| all | All | No |
| agricultural | Agricultural | No |
| energy | Energy | No |
| currencies | Currencies | No |
| metals | Metals | No |
| world-indices | World Indices | No |
| interest-rates | Interest Rates | No |

**Column Sets:**

| Column Set ID | Title |
|---------------|-------|
| overview | Overview |
| performance | Performance |
| technicals | Technicals |

### Forex (10 tabs, 3 column sets)

| Tab ID | Title | Market Code Required |
|--------|-------|---------------------|
| all | All | No |
| major | Major | No |
| minor | Minor | No |
| exotic | Exotic | No |
| americas | Americas | No |
| europe | Europe | No |
| asia | Asia | No |
| pacific | Pacific | No |
| middle-east | Middle East | No |
| africa | Africa | No |

**Column Sets:**

| Column Set ID | Title |
|---------------|-------|
| overview | Overview |
| performance | Performance |
| technicals | Technicals |

### Government Bonds (17 tabs, 0 column sets)

| Tab ID | Title | Market Code Required |
|--------|-------|---------------------|
| all | All | No |
| all-10-year | All 10 Year | No |
| major | Major | No |
| americas | Americas | No |
| europe | Europe | No |
| asia | Asia | No |
| pacific | Pacific | No |
| middle-east | Middle East | No |
| africa | Africa | No |
| usa | USA | No |
| uk | UK | No |
| eu | EU | No |
| germany | Germany | No |
| france | France | No |
| china | China | No |
| india | India | No |
| japan | Japan | No |

Omit `columnset` for this asset type. Its configured tabs supply the available fields.

### Corporate Bonds (6 tabs, 0 column sets)

| Tab ID | Title | Market Code Required |
|--------|-------|---------------------|
| highest-yield | Highest Yield | No |
| long-term | Long Term | No |
| short-term | Short Term | No |
| floating-rate | Floating Rate | No |
| fixed-coupon | Fixed Coupon | No |
| zero-coupon | Zero Coupon | No |

Omit `columnset` for this asset type. Its configured tabs supply the available fields.

### ETFs/Funds (40 tabs, 9 column sets)

| Tab ID | Title | Market Code Required |
|--------|-------|---------------------|
| largest | Largest | No |
| highest-aum-growth | Highest AUM Growth | No |
| highest-returns | Highest Returns | No |
| biggest-losers | Biggest Losers | No |
| equity | Equity | No |
| bitcoin | Bitcoin | No |
| ethereum | Ethereum | No |
| gold | Gold | No |
| fixed-income | Fixed Income | No |
| real-estate | Real Estate | No |
| total-market | Total Market | No |
| commodities | Commodities | No |
| asset-allocation | Asset Allocation | No |
| inverse-etfs | Inverse ETFs | No |
| leveraged-etfs | Leveraged ETFs | No |
| most-traded | Most Traded | No |
| largest-inflows | Largest Inflows | No |
| largest-outflows | Largest Outflows | No |
| highest-discount | Highest Discount | No |
| highest-premium | Highest Premium | No |
| highest-yield | Highest Yield | No |
| dividend | Dividend | No |
| monthly-distributions | Monthly Distributions | No |
| highest-diversification | Highest Diversification | No |
| actively-managed | Actively Managed | No |
| sector-etfs | Sector ETFs | No |
| highest-beta | Highest Beta | No |
| lowest-beta | Lowest Beta | No |
| negative-beta | Negative Beta | No |
| highest-expense-ratio | Highest Expense Ratio | No |
| all-time-high | All-Time High | No |
| all-time-low | All-Time Low | No |
| 52-week-high | 52 Week High | No |
| 52-week-low | 52 Week Low | No |
| usa | USA | No |
| canada | Canada | No |
| uk | UK | No |
| germany | Germany | No |
| japan | Japan | No |
| australia | Australia | No |

**Column Sets:**

| Column Set ID | Title |
|---------------|-------|
| overview | Overview |
| performance | Performance |
| extendedHours | Extended Hours |
| fundFlows | Fund Flows |
| dividends | Dividends |
| navPerformance | Nav Performance |
| holdings | Holdings |
| risk | Risk |
| technicals | Technicals |

## Market Codes

Market codes are required for stock leaderboard queries. Available market codes:

| Region | Country | Market Code |
|--------|---------|-------------|
| North America | United States | america |
| North America | Canada | canada |
| Europe | Austria | austria |
| Europe | Belgium | belgium |
| Europe | Switzerland | switzerland |
| Europe | Cyprus | cyprus |
| Europe | Czech Republic | czech |
| Europe | Germany | germany |
| Europe | Denmark | denmark |
| Europe | Estonia | estonia |
| Europe | Spain | spain |
| Europe | Finland | finland |
| Europe | France | france |
| Europe | Greece | greece |
| Europe | Hungary | hungary |
| Europe | Ireland | ireland |
| Europe | Iceland | iceland |
| Europe | Italy | italy |
| Europe | Lithuania | lithuania |
| Europe | Latvia | latvia |
| Europe | Luxembourg | luxembourg |
| Europe | Netherlands | netherlands |
| Europe | Norway | norway |
| Europe | Poland | poland |
| Europe | Portugal | portugal |
| Europe | Serbia | serbia |
| Europe | Russia | russia |
| Europe | Romania | romania |
| Europe | Sweden | sweden |
| Europe | Slovakia | slovakia |
| Europe | Turkey | turkey |
| Europe | United Kingdom | uk |
| Middle East & Africa | United Arab Emirates | uae |
| Middle East & Africa | Bahrain | bahrain |
| Middle East & Africa | Egypt | egypt |
| Middle East & Africa | Israel | israel |
| Middle East & Africa | Kenya | kenya |
| Middle East & Africa | Kuwait | kuwait |
| Middle East & Africa | Morocco | morocco |
| Middle East & Africa | Nigeria | nigeria |
| Middle East & Africa | Qatar | qatar |
| Middle East & Africa | Saudi Arabia | saudi-arabia |
| Middle East & Africa | Tunisia | tunisia |
| Middle East & Africa | South Africa | south-africa |
| South America | Argentina | argentina |
| South America | Brazil | brazil |
| South America | Chile | chile |
| South America | Colombia | colombia |
| South America | Mexico | mexico |
| South America | Peru | peru |
| South America | Venezuela | venezuela |
| Asia & Oceania | Australia | australia |
| Asia & Oceania | Bangladesh | bangladesh |
| Asia & Oceania | China | china |
| Asia & Oceania | Hong Kong | hongkong |
| Asia & Oceania | Indonesia | indonesia |
| Asia & Oceania | India | india |
| Asia & Oceania | Japan | japan |
| Asia & Oceania | South Korea | korea |
| Asia & Oceania | Sri Lanka | sri-lanka |
| Asia & Oceania | Malaysia | malaysia |
| Asia & Oceania | New Zealand | new-zealand |
| Asia & Oceania | Philippines | philippines |
| Asia & Oceania | Pakistan | pakistan |
| Asia & Oceania | Singapore | singapore |
| Asia & Oceania | Thailand | thailand |
| Asia & Oceania | Taiwan | taiwan |
| Asia & Oceania | Vietnam | vietnam |

## Supported Languages

The API supports the following languages (use `lang` parameter):

| Code | Language |
|------|----------|
| en | English |
| zh_CN | 简体中文 |
| de | Deutsch |
| fr | Français |
| es | Español |
| it | Italiano |
| pl | Polski |
| tr | Türkçe |
| ru | Русский |
| pt | Português |
| id | Bahasa Indonesia |
| ms | Bahasa Melayu |
| th | ภาษาไทย |
| vi | Tiếng Việt |
| ja | 日本語 |
| ko | 한국어 |
| zh_TW | 繁體中文 |
| ar | العربية |
| he | עברית |

## Usage Examples

### Get Stock Leaderboard
```bash
# Get top gainers for US stocks
GET /api/leaderboard/stocks?tab=gainers&market_code=america&columnset=overview&count=20
```

### Get Cryptocurrency Leaderboard
```bash
# Get all cryptocurrencies
GET /api/leaderboard/crypto?tab=all&columnset=overview&count=50
```

### Get News
```bash
# Get stock news for a specific symbol
GET /api/news/stock?symbol=HKEX:700&lang=zh-Hans&market_country=US

# Get cryptocurrency news
GET /api/news/crypto?lang=en

# Get general news with market filter
GET /api/news?market=stock&market_country=US&lang=en

# Get news detail by ID
GET /api/news/tag:reuters.com,2025:newsml_L1N3XK042:0?lang=en
```

### Get Metadata
```bash
# Get all tabs for crypto
GET /api/metadata/tabs?type=crypto

# Get all available markets
GET /api/metadata/markets

# Get columnsets by asset type
GET /api/metadata/columnsets

# Get all available exchanges
GET /api/metadata/exchanges
```


Start building with TradingView data today!
