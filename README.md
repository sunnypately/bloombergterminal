# Terminal

A Bloomberg-style market intelligence terminal. Classic amber-on-black aesthetic, function-code command bar (`DES`, `GIP`, `FA`, `TOP`, `WATCH`…), live quotes, fundamentals, news wire, watchlist, TradingView charts, and a scrolling ticker tape — all in a single HTML file.

![Terminal](https://img.shields.io/badge/status-live-ffa500?style=flat-square&labelColor=000000) ![HTML](https://img.shields.io/badge/html-5-ffa500?style=flat-square&labelColor=000000) ![No build](https://img.shields.io/badge/build-none-ffa500?style=flat-square&labelColor=000000)

---

## Features

- **Command bar** — type `TICKER FUNCTION` (e.g. `NVDA DES`, `TSLA GIP`) or a standalone function (`TOP`, `WATCH`, `TECH`, `CRYPTO`, `ETF`, `AI`, `HELP`)
- **Live quotes** — price, change, open/high/low/prev-close with flash-on-change animation
- **Fundamentals panel** — profile, valuation (P/E, P/B, P/S, EV/EBITDA), profitability (ROE, ROA, margins, growth), peer comparison
- **News wire** — company-specific or global market news, last 14 days, click through to source
- **Watchlist monitor** — sortable grid of quotes, auto-refresh every 45s, preset sector lists
- **TradingView chart** — embedded line chart with 1D / 1M / 3M / 1Y / 5Y / ALL ranges
- **Ticker tape** — scrolling indices, majors, crypto, leveraged ETFs
- **Rate-limit handling** — request queue capped at 50/min (free-tier safe), response cache, automatic 429 retry with exponential backoff
- **Usage meter** — live `X/60` readout in header shows API budget in real time

## Data sources

| Source | Used for |
| --- | --- |
| [Finnhub](https://finnhub.io) | Quotes, company profiles, financial metrics, peers, news |
| [TradingView](https://www.tradingview.com) | Embedded price charts |

## Quick start

### Option A — open locally

```bash
git clone https://github.com/sunnypately/terminal.git
cd terminal
open index.html
```

First load will prompt for a Finnhub API key. Grab a free one at [finnhub.io](https://finnhub.io) (60 requests/minute). The key is saved to `localStorage` and persists across sessions.

### Option B — skip the prompt (local dev)

Create `config.js` in the repo root:

```js
window.FINNHUB_KEY = 'your_finnhub_key_here';
```

This file is already listed in `.gitignore` so it never leaves your machine.

### Option C — deploy to GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages → Source**: select `main` branch, `/ (root)`.
3. Visit `https://sunnypately.github.io/terminal/`.
4. Enter your Finnhub key in the prompt on first visit (stored per-browser).

### Option D — deploy to Cloudflare Pages

1. Go to [pages.cloudflare.com](https://pages.cloudflare.com) → Create project → Connect to Git.
2. Pick this repo. Build command: *(none)*. Build output directory: `/`.
3. Deploy. Done.

## Command reference

### Ticker functions (syntax: `SYM FN`)

| Function | Description |
| --- | --- |
| `DES` | Full description, fundamentals, news |
| `GIP` / `GP` | Quote + chart + metrics |
| `FA` | Financial analysis (P/E, margins, ROE) |
| `CN` | Company news wire |
| `PEER` | Peer comparison table |
| `Q` | Quick quote |

### Global functions

| Function | Description |
| --- | --- |
| `TOP` / `N` / `NEWS` | Global market headlines |
| `WATCH` / `W` | Default watchlist |
| `TECH` | Tech sector (AAPL, MSFT, NVDA, …) |
| `FIN` | Financial sector (JPM, GS, MS, …) |
| `ENER` | Energy sector (XOM, CVX, …) |
| `AI` | AI infrastructure (NVDA, AVGO, PLTR, MU, NBIS, IREN, CRWV, …) |
| `ETF` | Leveraged ETFs (TQQQ, SOXL, TECL, FNGU, NAIL, …) |
| `CRYPTO` | Crypto equities + coins |
| `HOME` | Default view |
| `HELP` / `H` | Command reference |
| `KEY` | Reset saved API key |
| `CLEAR` | Clear input |

### Hotkeys

| Key | Action |
| --- | --- |
| `Enter` | Execute command |
| `F1` | Toggle function directory menu |
| `Esc` | Clear input / close menu |
| `/` | Focus command bar from anywhere |

## Rate limiting

Finnhub's free tier allows **60 requests/minute**. The terminal's built-in request queue caps concurrent traffic at **50/min** (10-request safety margin) with:

- Sliding-window throttle (waits when the minute fills up)
- Response cache with per-endpoint TTLs (quotes: 15s, profile: 1 day, metrics: 1 hour, news: 5 min)
- 429 auto-retry with exponential backoff (2s → 4s → 8s, max 3 attempts)
- Staggered boot sequence (main quote first, then watchlist, then ticker)

The live usage meter in the header shows `USED/60`:
- Green `LIVE · X/60` — healthy
- Orange `RATE X/60` — approaching limit
- Yellow pulsing `QUEUE N · X/60` — requests queued, draining

## Project structure

```
terminal/
├── index.html          # Everything — app, styles, logic, no build
├── config.js           # Optional, gitignored, sets window.FINNHUB_KEY
├── .gitignore
├── LICENSE
└── README.md
```

One HTML file. No npm, no bundler, no framework. Open it, it works.

## Disclaimer

Not affiliated with Bloomberg L.P. For informational and educational use only. Not investment advice. Data accuracy depends on upstream providers (Finnhub, TradingView).

## License

MIT — see [LICENSE](LICENSE).
