# World Economy

- Source: `openapi.json`
- Live Requests: `disabled`

## Discover a country's series and read its observations

Use a Console API key to search the symbol directory. With `country=US`, each entry in `data.data` includes a verified `symbol`.

```bash
python3 scripts/tv_api.py GET '/api/metadata/world-economy/indicators?view=symbols&country=US&search=inflation'
python3 scripts/tv_api.py GET '/api/price/ohlcv/ECONOMICS:USIRYY?format=observations&from=1735689600&to=1767225599'
```

The second request selects the 2025 calendar year in UTC. Read chronological `{date,value}` records from `data.data` and label them using `data.unit` and `data.frequency`. Observation dates can be sparse.

## Get World Economy Indicator Rankings

`GET /api/world-economy/indicators/{indicator}`

### Request

```bash
curl --request GET \
	--url 'https://api.tradingviewapi.com/api/world-economy/indicators/full-year-gdp-growth?region=g20' \
	--header 'Authorization: Bearer YOUR_API_KEY'
```

### Response

OpenAPI example / fallback

```json
{
  "success": true,
  "data": {
    "indicator": "full-year-gdp-growth",
    "region": "g20",
    "total": 20,
    "rows": [
      {
        "symbol": "INFYGDPG",
        "full_symbol": "ECONOMICS:INFYGDPG",
        "name": "India Full Year GDP Growth",
        "country_code": "IN",
        "logoid": "country/IN",
        "latest": 7.6,
        "previous": 7.1,
        "observation": "2026",
        "unit": "Percent",
        "frequency": "Annual"
      },
      {
        "symbol": "IDFYGDPG",
        "full_symbol": "ECONOMICS:IDFYGDPG",
        "name": "Indonesia Full Year GDP Growth",
        "country_code": "ID",
        "logoid": "country/ID",
        "latest": 5.11,
        "previous": 5.03,
        "observation": "2025",
        "unit": "Percent",
        "frequency": "Annual"
      },
      {
        "symbol": "CNFYGDPG",
        "full_symbol": "ECONOMICS:CNFYGDPG",
        "name": "China Full Year GDP Growth",
        "country_code": "CN",
        "logoid": "country/CN",
        "latest": 5,
        "previous": 5,
        "observation": "2025",
        "unit": "Percent",
        "frequency": "Annual"
      }
    ]
  },
  "msg": "Success"
}
```
