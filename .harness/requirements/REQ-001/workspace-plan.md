---
req: REQ-001
created: 2026-12-19
updated: 2026-12-19
integration: passed   # pending | passed | failed — see Integration notes for detail
---

# Workspace plan — REQ-001

One row per impacted component (from the REQ's impact map). Neither row depends on the other:
the type is duplicated in each unit, not shared.

- component: loan-webapp | status: done | owner: implementer-backend | outcome: LoanStatus includes "Rejected"; AC1, AC4, AC5 tests green | depends_on: - | evidence: loan-webapp/src/data/loanStore.ts:6
- component: lending-webapp | status: done | owner: implementer-backend | outcome: Loan.status typed with the same 4-value LoanStatus; AC2 green | depends_on: - | evidence: lending-webapp/src/data/approverStore.ts:18

## Integration notes
- No contract or data-shape change: the JSON on disk is unchanged. The integration check is both
  units' tsc and test suites, plus docker compose bringing up both apps and showing a Rejected loan on both dashboards.
- 2026-12-19: integration passed. Both units: tsc, vitest, eslint and prettier (`--end-of-line auto`) are green. `docker compose up --build` ran on a scratch copy of data/. GET /index returned 200 on :4000 and :4001, and both show a `bg-danger` badge with `Rejected` for the existing rejected loan. The containers were stopped afterwards.
