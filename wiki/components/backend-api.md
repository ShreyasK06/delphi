# Backend API (`backend/`)

**Files:** `backend/main.py`, `backend/api/index.py`, `backend/vercel.json`, `backend/requirements.txt`, `backend/.env.example`, `backend/README.md`.

## Endpoints (`backend/main.py`)
| Method | Path | What it does |
|---|---|---|
| GET | `/` | Service index listing the endpoints. |
| GET | `/api/health` | `{status: ok}` |
| GET | `/api/quote?symbol=` | yfinance quote: `fast_info` first, `.info` fallback; 404 if no price. |
| POST | `/api/quotes` | Batch; skips symbols that fail. |
| GET | `/api/history?symbol=&from_date=YYYY-MM-DD` | Closes; interval daily up to 2 years, weekly up to 5, monthly beyond. Defaults to the last 365 days. |
| GET | `/api/search?q=` | `yf.Search`, up to 8 results; falls back to treating `q` as a ticker. |
| POST | `/api/recommendations` | Rules-based diversification picks with live prices. |
| POST | `/api/coach` | Forwards `{model, messages, temperature, top_p, max_tokens}` to NVIDIA NIM chat completions with the server-side key; 503 if the key isn't set; 60 s timeout. |

## Details
- Quotes are cached in-process for 60 seconds (`_CACHE_TTL`).
- CORS origins come from `CORS_ORIGINS` (comma-separated, defaults to the Vite dev origins) plus `VERCEL_ORIGIN` if set.
- Vercel: `api/index.py` adds the parent folder to `sys.path` and re-exports `app`; `vercel.json` rewrites every path to `/api/index` with a 30 s max duration.

## Gotchas
- Only `/api/coach` is used by the current frontend; see [market-data.md](market-data.md).
- `backend/README.md` warns that yfinance pulls in pandas and numpy, which can approach Vercel's function size limit; Render or Railway are the fallback.
- `datetime.utcnow()` is used for history spans (deprecated in newer Python, still works).
