# Finance engine (`src/lib`)

Pure TypeScript functions over the `Profile` type in `src/types.ts`. No I/O except `budgetTemplates.ts` (localStorage).

| File | What it computes |
|---|---|
| `score.ts` | `calculateScore(p)`: 7 categories summing to 100: Payment Behavior 25, Spending Control 20, Debt Management 15, Goal Tracking 15, Financial Awareness 10, Credit Building 10, Emergency Savings 5. Returns total, categories with notes, the lowest category by points/max, and one priority action for it. Also the 5-question `knowledgeQuiz`, `scoreLabel` (Excellent 90+, Good 75+, Fair 55+, Needs Work 35+, Poor) and `scoreDescription`. |
| `budget.ts` | `buildBudget(p)`: 50/30/20 needs, wants and savings+debt rows plus per-category targets as shares of income (rent 30%, food 13%, transportation 7%, utilities 5%, subscriptions 5%, going out 10%, other 10%), each with an on-track/over/under status and a tolerance. Respects `hidden_expense_fields`. |
| `debt.ts` | `compareStrategies(debts, monthlyPayment)`: month-by-month simulation of avalanche (highest rate first) vs snowball (smallest balance first), capped at 600 months (`stalled` when payments can't beat interest); returns months, interest, payoff order and avalanche savings. |
| `goals.ts` | `planGoal(goal, profile)`: remaining, months left, monthly and weekly needed, feasibility against monthly surplus, an adjusted timeline, a 60-day "deadline soon" flag. `milestoneMessage` at 25/50/75/100%. Parses `yyyy-mm` as a local date to avoid a UTC day shift. |
| `emergency.ts` | `emergencyPlan(p)`: target is one month of essentials (min $500); from zero savings the first micro-goal is $500. Weekly save rounded to $5, at least $10. |
| `windfall.ts` | `allocateWindfall(amount, p)`: decision tree: high-interest debt over 7% APR first, then emergency fund to $500, then goals due within 6 months, then 50% savings / 30% goals / 20% guilt-free. |
| `creditCards.ts` | Card catalog in 4 stages, quick matches, do and never lists, `stageOfCard`. |
| `budgetTemplates.ts` | Saved budget templates in localStorage (`delphi_budget_templates_v1`) with a compact share code to encode, decode and import. |
| `videos.ts` | Video lesson modules and `suggestedVideos(p)`. |
| `types.ts` | `Profile`, `emptyProfile`, helpers `totalExpenses`, `essentialExpenses`, `totalDebt`, `monthlySurplus`, `fmtMoney`, `fmtMoneyCents`. |

## Gotchas
- Two different "high-interest" cutoffs: `score.ts` uses APR over 20%, `windfall.ts` uses over 7%.
- `score.ts` emergency savings is intentionally capped at 5 points (its own note says so).
- The mock coach's debt reply says "20/20 on the debt portion" while `score.ts` caps Debt Management at 15 (`src/lib/coach/mockCoach.ts`).
- New profile fields need a default in `emptyProfile`; `loadCachedState` merges cached data over it and re-fills `monthly_expenses` keys (`src/lib/storage.ts`).
