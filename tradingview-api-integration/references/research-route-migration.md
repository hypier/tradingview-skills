# Migrating November 2026 research requests

The November 15 consolidation moved 13 REST operations into existing endpoints. Find the method and path from an older example in the first column, then update both the request and the response parser. The dedicated [hosted MCP research tools](mcp-tools.md) keep their own arguments and result formats.

| Former REST operation | Current REST operation | Changes for the caller |
| --- | --- | --- |
| `GET /api/calendar/economic/events` | `GET /api/calendar/economic` | Send `countries`, `currencies`, `category` and `min_importance` as needed. Read events from `data.result` when present. |
| `GET /api/calendar/dividends` | `GET /api/calendar/revenue` | Pass `market` and optional `limit`. The limit counts symbol rows in `data.data`. |
| `POST /api/calendar/earnings/symbols` | `GET /api/calendar/earnings` | Move up to 50 symbols from the body to the comma-separated `symbols` query parameter. Read symbol rows from `data.data`. |
| `POST /api/calendar/dividends/symbols` | `GET /api/calendar/revenue` | Use the same `symbols` query parameter. Each row can contain recent and upcoming dividend fields. |
| `GET /api/news/page` | `GET /api/news?paginate=true` | Pass `limit` and `offset`. Read `data.items` and `data.has_more` within the latest 200-headline window. |
| `GET /api/screener/columns` | `GET /api/screener/presets?format=columns&asset_type=all` | Use `asset_type` for coverage. Add `group` or `search` when you need detailed column entries and variants. |
| `GET /api/screener/symbol/{symbol}` | `POST /api/screener/scan` | Send `{"symbols":["NASDAQ:AAPL"],"fields":["close","volume"]}`. A single match is still a row in `data.data`, with fields under `values`. |
| `POST /api/screener/symbol/batch` | `POST /api/screener/scan` | Pass 1–50 `symbols`. Rename `columns` to `fields`. Check `data.missing` for unmatched symbols. |
| `GET /api/market-data/{symbol}/financials` | `GET /api/market-data/{symbol}?view=financials` | Select comma-separated `metric` values and a `period`. Read `data.metrics` alongside the source-column mapping in `data.fields`. |
| `GET /api/market-data/{symbol}/financial-history` | `GET /api/market-data/{symbol}/history-quarterly?format=rows` or `GET /api/market-data/{symbol}/history-annual?format=rows` | Choose the path for the desired period. Read `data.history_quarterly.data` or `data.history_annual.data`. Optional `date_from` and `date_to` filter fiscal period ends. |
| `GET /api/market-data/{symbol}/forecasts` | `GET /api/market-data/{symbol}/forecast?format=normalized` | Read consensus, price targets and estimates from `data.forecast`. |
| `GET /api/world-economy/symbols` | `GET /api/metadata/world-economy/indicators?view=symbols` | Use a credential for the symbols view. Supply `country` to discover verified `ECONOMICS:` tickers. |
| `GET /api/world-economy/data/{symbol}` | `GET /api/price/ohlcv/{symbol}?format=observations` | Convert date bounds to inclusive Unix-second `from` and `to`. Read date/value rows from `data.data` and the native unit from `data.unit`. |

All four calendar migrations above require `from` and `to` in Unix seconds within a 40-day window. For example, the following request selects one company's earnings rows for November 1–14 UTC.

```bash
python3 scripts/tv_api.py GET '/api/calendar/earnings?symbols=NASDAQ:AAPL&from=1793491200&to=1794700799'
```
