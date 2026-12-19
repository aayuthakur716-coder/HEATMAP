# Liquidity Heatmap (Binance)

Bookmap-style live order book heatmap, volume bubbles, volume bars and CVD for Binance spot: BTCUSDT, ETHUSDT, SOLUSDT, XAUTUSDT.
Single static page (`index.html`), no build step, no API keys.

## Timeframes
30s, 1m, 5m, 15m, 1h, 4h, 1d, 1w.

## Where the data comes from
| Layer | Source | History |
|---|---|---|
| Resting-liquidity heatmap | Binance depth stream, recorded in your browser | Only from when you first opened the page (kept up to 7 days in IndexedDB, 20 s per column) |
| Price line, volume bars, CVD, 7d volume profile, POC/HVN levels | Binance 1m klines (REST) | Real, last 7 days, available immediately |
| Bubbles (30s-5m) | Binance aggTrade stream | Live only |

Binance does not publish historical order books, so past resting liquidity cannot be downloaded. The heatmap history builds up while a tab is open. For 24/7 recording you need a small server that stores the depth stream.

## Reading the chart
- **Numbers on the heatmap** are the resting order size (in the base coin, e.g. BTC) at that price row, written on large bands. The right column shows the current book size per price row. One row = the price band shown next to Range (`row 2` means $2), and the number is the total size inside that band.
- **Liquidity filter** slider: move right to fade small ("garbage") liquidity. Only sizes above the value shown next to the slider stay visible, and the colours stretch over what is left.

## Accuracy
- Order book is rebuilt from a 5000-level snapshot plus diff events. Any gap in update IDs triggers an automatic resync.
- Heat columns and trades are aligned to Binance server time (estimated from event timestamps).
- Heat colour is relative to the largest visible size, so colours are not comparable across timeframes.

## Run locally
Open `index.html` in a browser.

## Deploy
GitHub Pages workflow is included (Settings > Pages > Source: GitHub Actions). Also works on Vercel as a static site.

Not financial advice. Displayed liquidity can be cancelled at any time. XAUTUSDT is a newer, thinner market (Seed Tag).
