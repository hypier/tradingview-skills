---
name: tradingview-quantitative
description: Use TradingView data to assess individual equities, option overlays, ETF holdings, screening candidates, market and macro context, event studies, portfolio risk, and trading signals. Prefer hosted TradingView MCP. Portfolio risk and opportunity screening also support authenticated tvapi CLI when MCP is unavailable.
---

# TradingView Quantitative Research

This skill frames the research question, combines data, tests competing explanations, and communicates conclusions. Use multiple types of evidence when the question requires them.

## Choose a research mode

- **Equity research**: one company’s trend, catalysts, valuation, and invalidation risks. Read `references/equity-research.md`.
- **Options and ETF structure**: listed chain vs live contract quote; fund AUM and holdings vs related ETF tickers. Read `references/options-and-etf.md`.
- **Opportunity discovery**: turn an investment hypothesis into a multi-factor candidate search. Read `references/opportunity-screening.md`.
- **Market and macro research**: explain regime, breadth, rotation, macro drivers, and cross-asset implications. Read `references/market-macro-research.md`.
- **Event study**: measure an event’s effect before and after it occurs. Read `references/event-study.md`.
- **Portfolio and risk**: evaluate exposures, concentration, correlation, drawdown, and position risk together. Read `references/portfolio-risk.md`.
- **Signal validation**: test whether a technical, fundamental, or event rule has historical evidence. Read `references/signal-validation.md`.
- **Strategy research and backtesting**: turn a rule into a measurable strategy and test robustness. Read `references/strategy-research.md`.
- **Trade execution**: assess liquidity, spread, slippage, and whether a signal is executable. Read `references/execution-analysis.md`.
- **Monitoring and triggers**: turn strategy, portfolio, and event conditions into state-change alerts. Read `references/monitoring-and-alerts.md`.

Use `references/analysis-framework.md` for shared evidence, uncertainty, and scoring rules, and `references/output-templates.md` for the chat summary. For a formal report, also read `references/visual-report.md` and write a portable HTML research board. Do not treat a Cursor canvas as the deliverable.

## Connect live data

Use the required hosted `tradingview_*` MCP tools when available. If a required tool is missing, the portfolio-risk and opportunity-screening workflows can use `tvapi` 0.2.0 or later on a host that can run shell commands. Check `tvapi --version` and `tvapi status`. Status reports local credentials. The first data request verifies live access and plan permissions.

For CLI setup, install `@tradingviewapi/cli` with Node.js 22 or later and have the user approve `tvapi login` in Console. In CI or SSH, use a Console API key already configured as `TRADINGVIEW_API_KEY`. See the [CLI setup guide](https://www.tradingviewapi.com/cli/). Report access or quota errors from the selected connection and honor retry guidance for rate limits.

If the selected workflow lacks a usable connection, use [the hosted MCP setup guide](references/mcp-install.md). Research modes outside portfolio risk and opportunity screening require hosted MCP.

## Operating rules

1. Resolve the instrument, market, currency, timeframe, and user objective before collecting data.
2. Build a small evidence plan, then combine relevant data sources through the selected connection.
3. Keep facts, derived metrics, interpretations, and recommendations visibly separate.
4. Record the analysis timestamp, data window, market session, source tool or CLI command, missing fields, and assumptions.
5. Cross-check important conclusions with an independent data type. State conflicts or stale data.
6. Prefer conditional conclusions with invalidation conditions over unconditional buy/sell labels.
7. Respect rate limits and use the smallest dataset that answers the question.
8. If live data is unavailable, state which evidence is missing and limit the conclusions to the data available.
9. Formal reports write JSON, then `scripts/render_research_board.py`, then a short chat summary with the HTML path. Skip the board for quote lookups or when files cannot be written.

## Scope

This is a research and decision-support workflow. It does not provide personalized investment advice or guarantee returns.
