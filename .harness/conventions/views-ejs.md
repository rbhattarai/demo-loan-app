---
area: views-ejs
status: confirmed
scope: workspace
applies_to: ["src/views/**/*.ejs"]
libraries:
  - { name: "ejs", version: "5.0.1" }
  - { name: "bootstrap (CDN)", version: "5.3.3" }
  - { name: "bootstrap-icons (CDN)", version: "1.11.3" }
evidence_hash: "400e71ecbfeef174"
updated: 2026-12-19
---

# views-ejs conventions

> Loaded by agents before they write or review EJS views in either unit. MUST = enforced at the
> PR gate. SHOULD = default; deviate only with a stated reason. Paths are from the repo root.

## Rules
| # | Level | Rule | Evidence |
|---|---|---|---|
| 1 | MUST | Output data only with escaped `<%= %>`; never `<%- %>` (0 uses today, keeps user input from becoming markup). | all 5 views |
| 2 | SHOULD | Bootstrap 5.3.3 CSS/JS bundle and bootstrap-icons 1.11.3 from jsdelivr, same pinned versions in every view. | `<head>` of all 5 views |
| 3 | SHOULD | Every page that shows loan data includes the SSE reload snippet: `new EventSource('/events')`, reload on `loan-updated`, on error close and reload after 3 s. | `*/src/views/index.ejs`, `*/src/views/loan.ejs` |
| 4 | SHOULD | Create actions use a Bootstrap modal with `<form method="POST" action="/<resource>">`; deletes `POST /<resource>/:id/delete`. No client-side fetch for writes. | `lending-webapp/src/views/lendor.ejs` |
| 5 | SHOULD | Each view receives `title` from `res.render` and uses it in `<title>`. | all routes and views |

## Library catalog (compose first)
No internal UI library. Use Bootstrap 5 classes and bootstrap-icons (`bi bi-*`) before writing custom CSS.

## Anti-patterns
- `<%- someValue %>` for data (rule 1)
- A second Bootstrap version or a local copy of it (rule 2)

## Golden examples
- `lending-webapp/src/views/loan.ejs`: status badges, SSE snippet, action forms
- `lending-webapp/src/views/lendor.ejs`: modal create form and delete form

## Review checklist
- [ ] No `<%-` in the diff
- [ ] Pages listing loans keep the SSE reload snippet
- [ ] Same CDN versions as the other views

## Open questions
- Views are full pages (no partials), so the navbar and `<head>` are duplicated per view. Accepted as-is for now.
