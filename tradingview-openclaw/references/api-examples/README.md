# TradingView API Examples

This directory contains real API request/response examples from the TradingView Data API. These examples serve as reference data for quantitative analysis.

## Files Overview

| File | Description | Size |
|------|-------------|------|
| 01-price-data.txt | OHLCV candlestick data examples | 26K |
| 02-quote-data.txt | Real-time quote data examples | 8K |
| 03-market-search.txt | Market search results examples | 2.8K |
| 04-technical-analysis.txt | Technical analysis indicators examples | 4.2K |
| 05-leaderboards.txt | Market leaderboard examples (stocks, crypto, etc.) | 5.9K |
| 06-news.txt | Financial news examples | 9.6K |
| 07-metadata.txt | API metadata examples (markets, tabs, columnsets) | 3.6K |
| 08-calendar.txt | Calendar events examples (earnings, economic, IPO) | 8K |
| 09-logo.txt | Logo image URL examples | 239B |

## Usage

These captures show the request and response at the time of collection. The Price capture uses the chart-style endpoint, whose ordinary default is Heikin-Ashi. Use Japanese OHLCV for returns and risk calculations. See the [REST reference](../api-documentation.md) for current parameters.

These examples demonstrate:
- Request format (curl commands with headers and parameters)
- Response structure (JSON format)
- Available data fields
- Parameter options

## Data Format

Each file contains:
```
curl --request GET \
  --url 'https://api.tradingviewapi.com/api/...' \
  --header 'Authorization: Bearer YOUR_API_KEY'

{
  "success": true,
  "data": { ... }
}
```

## Note

These are example responses for reference. For real-time data access:
- Console (recommended): https://console.tvapis.com/start
- RapidAPI (alternate): https://rapidapi.com/hypier/api/tradingview-data1
