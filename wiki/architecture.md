# Architecture

```mermaid
flowchart LR
  U[Browser: React SPA<br/>GitHub Pages /delphi/] -->|auth, profiles, score_history,<br/>chat_conversations, chat_messages| S[(Supabase<br/>Postgres + Auth, RLS)]
  U -->|POST /api/coach| B[FastAPI backend<br/>Vercel]
  B -->|Bearer NVIDIA_API_KEY| N[NVIDIA NIM<br/>Nemotron]
  U -->|quotes, search| F[Finnhub]
  U -->|history, crypto| T[Twelve Data]
  U <-->|cache delphi_state_v1| L[(localStorage)]
```

## Layers
- **Entry**: `src/main.tsx` mounts `<App/>` inside `BrowserRouter` with `basename={import.meta.env.BASE_URL}`; `vite.config.ts` sets `base` to `/delphi/` for builds only.
- **Providers** (`src/App.tsx`): `ThemeProvider` > `AuthProvider` > `ProfileProvider` > routes. `RequireAuth` sends signed-out users to `/`; `RequireProfile` sends users without a profile to `/onboarding`. All app pages render inside `Layout`. See [components/app-shell.md](components/app-shell.md).
- **Domain logic**: pure functions in `src/lib/*.ts` that take a `Profile` (`src/types.ts`) and return plans and scores. See [components/finance-engine.md](components/finance-engine.md).
- **Persistence**: Supabase is the source of truth for the profile; localStorage is an owner-stamped cache. See [components/supabase-data.md](components/supabase-data.md).
- **Coach**: pages call a `CoachAdapter`; the Nemotron adapter posts to the backend and falls back to the rule-based mock on any failure. See [components/coach.md](components/coach.md).
- **Market data**: browser-side clients in `src/lib/stocks.ts`. See [components/market-data.md](components/market-data.md).
- **Backend**: `backend/main.py`, wrapped for Vercel by `backend/api/index.py`. See [components/backend-api.md](components/backend-api.md).

## Main data flow
1. Sign up or log in with Supabase email + password (`useAuth`).
2. `useProfile` loads `profiles.profile_data` for the user; no row means a new account, so routing sends them to onboarding.
3. Onboarding (`src/pages/Onboarding.tsx`, steps Welcome, Income, Expenses, Debt, Savings, Payments, Credit, Goals, Quiz, Score) builds a `Profile` and calls `update(profile)`.
4. `update` recomputes the score with `calculateScore`, appends to score history if it changed, writes localStorage, then upserts `profiles` and inserts a `score_history` row in the background.
5. Pages read `state.profile` and run the `src/lib` functions on it; edits go back through `update`.
6. Sync failures fire a `delphi:sync-error` window event that `Layout` listens for.
