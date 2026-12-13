# Portfolio and Risk Workflow

Evaluate the portfolio as a system, then translate the result into position-level controls.

Collect holdings, weights, cost basis, currency, and user risk limits when available. Combine current quotes and historical prices to calculate exposure, concentration, correlation, volatility, drawdown, and contribution to risk. Add fundamentals, technicals, and events only when they change the risk decision.

Output exposures, largest risk contributors, concentration or correlation problems, stress scenarios, sizing constraints, and measurable rebalance or stop conditions. Keep assumptions visible; no sizing formula is universally suitable. Formal reports also write a `portfolio` HTML board; see `visual-report.md`.

## MCP composition

Resolve unknown holdings with `tradingview_search_market`, then use `tradingview_get_quote_batch` and `tradingview_get_ohlcv_batch` for portfolio calculations. For ETF positions, call `tradingview_get_etf` to look through AUM and top holdings before treating the ticker as one name. Add `tradingview_get_market_data`, `tradingview_get_ta`, `tradingview_get_news`, or `tradingview_get_calendar` only for material position risks. Option overlays: `options-and-etf.md`.

Use the MCP quote preset `fields="all"` when checking trade time, session and currency. A custom field list can return the full quote on MCP. Hosted OHLCV supports `adjustment` values `splits` and `dividends`. Record any evidence gaps if the analysis requires unadjusted prices or an explicit futures settlement policy.

## CLI when MCP is unavailable

Resolve unfamiliar names with a search such as `tvapi search Apple --filter stock --lang en`. Verify the listing and use its exchange-qualified `id` from `data.markets[]`. For a basket of US stocks and ETFs, example requests are:

```sh
tvapi quote batch --body '{"symbols":["NASDAQ:AAPL","NASDAQ:MSFT","AMEX:SPY"],"session":"regular","fields":"lp,lp_time,currency_code,current_session,update_mode"}'
tvapi candles batch --body '{"requests":[
  {"symbol":"NASDAQ:AAPL","timeframe":"D","range":61,"session":"regular","adjustment":"dividends"},
  {"symbol":"NASDAQ:MSFT","timeframe":"D","range":61,"session":"regular","adjustment":"dividends"},
  {"symbol":"AMEX:SPY","timeframe":"D","range":61,"session":"regular","adjustment":"dividends"}
]}'
tvapi etf AMEX:SPY --limit 20
```

Limit quote and candle batches to ten instruments per call. For each batch, inspect the exit code and the JSON on stdout. Match rows in `data.data[]` by `symbol`. With a partial failure, the CLI can exit nonzero and still emit usable rows. Keep the rows with `success: true` and the needed fields, and record missing symbols and each failed row's `errorType` or `error`. Quotes expose `row.data.lp`, `lp_time`, `currency_code`, and `current_session`. Candle rows expose `row.history[]` with Unix-second `time` and `close`. Use ETF `data.is_etf`, `data.aum`, `data.holdings_count`, and `data.holdings[]`. Quantify look-through concentration from reported holding weights, show the share covered, and report the rest as unobserved when the holdings list is truncated.

For the reverse question, `tvapi request GET /api/market-data/NASDAQ:AAPL/related/etfs --query sort_by=HoldingWeight` ranks ETFs by Apple's weight in each portfolio. The default `MarketValue` ranks by the value of each fund's Apple position. Verify actual portfolio overlap against the holdings of the funds owned.

## Comparable returns and exposures

- Use regular-session standard OHLCV with a common cutoff and consistent adjustment. The example uses dividend and split adjustment for stock and ETF returns. Choose split-only adjustment when measuring price returns without cash dividends and document that choice. To fix the cutoff in CLI requests, set the same Unix-second `to` and `strictTo: true` in each batch item.
- For historical trade reconciliation, CLI candle batch items accept `"adjustment":"none"`. A split can cause a price jump in this series. For futures with `info.has_settlement=true` on daily, weekly or monthly bars, `settlement_as_close` selects settlement (`true`) or last trade (`false`). Omission keeps the provider default. Record `backadjustment` separately for continuous contract rolls.
- For commodity positions, verify `info.unit_id` and `info.currency_code` before comparing notionals. Standard CLI candle batch items can combine `unit_id` (for example `GRM` or `KGM` for `COMEX:GC1!`) with `currency`. Omit `replay` when specifying a unit.
- Sort prices by time and exclude unfinished bars. Align daily closes by trading date. If market holidays or missing records reduce overlap, calculate each return over the same pair of dates across holdings and disclose gaps and sample size. Leave missing closes unavailable. Sixty daily returns need 61 comparable closes and may require requesting extra bars.
- Value holdings in one base currency using a documented FX rate and timestamp where needed. Check `update_mode` for feed delay when available. `lp_time` timestamps the last trade, so an old trade alone cannot establish feed delay. If any holdings lack usable data, report coverage by portfolio weight when possible and label any metrics limited to the covered subset.
