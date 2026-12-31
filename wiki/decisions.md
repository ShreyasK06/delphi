# Decisions

- **No bank connections; the student types their own numbers.** Keeps setup to about two minutes and avoids bank logins (`README.md`).
- **Moved from localStorage-only to Supabase.** Design doc dated 2026-06-11 marked Approved: Supabase Auth plus a JSONB profile, with normalized score history and chat rows (`docs/superpowers/specs/2026-06-11-supabase-backend-design.md`). The JSONB blob was chosen "for simplicity" (same doc).
- **Optimistic local cache stamped with the owner.** The UI updates at once and syncs in the background; the `owner_id` check stops one account seeing another's cached data (`src/hooks/useProfile.tsx`, `src/lib/storage.ts`).
- **Coach behind an adapter, with a rule-based fallback.** The `CoachAdapter` seam let the app ship with a mock first and swap in a real model later (`src/lib/coach/adapter.ts`, `README copy.md`). Falling back to the mock keeps the chat usable when the backend is down (`nemotronCoach.ts`).
- **Backend proxy for the coach.** NVIDIA NIM doesn't send CORS headers on responses and the key is billed per token, so it stays server-side (`backend/.env.example`, `backend/main.py`).
- **Market data from the browser.** Free Finnhub and Twelve Data keys called directly so no backend is needed for the Portfolio page (`src/lib/stocks.ts`, `.env.example`). This replaced the yfinance backend endpoints for the frontend (inferred: the backend endpoints still exist but nothing calls them).
- **Two market data providers.** Finnhub for high-frequency quotes, Twelve Data only on demand for history and crypto, because of its lower free rate limit (`src/lib/stocks.ts` header comment).
- **Student-adjusted rules.** Emergency fund target of one month of essentials instead of the usual 3 to 6, with a $500 micro-goal from zero (`src/lib/emergency.ts`); 50/30/20 budget split (`src/lib/budget.ts`).
- **Score weights.** Payment behavior is weighted highest (25) and emergency savings capped at 5 on purpose (`src/lib/score.ts` notes). The reason for the low emergency weight isn't stated (inferred: to avoid penalizing students who can't save much yet).
- **GitHub Pages under `/delphi/`.** `base` is set only for builds so the dev server stays at `/` (`vite.config.ts`); `404.html` copy handles SPA deep links (workflow comment).
- **Strict style guide.** Money-greens tokens with `light-dark()` dark mode, no em dashes in UI copy, minimal emoji and motion (`STYLEGUIDE.md`, `CLAUDE.md`).
