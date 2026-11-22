# Price Data

- Source: `openapi.json`
- Live Requests: `enabled`

## Standard candles, replay and batch options

From the skill directory, fetch NVDA intraday history including extended hours. The fixed Unix-second cutoff and `strictTo=true` keep the page anchored. To page backward, use the earliest returned `history[].time` as the next `to`.

```bash
python3 scripts/tv_api.py GET '/api/price/ohlcv/NASDAQ:NVDA?timeframe=1&range=500&session=extended&to=1794618000&strictTo=true'
```

For a snapshot of the BTC candle as it stood at a particular second, pass `replay` with a positive range and omit `from` and `to`. Both Price and OHLCV return Japanese candles in replay mode. `data.replay` identifies the snapshot time and `data.current.time` identifies the candle's opening time.

```bash
python3 scripts/tv_api.py GET '/api/price/BINANCE:BTCUSDT?timeframe=1&range=3&replay=1795065570'
```

Batch options belong to each item. The first item requests a EUR-denominated daily history. The second summarizes 20 daily bars with futures rolls back-adjusted. Check each item's `success` in `data.data` before reading its history or summary.

```bash
python3 scripts/tv_api.py POST '/api/price/ohlcv/batch' --body '{"requests":[{"symbol":"NASDAQ:AAPL","timeframe":"D","range":20,"currency":"EUR"},{"symbol":"CME_MINI:ES1!","timeframe":"D","range":20,"backadjustment":true,"summary":true}]}'
```

## Find earnings, dividend and split markers

```bash
python3 scripts/tv_api.py GET '/api/price/NASDAQ:AAPL/events?timeframe=D&range=100'
```

Read `type` and `time` from each entry in `data.events`. Earnings markers can include `actual` and `estimate`. Dividend markers can include `ex_date`.

## Get Price History

`GET /api/price/{symbol}`

### Request

```bash
curl --request GET \
	--url 'https://api.tradingviewapi.com/api/price/BINANCE:BTCUSDT?timeframe=1&range=10' \
	--header 'Authorization: Bearer YOUR_API_KEY'
```

### Response

HTTP `200`

```json
{
  "success": true,
  "data": {
    "symbol": "BINANCE:BTCUSDT",
    "current": {
      "time": 1781237220,
      "open": 63443.36,
      "close": 63439.42,
      "max": 63443.36,
      "min": 63439.41,
      "volume": 5.52
    },
    "history": [
      {
        "time": 1781237220,
        "open": 63443.36,
        "close": 63439.42,
        "max": 63443.36,
        "min": 63439.41,
        "volume": 5.52
      },
      {
        "time": 1781237160,
        "open": 63498.01,
        "close": 63443.36,
        "max": 63498.01,
        "min": 63443.35,
        "volume": 3.73
      },
      {
        "time": 1781237100,
        "open": 63514,
        "close": 63498,
        "max": 63514,
        "min": 63498,
        "volume": 1.58
      },
      "... +7 more items (truncated)"
    ],
    "info": {
      "series_id": "ser_1",
      "source2": {
        "country": "MT",
        "description": "Binance",
        "exchange-type": "exchange",
        "id": "BINANCE",
        "name": "Binance",
        "url": "https://www.binance.com/en"
      },
      "currency_code": "USDT",
      "source_id": "BINANCE",
      "subsession_id": "regular",
      "provider_id": "binance",
      "base_currency_id": "XTVCBTC",
      "base_currency": "BTC",
      "currency_id": "XTVCUSDT",
      "format": "price",
      "formatter": "price",
      "pro_perm": "",
      "volume_type": "base",
      "measure": "price",
      "allowed_adjustment": "none",
      "short_description": "Bitcoin / TetherUS",
      "variable_tick_size": "",
      "name": "BTCUSDT",
      "full_name": "BINANCE:BTCUSDT",
      "pro_name": "BINANCE:BTCUSDT",
      "base_name": [
        "BINANCE:BTCUSDT"
      ],
      "description": "Bitcoin / TetherUS",
      "exchange": "Binance",
      "pricescale": 100,
      "pointvalue": 1,
      "minmov": 1,
      "session": "24x7",
      "session_display": "24x7",
      "subsessions": [
        {
          "description": "Regular Trading Hours",
          "id": "regular",
          "private": false,
          "session": "24x7",
          "session-display": "24x7"
        }
      ],
      "type": "spot",
      "typespecs": [
        "crypto",
        "defi"
      ],
      "has_intraday": true,
      "fractional": false,
      "listed_exchange": "BINANCE",
      "legs": [
        "BINANCE:BTCUSDT"
      ],
      "is_tradable": true,
      "minmove2": 0,
      "timezone": "Etc/UTC",
      "aliases": [],
      "alternatives": [],
      "is_replayable": true,
      "has_adjustment": false,
      "has_extended_hours": false,
      "bar_source": "trade",
      "bar_transform": "none",
      "bar_fillgaps": false,
      "visible_plots_set": "ohlcv",
      "is-tickbars-available": true,
      "exchange_listed_name": "Binance"
    }
  },
  "msg": "Success"
}
```

