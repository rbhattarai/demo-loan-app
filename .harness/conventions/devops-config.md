---
area: devops-config
status: confirmed
scope: workspace
applies_to: ["Dockerfile", "scripts/**", "tsconfig.json", "eslint.config.js", ".prettierrc.json", "vitest.config.*", "package.json", "../docker-compose.yml"]
libraries:
  - { name: "node (docker image)", version: "22-alpine" }
  - { name: "eslint", version: "10.7.0" }
  - { name: "prettier", version: "3.9.5" }
evidence_hash: "400e71ecbfeef174"
updated: 2026-12-19
---

# devops-config conventions

> Loaded by agents before they touch build, container or tooling config in either unit.
> MUST = enforced at the PR gate. SHOULD = default. Paths are from the repo root.

## Rules
| # | Level | Rule | Evidence |
|---|---|---|---|
| 1 | MUST | Prettier (4 spaces, double quotes, `trailingComma: all`, `printWidth: 100`) and the ESLint flat config (typescript-eslint recommended + eslint-config-prettier) are the standard; `npm run lint` and `npm run format:check` pass before PR. | `.prettierrc.json`, `eslint.config.js` |
| 2 | MUST | Compose ports bind to `127.0.0.1` only (`"127.0.0.1:<port>:<port>"`). | `docker-compose.yml`, commit a3e163b |
| 3 | MUST | Both Dockerfiles use `node:22-alpine`. | `*/Dockerfile` |
| 4 | MUST | Build is `tsc && node scripts/copy-assets.js`; any new non-TS folder under `src/` is added to `copyTargets` in `scripts/copy-assets.js`, or it is missing from `dist/`. | `scripts/copy-assets.js` |
| 5 | MUST | lending-webapp's image builds with the repo root as context (it copies `loan-webapp/src/certs`); don't change its compose `context: .`. | `lending-webapp/Dockerfile`, `docker-compose.yml` |
| 6 | MUST | `vitest.config.ts` is the only Vitest config; no compiled `.js` copies next to it. | user decision 2026-12-19 |
| 7 | SHOULD | `tsconfig.json`, `eslint.config.js` and `.prettierrc.json` stay byte-identical across the two units; change both in the same PR. | matching hashes today |

## Library catalog (compose first)
Not applicable.

## Anti-patterns
- `"4000:4000"` without the `127.0.0.1:` prefix (rule 2)
- `loan-webapp/vitest.config.js`, a compiled leftover (rule 6); remove via a REQ

## Golden examples
- `lending-webapp/Dockerfile`: root-context build that pulls in the shared certs
- `loan-webapp/scripts/copy-assets.js`: what gets copied to `dist/`
- `docker-compose.yml`: localhost-bound ports, peer URLs via env

## Review checklist
- [ ] Config change applied to both units
- [ ] New asset folder registered in `copyTargets`
- [ ] Ports still localhost-bound

## Open questions
- CI is planned on GitHub Actions but no workflow exists yet.
