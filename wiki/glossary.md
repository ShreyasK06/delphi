# Glossary

- **Financial Health Score**: 0-100 score from `calculateScore` in `src/lib/score.ts`, 7 weighted categories.
- **Priority action**: the one suggested move for the lowest-scoring category.
- **50/30/20**: needs 50%, wants 30%, savings and debt payments 20% of income (`src/lib/budget.ts`).
- **Avalanche / snowball**: pay the highest-rate debt first vs the smallest balance first (`src/lib/debt.ts`).
- **Stalled**: a debt simulation that hits 600 months because payments can't beat interest.
- **Micro-goal**: the $500 first emergency fund target when savings are zero (`src/lib/emergency.ts`).
- **Extra Cash / windfall**: a one-off sum (refund, gift, side gig) and its allocation plan (`src/lib/windfall.ts`, `/extra-cash`). UI copy says "Extra Cash" (`STYLEGUIDE.md`).
- **CoachAdapter**: the interface every coach backend implements (`src/lib/coach/adapter.ts`).
- **NIM / Nemotron**: NVIDIA's hosted inference API and the Llama-based model the coach uses.
- **StoredState**: `{profile, scoreHistory, lastUpdated, owner_id}`, the shape cached in localStorage and stored in `profiles.profile_data`.
- **Stage (cards)**: one of 4 credit card tiers in `src/lib/creditCards.ts`.
