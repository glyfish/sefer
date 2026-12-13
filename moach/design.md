# moach — Qwen-Managed Knowledge & Metadata Agent

**Status:** active (Slice 1 in progress, 2026-12-13).

**Spans:** `moach` (new standalone sibling repo `~/Develop/gly.fish/moach`), reading `sefer`, `meida`, `yada`, `alef`, and `navi` read-only.

`moach` (מוח) is a local-LLM-managed document, metadata, and traceability service built to grow with `gly.fish` — starting with engineering docs, git history, and code-to-doc consistency checks today, and scaling cleanly to live data-analysis outputs, trading requirements/backtests, and enterprise BI data-analysis pipelines.

---

## 1. Goals & Architectural Boundary

### Goals

1. **Natural-language interface over a hybrid store:** Run local **Qwen** models to translate natural-language requests from humans or orchestrator agents into validated structured retrieval plans, iterate when needed, and return verified evidence or strictly cited answers.
2. **Doc↔code consistency & future traceability:** Connect design docs, flat-file requirements, and analysis reports to the exact code files, commits, and tests that implement them — surfacing staleness *before* coding and auditing semantic drift *after* code changes.
3. **Enterprise BI transferability:** Mirror production enterprise patterns (Postgres hybrid search, domain workspaces, SQL-enforced visibility/temporal filters, pluggable loaders, OpenAI-compatible inference API, persisted traces, and model benchmarks) so the architecture transfers directly to an enterprise BI stack.
4. **Hands-on LLM engineering lab:** Build the agent loop directly on the OpenAI Python SDK + Pydantic (no opaque framework wrapper) so structured outputs, Qwen3 thinking-mode tradeoffs, retrieval quality, grounding/abstention, and model-size benchmarks are directly observable.

### Boundary With `sefer` and Code Repos

- **`sefer` stays pure Markdown.** Zero runtime code, zero Python environment, and zero IDE hooks live in `sefer`. If `moach` is stopped or removed, `sefer` remains ordinary Markdown in git.
- **Strict one-way read:** `moach` reads `sefer` and code repos strictly read-only (`git --no-optional-locks`). It **never** writes to `sefer` and **never** commits. Edit proposals are returned to the user or active coding agent to review and apply.
- **Privacy & secret boundary:** `sefer/research/`, `.env*`, private keys, and gitignored files are excluded by default and never indexed or sent to any model.
- **Separate from `yada`'s public MCP:** `yada` remains the public data/plotting application API (Goose client); `moach` is the internal knowledge, metadata, and engineering/pipeline agent service.

```mermaid
flowchart LR
    subgraph SOURCES["Configured Sources (Read-Only)"]
        SEFER["sefer/<br/>Markdown docs & specs"]
        CODE["meida · yada · alef · navi<br/>git logs · symbols · @doc/@req traces"]
        FUTURE["Future Loaders<br/>requirements · BI catalogs · analysis · trading"]
    end

    subgraph MOACH["moach Service"]
        SYNC["Pluggable Loaders + Sync<br/>(CLI sync or --watch)"]
        DB["Postgres 18<br/>documents · chunks · chunk_embeddings<br/>entities · edges · query_examples · agent_traces"]
        AGENT["Qwen Agent Layer<br/>Planner · Iterative Loop · Grounded Synth · Drift Audit"]
        API["MCP (stdio / HTTP) · FastAPI · CLI"]
        SYNC --> DB <--> AGENT <--> API
    end

    QWEN["Local Inference Server<br/>Ollama on M5 Ultra (96 GB)<br/>(swappable to MLX / vLLM)"]
    AGENT <-->|"OpenAI-compatible HTTP"| QWEN
    SYNC -->|"embeddings / optional context prefix"| QWEN

    SEFER --> SYNC
    CODE --> SYNC
    FUTURE -.-> SYNC

    CALLER["You or Upstream Agent<br/>(Antigravity · Claude Code · Goose · Pipeline)"]
    API <--> CALLER
    CALLER -.->|"reviewed edits + git commit"| SEFER
```

---

## 2. Infrastructure & Local Qwen Stack