## Get Batch Price History

`POST /api/price/batch`

### Request

```bash
curl --request POST \
	--url 'https://api.tradingviewapi.com/api/price/batch' \
	--header 'Content-Type: application/json' \
	--header 'Authorization: Bearer YOUR_API_KEY' \
	--data '{"requests":[{"symbol":"BINANCE:BTCUSDT","timeframe":"60","range":20}]}'
```

### Response

HTTP `200`

```json
{
  "success": true,
  "data": {
    "total": 1,
    "successful": 1,
    "failed": 0,
    "data": [
      {
        "success": true,
        "symbol": "BINANCE:BTCUSDT",
        "current": {
          "time": 1781236800,
          "open": 63524.81,
          "close": 63435.36,
          "max": 63524.82,
          "min": 63431.08,
          "volume": 36.92
        },
        "history": [
          {
            "time": 1781236800,
            "open": 63524.81,
            "close": 63435.36,
            "max": 63524.82,
            "min": 63431.08,
            "volume": 36.92
          },
          {
            "time": 1781233200,
            "open": 63624.07,
            "close": 63524.82,
            "max": 63649.99,
            "min": 63357.7,
            "volume": 280.55
          },
          {
            "time": 1781229600,
            "open": 63446.02,
            "close": 63624.07,
            "max": 63779.11,
            "min": 63442.81,
            "volume": 396.72
          },
          "... +17 more items (truncated)"
        ],
        "info": {
          "series_id": "ser_1",
          "source2": {
            "country": "MT",
            "description": "Binance",
            "exchange-type": "exchange",
            "id": "BINANCE",
            "name": "Binance",
            "url": "https://www.binance.com/en"
          },
          "currency_code": "USDT",
          "source_id": "BINANCE",
          "subsession_id": "regular",
          "provider_id": "binance",
          "base_currency_id": "XTVCBTC",
          "base_currency": "BTC",
          "currency_id": "XTVCUSDT",
          "format": "price",
          "formatter": "price",
          "pro_perm": "",
          "volume_type": "base",
          "measure": "price",
          "allowed_adjustment": "none",
          "short_description": "Bitcoin / TetherUS",
          "variable_tick_size": "",
          "name": "BTCUSDT",
          "full_name": "BINANCE:BTCUSDT",
          "pro_name": "BINANCE:BTCUSDT",
          "base_name": [
            "BINANCE:BTCUSDT"
          ],
          "description": "Bitcoin / TetherUS",
          "exchange": "Binance",
          "pricescale": 100,
          "pointvalue": 1,
          "minmov": 1,
          "session": "24x7",
          "session_display": "24x7",
          "subsessions": [
            {
              "description": "Regular Trading Hours",
              "id": "regular",
              "private": false,
              "session": "24x7",
              "session-display": "24x7"
            }
          ],
          "type": "spot",
          "typespecs": [
            "crypto",
            "defi"
          ],
          "has_intraday": true,
          "fractional": false,
          "listed_exchange": "BINANCE",
          "legs": [
            "BINANCE:BTCUSDT"
          ],
          "is_tradable": true,
          "minmove2": 0,
          "timezone": "Etc/UTC",
          "aliases": [],
          "alternatives": [],
          "is_replayable": true,
          "has_adjustment": false,
          "has_extended_hours": false,
          "bar_source": "trade",
          "bar_transform": "none",
          "bar_fillgaps": false,
          "visible_plots_set": "ohlcv",
          "is-tickbars-available": true,
          "exchange_listed_name": "Binance"
        }
      }
    ]
  },
  "msg": "Success"
}
```
