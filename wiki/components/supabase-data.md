# Supabase data

**Files:** `supabase/schema.sql`, `src/lib/supabase.ts`, `src/lib/storage.ts`, `src/hooks/useProfile.tsx`, `src/hooks/useCoachChat.tsx`; design notes in `docs/superpowers/specs/2026-06-11-supabase-backend-design.md` and the plan in `docs/superpowers/plans/2026-06-11-supabase-backend.md`.

## Tables (all with row-level security: `auth.uid()` must match the owner)
| Table | Key columns | Notes |
|---|---|---|
| `profiles` | `id` (= auth user id), `profile_data` jsonb, `updated_at` | Whole `StoredState` as JSON. |
| `score_history` | `user_id`, `score`, `recorded_at` | Append-only snapshots. |
| `chat_conversations` | `user_id`, `title`, `created_at`, `updated_at` | One per saved coach thread. |
| `chat_messages` | `user_id`, `conversation_id`, `role` (`user` or `coach`), `text`, `created_at` | Cascades on conversation delete. |

The end of `schema.sql` has a commented migration for databases that had `chat_messages` before conversations existed.

## Client
- `createClient(VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY)`, falling back to placeholder values so the app loads without config (`src/lib/supabase.ts`); auth calls fail in that case.
- localStorage key `delphi_state_v1` caches the `StoredState` with an `owner_id`; it's used only when it belongs to the signed-in user or, when signed out, for routing.

## Gotchas
- Profile writes are optimistic: local state and cache first, Supabase upsert after. Errors only raise `delphi:sync-error`.
- The `score_history` insert result isn't checked.
- Profile data is one JSON blob, so new fields don't need a migration, but old rows lack them; defaults come from `emptyProfile`.
