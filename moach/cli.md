# moach — CLI Reference

**Status:** active, 2026-12-13 (Slice 1 commands implemented; Slice 2–3 commands noted as planned).

**Spans:** `moach` (`~/Develop/gly.fish/moach`), entry point `moach.cli:main`.

Companion reference to [design.md](design.md) and [implementation-plan.md](implementation-plan.md). Documents every CLI subcommand's arguments, flags, environment inputs, side effects, human-readable output, `--json` schema, and exit codes.

---

## Global Configuration (Environment & Config Files)

Every `moach` command loads `moach/.env` (if present) and reads configuration from environment variables plus `sources.yaml`:

| Variable | Default | Used By |
| --- | --- | --- |
| `MOACH_ENV` | `dev` | Picks default DB (`moach_dev` for `dev`, `moach` for `prod`) when `MOACH_DB_URL` is unset |
| `MOACH_DB_URL` | `postgresql+psycopg://localhost:5432/moach_dev` | All commands |
| `MOACH_LLM_BASE_URL` | `http://127.0.0.1:11434/v1` | `sync`, `reembed`, `search` (and Slice 2+ `ask`, `audit`, `eval`) |
| `MOACH_LLM_API_KEY` | `ollama` | OpenAI-compatible HTTP auth header |
| `MOACH_EMBED_MODEL` | `qwen3-embedding:4b` | `sync`, `reembed`, `search`, `check` |
| `MOACH_EMBED_DIMS` | `1024` | `sync`, `reembed`, `search` (MRL truncation + L2 norm fallback if server ignores `dimensions`) |
| `MOACH_PLANNER_MODEL` | `qwen3:14b` | Planned Slice 2 (`ask`) |
| `MOACH_SYNTH_MODEL` | `qwen3:14b` | Planned Slice 2 (`ask`) |
| `MOACH_AUDIT_MODEL` | `qwen3:32b` | Planned Slice 3 (`audit`) |
| `MOACH_SOURCES_FILE` | `sources.yaml` (in `moach` repo root) | `sync`, `impact` |

No `moach` command ever writes to `sefer` or any code repository. All repository access is read-only (`git --no-optional-locks`), and denylisted paths (`research/**`, `.git/**`, `.env*`, private keys) are always excluded.

---

## Command Summary

| Command | Status | Postgres | Git | Ollama | `--json` |
| --- | --- | --- | --- | --- | --- |
| `moach sync` | Implemented (Slice 1) | Read / Write | Read-only | Embeddings (unless `--skip-embed`) | Yes |
| `moach reembed` | Implemented (Slice 1) | Read / Write | None | Embeddings | No |
| `moach describe` | Implemented (Slice 1) | Read-only | None | None | Yes |
| `moach search` | Implemented (Slice 1) | Read-only | None | 1 query embedding (unless `--no-vector`) | Yes |
| `moach impact` | Implemented (Slice 1) | Read-only | Read-only (`diff`) | None | Yes |
| `moach check` | Implemented (Slice 1) | Read-only | None | None | Yes |
| `moach ask` | Planned (Slice 2) | Read / Write (`agent_traces`) | None | Chat + Embeddings | Planned |
| `moach serve` | Planned (Slice 2) | Read / Write | Optional (`--watch`) | Chat + Embeddings | N/A |
| `moach audit` | Planned (Slice 3) | Read / Write (`agent_traces`) | Read-only (`diff` + lines) | Chat (reasoning) | Planned |
| `moach eval` | Planned (Slice 3) | Read / Write (`agent_traces`) | None | Chat + Embeddings | Planned |

---

## 1. `moach sync`

Incrementally indexes configured workspaces from `sources.yaml` into PostgreSQL and generates vector embeddings for new or unembedded chunks.

### Synopsis

```bash
moach sync [--workspace NAME] [--skip-embed] [--force] [--json]
```

### Inputs

| Flag | Type | Default | Description |
| --- | --- | --- | --- |
| `--workspace NAME` | `str` | all workspaces | Only sync the named workspace from `sources.yaml` (e.g. `engineering` or `changelog`). |
| `--skip-embed` | flag | `false` | Skip calling the embedding model; chunks are still indexed for lexical (`tsvector`) and identifier (`pg_trgm`) search. |
| `--force` | flag | `false` | Re-parse and rewrite Markdown docs, chunks, and edges even if `content_hash` is unchanged (useful after loader/parser upgrades). |
| `--json` | flag | `false` | Emit machine-readable JSON instead of text lines. |

