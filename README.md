# Stock Watchlist

A lightweight personal stock watchlist UI designed for GitHub Pages, with a Google Finance-backed data architecture.

## Current version
- Add/remove tickers
- Persistent browser watchlist
- Responsive dashboard
- Refresh timestamp
- Google Finance integration guidance

## Google Finance data
Google Sheets provides the `GOOGLEFINANCE()` function for securities data. A static GitHub Pages site cannot execute that spreadsheet function directly, so production live-ish quotes should flow through a Google Sheet plus a small backend/API that returns the permitted fields to the frontend.

Google documents that current-price quotes can be delayed by up to 20 minutes. See: https://support.google.com/docs/answer/3093281

## GitHub Pages
Enable Pages for the `main` branch and `/ (root)` in repository Settings → Pages.

Live URL after Pages is enabled:
https://agenticrx.github.io/stock-watchlist/
