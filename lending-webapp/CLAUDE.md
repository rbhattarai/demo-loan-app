<!-- SEAA:GENERATED:START — managed by se-harness; sync rewrites ONLY this block. -->
See @AGENTS.md for the project brief, org conventions (compose-first), memory rules, and workflow.
This file carries only Claude-specific additions (AGENTS.md is the cross-tool source of truth).

## Claude-specific
- MCP servers: configured in `.mcp.json` (github, atlassian, code-graph, oci)
- Subagents: `.claude/agents/` — phase agents with narrow tool access; use worktrees for parallel tasks
- Hooks: se-harness gates are active (context injection, HITL gate-check on push/PR/deploy,
  org-rules post-edit validation) — if a gate blocks you, satisfy it, don't work around it
<!-- SEAA:GENERATED:END sha=95611dbcbbb8ad6d -->

<!-- Hand-written notes below this line survive every sync. -->

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, use the graph before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. For a precise structural lookup, run a terse `file:line` command — `graphify def NAME`, `graphify callers NAME` / `graphify callees NAME` (add `--depth 3` for callers of callers), `graphify chain FROM TO`, `graphify importers FILE`, `graphify tests NAME`, or `graphify outline FILE`; `callers` already cross-checks with rg, so do not grep again to confirm. Use `graphify query "<question>"` for a broad question about how a feature spans files. Read raw files only for the lines these commands point to. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
