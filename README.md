# Binance Liquidity Heatmap

Bookmap-style live order book heatmap, volume bubbles and DOM ladder for Binance spot pairs (BTCUSDT, ETHUSDT, SOLUSDT).
Single static page: no build step, no API keys. Data comes from Binance public WebSocket and REST endpoints.

## Run locally
Open `index.html` in a browser.

## Deploy (GitHub Pages)
Push to `main`. In the repo go to Settings > Pages > Source and pick **GitHub Actions**.
The site goes live at `https://<your-username>.github.io/<repo-name>/`.

## Notes
- Needs a network where Binance is reachable.
- Order book sync is simplified (no strict update-ID gap check). Refresh the page if the book drifts.
- Not financial advice. Displayed liquidity can be cancelled at any time.
