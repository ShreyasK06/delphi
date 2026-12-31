# Market data (Invest and Portfolio)

**Files:** `src/lib/stocks.ts`, `src/pages/Portfolio.tsx`, `src/pages/Invest.tsx`.

## What it does
- Holdings (`Profile.investments`: symbol, asset type, shares, buy price, purchase date) live in the profile.
- `stocks.ts` calls hosted APIs straight from the browser:
  - Finnhub (`VITE_FINNHUB_API_KEY`): stock and ETF quotes and symbol search. The file notes about 60 requests/min on the free tier.
  - Twelve Data (`VITE_TWELVEDATA_API_KEY`): price history for trend charts and crypto quotes (Finnhub free has no crypto). The file notes 8 requests/min, so it's called on demand.
- Public functions: `getQuote`, `getQuotes`, `getHistory`, `searchSymbols`, `getRecommendations`. Crypto symbols are stored yfinance style (`BTC-USD`) and translated to Twelve Data's `BTC/USD` at the boundary.
- `getRecommendations` is rules-based diversification: empty portfolio gets VOO, SCHD, BTC-USD; otherwise add VOO if no broad-market fund, BND if individual stocks and no bonds, VXUS if no international, BTC-USD if no crypto and 2+ holdings, then SCHD and QQQ, max 5. The same rules exist in `backend/main.py`.

## Gotchas
- Missing keys raise clear errors that the Portfolio page shows, naming the env var.
- The backend's `/api/quote`, `/api/quotes`, `/api/history`, `/api/search`, `/api/recommendations` aren't called by the current frontend (no references to `VITE_API_URL` outside `nemotronCoach.ts`). The READMEs still describe them as the Portfolio data source.
- Keys prefixed `VITE_` end up in the public JS bundle; the free-tier market data keys are used that way on purpose (comments in `.env.example`).
