# API Tools Usage Guide

The examples below use abbreviated MCP names. On the hosted TradingView MCP, `get_ohlcv` means `tradingview_get_ohlcv`. In OpenClaw, apply the workflows to supplied data only. Direct live research to `tradingview-quantitative` and API integration to `tradingview-api-integration`.

---

## Metadata-First Rules

Before calling tools that require parameter values, first get available values through `tradingview_get_metadata`. For complete metadata dictionary, see `api-documentation.md` (search for `Market Codes`, `Asset Types and Tabs`).

### When to Call Metadata

| Scenario | Call Method | Parameters Obtained |
|----------|------------|-------------------|
| Query stock leaderboard | `get_metadata(type='markets')` | market_code (e.g., america, china) |
| Query any leaderboard | `get_metadata(type='tabs', asset_type='stocks')` | tab (e.g., gainers, losers) |
| Need non-overview data | `get_metadata(type='columnsets')` | columnset (e.g., valuation, dividends) |
| Unsure about exchanges | `get_metadata(type='exchanges')` | 353+ exchange list |

### Common market_code Quick Reference

No need to call metadata every time, here are common values:

- **North America**: america, canada
- **Europe**: uk, germany, france, switzerland, spain, italy
- **Asia**: china, hongkong, japan, korea, india, taiwan, singapore
- **Others**: australia, brazil

### Common columnset Quick Reference

| columnset | Data Included | Use Cases |
|-----------|--------------|-----------|
| overview | Price, change percentage, market cap, volume | Default overview |
| performance | 1W/1M/3M/6M/1Y/YTD returns | Performance comparison, sector rotation |
| valuation | PE, PB, PS, EV/EBITDA | Valuation screening |
| dividends | Dividend yield, payout ratio, ex-dividend date | High dividend strategy |
| profitability | ROE, ROA, gross margin, net margin | Profitability screening |
| incomeStatement | Revenue, net profit, EPS | Financial analysis |
| balanceSheet | Total assets, debt ratio, current ratio | Financial health |
| cashFlow | Operating/investing/financing cash flow | Cash flow analysis |
| technicals | RSI, Beta, SMA | Technical overview |

Screener `preset_fields` use snake_case (`income_statement`, `technicals`). Leaderboard `columnset` uses camelCase above.

---

## Tool Combination Patterns

### Pattern 1: Deep Individual Stock Analysis

```
1. search_market(query="company name") → Get accurate symbol
2. get_quote(symbol) → Real-time price, change, volume
3. get_ohlcv(symbol, timeframe='D', range=120) → Real daily Japanese candles (do not use get_price; that defaults to Heikin-Ashi)
4. get_ta(symbol, include_indicators=true) → Detailed technical indicators
5. get_news(symbol=symbol, lang='zh-Hans') → Related news
6. get_earnings_calendar(symbols=[symbol]) → Known company earnings dates
```

### Pattern 2: Smart Stock Screening (Technical + Fundamental)

```
1. get_metadata(type='markets') → Confirm market_code
2. get_metadata(type='tabs', asset_type='stocks') → Confirm tab
3. get_leaderboard(asset_type='stocks', tab='gainers', market_code='america', columnset='overview') → Candidate pool
4. get_leaderboard(asset_type='stocks', tab='gainers', market_code='america', columnset='valuation') → Valuation data
5. get_leaderboard(asset_type='stocks', tab='gainers', market_code='america', columnset='profitability') → Profitability data
6. For Top candidates: get_ta(symbol, include_indicators=true) → Technical verification
7. For Top candidates: get_ohlcv(symbol, timeframe='D', range=60) → K-line verification
```

### Pattern 3: Multi-Timeframe Trend Confirmation

```
1. get_ohlcv(symbol, timeframe='M', range=24) → Monthly trend
2. get_ohlcv(symbol, timeframe='W', range=52) → Weekly trend
3. get_ohlcv(symbol, timeframe='D', range=120) → Daily trend
4. get_ohlcv(symbol, timeframe='60', range=100) → 60-minute details
5. get_ta(symbol, include_indicators=true) → Multi-period TA signals
```

