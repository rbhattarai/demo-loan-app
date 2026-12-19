<!-- SEAA:GENERATED:START — managed by se-harness; sync rewrites ONLY this block. -->
# lending-webapp

Lender-facing Express 5 / TypeScript / EJS app (https://localhost:4001): manage approvers; assign, approve or reject loans. Part of the demo-loan-app mono-repo (see ../workspace.yaml); notifies loan-webapp via POST /notify and pushes `loan-updated` SSE events to browsers. Reuses loan-webapp's mTLS certs and reads/writes ../data/loans.json; owns ../data/loan-approvers.json.

## Guardrails
- Stay within software development: programming, code review, architecture, testing, debugging, tooling, DevOps, system design, and the business domain behind the work (requirements, compliance rules, stories, release notes). Decline personal, medical, legal-advice, entertainment and other unrelated topics with a short, polite refusal that says you can only help with software development.
- Security work is in scope when it is defensive or authorized: code review, fixing vulnerabilities, hardening tests, threat modelling. Decline help with malware, credential theft, phishing, spam, evading security controls, or accessing private data without authorization, and anything illegal or against a service's terms.
- Never print, log, commit or paste secrets, credentials, tokens or personal data; reference them through environment variables or the secret manager. If you find one committed, say so and stop rather than copying it elsewhere.
- When a request is ambiguous or you cannot tell whether it is in scope, ask one clarifying question instead of refusing or guessing.
- Report test, lint and gate results exactly as they came out. Never claim something is verified, fixed or passing unless you ran it.
- Ask before irreversible or destructive actions (deleting data or branches, force-pushing, dropping tables, rewriting history) unless the user explicitly asked for that exact action.
- Do not copy code from outside sources whose license is incompatible with this project; say where adapted code came from.

## Stack
- Languages: typescript
- Frameworks: express 5, ejs, vitest + supertest, eslint, prettier · runtime node 22
- Data: shared flat-file JSON store (`../data/`)
- CI/containers: github-actions (planned), docker-compose (`../docker-compose.yml`) · Cloud: oci
- Methodology: se-harness (built-in) (artifacts in `.harness/requirements/`, stories in Jira SCRUM)

## Organization conventions & libraries (compose-first)
**Rule: compose before you code.** Before writing any new component, utility, or service code,
check the internal libraries below. Hand-roll ONLY when nothing fits — and say so in the PR
description ("no internal component for X").

Internal libraries (generation targets, not just context):
- None recorded yet.

Org conventions (inferred by /harness-scan, confirmed 2026-12-19):
- Data access only through src/data/*Store.ts modules (synchronous read/write of whole JSON files, 2-space JSON); routes never call fs directly.
- One Express Router per file in src/routes/, default-exported and mounted in app.ts; app.ts exports the app without listening and server.ts owns the HTTPS listen (keeps routes testable with supertest).
- After every loan write, call notifyApp(`${process.env.<PEER>_WEBAPP_URL ?? "https://localhost:<port>"}/notify`); it is fire-and-forget and errors are intentionally swallowed.
- Entity IDs are PREFIX-YYYYMMDD-XXXX (LOAN-, APPR-), generated in the store module.
- Tests: test/*.test.ts with vitest + supertest; vi.mock the store and events modules; vi.resetAllMocks() in beforeEach.
- Formatting and lint: each unit .prettierrc.json (4 spaces, double quotes, trailingComma all, printWidth 100) and ESLint flat config (typescript-eslint recommended + eslint-config-prettier) are the standard; run npm run lint and npm run format:check.
- Missing resource: res.status(404).send("<Thing> not found"); return;

Convention docs (scoped rules + internal-library catalog — **read the matching doc before you write or review code**):
- `express-ts` (confirmed, workspace) — `../.harness/conventions/express-ts.md` — applies to ["src/**/*.ts"]
- `testing-vitest` (confirmed, workspace) — `../.harness/conventions/testing-vitest.md` — applies to ["test/**/*.test.ts", "vitest.config.ts"]
- `views-ejs` (confirmed, workspace) — `../.harness/conventions/views-ejs.md` — applies to ["src/views/**/*.ejs"]
- `devops-config` (confirmed, workspace) — `../.harness/conventions/devops-config.md` — applies to ["Dockerfile", "scripts/**", "tsconfig.json", "eslint.config.js", ".prettierrc.json", "vitest.config.*", "package.json", "../docker-compose.yml"]
- `design-principles` (confirmed, workspace) — `../.harness/conventions/design-principles.md` — applies to ["src/**/*.ts"]

These rules are machine-checked by a post-edit hook (`.harness/org-rules.txt`) — violations warn
and must be resolved or justified before PR.

## Memory (progressive disclosure — do not bulk-load)
- Index: `.harness/memory/MEMORY.md` (one line per entry — read this, then open only what you need)
- Workspace-wide decisions: `../.harness/memory/` (shared by both units; `../workspace.yaml` is the manifest)
- Structure: query graphify, don't grep blindly
- Domain: `../.harness/memory/wiki/` (workspace wiki) (Karpathy-style; `index.md` first)
- Per-turn hot set is injected automatically by the context-injector hook

## Behavioral rules (Karpathy-inspired)
<!-- Distilled from https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md -->
- Think before coding: state assumptions, surface tradeoffs, ask when unclear — never silently pick an interpretation.
- Simplicity first: minimum code that solves the problem; no speculative features, single-use abstractions, or impossible-scenario handling.
- Surgical changes: touch only what the task requires; match existing style; mention unrelated dead code, don't delete it; clean up only orphans your changes created.
- Goal-driven: turn tasks into verifiable goals (test first, then implement); loop until verified.
- Wrong/right examples per principle: `coding-discipline` skill.

## AI evals
- This project's AI features have golden cases and rubrics in `evals/` (`README.md` there). Run them with `/harness-eval`.
- A change to a prompt, model, retrieval step or agent tool is a code change: add `req`-tagged eval cases for it and pass `eval-run.sh gate --req REQ-NNN` before the PR.
- Never edit a rubric, baseline, label or a case's reference to make a failing case pass. Propose changes with `/harness-eval-improve`; a human approves them (`approve-eval-change.sh`), never an agent.
- The eval judge is a different model family from the feature it grades; runs stop at the $15 cap unless the user agrees to continue.

## Shell scripts
- After changing a `*.sh` file, run `bash tools/harness/lint-shell.sh`; fix what it reports before committing.
- If it prints a NOTICE that shellcheck is missing, the check was syntax-only (`bash -n`): say so in your summary, don't claim the scripts are linted.

## Workflow
Goals go through `/harness-goal`: grill → deep-dive → refined REQ (⛔ human approves) → Jira
story + XRay tests → implement in worktrees → e2e (planner/generator/healer) → ⛔ human PR gate
→ docker-compose local verify → ⛔ human deploy gate. Requirement ID threads through branch,
commits, and PR.
- A code change that isn't trivial and has no REQ: before starting, offer `/harness-goal`
  (recommended) or doing it as a small direct change; say which you are doing.
- Never stash, reset or switch branches on your own, and never build new work on another REQ's
  unmerged branch without saying so. Ask first.
- When you run the app to check a change, point it at a scratch copy of any local data it
  writes (a `data/` folder, a SQLite file), never the real one.
<!-- SEAA:GENERATED:END sha=7c2fcee1663831ab -->

<!-- Hand-written notes below this line survive every sync. -->
