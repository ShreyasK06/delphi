# Wiki index: delphi

delphi is a budgeting and financial-literacy web app for college students. A React 19 + TypeScript single-page app (Vite, Tailwind v4) turns a student's own numbers into a 0-100 Financial Health Score and a set of planning tools (budget, debt payoff, goals, extra cash, credit cards, investing, discounts, lessons), with an AI coach chat. Supabase holds auth and profile data; a small FastAPI backend proxies the coach to NVIDIA NIM (Nemotron). The frontend deploys to GitHub Pages on every push to `main`.

Read this page first, then only the pages you need. UI work must also follow `STYLEGUIDE.md` (see the repo's `CLAUDE.md`).

## Project
- [overview.md](overview.md): purpose, stack, live demo, status, stale docs to know about.
- [architecture.md](architecture.md): frontend, Supabase, backend and third-party APIs, with the data flow.
- [decisions.md](decisions.md): design choices and why.
- [glossary.md](glossary.md): avalanche, snowball, 50/30/20, Extra Cash, CoachAdapter and other terms.

## Components
- [components/app-shell.md](components/app-shell.md): routing, auth and profile providers, theme, layout and pages.
- [components/finance-engine.md](components/finance-engine.md): the pure logic in `src/lib` (score, budget, debt, goals, emergency fund, windfall, cards).
- [components/coach.md](components/coach.md): coach chat: `CoachAdapter`, Nemotron and the rule-based fallback, saved conversations.
- [components/supabase-data.md](components/supabase-data.md): tables, row-level security, localStorage cache.
- [components/market-data.md](components/market-data.md): Portfolio and Invest market data from Finnhub and Twelve Data.
- [components/backend-api.md](components/backend-api.md): the FastAPI service in `backend/` and its Vercel entrypoint.

## Working on it
- [how-to-run.md](how-to-run.md): install, dev server, checks, backend, deploy, env var names.
- [log.md](log.md): append-only history of wiki updates.