Signal consistency: Monthly/weekly/daily trend direction consistent → High confidence

### Pattern 4: Sector Rotation Analysis

```
1. get_metadata(type='tabs', asset_type='indices') → Find the S&P sectors tab
2. get_leaderboard(asset_type='indices', tab='snp', columnset='performance') → S&P sector index returns
3. Compare returns over the same period across sectors
4. get_news(market='stock', market_country='US') → Review recent US market news
```

### Pattern 5: Fundamental Screening

```
1. get_leaderboard(asset_type='stocks', market_code='america', tab='high-dividend', columnset='dividends') → High dividend
2. get_leaderboard(asset_type='stocks', market_code='america', tab='all-stocks', columnset='valuation') → Valuation metrics
3. get_leaderboard(asset_type='stocks', market_code='america', tab='all-stocks', columnset='profitability') → Profitability metrics
4. Cross-filter above results → Value stock candidates
```

### Pattern 6: Market Review

```
1. get_leaderboard(asset_type='stocks', tab='gainers', market_code='china', count=50) → Gainers
2. get_leaderboard(asset_type='stocks', tab='losers', market_code='china', count=50) → Losers
3. get_leaderboard(asset_type='stocks', tab='active', market_code='china') → Active stocks
4. get_leaderboard(asset_type='stocks', tab='unusual-volume', market_code='china') → Unusual volume
5. get_news(market_country='CN', lang='zh-Hans', limit=10) → News
6. For each news: get_news_detail(news_id) → Full content
```

---

## Key Parameter Description

### Hosted MCP and REST parameters

| Workflow | Hosted MCP | [REST reference](api-documentation.md) |
| --- | --- | --- |
| Find a listing | `search_market` uses `limit` and `offset`. | Market search uses zero-based `start`, with optional `country`, `sector` and `industry` restrictions. |
| Select quote fields | `get_quote` and `get_quote_batch` support `all`, `price` and `enhanced`. Custom strings can return a full quote. | Quotes also accept one field or a comma-separated list. The same selection is available on standard WS and SSE quotes. |
| Select indicators | `get_ta` accepts `interval` and `include_indicators`. | The indicators route also accepts `fields` such as `RSI,EMA20`. |
| Screen stocks | `screen_assets` accepts `filters.index` and `filters.is_primary`. Boolean `false` selects secondary listings only. | REST also supports `filter2` for nested conditions and `price_conversion` for financial values. |
| Find related funds | `get_market_data` with `category='related_etfs'` returns related funds. | `sort_by=HoldingWeight` ranks the funds by the stock's weight in each. |
| Filter news and ideas | `get_news` takes a `symbol` string. | News lists accept multiple symbols and providers. Ideas support `sort`, `type` and `is_video`. Minds uses the `c` cursor. |

### get_ohlcv vs get_price

| Need | Series |
|------|--------|
| Real OHLC for returns, stops, targets, backtests | `get_ohlcv` (Japanese candles) |
| Heikin-Ashi or Range visualization | `get_price` with `type='HeikinAshi'` or `Range` |

On MCP, `get_price` defaults to HeikinAshi and accepts up to 500 bars. `get_ohlcv` accepts up to 5,000. Each supports a Unix-second `from` (forward) or `to` (backward), `adjustment` (`splits` or `dividends`), and `session` (`regular` or `extended`). The batch tools take up to 10 such requests. Set `summary=true` on OHLCV for aggregate window statistics or omit it when you need individual bars.

`get_price` and `get_price_batch` accept an `inputs` object per chart. For `type='Range'`, `inputs.range` controls bar size and the outer `range` counts bars.

REST adds `adjustment=none`, `replay`, `currency`, `strictTo` and explicit `backadjustment`. Standard REST OHLCV also supports `settlement_as_close` on eligible futures and `unit_id` for commodity units. See the [candle parameter reference](api-documentation.md).