### Behavior & Tables Written

- **`markdown` loader:** Hashes each `*.md` file, skips unchanged files (unless `--force`), replaces `chunks` and outgoing chunk `edges` for modified files, prunes deleted files, and upserts `doc` / `code_file` `entities` plus `links_to` and `describes` `edges`.
- **`code_traces` loader:** Lists tracked repo files, parses Python ASTs (`code_symbol` + `defined_in`), scans `# @doc` / `# @req` / `# @implements` / `# @verifies` comments, and marks deleted files `exists = false`.
- **`git_commits` loader:** Reads commits since `sync_cursors[git_commits:<ws>:<repo>]`, writes commit `documents` / `chunks`, adds `code_file --modified_in--> commit` `edges`, and advances `sync_cursors`.
- **Embeddings:** Embeds newly written chunks plus any chunks missing an embedding for `MOACH_EMBED_MODEL`, upserts into `chunk_embeddings`, and ensures the partial HNSW index exists.

### Outputs

**Text (default):**

```text
[engineering] docs: +49 updated, 0 unchanged, -0 removed | chunks: 824 | entities: 4427 | edges: 4231
[changelog] docs: +721 updated, 0 unchanged, -0 removed | chunks: 721 | entities: 1676 | edges: 3475
Embeddings written (qwen3-embedding:4b): 1545
```

Any loader errors print to `stderr` prefixed with `ERROR: `.

**JSON (`--json`):**

```json
{
  "workspaces": {
    "engineering": {
      "docs_updated": 0,
      "docs_unchanged": 49,
      "docs_removed": 0,
      "chunks_written": 0,
      "entities_upserted": 4427,
      "edges_upserted": 4231
    },
    "changelog": {
      "docs_updated": 0,
      "docs_unchanged": 0,
      "docs_removed": 0,
      "chunks_written": 0,
      "entities_upserted": 0,
      "edges_upserted": 0
    }
  },
  "embeddings_written": 0,
  "errors": []
}
```

### Exit Codes

- `0` — Sync completed with `errors == []`.
- `1` — One or more loader errors occurred.

---

## 2. `moach reembed`

Re-embeds every stored row in `chunks` under a specified embedding model and dimension count without re-reading git repos or touching existing rows from other embedding models.

### Synopsis

```bash
moach reembed [--model MODEL_NAME] [--dims INT]
```

### Inputs

| Flag | Type | Default | Description |
| --- | --- | --- | --- |
| `--model MODEL_NAME` | `str` | `MOACH_EMBED_MODEL` | Embedding model name passed to `/v1/embeddings` and stored as `chunk_embeddings.model_name`. |
| `--dims INT` | `int` | `MOACH_EMBED_DIMS` | Target vector dimension (MRL truncated + L2 normalized if the server returns more dimensions; must be `<= 2000` for an HNSW index). |

### Outputs

```text
Re-embedded 1545 chunks with qwen3-embedding:4b.
```

### Exit Codes

- `0` — Re-embedding completed.

---

## 3. `moach describe`

Returns a live inventory of stored workspaces, documents, chunks, embeddings by model, entities by type, edges by relation, and (in `--json`) sync cursors.

### Synopsis

```bash
moach describe [--json]
```

### Inputs

| Flag | Type | Default | Description |
| --- | --- | --- | --- |
| `--json` | flag | `false` | Emit JSON including `cursors` (omitted in compact text mode). |

### Outputs

**Text (default):**

```text
Workspaces:
  changelog      git_commit   (internal)   721 docs  latest=2026-12-12T17:03:49-06:00
  engineering    markdown     (internal)    49 docs  latest=2026-12-13T14:49:35.959088-06:00

Chunks: 1545
Embeddings: [{'model_name': 'qwen3-embedding:4b', 'dims': 1024, 'embeddings': 1545}]
Entities: {'code_symbol': 3567, 'code_file': 1203, 'commit': 721, 'doc': 49}
Edges: {'defined_in': 3567, 'modified_in': 3475, 'describes': 496, 'links_to': 144}
```

**JSON (`--json`):**

