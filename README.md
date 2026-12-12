# sefer

Shared documentation for the **gly.fish** project — the single source of truth
across `meida`, `yada`, `alef`, and `navi`. Start with
[overview.md](overview.md).

## Contents

- **[overview.md](overview.md)** — system map: the four repos, their roles, and
  how work flows between them. This is what each repo's `CLAUDE.md` imports.
- **[conventions.md](conventions.md)** — shared doc, code, and workflow conventions.
- **[known-issues.md](known-issues.md)** — running log of deferred problems / rough edges.
- **planning/** — overall, cross-cutting plans that span repos:
  [structural demographic theory](planning/structural-demographic-theory.md),
  [pairs/triples screening](planning/llm-pairs-triples-screening.md),
  [data-sources backlog](planning/data-sources-backlog.md),
  [MCP integration](planning/mcp-integration.md),
  [MCP 2.x upgrade](planning/mcp2-upgrade.md),
  [BLS catalogue over MCP](planning/bls-catalogue-over-mcp.md), and
  [concept registry](planning/concept-registry-over-data-sources.md).
- **meida/ · yada/ · alef/ · moach/ · navi/** — each component's own docs (architecture,
  component plans/todos, and reference material).
- **evaluations/** — independent codebase and architecture reviews.

## Layout

```text
sefer/
├── overview.md          system map (imported into every repo's CLAUDE.md)
├── conventions.md       shared conventions
├── known-issues.md      running log of deferred problems
├── planning/            overall cross-cutting plans (Spans: multiple repos)
├── meida/               architecture, component plans/todos, api/ (data-source references)
├── yada/                architecture, component plans/todos, bugs, data-store-*
├── alef/                architecture
├── moach/               design for the Qwen-managed knowledge & metadata agent
├── evaluations/         codebase and architecture reviews
└── navi/                (docs as they arrive)
```

## How it's consumed

- **Claude Code (VSCode)** — each repo commits a `CLAUDE.md` that imports
  `@../sefer/overview.md` (+ `@../sefer/conventions.md`) plus its own specifics.
  Because it's committed, `git clone` brings the wiring along — nothing to run per
  machine. Only `overview.md`/`conventions.md` auto-load; the rest is read on
  demand. (If a repo is cloned without `sefer` alongside, the import just no-ops.)
- **Claude Desktop** — point its Filesystem connector (or a Project) at this repo;
  it reads the same markdown (Desktop ignores `CLAUDE.md` and `@` imports).
