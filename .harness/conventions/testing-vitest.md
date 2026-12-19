---
area: testing-vitest
status: confirmed
scope: workspace
applies_to: ["test/**/*.test.ts", "vitest.config.ts"]
libraries:
  - { name: "vitest", version: "4.1.10" }
  - { name: "supertest", version: "7.2.2" }
evidence_hash: "400e71ecbfeef174"
updated: 2026-12-19
---

# testing-vitest conventions

> Loaded by agents before they write or review tests in either unit. MUST = enforced at the PR
> gate. SHOULD = default; deviate only with a stated reason. Paths are from the repo root.

## Rules
| # | Level | Rule | Evidence |
|---|---|---|---|
| 1 | MUST | Tests live in `test/*.test.ts` and run with `npm test` (`vitest run`, node environment). | `vitest.config.ts` |
| 2 | MUST | Route tests use supertest against the exported app: `request(app).get(...)`; never start a live server. | `*/test/*Route.test.ts` |
| 3 | MUST | Route tests `vi.mock` the store module and `../src/events`; `beforeEach` calls `vi.resetAllMocks()`. | `loan-webapp/test/loanRoute.test.ts` |
| 4 | MUST | Tests never read or write the real `data/` files: mock `fs` or the store. | all 9 test files |
| 5 | SHOULD | One test file per source module: `<module>.test.ts` for stores/events, `<name>Route.test.ts` for routes. | `*/test/` listing |
| 6 | SHOULD | Store tests use `vi.mock("fs")` and drive it with `vi.mocked(fs.existsSync)` / `vi.mocked(fs.readFileSync)`. | `lending-webapp/test/approverStore.test.ts` |
| 7 | SHOULD | Fixture builders with overrides: `const loan = (overrides: Partial<Loan> = {}): Loan => ({ ...defaults, ...overrides })`. | `lending-webapp/test/approverStore.test.ts` |
| 8 | SHOULD | Assert on side effects too: `writeLoan` called with the expected record, `notifyApp` called with the peer `/notify` URL. | `loanRoute.test.ts` |

## Library catalog (compose first)
No internal test utilities. Use Vitest built-ins (`vi.mock`, `vi.mocked`, `vi.resetAllMocks`) and supertest.

## Anti-patterns
- Writing to `../data/loans.json` in a test, or relying on its current contents (rule 4)
- `https.createServer(...).listen` in a test (rule 2)

## Golden examples
- `lending-webapp/test/approverStore.test.ts`: `fs` mocking and fixture builders
- `loan-webapp/test/loanRoute.test.ts`: supertest + mocked store/events + `resetAllMocks`

## Review checklist
- [ ] New source module has a matching test file
- [ ] No real filesystem or network access
- [ ] Mocks reset in `beforeEach`

## Open questions
- None.
