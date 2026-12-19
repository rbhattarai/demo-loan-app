---
req: REQ-001
story: SCRUM-4
status: local    # kept local by user choice; not created in Jira (Atlassian MCP not loaded)
---

# Test cases — REQ-001 (SCRUM-4)

| ID | AC | Level | Steps | Expected |
|---|---|---|---|---|
| TC-1 | AC1 | type-check | `npx tsc --noEmit` in loan-webapp with `status: "Rejected"` assigned to a `Loan` | compiles |
| TC-2 | AC2 | type-check | `npx tsc --noEmit` in lending-webapp; route assigns "Pending"/"Approved"/"Rejected" | compiles; a non-member literal would fail |
| TC-3 | AC3 | suite | `npm test`, `npm run lint`, `npm run format:check` in both units | all green |
| TC-4 | AC4 | unit | loanStore: file holds a loan with `status: "Rejected"`; call `readLoans()` | returned loan has `status: "Rejected"` |
| TC-5 | AC5 | route | loan-webapp `GET /` with a mocked `Rejected` loan | 200; HTML has `bg-danger` badge with text `Rejected` |
| TC-6 | SCRUM-4 | manual / e2e | Create loan → assign lendor → Reject in lending app | both dashboards show `Rejected` (behaviour unchanged by this REQ; smoke check only) |
