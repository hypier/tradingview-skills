# ETF Holdings

- Source: `openapi.json`
- Live Requests: `disabled`

Use `GET /api/etf/{symbol}` or MCP `tradingview_get_etf` for one fund’s AUM, NAV, expense ratio and top holdings. The REST `limit` defaults to 20 and caps at 100. Compare `data.holdings.length` with `data.holdings_count` before describing the portfolio.

## Find ETFs holding a stock

```bash
tvapi request GET '/api/market-data/NASDAQ:AAPL/related/etfs?sort_by=HoldingWeight&start=0&count=10'
```

Pass the held security as the path symbol. `HoldingWeight` orders funds by portfolio share, while `MarketValue` (default) orders them by position value. Both are descending. Take an ETF symbol from `data.items` and use it in the profile request below. See [related assets](12-market-data.md#overview-and-related-assets) for paging and MCP support.

## Get ETF Profile

`GET /api/etf/{symbol}`

### Request

```bash
curl --request GET \
	--url 'https://api.tradingviewapi.com/api/etf/AMEX:SPY?limit=20' \
	--header 'Authorization: Bearer YOUR_API_KEY'
```

### Response

```json
{
  "success": true,
  "data": {
    "symbol": "AMEX:SPY",
    "is_etf": true,
    "aum": 804000000000,
    "nav": 757.82,
    "nav_discount_premium": 0.01,
    "expense_ratio": 0.0945,
    "holdings_count": 505,
    "holdings": [
      {
        "name": "NVIDIA Corp",
        "symbol": "NVDA",
        "weight": 8.08,
        "shares": 1200,
        "change_1m": 0.12
      }
    ],
    "region_exposure": [{ "name": "United States", "weight": 99.4 }],
    "asset_type_exposure": [{ "name": "Equity", "weight": 100 }],
    "issuer": "State Street",
    "brand": "SPDR",
    "launch_date": 19930122,
    "index_tracked": "S&P 500",
    "focus": "Large Cap"
  },
  "msg": "Success"
}
```

Non-ETF symbols return HTTP 200 with `"is_etf": false` and an empty holdings list. `limit` defaults to 20 and caps at 100; `holdings_count` uses the provider’s total if supplied or the available holdings count before truncation. QQQ is `NASDAQ:QQQ`, not `AMEX:QQQ`.