`moach` does not load model weights in-process. Like Postgres, inference runs as an external service behind standard OpenAI-compatible endpoints (`/v1/chat/completions`, `/v1/embeddings`):

| Stage | Inference Runtime | App Config Change |
| --- | --- | --- |
| **Today (Apple M5 Ultra · 96 GB)** | **Ollama** (`http://127.0.0.1:11434/v1`) for Qwen chat + embeddings; optional **MLX** benchmark later | `.env` URL + model names |
| **Home Server** | **vLLM** (Linux/NVIDIA) or **Ollama / MLX** (Mac) over LAN/Tailscale | `.env` URL + model names |
| **Enterprise BI** | Internal **vLLM / SGLang** GPU cluster or corporate OpenAI-compatible gateway inside VPC | `.env` URL + API key |

### Tiered Model Roles (Configured Per Role)

- **Planner / Router (`MOACH_PLANNER_MODEL`, default `qwen3:14b`):** Dense `qwen3:14b` with **`reasoning_effort: "none"`** (Ollama's `/v1/chat/completions` layer silently ignores native `think: false`, so OpenAI's `reasoning_effort` parameter is required) and JSON Schema constrained decoding for fast, reliable `RetrievalPlan` generation. Live testing on `yada`'s 23-tool MCP surface confirmed `qwen3:14b` matches `qwen3:32b` orchestration quality at ~2× the speed, while `qwen3:30b` (30B-A3B MoE) dropped edge-case tool fidelity despite higher tok/s.
- **Synthesizer / Drift Auditor (`MOACH_SYNTH_MODEL`, default `qwen3:14b`, optional `qwen3:32b`):** Configurable per call with reasoning enabled for grounded multi-chunk synthesis and semantic doc-vs-diff drift auditing.
- **Embeddings (`MOACH_EMBED_MODEL`, default `qwen3-embedding:4b` at `1024` MRL dims):** Stored in decoupled `chunk_embeddings` (1024 dims fits cleanly inside `pgvector`'s 2,000-dim HNSW `vector` cap, with client-side Matryoshka truncation + L2 normalization fallback if the server returns full 2,560 dims).
- **Reranker (`MOACH_RERANK_MODEL`, optional toggle):** Local cross-encoder (`Qwen3-Reranker` or compatible) applied after RRF and toggled on/off in `moach eval`.

### Environment & Ports

- Standalone repo: `~/Develop/gly.fish/moach`, pyenv env `moach-3.14.7`, independent of `navi`.
- Database: Homebrew PostgreSQL 18 + `pgvector` (`moach_dev` / `moach`), managed via Alembic.
- Default HTTP/MCP port: `127.0.0.1:8082` (`8080` is `meida`, `8081` is `yada`).

---

## 3. PostgreSQL Data Model

One database holds structured chunks, hybrid search indexes, bi-temporal validity, deterministic traceability edges, verified query examples, and full agent execution traces.

### Table Relationships

```mermaid
erDiagram
    documents ||--o{ chunks : "contains"
    documents |o--o{ documents : "superseded_by"
    chunks ||--o{ chunk_embeddings : "embedded per model"
    documents |o--o{ entities : "optional doc_id"
    entities ||--o{ edges : "src_entity_id"
    entities ||--o{ edges : "dst_entity_id"
    chunks |o--o{ edges : "source_chunk_id"

    documents {
        uuid doc_id PK
        text workspace
        text source_type
        text uri UK
        text content_hash
        text visibility
        timestamptz valid_from
        timestamptz valid_to
        timestamptz source_updated_at
    }

    chunks {
        uuid chunk_id PK
        uuid doc_id FK
        int chunk_index
        text heading_path
        int line_start
        int line_end
        tsvector tsv
    }

    chunk_embeddings {
        uuid chunk_id PK
        text model_name PK
        int dims
        vector embedding
    }

    entities {
        uuid entity_id PK
        text workspace
        text entity_type
        text canonical_key
        uuid doc_id FK
        jsonb metadata
    }

    edges {
        uuid edge_id PK
        uuid src_entity_id FK
        uuid dst_entity_id FK
        text rel_type
        timestamptz valid_from
        timestamptz valid_to
        uuid source_chunk_id FK
        jsonb metadata
    }

    sync_cursors {
        text source_key PK
        text cursor_value
        timestamptz updated_at
    }

    query_examples {
        uuid example_id PK
        text workspace
        text question
        jsonb plan_json
        vector embedding
    }

    agent_traces {
        uuid trace_id PK
        text operation
        text workspace
        jsonb models
        jsonb plan_json
        text status
    }
```

Key design points of the relational layout:

- **Search layer (`documents` -> `chunks` -> `chunk_embeddings`):** Only narrative/searchable sources (`sefer` Markdown sections and git commit summaries) live in `documents` and `chunks`. Decoupling `chunk_embeddings` by `(chunk_id, model_name)` lets multiple embedding models coexist for re-embedding and benchmarking.
- **Graph layer (`entities` <-> `edges`):** Code files, Python symbols, and future requirements do **not** bloat `documents` or `chunks` — they live as lightweight rows in `entities` (`doc_id` is `NULL`). Docs and commits exist in *both* layers, linked via `entities.doc_id`.
- **Section-level edge provenance (`edges.source_chunk_id`):** Every edge extracted from a Markdown section or commit points back to the exact `chunk_id` that asserted it. That lets `moach impact` and `moach check` pinpoint the exact `heading_path` and `Lstart-Lend` line range — and lets `moach sync` cleanly delete stale edges whenever a single doc is edited.

### How `entities` and `edges` Connect

```mermaid
flowchart LR
    DOC1["doc\nsefer:yada/architecture.md\n(engineering · has doc_id)"]
    DOC2["doc\nsefer:yada/mcp-auth.md\n(engineering · has doc_id)"]
    FILE["code_file\nyada:mcp_server/server.py\n(engineering · exists=true)"]
    SYM["code_symbol\nyada:mcp_server/server.py::build_server\n(engineering)"]
    COMMIT["commit\ngit:yada:5df624d\n(changelog · has doc_id)"]
    REQ["requirement\nREQ-RISK-04\n(Slice 3 / flat files)"]
    REQ_OLD["requirement\nREQ-RISK-01\n(superseded)"]

    DOC1 -->|"links_to\n(source_chunk_id, target_exists)"| DOC2
    DOC1 -->|"describes\n(source_chunk_id or # @doc)"| FILE
    SYM -->|"defined_in\n(AST parse)"| FILE
    FILE -->|"modified_in\n(valid_from = commit date)"| COMMIT
    FILE -->|"implements\n(# @req / # @implements)"| REQ
    FILE -->|"verifies\n(# @verifies / test # @req)"| REQ
    REQ -.->|"supersedes\n(bi-temporal)"| REQ_OLD
```

| `rel_type` | `src` -> `dst` | Created by | Carries | Used by |
| --- | --- | --- | --- | --- |
| `links_to` | `doc` -> `doc` | `markdown` loader | `source_chunk_id`, `metadata.target_exists` | `moach check` (broken links), graph expansion |
| `describes` | `doc` -> `code_file` | `markdown` backtick citations & `code_traces` `# @doc` | `source_chunk_id` (doc section), `metadata.from_comment` | `moach impact`, `STALE_WARNING`, `moach check` (missing code citations) |
| `defined_in` | `code_symbol` -> `code_file` | `code_traces` Python AST | line number in symbol `metadata` | symbol-to-file resolution & future symbol impact |
| `modified_in` | `code_file` -> `commit` | `git_commits` loader | `valid_from` (commit timestamp), `source_chunk_id`, `metadata.status` | `STALE_WARNING`, recent-change lookups |
| `implements` | `code_file` -> `requirement` | `code_traces` `# @req` / `# @implements` | `metadata.trace_line` | `moach impact`, `moach check` (uncovered requirements), `moach audit` |
| `verifies` | `code_file` -> `requirement` | `code_traces` `# @verifies` or test-file `# @req` | `metadata.trace_line` | test coverage & `moach impact` |
| `supersedes` | `doc`/`requirement` -> older one | Slice 3 / front matter | `valid_from` / `valid_to` | temporal filtering (`only_current=true`) |

How the core deterministic features walk these edges:

1. **`STALE_WARNING` on `search` / `ask`:** Starts at a retrieved `doc`, follows `doc --describes--> code_file --modified_in--> commit`, and warns whenever `max(modified_in.valid_from) > doc.source_updated_at`.
2. **`moach impact <repo> <git_ref>`:** Takes changed paths from `git diff`, matches their `code_file` entities, walks *backwards* over `describes` (using `source_chunk_id` to report the exact Markdown heading and line range) and *forwards* over `implements` / `verifies` to list impacted requirements.
3. **`moach check`:** Inspects `links_to` where `target_exists = false`, `describes` pointing to a `code_file` with `exists != true`, and active `requirement` entities with zero incoming `implements` edges.

### Core Tables

```sql
-- 1. Documents (schema-agnostic; no rigid folder allowlist)
CREATE TABLE documents (
    doc_id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace         TEXT NOT NULL,                 -- e.g. 'engineering', 'changelog', 'trading', 'analysis'
    source_type       TEXT NOT NULL,                 -- 'markdown', 'git_commit', 'requirement', 'report', 'catalog'
    uri               TEXT NOT NULL UNIQUE,          -- e.g. 'sefer:yada/architecture.md', 'git:yada:5df624d'
    title             TEXT NOT NULL,
    content_hash      TEXT NOT NULL,
    visibility        TEXT NOT NULL DEFAULT 'internal', -- 'public' | 'internal' | 'private'
    status            TEXT,                          -- optional: 'current', 'proposed', 'implemented', 'historical'
    valid_from        TIMESTAMPTZ,                   -- bi-temporal validity (Zep/Graphiti-inspired)
    valid_to          TIMESTAMPTZ,                   -- NULL = currently valid
    superseded_by     UUID REFERENCES documents(doc_id),
    source_updated_at TIMESTAMPTZ,
    indexed_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    metadata          JSONB NOT NULL DEFAULT '{}'::jsonb,
    provenance        JSONB NOT NULL DEFAULT '{}'::jsonb
);

-- 2. Section-aware chunks + optional Anthropic-style contextual prefix
CREATE TABLE chunks (
    chunk_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    doc_id         UUID NOT NULL REFERENCES documents(doc_id) ON DELETE CASCADE,
    chunk_index    INT NOT NULL,
    heading_path   TEXT[] NOT NULL DEFAULT '{}',
    line_start     INT,
    line_end       INT,
    raw_text       TEXT NOT NULL,
    context_prefix TEXT,                             -- optional offline Qwen contextual header
    content_hash   TEXT NOT NULL,
    tsv            TSVECTOR GENERATED ALWAYS AS (
        to_tsvector('english', coalesce(context_prefix, '') || ' ' || raw_text)
    ) STORED,
    metadata       JSONB NOT NULL DEFAULT '{}'::jsonb,
    UNIQUE (doc_id, chunk_index)
);

-- 3. Decoupled embeddings (supports side-by-side model benchmarks & re-embedding)
CREATE TABLE chunk_embeddings (
    chunk_id   UUID NOT NULL REFERENCES chunks(chunk_id) ON DELETE CASCADE,
    model_name TEXT NOT NULL,
    dims       INT NOT NULL,
    embedding  VECTOR NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (chunk_id, model_name)
);

-- 4. Canonical entities (docs, code files/symbols, commits, requirements, tables, series, strategies)
CREATE TABLE entities (
    entity_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace     TEXT NOT NULL,
    entity_type   TEXT NOT NULL,                     -- 'doc', 'code_file', 'code_symbol', 'commit', 'requirement', ...
    canonical_key TEXT NOT NULL,                     -- e.g. 'yada:mcp_server/server.py', 'REQ-RISK-04'
    name          TEXT NOT NULL,
    aliases       TEXT[] NOT NULL DEFAULT '{}',
    doc_id        UUID REFERENCES documents(doc_id) ON DELETE SET NULL,
    valid_from    TIMESTAMPTZ,
    valid_to      TIMESTAMPTZ,
    metadata      JSONB NOT NULL DEFAULT '{}'::jsonb,
    UNIQUE (workspace, entity_type, canonical_key)
);

-- 5. Typed bi-temporal edges (deterministic lineage, doc<->code links, requirement traces)
CREATE TABLE edges (
    edge_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    src_entity_id   UUID NOT NULL REFERENCES entities(entity_id) ON DELETE CASCADE,
    dst_entity_id   UUID NOT NULL REFERENCES entities(entity_id) ON DELETE CASCADE,
    rel_type        TEXT NOT NULL,                   -- 'links_to', 'describes', 'defined_in', 'modified_in', 'implements', 'verifies', 'supersedes'
    valid_from      TIMESTAMPTZ,
    valid_to        TIMESTAMPTZ,
    source_chunk_id UUID REFERENCES chunks(chunk_id) ON DELETE SET NULL,
    metadata        JSONB NOT NULL DEFAULT '{}'::jsonb
);

-- 6. Verified few-shot examples for Qwen's query planner (Uber QueryGPT pattern)
CREATE TABLE query_examples (
    example_id  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace   TEXT,
    question    TEXT NOT NULL,
    plan_json   JSONB NOT NULL,
    model_name  TEXT NOT NULL,
    embedding   VECTOR NOT NULL,
    verified_by TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- 7. Execution & benchmark traces (inspectable in DataGrip)
CREATE TABLE agent_traces (
    trace_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    operation        TEXT NOT NULL,                  -- 'ask', 'audit', 'eval'
    workspace        TEXT,
    models           JSONB NOT NULL,
    question         TEXT NOT NULL,
    plan_json        JSONB,
    retrieval_debug  JSONB,
    retries          INT NOT NULL DEFAULT 0,
    tokens_in        INT,
    tokens_out       INT,
    stage_timings_ms JSONB,
    status           TEXT NOT NULL
);

-- 8. Incremental loader watermarks (e.g. latest indexed git HEAD SHA per repo)
CREATE TABLE sync_cursors (
    source_key   TEXT PRIMARY KEY,
    cursor_value TEXT NOT NULL,
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Indexing & Access-Control Rules

- **Indexes:** GIN on `chunks.tsv` and `documents.metadata`; `pg_trgm` GIN on `chunks.raw_text` (or identifier column) for exact substring matching on paths/symbols/IDs; partial HNSW indexes per `model_name` on `chunk_embeddings` (using expression cast `(embedding::vector(D)) vector_cosine_ops`); B-tree indexes on `edges(src_entity_id, rel_type)` and `edges(dst_entity_id, rel_type)`.
- **Push filters into SQL:** `workspace`, `visibility`, `source_type`, and `valid_to IS NULL` are always applied inside SQL `WHERE` clauses before top-K — never post-filtered in Python. This maps directly to Postgres Row-Level Security (RLS) in enterprise deployments.

---

## 4. Source & Code Access (`RepoProvider` + Pluggable Loaders)

All source ingestion is driven by `sources.yaml` (no hardcoded repo paths in code):

```yaml
workspaces:
  engineering:
    visibility: internal
    loaders:
      - type: markdown
        path: ../sefer
        exclude: ["research/**", ".git/**"]
      - type: git_commits
        repos: [../sefer, ../meida, ../yada, ../navi]
      - type: code_traces
        repos: [../meida, ../yada, ../alef, ../navi]
```

### `RepoProvider` Abstraction

All git and code reads pass through a read-only `RepoProvider` (`list_files`, `read_lines`, `diff`, `log`):
- **Local today (`LocalGitProvider`):** Reads local sibling checkouts via `git --no-optional-locks`. Never touches untracked files or denylisted paths (`.env*`, `*.key`, `*.pem`, `sefer/research/`).
- **Remote / CI tomorrow:** Swappable to read-only bare mirrors or a `GitHubProvider` / `GitLabProvider` without changing loaders, schema, or Qwen logic.

### Loaders (Built Incrementally)

| Loader | Slice | What It Ingests |
| --- | --- | --- |
| `markdown` | Slice 1 | Section-chunked Markdown (`##`/`###`), optional YAML front matter (`status`, `valid_from`, `tags`), relative Markdown links (`links_to`), backticked code path/symbol citations (`describes`). |
| `git_commits` | Slice 1 | Incremental `git log <last_sha>..HEAD --name-status -m` (handles merge commits cleanly) → commit docs + `modified_in` edges to file entities. |
| `code_traces` | Slice 1 | Tracked code files (`git ls-files`), top-level Python symbols via `ast`, and optional trace comments (`# @doc <path>`, `# @req <ID>`) → `code_file`/`code_symbol` entities + `implements`/`verifies` edges. |
| `requirements` | Slice 3 / Later | Flat-file requirements (Markdown/YAML/CSV with IDs like `REQ-RISK-04`) → requirement docs/entities linked via `implements`/`verifies`/`supersedes`. |
| `catalog` / `ingest` API | Later | Read-only snapshots of `meida`/`yada` schemas or push API for generated live-analysis & trading backtest reports. |

### Freshness & Sync

- **`moach sync`:** Content-hash diff on files + `HEAD` SHA cursors on repos. Unchanged files/commits skip chunking and embedding entirely.
- **`moach serve --watch`:** Optional macOS FSEvents (`watchfiles`) debounced sync (~1 s after save) so edits from any editor or agent become searchable automatically with zero IDE hooks.

---

## 5. Qwen Agent Pipeline & Drift Consistency

Built directly on the official OpenAI Python SDK + Pydantic (~200 lines of readable code, zero framework magic).

### A. Natural-Language Query Flow (`ask`)

1. **Context Primer (Letta-inspired core map):** Load a compact live summary of available `workspaces`, `source_types`, and common metadata facets + top-3 similar `query_examples` (when present).
2. **Query Planner (`thinking: false`):** Fast Qwen model emits a validated Pydantic `RetrievalPlan`:
   - `sub_queries`: 1–3 decomposed search intents, each carrying `lexical_query`, `semantic_query`, and optional `identifiers`
   - `workspaces`, `source_types`, `only_current: bool = True`, optional `since` date
   - `expand_graph_hops: int` (`0..2`) for impact/lineage questions
   - On Pydantic validation error or nonexistent workspace/facet, feed the exact error + valid values back to Qwen for **1 self-correction retry**.
3. **Hybrid Retrieval + Staleness Check (Deterministic):**
   - For each sub-query, run Postgres `tsvector` + `pg_trgm` (for identifiers) + `pgvector` cosine similarity, fuse with **RRF (`k=60`)**, optionally apply `Qwen3-Reranker`, and optionally expand 1–2 hops over `edges`.
   - For every retrieved doc chunk that has `describes` edges to code files, compare `documents.source_updated_at` against the latest `modified_in` commit timestamp on those code files. Attach an explicit **`stale_warning`** whenever linked code moved ahead of the doc.
4. **Bounded Iterative Loop & Grounded Output:**
   - Up to 3–5 bounded steps: Qwen may inspect returned snippets, refine filters, or call `get_section` for fuller context within a hard **~4k–6k token context budget**. Retrieved text is wrapped in `<source id="…" uri="…" lines="…">…</source>` delimiters.
   - `mode="evidence"`: returns the `RetrievalPlan`, ranked chunks with provenance & staleness warnings, and trace ID (zero synthesis — ideal for coding/pipeline agents).
   - `mode="answer"`: Qwen (`thinking: true`) synthesizes a concise answer that **must** cite chunk IDs, surface conflicts/staleness warnings, and return `status="insufficient_evidence"` rather than guessing.

### B. Consistency & Drift Workflow (`impact`, `check`, `audit`)

- **`moach impact <repo> [git_ref]` (Deterministic, <1 s):** Reads changed files from `git diff`, traverses `describes`/`implements` edges in Postgres, and outputs the exact affected doc or requirement sections.
- **`moach check` (Deterministic):** Flags broken relative Markdown links, doc citations pointing to deleted files/symbols, orphaned `# @doc`/`# @req` comments, and active requirements with zero `implements` or `verifies` edges.
- **`moach audit <repo> [git_ref]` (Targeted Qwen, `thinking: true`):** Runs `impact()` first, then for *only* the affected `(code_diff + code_slice, doc_section)` pairs asks Qwen for a structured `AuditVerdict`:
  - `verdict`: `consistent | drifted | needs_human`
  - `doc_claim`, `code_evidence` (`repo@sha path:line`), `explanation`, and a small `suggested_hunk`.

---

## 6. Interfaces (MCP + HTTP + CLI)

All three surfaces wrap the same core Python service module:

| Operation | MCP Tool | HTTP Endpoint | CLI Command |
| --- | --- | --- | --- |
| Natural-language query | `ask_moach` | `POST /v1/ask` | `moach ask "..."` |
| Deterministic browse / search | `describe_store`, `search_store`, `get_section` | `GET /v1/store`, `POST /v1/search` | `moach describe`, `moach search "..."` |
| Impact & hygiene | `check_impact`, `check_hygiene` | `POST /v1/impact`, `GET /v1/check` | `moach impact`, `moach check` |
| Semantic drift audit | `audit_drift` | `POST /v1/audit` | `moach audit` |
| Sync & benchmarking | `sync_sources` *(optional)* | `POST /v1/sync` | `moach sync`, `moach reembed`, `moach eval` |

MCP supports both **stdio** (for local coding agents) and **Streamable HTTP** (`127.0.0.1:8082/mcp`, `json_response=True` for Goose/network clients).

---

## 7. Phased Build Order & Eval Bench

### Slice 1 — Hybrid Store, Graph & Deterministic Consistency
- Install `pgvector` (`brew install pgvector`) and **Ollama** (`ollama pull qwen3:14b qwen3:32b qwen3-embedding`).
- Create `~/Develop/gly.fish/moach` (`moach-3.14.7`), Alembic schema for the 7 tables, `LocalGitProvider`, `sources.yaml`, and the 3 Slice 1 loaders (`markdown`, `git_commits`, `code_traces`).
- Implement hybrid Postgres search (`tsvector` + `pg_trgm` + `pgvector` + RRF), staleness warnings, `moach sync`, `moach impact`, and `moach check`.
- **Done when:** `sefer` + 4 code repos sync incrementally in <2 s on no-op, hybrid search passes unit/integration tests, and `moach impact` / `moach check` reproduce known drift on real `yada`/`meida` commits.

### Slice 2 — Qwen Agent, Dual API & Traces
- Build the OpenAI-compatible Qwen client (with per-role `thinking` toggle and retry-on-validation-error), Pydantic `RetrievalPlan`, bounded iterative loop, grounded `answer`/`evidence` modes, and `agent_traces` logging.
- Expose MCP (stdio + Streamable HTTP), FastAPI HTTP, and CLI (`moach ask`, `moach serve --watch`).
- **Done when:** End-to-end NL queries from Antigravity / Claude Code / CLI return cited answers + full Postgres traces and abstain cleanly on unanswerable queries.

### Slice 3 — Qwen Semantic Drift Audit, Contextual Retrieval & Model Eval Bench
- Implement `moach audit` (`AuditVerdict`), optional offline Qwen contextual chunking (`context_prefix`), toggleable reranking, and a small requirements + `# @req` trace fixture verifying end-to-end coverage & drift detection.
- Build `moach eval` over ~25–30 real questions (lexical, paraphrase, multi-hop, unanswerable, and real drift pairs) benchmarking **Qwen model sizes (`8B` vs `14B` vs `30B-A3B` vs `32B`)** and **retrieval toggles** (lexical vs. vector vs. hybrid vs. contextual vs. reranked) on plan validity, recall@k, citation faithfulness, abstention, and latency.

---

## 8. Deliberately Deferred

- **IDE-specific shell hooks** (`Stop`, `PreCompact`, `PreToolUse`): replaced by client-agnostic `moach sync` / `--watch` + explicit `impact`/`audit` calls.
- **Rigid folder-placement rules & automated file moves:** corpus structure will evolve as trading and live analysis arrive.
- **Autonomous writes / git commits:** `moach` proposes hunks; humans or active coding sessions edit and commit.
- **LLM-extracted knowledge graphs (full Graphiti/GraphRAG):** deterministic `entities`/`edges` come first; LLM fact extraction + automatic temporal edge invalidation can be layered onto the exact same tables as a Phase 4 experiment once the eval bench is running.
- **Dedicated vector DBs or ParadeDB BM25:** Postgres `tsvector` + `pg_trgm` + `pgvector` stays behind a thin `DocumentStore` interface so backends can swap only if benchmarks justify it.
