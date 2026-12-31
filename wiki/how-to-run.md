# How to run

Commands as the repo defines them (`README.md`, `package.json`, `CLAUDE.md`, `backend/README.md`).

## Frontend
```bash
npm install
cp .env.example .env.local      # then fill in your own values
npm run dev                     # http://localhost:5173
npm run build                   # tsc -b && vite build -> dist/
npm run preview
npm run lint                    # eslint .
```
`CLAUDE.md` says Node is installed user-locally at `~/.local/node` on the author's machine; prefix with `export PATH="$HOME/.local/node/bin:$PATH"` there. Checks: `npx tsc -b` and `npm run build`. `.claude/launch.json` defines a `delphi-dev` config running `npm run dev` on port 5173.

## Database
Run `supabase/schema.sql` in the Supabase SQL editor.

## Backend (optional)
```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload --port 8000     # docs at /docs
```
Render or Railway start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`.

## Tests
None in the repo.

## Env vars (names only)
- Frontend (`.env.example`, also GitHub Actions secrets in the deploy workflow): `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_FINNHUB_API_KEY`, `VITE_TWELVEDATA_API_KEY`, `VITE_API_URL`.
- Backend (`backend/.env.example`, `backend/README.md`): `NVIDIA_API_KEY`, `CORS_ORIGINS`, `VERCEL_ORIGIN`.

## Deploy
- Frontend: `.github/workflows/deploy-pages.yml` runs on every push to `main` (and manually): Node 20, `npm ci`, `npm run build` with the `VITE_*` secrets, copies `index.html` to `404.html`, uploads `dist/` and deploys to GitHub Pages. Only `src/`, `index.html`, `public/` and configs feed the build; markdown files elsewhere don't.
- Backend: Vercel with Root Directory `backend` and no build command; then set `VITE_API_URL` to the Vercel URL in the frontend secrets and redeploy (`backend/README.md`).