```json
{
  "workspaces": [
    {
      "workspace": "engineering",
      "source_type": "markdown",
      "visibility": "internal",
      "docs": 49,
      "latest_update": "2026-12-13T14:49:35.959088-06:00"
    }
  ],
  "chunks": 1545,
  "embeddings": [
    {"model_name": "qwen3-embedding:4b", "dims": 1024, "embeddings": 1545}
  ],
  "entities": [
    {"entity_type": "code_symbol", "count": 3567}
  ],
  "edges": [
    {"rel_type": "defined_in", "count": 3567}
  ],
  "cursors": [
    {"source_key": "git_commits:changelog:yada", "cursor_value": "<40-char-sha>", "updated_at": "..."}
  ]
}
```

### Exit Codes

- `0` — Always on success.

---

## 4. `moach search`

Runs deterministic 3-channel hybrid search (`tsvector` lexical + `pg_trgm` identifier substring + `pgvector` cosine distance), fuses candidates with Reciprocal Rank Fusion (`k=60`), and attaches `STALE_WARNING`s where linked code changed after a doc was updated.

### Synopsis

```bash
moach search QUERY [--workspace NAME]... [--source-type TYPE]... [--limit N] [--no-vector] [--json]
```

### Inputs

| Argument / Flag | Type | Default | Description |
| --- | --- | --- | --- |
| `QUERY` | positional `str` | required | Search string (natural language and/or code identifiers). |
| `--workspace NAME` | repeatable `str` | all | Restrict SQL retrieval to one or more workspaces (e.g. `--workspace engineering`). |
| `--source-type TYPE` | repeatable `str` | all | Restrict SQL retrieval to one or more source types (e.g. `--source-type markdown`, `--source-type git_commit`). |
| `--limit N` | `int` | `8` | Maximum number of fused chunks to return. |
| `--no-vector` | flag | `false` | Skip Ollama query embedding and run only `lexical` + `identifier` channels. |
| `--json` | flag | `false` | Emit full `SearchHit` objects as a JSON array (including full `raw_text`, `metadata`, and `stale_warnings`). |

### Outputs

**Text (default):**

Each hit prints rank, RRF score, matched channels, URI + line range, title + heading breadcrumb, up to 2 `STALE_WARNING`s (when present), and a 220-character snippet. Prints `No matches.` when empty.

```text
1. [0.0323 via lexical,vector] sefer:evaluations/codebase-review-2026-12-06.md L66-71
   gly.fish — Independent Codebase & Claude Performance Evaluation :: 3. Concrete Bugs & Security Defects Found > Security & Auth (`yada`)
   STALE_WARNING: yada:mcp_server/request_log.py changed on 2026-12-10 (doc last updated 2026-12-06)
   ### Security & Auth (`yada`) 1. Disabling request logging silently disables ALL authentication...
```

**JSON (`--json`):**

Array of `SearchHit` objects:

```json
[
  {
    "chunk_id": "uuid",
    "doc_id": "uuid",
    "workspace": "engineering",
    "source_type": "markdown",
    "uri": "sefer:evaluations/codebase-review-2026-12-06.md",
    "title": "gly.fish — Independent Codebase & Claude Performance Evaluation",
    "heading_path": ["3. Concrete Bugs & Security Defects Found", "Security & Auth (`yada`)"],
    "line_start": 66,
    "line_end": 71,
    "raw_text": "...",
    "rrf_score": 0.032258,
    "matched_by": ["lexical", "vector"],
    "source_updated_at": "2026-12-06T...",
    "stale_warnings": [
      "yada:mcp_server/request_log.py changed on 2026-12-10 (doc last updated 2026-12-06)"
    ],
    "metadata": {}
  }
]
```

### Exit Codes

- `0` — Query executed cleanly (including when 0 matches are found).

---

## 5. `moach impact`

Finds every indexed documentation section (`describes`) and requirement (`implements` / `verifies`) potentially affected by changed files in a git diff or commit.

### Synopsis

```bash
moach impact REPO [GIT_REF] [--json]
```

### Inputs

| Argument / Flag | Type | Default | Description |
| --- | --- | --- | --- |
| `REPO` | positional `str` | required | Configured repo name from `sources.yaml` (`sefer`, `meida`, `yada`, `alef`, `navi`). |
| `GIT_REF` | positional `str` | `working` | Git scope to diff: `working` (uncommitted vs `HEAD`), `staged` (`--cached`), `<BASE>..<HEAD>` (commit range, e.g. `HEAD~5..HEAD`), or a single commit `<SHA>` (uses `git diff-tree -m`, supporting merge commits). |
| `--json` | flag | `false` | Emit structured JSON with `changed_files` and `impacted` sections. |

