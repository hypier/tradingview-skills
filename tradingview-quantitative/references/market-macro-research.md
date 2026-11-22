# Market and Macro Research Workflow

Explain the current regime from the top down and connect macro conditions to asset and sector behavior.

Combine broad market performance, breadth or leadership, sector rotation, world-economy indicators, scheduled events, and relevant news. Compare regions and asset classes over the same window where possible. Separate macro observations from market implications and identify confirming or challenging indicators.

Output regime, leading and weakening areas, catalysts, cross-asset implications, scenarios, and risks. Do not infer causality from one headline or one day’s move. Formal reports also write a `market` HTML board; see `visual-report.md`.

## MCP composition

Use `tradingview_get_world_economy_indicators` for current country rankings and `tradingview_get_world_economy_indicator_metadata` to discover slugs. For historical comparisons, call `tradingview_get_economic_symbols` with a country and search term, then `tradingview_get_economic_data` with the returned ticker and an ISO date window. Its dates identify observation periods. For the announcement time and release surprise, query `tradingview_get_economic_calendar` by country, currency and importance. Use matching windows for leaderboard, quote and news comparisons.
