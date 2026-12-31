# Overview

## Purpose
A two-minute setup that turns a student's own income, expenses, debt and goals into a plan, with no bank logins (`README.md`). It is an educational planning tool, not a financial advisor; it doesn't connect to bank accounts or move money (`README.md`, Disclaimer).

## Stack
- Frontend: React 19, TypeScript ~6.0, Vite 8, Tailwind CSS 4, React Router 7, `@supabase/supabase-js` (`package.json`).
- Data and auth: Supabase Postgres + Auth (`src/lib/supabase.ts`, `supabase/schema.sql`).
- Backend: FastAPI + uvicorn, yfinance, requests, python-dotenv (`backend/requirements.txt`).
- Coach model: `nvidia/llama-3.3-nemotron-super-49b-v1.5` via NVIDIA NIM (`src/lib/coach/nemotronCoach.ts`).
- Market data: Finnhub (quotes, search) and Twelve Data (history, crypto), called from the browser (`src/lib/stocks.ts`).

## What's live
- Frontend, per README: https://ShreyasK06.github.io/delphi/ (GitHub Pages, built by `.github/workflows/deploy-pages.yml`).
- Backend: deployed separately on Vercel (Render or Railway as fallbacks), per `backend/README.md`. No URL is in the repo.

## Features (routes in `src/App.tsx`)
Landing (`/`), Onboarding (`/onboarding`), Dashboard, Budget, Debt Planner (`/debt`), Goals, Invest, Portfolio, Extra Cash (`/extra-cash`, `/windfall` redirects there), Discounts, Credit Cards, Learn, Coach. Feature summaries are in the README's Features table.

## Status
- No automated tests in the repo. Checks are `npx tsc -b`, `npm run build` and `npm run lint` (`CLAUDE.md`, `package.json`).
- The repo was cloned shallow for this wiki, so commit history wasn't read.

## Stale docs to know about
- `CLAUDE.md` says auth and data are localStorage-only with no backend, and that the mock coach is the only one. The code now uses Supabase (`src/hooks/useAuth.tsx`, `src/hooks/useProfile.tsx`) and the Nemotron coach (`src/pages/Coach.tsx`, `src/components/CoachWidget.tsx`).
- `README copy.md` is an older README for the localStorage-only version and says the score has 6 categories; `src/lib/score.ts` has 7.
- `README.md` and `backend/README.md` say the backend serves market data for the Portfolio page; the current frontend calls Finnhub and Twelve Data directly and only uses the backend for `/api/coach`. See [components/market-data.md](components/market-data.md).
- `Financial Coach/delphi-preview.html` is a single-file built bundle of an earlier version (inferred from its contents), not source.