### Timeframe Selection

| timeframe | Meaning | Typical range | Use Cases |
|-----------|---------|--------------|-----------|
| 1 | 1 minute | 60-240 | Intraday trading |
| 5 | 5 minutes | 48-120 | Short-term analysis |
| 15 | 15 minutes | 48-96 | Short-term analysis |
| 60 | 1 hour | 48-168 | Swing analysis |
| 240 | 4 hours | 30-90 | Swing analysis |
| D | Daily | 60-250 | Medium-term analysis |
| W | Weekly | 52-104 | Medium-long term analysis |
| M | Monthly | 24-60 | Long-term trend |

### get_ta include_indicators Return Fields

With `include_indicators=true` and no interval, the summary covers multiple timeframes and detailed indicators use daily data. Set `interval='60'` for hourly indicators. Lowercase `1m` is monthly by default. Set `minute_aliases=true` to use lowercase minute aliases.

Detailed indicator fields include the following.

- **RSI(14)**: Relative Strength Index (>70 overbought, <30 oversold)
- **MACD**: Trend momentum (DIF, DEA, histogram)
- **Stoch**: Stochastic Oscillator (K, D values)
- **CCI(20)**: Commodity Channel Index
- **ADX(14)**: Trend Strength (>25 trending, >50 strong trend)
- **SMA/EMA**: Simple/Exponential Moving Average
- **Pivot Points**: Pivot points (support/resistance levels)

### get_news Language Codes

| Market | lang | market_country |
|---------|------|----------------|
| China | zh-Hans | CN |
| United States | en | US |
| Japan | ja | JP |
| Hong Kong | zh-Hans or en | HK |
| South Korea | ko | KR |

### get_calendar Timestamps

The market-wide `get_calendar` takes Unix seconds and a window of up to 40 days. The dedicated `get_earnings_calendar`, `get_dividends_calendar` and `get_economic_calendar` tools accept inclusive `date_from` / `date_to` in ISO format. For example, pass `symbols=['NASDAQ:AAPL']` to filter earnings or dividends to Apple.

`get_economic_calendar` defaults to the US. Check `partial` before treating a window as complete. REST economic events default to all countries. REST earnings, dividend and IPO calendars support `lang`, `columns`, `sort_by` and `sort_order`. Earnings and dividends also support `offset` with `limit`, while IPO supports `preset`. These options are absent from the hosted calendar tools.

```javascript
// Current time
const now = Math.floor(Date.now() / 1000);
// 7 days later
const weekLater = now + 7 * 24 * 60 * 60;
// 14 days later
const twoWeeksLater = now + 14 * 24 * 60 * 60;
```

---

## Multi-Asset Type Support

The API supports 8 asset types. Fetch exact tabs/columnsets from metadata rather than hardcoding counts.

| Asset Type | asset_type | Columnsets | Requires market_code |
|------------|-----------|------------|-------------------|
| Stocks | stocks | overview, performance, valuation, dividends, profitability, incomeStatement, balanceSheet, cashFlow, technicals | Yes |
| Indices | indices | overview, performance, technicals | No |
| Cryptocurrency | crypto | overview, performance, valuation, addresses, transactions, sentiment, technicals | No |
| Futures | futures | overview, performance, technicals | No |
| Forex | forex | overview, performance, technicals | No |
| Government Bonds | bonds | none | No |
| Corporate Bonds | corporate_bonds | none | No |
| ETF/Funds | etfs | overview, performance, extendedHours, fundFlows, dividends, navPerformance, holdings, risk, technicals | No |

### Crypto-Specific Tabs

DeFi, TVL ranking, address count, volume, supply, etc. → Use `get_metadata(type='tabs', asset_type='crypto')` to see complete list.

### ETF-Specific Tabs

By strategy: bitcoin, gold, fixed-income, leveraged, inverse, sector, etc. 40 categories.
