# Event Study Workflow

Measure an event’s market impact instead of only summarizing it.

Define the event, affected universe, event date or window, comparison asset, and pre/post periods. Combine calendar or news records with historical prices, volume, volatility, and sector or market benchmarks. For recurring events, compare a meaningful historical sample and report its size.

Output event facts, abnormal or relative performance, volatility and volume response, affected beneficiaries or losers, scenario risks, and invalidation conditions. Distinguish scheduled information from surprise information. Formal reports also write an `event` HTML board; see `visual-report.md`.

## MCP composition

Use `tradingview_get_calendar` or `tradingview_get_news` to identify events and `tradingview_get_price_events` for historical markers. Use `tradingview_get_ohlcv_batch` with the same timeframe and session for the affected instrument and benchmark to calculate pre/post relative returns. Use `tradingview_search_market` when the affected universe is described by name.

For a list of known tickers, `tradingview_get_earnings_calendar` and `tradingview_get_dividends_calendar` expose each symbol’s latest and next known events. Use historical markers for older samples. For an after-hours earnings release, fetch intraday OHLCV with `session="extended"` on both the stock and benchmark, then check that the returned bars cover the announcement.
