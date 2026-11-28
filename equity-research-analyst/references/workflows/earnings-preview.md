# Earnings Preview

description: Build pre-earnings analysis with estimate models, scenario frameworks, and key metrics to watch. Use before a company reports quarterly earnings to prepare positioning notes, set up bull/bear scenarios, and identify what will move the stock. Triggers on "earnings preview", "what to watch for [company] earnings", "pre-earnings", "earnings setup", or "preview Q[X] for [company]".

## Structured Data Source

Fetch structured data before Web Search. Use the hosted MCP tools when available. If this workflow's MCP tools are unavailable, use authenticated `tvapi` 0.2.0 or later.

For the CLI, check `tvapi --version` and `tvapi status`. Install with `npm install -g @tradingviewapi/cli` on Node.js 22 or newer if needed. The user can authorize desktop access with `tvapi login`. For CI or SSH, use the Console API key already injected as `TRADINGVIEW_API_KEY`. The environment key takes precedence over a saved login. `tvapi status` checks local credentials. The first required data request verifies online access.

| Need | Hosted MCP tool and fields under `structuredContent` | CLI command and fields on stdout |
|---|---|---|
| Resolve a company name | `tradingview_search_market(query, filter='stock')` → `markets[].id` | `tvapi search "$query" --filter stock` → `.data.markets[].id` |
| Earnings date, last reported period, and TTM context | `tradingview_get_market_data(symbol, category='all')` → `indicators`, `current`, `ttm` | `tvapi market-data "$symbol"` → `.data.indicators`, `.data.current`, `.data.ttm` |
| Consensus, ratings, and price targets | `tradingview_get_forecasts(symbol)` → `eps`, `revenue`, `recommendation`, `price_targets` | `tvapi market-data forecast "$symbol" --format normalized` → `.data.forecast` |
| Regular quote and session context | `tradingview_get_quote(symbol, session='regular', fields='all')` → `data` | `tvapi quote "$symbol" --session regular --fields all` → `.data.data` |
| Up to 252 daily Japanese candles | `tradingview_get_ohlcv(symbol, timeframe='D', range=252, session='regular', adjustment='splits')` → `history` | `tvapi candles "$symbol" --timeframe D --range 252 --session regular --adjustment splits` → `.data.history` |
| Daily technical context | `tradingview_get_ta(symbol, interval='1D', include_indicators=true)` → `indicators` | `tvapi ta indicators "$symbol" --interval 1D` → `.data`, with keys such as `RSI` and `MACD.macd` |

Use the resolved `EXCHANGE:TICKER` as `$symbol`. Check MCP results for `isError` and `structuredContent.success === false`. For CLI calls, read the exit code and JSON response together. Keep track of incomplete history, stale quotes, and `degraded: true` responses. Surface a quota or rate-limit error from the selected channel and respect `Retry-After` when present.

## Execution Notes

- Read the next reporting date and session from `indicators.earnings_release_next_date` (Unix seconds) and `indicators.earnings_release_next_time` in the market-data payload. Use the date and timing published by company IR when available. Mark an unconfirmed date as estimated and an unknown session as unavailable.
- Use `current.fiscal_period_current` and `current.fiscal_period_end_current` to identify the last reported period in the provider data. Use the fiscal-quarter label and period-end date from company IR or SEC filings in the preview, and cite that source when either differs.
- In the normalized forecast, read `eps.next_fq` and `revenue.next_fq` for the upcoming quarter. The `actual_fq` and `forecast_fq` fields describe the reported quarter. Check that the forecast refers to the period being previewed. Use `fundamental_currency` for EPS and revenue, and `currency` for `price_targets` and their reference price. Keep an absent currency or estimate unavailable. Use `recommendation.distribution` for analyst ratings.
- Read `lp`, `lp_time`, `current_session`, and volume from the quote fields. When calculating trading returns, record the candle dates actually returned and use completed daily bars.
- Use Web Search for management's exact guidance, company IR or SEC fiscal-calendar confirmation, and narrative context. Source segment-level consensus, whisper numbers, or options-implied move separately when needed and available.

## Workflow

### Step 1: Gather Context

- Identify the company and reporting quarter. Resolve the ticker if needed and collect the consensus, earnings timing, and trading baseline from the selected data source above.
- Review the company's prior quarter earnings call and letter only for guidance wording or narrative commentary that is not in the API

### Step 2: Key Metrics Framework

Build a "what to watch" framework specific to the company:

**Financial Metrics:**
- Revenue vs. consensus (total and by segment)
- EPS vs. consensus
- Margins (gross, operating, net) — expanding or contracting?
- Free cash flow
- Forward guidance vs. consensus

**Operational Metrics** (sector-specific):
- Tech/SaaS: ARR, net retention, RPO, customer count
- Retail: Same-store sales, traffic, basket size
- Industrials: Backlog, book-to-bill, price vs. volume
- Financials: NIM, credit quality, loan growth, fee income
- Healthcare: Scripts, patient volumes, pipeline updates

### Step 3: Scenario Analysis

Build 3 scenarios with stock price implications:

| Scenario | Revenue | EPS | Key Driver | Stock Reaction |
|----------|---------|-----|------------|----------------|
| Bull | | | | |
| Base | | | | |
| Bear | | | | |

For each scenario:
- What would need to happen operationally
- What management commentary would signal this
- Historical context — how has the stock moved on similar prints?

### Step 4: Catalyst Checklist

Identify the 3-5 things that will determine the stock's reaction:

1. [Metric] vs. [consensus/whisper number] — why it matters
2. [Guidance item] — what the buy-side expects to hear
3. [Narrative shift] — any strategic changes, M&A, restructuring

### Step 5: Output

One-page earnings preview with:
- Company, quarter, earnings date
- Consensus estimates table
- Key metrics to watch (ranked by importance)
- Bull/base/bear scenario table
- Catalyst checklist
- Trading setup with recent stock performance and an externally sourced options-implied move when available and relevant

## Important Notes

- Cite the actual MCP tool or `tvapi` command, retrieval date, covered fiscal period, and currency for each estimate. Use “consensus not available” for a missing or unmatched estimate.
- "Whisper numbers" from buy-side surveys are often more relevant than published consensus
- Historical earnings reactions help calibrate expectations (search for "[company] earnings reaction history")
- Compare any externally sourced options-implied move with the scenario range.
