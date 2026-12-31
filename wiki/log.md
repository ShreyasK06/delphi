# Wiki log

## [2026-12-31] ingest | Initial wiki built from the codebase
- Read docs: `README.md`, `README copy.md`, `CLAUDE.md`, `STYLEGUIDE.md` (headings and copy rules), `backend/README.md`, the Supabase design spec (overview and architecture).
- Read configs: `package.json`, `vite.config.ts`, `tsconfig.app.json`, `tsconfig.json`, `.env.example`, `backend/.env.example`, `backend/requirements.txt`, `backend/vercel.json`, `.github/workflows/deploy-pages.yml`, `.claude/launch.json`, `.gitignore`.
- Read code: `backend/main.py`, `backend/api/index.py`, `src/main.tsx`, `src/App.tsx`, `src/types.ts`, `src/lib/{supabase,storage,score,budget,debt,goals,emergency,windfall}.ts`, `src/lib/coach/*`, `src/hooks/*`, `supabase/schema.sql`; skimmed `src/lib/stocks.ts`, `creditCards.ts`, `budgetTemplates.ts`, `videos.ts`, `Layout.tsx`, `CoachWidget.tsx`, `Onboarding.tsx`.
- Not read in full: the large page components (`Goals`, `Portfolio`, `Invest`, `Budget`, `DebtPlanner`, `CreditCards`, `Discounts`, `Learn`), the implementation plan in `docs/superpowers/plans/`, and the built `Financial Coach/delphi-preview.html`.
- No tests found. A push to `main` runs the GitHub Pages deploy workflow.
