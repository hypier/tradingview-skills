# Market Search

- Source: `openapi.json`
- Live Requests: `disabled`

## Page through the symbol catalog

```bash
python3 scripts/tv_api.py GET '/api/symbols?q=AAPL&exchange=NASDAQ&type=stock&market=america&is_primary=true&limit=10&offset=0'
```

Read the qualified identifier from `data.symbols[].id`. If `data.has_more` is true, advance the offset by the returned `data.limit`.

## Filter and page through market search

```bash
tvapi request GET '/api/search/market/APPLE?filter=stock&country=US&sector=Electronic%20Technology&industry=Telecommunications%20Equipment&start=0&enable_grouping=false'
```

Use a two-letter `country` to restrict results. `sort_by_country` only changes priority. Supply the exact sector and industry names with URL-encoded spaces. An exchange-qualified query such as `NASDAQ:AAPL` supplies its own exchange filter.

Start at `0`. While `data.symbols_remaining` is positive, add `data.count` to `start` and keep the same filters. Stop on an empty page. Leave `enable_grouping=false` to avoid overlapping pages. Invalid offsets, country codes or blank sector and industry names return HTTP 400.

The MCP tool `tradingview_search_market` uses `limit` and `offset`. Use REST for `start`, `country`, `sector` and `industry`. The CLI’s `tvapi request` form works even when the dedicated search command lacks those flags.

## Search Markets

`GET /api/search/market/{query}`

### Request

```bash
curl --request GET \
	--url 'https://api.tradingviewapi.com/api/search/market/AAPL?filter=stock' \
	--header 'Authorization: Bearer YOUR_API_KEY'
```

### Response

Archived response excerpt. Current REST responses can also include `data.symbols_remaining`.

```json
{
  "success": true,
  "data": {
    "markets": [
      {
        "symbol": "AAPL",
        "description": "Apple Inc.",
        "type": "stock",
        "exchange": "NASDAQ",
        "found_by_isin": false,
        "found_by_cusip": false,
        "cusip": "037833100",
        "isin": "US0378331005",
        "cik_code": "0000320193",
        "currency_code": "USD",
        "currency-logoid": "country/US",
        "logoid": "apple",
        "logo": {
          "style": "single",
          "logoid": "apple"
        },
        "provider_id": "ice",
        "source_logoid": "source/NASDAQ",
        "source2": {
          "id": "NASDAQ",
          "name": "Nasdaq Stock Market",
          "description": "Nasdaq Stock Market"
        },
        "source_id": "NASDAQ",
        "country": "US",
        "is_primary_listing": true,
        "typespecs": [
          "common"
        ],
        "id": "NASDAQ:AAPL",
        "fullExchange": "NASDAQ",
        "full_name": "NASDAQ:AAPL"
      },
      {
        "symbol": "AAPL",
        "description": "APPLE INC / US DOLLAR",
        "type": "stock",
        "exchange": "Pyth",
        "found_by_isin": false,
        "found_by_cusip": false,
        "currency_code": "USD",
        "currency-logoid": "country/US",
        "provider_id": "pyth",
        "source_logoid": "provider/pyth",
        "source2": {
          "id": "PYTH",
          "name": "Pyth",
          "description": "Pyth"
        },
        "source_id": "PYTH",
        "typespecs": [
          "crypto",
          "oracle"
        ],
        "prefix": "PYTH",
        "id": "PYTH:AAPL",
        "fullExchange": "Pyth",
        "full_name": "PYTH:AAPL"
      },
      {
        "symbol": "AAPL",
        "description": "Apple Inc. Shs Cert Deposito Arg Repr 0.05 Shs",
        "type": "dr",
        "exchange": "BYMA",
        "found_by_isin": false,
        "found_by_cusip": false,
        "isin": "ARDEUT116183",
        "currency_code": "ARS",
        "currency-logoid": "country/AR",
        "logoid": "apple",
        "logo": {
          "style": "single",
          "logoid": "apple"
        },
        "provider_id": "ice",
        "source_logoid": "source/BCBA",
        "source2": {
          "id": "BCBA",
          "name": "Buenos Aires Stock Exchange",
          "description": "Buenos Aires Stock Exchange"
        },
        "source_id": "BCBA",
        "country": "AR",
        "prefix": "BCBA",
        "id": "BCBA:AAPL",
        "fullExchange": "BYMA",
        "full_name": "BCBA:AAPL"
      }
    ],
    "count": 50
  },
  "msg": "Success"
}
```