### Outputs

**Text (default):**

```text
yada (HEAD~5..HEAD): 11 changed file(s) -> 25 impacted section(s)
  - sefer:yada/bugs.md L95-181 (`plot_report` never refreshes a stale series) <- yada:apps/agentic/core/constants.py, yada:mcp_server/series_tools.py, yada:mcp_server/server.py
```

**JSON (`--json`):**

```json
{
  "repo": "yada",
  "git_ref": "HEAD~5..HEAD",
  "changed_files": ["apps/agentic/core/constants.py", "mcp_server/server.py"],
  "impacted": [
    {
      "doc_uri": "sefer:yada/bugs.md",
      "doc_title": "yada bugs",
      "heading_path": ["`plot_report` never refreshes a stale series"],
      "line_start": 95,
      "line_end": 181,
      "rel_type": "describes",
      "matched_files": ["yada:apps/agentic/core/constants.py", "yada:mcp_server/server.py"],
      "doc_updated_at": "2026-12-05T..."
    }
  ]
}
```

### Exit Codes

- `0` — Impact check completed.
- Non-zero (`SystemExit`) — Unknown `REPO` name not found in `sources.yaml`.

---

## 6. `moach check`

Runs deterministic graph and storage hygiene checks over PostgreSQL without calling git or Ollama.

### Synopsis

```bash
moach check [--json]
```

### Inputs

| Flag | Type | Default | Description |
| --- | --- | --- | --- |
| `--json` | flag | `false` | Emit all findings (text mode truncates each list to the first 15 items). |

### Checks Performed

1. **Broken markdown links:** `links_to` edges where `metadata.target_exists = false`.
2. **Missing code citations:** `describes` edges pointing to a `code_file` whose `exists` flag is not `true` (and no suffix-matching live `code_file` exists).
3. **Unimplemented requirements:** Active `requirement` entities (`valid_to IS NULL`) with zero incoming `implements` edges.
4. **Chunks missing embeddings:** Count of `chunks` without a `chunk_embeddings` row for `MOACH_EMBED_MODEL`.

### Outputs

**Text (default):**

```text
Broken markdown links:       0
Missing code citations:      142
  - sefer:alef/architecture.md L126: alef:lib/db/backtest_db.py
  ... (up to 15 shown per category)
Unimplemented requirements:  0
Chunks missing embeddings:   0
```

**JSON (`--json`):**

```json
{
  "broken_markdown_links": [
    {"doc_uri": "sefer:...", "line_start": 42, "target": "missing.md"}
  ],
  "missing_code_citations": [
    {"doc_uri": "sefer:alef/architecture.md", "line_start": 126, "cited_code": "alef:lib/db/backtest_db.py"}
  ],
  "unimplemented_requirements": [
    {"req_id": "REQ-RISK-04", "name": "Max drawdown limit"}
  ],
  "chunks_missing_embeddings": 0
}
```

### Exit Codes

- `0` — Check completed (findings are informational; exit code is `0` regardless of counts).

---

## Planned Commands (Slice 2 & Slice 3)

Not yet wired into `moach.cli`; tracked in [implementation-plan.md](implementation-plan.md):

- **`moach ask QUESTION [--mode evidence|answer] [--workspace ...] [--model ...] [--json]`** *(Slice 2)* — Runs the bounded Qwen agent loop (`RetrievalPlan` -> hybrid/graph retrieval -> grounded answer or evidence bundle) and records a row in `agent_traces`.
- **`moach serve [--transport stdio|http] [--port 8082] [--watch]`** *(Slice 2)* — Runs the MCP server (`stdio` or Streamable HTTP `/mcp`) and FastAPI `/v1/*` endpoints, with optional `watchfiles` debounced auto-sync.
- **`moach audit REPO [GIT_REF] [--model ...] [--json]`** *(Slice 3)* — Runs `impact` first, reads affected diffs/code slices, and asks Qwen for structured `AuditVerdict`s (`consistent | drifted | needs_human`, `doc_claim`, `code_evidence`, `suggested_hunk`).
- **`moach eval [--models ...] [--json]`** *(Slice 3)* — Benchmarks Qwen models and retrieval toggles against `eval/questions.toml`.
