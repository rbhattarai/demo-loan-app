# Loan lifecycle and end-to-end workflows

How a loan moves through demo-loan-app, and what Jira (project SCRUM) expects from each app.
Synthesized from the SCRUM backlog. The code state was checked on 2026-12-19.

## Status lifecycle
`New` → `Pending` (an approver, or "lendor", is assigned) → `Approved` **or** `Rejected`

- **New** is set by loan-webapp when a borrower creates a loan (SCRUM-1, SCRUM-3).
- **Pending** is set by lending-webapp when an approver is assigned to a `New` loan (SCRUM-4).
- **Approved / Rejected** are set by lending-webapp from the loan detail page (SCRUM-1, SCRUM-4).
- Both apps show the current status on their dashboards. A change in one app must appear in the
  other: the `/notify` webhook triggers a `loan-updated` SSE event, and the page reloads.

## Story map (SCRUM)
| Key | Type | Status | What it asks for |
|---|---|---|---|
| SCRUM-1 | Story | In Progress | E2E loan **approval** workflow; loan app can add a new loan |
| SCRUM-2 | Story | In Progress | Lending app: add a new lendor (loan approver) |
| SCRUM-3 | Story | In Progress | Dashboard lists all loans created or edited |
| SCRUM-4 | Story | In Progress | E2E loan **rejection** workflow (steps below) |
| SCRUM-5 | Test | To Do | Verify loan addition and lendor addition (no steps in the issue body) |
| SCRUM-6 | Test | To Do | Verify E2E loan approval workflow (no steps in the issue body) |
| SCRUM-27 | Story | To Do | Reject loan **with reason** (no description yet) |

## E2E rejection workflow (SCRUM-4, the only story with written steps)
1. Loan app → Loans → create a new loan; the grid shows `New`.
2. Lending app → Lendors → add a new lender.
3. Lending app → Dashboard → open the new loan, assign the new lendor.
4. Lending app dashboard shows `Pending`; the loan app dashboard shows `Pending`.
5. Lending app → open the loan → **Reject**, by the assigned lendor.
6. Both dashboards show `Rejected`.
7. Cleanup: loan app deletes the rejected loan; lending app deletes the lendor.

The approval workflow (SCRUM-1/SCRUM-6) is the same flow with **Approve** in step 5.

## Contradictions and gaps (flagged 2026-12-19)
- ⚠️ **`Rejected` is a required status, but loan-webapp's type omits it.** SCRUM-4 requires the
  loan app to show `Rejected`, and lending-webapp writes it (`lending-webapp/src/routes/loan.ts:38`),
  but `LoanStatus` in `loan-webapp/src/data/loanStore.ts:6` is `"New" | "Pending" | "Approved"`.
  The loan app's views already render `Rejected`, so only the type is out of date. Jira
  settles the open question in the scratchpad: the status set is **New, Pending, Approved, Rejected**.
- **SCRUM-27 (reject with reason) has no implementation:** the `Loan` record has no reason field,
  and the reject form sends only `action=reject`. A new field would change the shared
  `data/loans.json` shape, so both units' `Loan` interfaces must change in the same PR
  (design-principles rule 5).
- **The test issues have no steps** (SCRUM-5, SCRUM-6). Their steps may live in Xray/Zephyr test
  fields, which this REST read does not include. Re-check with the Atlassian MCP.

## Sources
- Jira SCRUM-1, SCRUM-2, SCRUM-3, SCRUM-4, SCRUM-5, SCRUM-6, SCRUM-27: https://aosqa.atlassian.net/browse/SCRUM-4 (and siblings); read via REST API v3, 2026-12-19
- Code cross-check: `loan-webapp/src/data/loanStore.ts`, `lending-webapp/src/routes/loan.ts`, 2026-12-19
