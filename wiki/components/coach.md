# Coach chat

**Files:** `src/lib/coach/adapter.ts`, `src/lib/coach/nemotronCoach.ts`, `src/lib/coach/mockCoach.ts`, `src/hooks/useCoachChat.tsx`, `src/pages/Coach.tsx`, `src/components/CoachWidget.tsx`, `src/components/ChatPanel.tsx`; backend route in `backend/main.py`.

## Shape
- `CoachAdapter.send(profile, history, message): Promise<string>` is the seam. Both the Coach page and the floating widget pass `nemotronCoach`.
- `NemotronCoach` builds a system prompt (role, formatting rules for the chat UI, boundaries, and a serialized profile with score and weakest area), keeps the last 16 messages, and posts `{model, messages, temperature 0.5, top_p 0.9, max_tokens 700}` to `${VITE_API_URL}/api/coach`. It strips `<think>` blocks from the reply.
- Any network error, non-OK status, unreadable JSON or empty reply falls back to `mockCoach.send`.
- `mockCoach` is rule-based: a distress regex first (leads with campus resources), then keyword routes for windfall, investing, score, debt, emergency fund, goals, food, budget, taxes and FAFSA, built from the finance engine functions.

## Saved conversations (`useCoachChat`, Coach page only)
- Tables `chat_conversations` and `chat_messages` (see [supabase-data.md](supabase-data.md)).
- A new conversation row is created on the first message, titled from it (60 chars max).
- Message inserts retry twice and then fail silently; the message stays in local state.
- Lazy migration: messages with a null `conversation_id` are folded into an "Earlier conversation" thread on load.
- The widget (`CoachWidget.tsx`) auto-opens once per browser session (`sessionStorage` key `delphi_coach_greeted`) with a local greeting.

## Gotchas
- The backend proxy exists because NVIDIA's API returns no CORS headers on the response, so browsers can't call it directly, and it keeps the key out of the bundle (comments in `nemotronCoach.ts` and `backend/main.py`).
- Without a reachable backend the chat still answers, from the mock, with only a console error.
- `adapter.ts` and `README copy.md` still describe a future Claude API proxy; the code uses NVIDIA NIM.
