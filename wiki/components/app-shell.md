# App shell: routing, providers, layout

**Files:** `src/main.tsx`, `src/App.tsx`, `src/hooks/useAuth.tsx`, `src/hooks/useProfile.tsx`, `src/hooks/useTheme.tsx`, `src/components/Layout.tsx`, `src/pages/*.tsx`, `src/index.css`.

## Routing
- `BrowserRouter` with `basename` from Vite's `BASE_URL`, so routes work under `/delphi/` on Pages.
- The deploy workflow copies `dist/index.html` to `dist/404.html` so deep links and refreshes don't 404 (`.github/workflows/deploy-pages.yml`).
- Unknown paths inside the app redirect to `/dashboard`; `/windfall` redirects to `/extra-cash`.

## Auth (`useAuth`)
- Supabase `getSession` on mount plus `onAuthStateChange`.
- `signup` validates name, an email regex and a 6+ character password before calling Supabase; returns the string `CONFIRM_EMAIL` when Supabase has email confirmation on and returns no session.
- The user's display name comes from `user_metadata.name`.

## Profile (`useProfile`)
- Exposes `state` (`StoredState`: profile, scoreHistory, lastUpdated, owner_id), `loading`, `update(profile)`, `reset()`.
- On a user switch or sign-out it clears the local cache so one user never sees another's cached data.
- `reset` clears the cache and upserts an empty `profile_data`.

## Theme (`useTheme`)
- `system | light | dark`, stored in localStorage under `delphi_theme_v1`; sets `document.documentElement.style.colorScheme`, and the `light-dark()` tokens in `src/index.css` do the rest.

## Layout and pages
- `Layout.tsx` holds the sidebar nav (Dashboard, Budget, Debt Planner, Goals, Invest, Portfolio, Extra Cash, Discounts, Credit Cards, Learn, Coach), the theme toggle, the sync-error listener and the floating `CoachWidget`.
- Largest pages: `Goals.tsx`, `Portfolio.tsx`, `Onboarding.tsx`, `Invest.tsx`, `Budget.tsx`. Shared UI lives in `src/components` (`ScoreCard`, `BudgetTable`, `Tabs`, `Collapsible`, `KnowledgeQuiz`, `ShareScore`, `VideoModuleCard`, `icons.tsx`).
- `ShareScore.tsx` draws a 1080x1080 branded PNG on a canvas with explicit hex colors, a documented exception to the token rule.

## Gotchas
- Follow `STYLEGUIDE.md` for any UI change: semantic tokens only, Space Grotesk headings and Inter body, minimal emoji, no em dashes in user-facing copy, icons only via `icons.tsx`.
- `tsconfig.app.json` sets `noUnusedLocals` and `noUnusedParameters`, so unused code fails `tsc -b` and the deploy build.
