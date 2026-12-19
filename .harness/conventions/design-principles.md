---
area: design-principles
status: confirmed
scope: workspace
applies_to: ["src/**/*.ts"]
libraries: []
evidence_hash: "400e71ecbfeef174"
updated: 2026-12-19
---

# design-principles conventions

> This project's own stance on design, applied by `reviewer` in /harness-goal step 5.6. Drawn
> from how the code is actually written; simplicity first. Paths are from the repo root.

## Rules
| # | Level | Rule | Evidence |
|---|---|---|---|
| 1 | SHOULD | Exported functions plus plain data `interface`/`type`s; no classes (0 today). | all of `*/src/` |
| 2 | SHOULD | No dependency injection or interface for a single implementation; the test seam is `vi.mock` of the module. | route tests mock store/events modules |
| 3 | SHOULD | No new layers (database/ORM, async refactor, service/repository classes, another framework) unless an approved REQ asks for it. | sync fs stores, Express only |
| 4 | SHOULD | Small duplication across the two units is acceptable; a shared package is introduced only via a REQ. | `events.ts`, `Loan` interface |
| 5 | SHOULD | Duplicated code is kept in sync by hand: a change to `events.ts` or the `Loan` shape in one unit is mirrored in the other in the same PR. | user decision 2026-12-19 |

## Library catalog (compose first)
Not applicable.

## Anti-patterns
- `class LoanService` wrapping the store functions (rule 1, 2)
- Changing `loan-webapp/src/events.ts` without the same change in `lending-webapp/src/events.ts` (rule 5)

## Golden examples
- `loan-webapp/src/events.ts`: small, function-only module
- `loan-webapp/src/data/loanStore.ts`: data shape + functions, nothing more

## Review checklist
- [ ] No new class, DI container or single-use abstraction
- [ ] Shared-shape changes applied to both units

## Open questions
- None.
