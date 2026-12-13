# Opportunity Discovery Workflow

Turn a market view or investment hypothesis into a candidate universe, then verify a small number of candidates in depth.

Define the universe, liquidity floor, factor definitions, exclusions, ranking rule, and output before screening. Combine technical, fundamental, valuation, performance, dividend, sentiment, or sector data only when each factor has a role in the hypothesis. Spot-check leading candidates with independent market data and record false-positive risks.

Return a ranked shortlist with why each candidate passed, what still needs verification, and conditions that remove it from the list. A screen is a research starting point, not a trade recommendation. Formal reports also write a `screening` HTML board; see `visual-report.md`.

## MCP composition

For predefined rankings, use `tradingview_get_metadata` to discover leaderboard values, then `tradingview_get_leaderboard`. For custom screens, discover filters and groups with `tradingview_get_screener_filter_options` and `tradingview_get_screener_presets`, then use `tradingview_screen_assets`. Read ranked rows and match counts from `structuredContent.data` and `structuredContent.totalCount` on the custom screen. Verify shortlisted names with `tradingview_get_quote_batch`, `tradingview_get_ohlcv_batch`, and individual `tradingview_get_ta` checks as needed. Use `tradingview_get_etf` for ETF AUM and holdings. For option-income or overlay screens, see `options-and-etf.md`.

For index membership, look up `ids=["index"]` with `tradingview_get_screener_filter_options`. Pass an ID or array of IDs in `filters.index` on a stock screen. Market and other filters still apply. Primary listings are the default. Boolean `filters.is_primary=false` selects secondary listings only. Hosted MCP omits `filter2` and `price_conversion`. If those conditions matter, disclose any limitations in the candidate universe or currency comparison.

To compare a known shortlist on the same factors, discover raw column names with `tradingview_get_screener_columns`, then pass them as `columns` to `tradingview_get_symbol_data_batch` for up to 50 `symbols`. Preserve missing tickers and null factor values when ranking the results.

## CLI when MCP is unavailable

For a stock screen, set both `market` and `lang` explicitly. Use `tvapi screener filter-options` to confirm filter IDs, operators, and enum values, and `tvapi screener presets --asset-type stock` when choosing preset groups. This example samples US large caps by market capitalization and collects valuation and earnings growth fields:

```sh
tvapi screener filter-options --asset-type stock --lang en --id market_cap_basic
tvapi screener scan --body '{
  "market":"america","lang":"en","range":[0,10],
  "preset_fields":["overview","valuation"],
  "filters":{"market_cap_basic":{"operation":"greater_or_equal","value":10000000000}},
  "sort":{"sortBy":"market_cap_basic","sortOrder":"desc"}
}'
```

Read ordinary scan rows in `data.data[]` and the full match count in `data.totalCount`. Each row has an exchange-qualified `symbol` and factor fields such as `price_earnings_ttm`. If a needed liquidity filter is absent from the metadata, apply it locally using a defined metric such as average daily traded value from closed candles. Record the page and sort order. Rank the candidates actually retrieved using the user's factor rule, and disclose when a page covers only part of the matching universe.

To compare Apple and Microsoft within the S&P 500 in EUR, combine membership with an `or` group and request the financial currency alongside the trading currency.

```sh
tvapi screener scan --body '{
  "market":"america","lang":"en","filters":{"index":"SYML:SP;SPX"},
  "filter2":{"operator":"or","operands":[
    {"expression":{"left":"name","operation":"equal","right":"AAPL"}},
    {"expression":{"left":"name","operation":"equal","right":"MSFT"}}
  ]},
  "fields":["name","market_cap_basic","fundamental_currency_code","close","currency"],
  "price_conversion":{"to_currency":"eur"}
}'
```

Stock, ETF, crypto, CEX and DEX scans combine `filter2` with existing filters and asset restrictions. Nest `and` or `or` groups under `operation` up to four levels and 50 expressions. Keep `index` in `filters`. Bonds and exact-symbol requests reject `filter2`.

Stock, ETF and exact-symbol requests support `price_conversion.to_currency` for USD, EUR, JPY, GBP, AUD, CAD, CHF and CNY. Check `fundamental_currency_code` before ranking market caps or fund assets. `close` and trading `currency` stay unchanged.

For a known shortlist, call `tvapi screener scan` with up to 50 `symbols` and the needed `fields` instead of the universe filters. Discover unfamiliar columns with `tvapi screener presets --asset-type all --format columns`:

```sh
tvapi screener scan --body '{"symbols":["NASDAQ:AAPL","NASDAQ:MSFT"],"fields":["close","price_earnings_ttm","earnings_per_share_diluted_yoy_growth_ttm"]}'
```

Read `data.data[].values` for the requested fields and check `data.partial` and `data.missing[]` before publishing a rank. A null factor or a missing symbol is unavailable evidence. Check stdout and the exit code, since an exact-symbol scan can be partial even with exit code 0.

Spot-check the leading candidates with the batch quote and standard OHLCV commands in [Portfolio and risk](portfolio-risk.md). Use comparable sessions and adjustment across candidates, and record failed or stale rows as verification gaps. When a technical indicator is material, `tvapi ta indicators NASDAQ:AAPL --interval 1D` returns indicator values under `data`. For an ETF screen, use `tvapi screener etf scan` with ETF filters. Use `tvapi etf AMEX:SPY --limit 20` to verify the leading funds' actual AUM and reported holdings.
