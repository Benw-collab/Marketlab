# MarketLab V2

## Run locally
- Extract the ZIP.
- For a quick desktop preview, open `index.html` in a modern browser. Most simulator features work.
- For PWA installation and offline caching, serve the folder from **HTTPS** or `localhost` (service workers and install prompts do not work from a `file://` URL).

## Install on devices
- Android: host the folder on an HTTPS site, open it in Chrome, then use **Install app** or Chrome menu → **Add to Home screen**.
- Windows: open the HTTPS site in Edge or Chrome, then use the install icon in the address bar or menu → **Install MarketLab**.
- ChromeOS: open the HTTPS site in Chrome, then use the install icon/menu → **Install page as app**.

## Data limitations
- Default prices are generated demo data, not live market data.
- Crypto: the Settings tab can connect a public Coinbase Exchange ticker WebSocket for supported `*-USD` products. The paper account remains simulated.
- Stocks, ETFs and forex: a production feed needs a provider and a backend proxy. Do not embed private provider API keys in a public frontend. Provider terms, entitlements and delays vary.
- The saved quote endpoint field is a configuration placeholder; this build does not yet call it.
- Stop/limit ticket features are educational; stop-loss/take-profit thresholds on holdings are monitored when live crypto ticks arrive, but not all order types are fully exchange-realistic.

## Included
Portfolio persistence in this browser, account export, watchlist, synthetic candlesticks, SMA/EMA overlays, rule-based technical coach (RSI/MACD-style), learning academy, quiz, position sizing calculator, replay, and a simple demo moving-average backtest.

## Production next steps
1. Deploy behind HTTPS.
2. Add a server-side quote adapter for a chosen stocks/ETF/forex provider.
3. Implement server-side quote normalization, timestamps, rate-limit handling and stale-feed warnings.
4. Add robust execution simulation (bid/ask, spread, partial fills, slippage, order queue assumptions).
5. Add account sync/authentication only if cross-device persistence is needed.
