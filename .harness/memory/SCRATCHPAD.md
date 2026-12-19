# Scratchpad — open items (injected first, every turn; keep under ~20 lines)

<!-- - [ ] example open item -->
- [ ] Loan status set undecided: lending-webapp writes "Rejected" (routes/loan.ts:38, 1 record in data/loans.json) but loan-webapp LoanStatus type omits it (data/loanStore.ts:6). Decide the standard, then fix via /harness-goal. (found by /harness-scan 2026-12-19)
  - Evidence (wiki ingest 2026-12-19): Jira SCRUM-4 requires the loan app to show "Rejected" → points to 4 states New|Pending|Approved|Rejected; see wiki/loan-lifecycle-and-workflows.md. Still your decision.
- [ ] SCRUM-27 "Reject loan with reason" has no description and no reason field in code; refine via /harness-goal.
