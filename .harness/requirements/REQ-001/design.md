---
req: REQ-001
status: final
---

# Design — REQ-001

No new design decisions are needed. This is a type-only change that follows existing patterns.

- **loan-webapp** `src/data/loanStore.ts`: extend `LoanStatus` with `"Rejected"`.
- **lending-webapp** `src/data/approverStore.ts`: add
  `export type LoanStatus = "New" | "Pending" | "Approved" | "Rejected";` next to `Loan`, and type
  `Loan.status: LoanStatus`. The route's literal assignments (`"Pending"`, `"Approved"`, `"Rejected"`)
  and `readLoans`' `?? "New"` default type-check against it unchanged.
- The type is duplicated in each unit on purpose: design-principles rules 4 and 5 say small
  duplication is acceptable and that both copies change together in the same PR.
- Tests (testing-vitest): loanStore preserves a `Rejected` status (AC4); the dashboard renders a
  `Rejected` badge with `bg-danger` (AC5). The dashboard route is `GET /index`, because `GET /`
  redirects to it.
- Task breakdown: one task per workspace-plan row. Neither depends on the other.
