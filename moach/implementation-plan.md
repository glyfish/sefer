# moach — Implementation Plan

**Status:** active, 2026-12-13 (Slice 1 built & offline-tested; ready for `moach_dev` bring-up and Slice 2).

**Spans:** `moach` (`~/Develop/gly.fish/moach`), reading `sefer`, `meida`, `yada`, `alef`, and `navi` read-only.

Companion execution plan to [design.md](design.md). Each slice ends with concrete, verifiable acceptance gates before moving to the next.

---

## Slice 1 — Hybrid Store, Graph & Deterministic Consistency

**Status:** code complete & offline unit-tested (13/13 passing); awaiting live `moach_dev` bring-up.

### Deliverables

| Module / File | Purpose | State |
| --- | --- | --- |
| `pyproject.toml`, `.python-version`, `sources.yaml`, `.env.example` | Package metadata (`moach` CLI script, `[dev]`/`[mcp]` extras), `moach-3.14.7` env, workspace config | Done |
| `alembic/versions/0001_initial_schema.py`, `src/moach/db/schema.py` | 7 core tables (`documents`, `chunks`, `chunk_embeddings`, `entities`, `edges`, `query_examples`, `agent_traces`) + `sync_cursors`, `vector` & `pg_trgm` extensions | Done |
| `src/moach/db/engine.py`, `src/moach/config.py` | Single shared lazy SQLAlchemy `Engine` (no import-time DB connect), URL password redaction | Done |
| `src/moach/repos/git_provider.py` | Read-only `LocalGitProvider` (`--no-optional-locks`, `-m` merge-commit paths, `.env*`/`research/**` denylist, traversal guard) | Done |
| `src/moach/loaders/{base,markdown,git_commits,code_traces}.py` | Section-aware Markdown chunker + link/code citations; incremental git commit log loader; tracked-file + Python AST symbol + `@doc`/`@req`/`@implements`/`@verifies` comment scanner | Done |
| `src/moach/embeddings.py`, `src/moach/retrieval.py` | OpenAI-compatible batch embedder with 1024-dim MRL truncation + L2 norm fallback; identifier extraction (all-caps prose excluded) & RRF (`k=60`) | Done |
| `src/moach/db/store.py`, `src/moach/sync.py`, `src/moach/cli.py` | Incremental upserts, stale-edge cleanup on edit, deleted-file tracking, 3-channel hybrid SQL search (`tsvector` + `pg_trgm` + `pgvector`), `STALE_WARNING`, `impact`, `check`, `reembed`, CLI | Done |
| `tests/test_*.py` | 13 offline unit tests covering config, git merges/denylists, Markdown/AST/trace/commit loaders, MRL fallback, and RRF | Done |

### Live Bring-Up Gate (Before Starting Slice 2)

```bash
cd ~/Develop/gly.fish/moach
pyenv virtualenv 3.14.7 moach-3.14.7
pip install -e ".[dev]"
cp .env.example .env
createdb moach_dev
alembic upgrade head
pytest -v
moach sync
moach describe
moach check
moach impact yada HEAD~5..HEAD
moach search "how does yada authenticate MCP requests"
```

**Gate passes when:**
1. `moach sync` indexes `sefer` + 4 code repos and writes `qwen3-embedding:4b` (1024-dim) vectors cleanly; a second `moach sync` is a near-instant no-op (`0 updated`).
2. `moach check` reports real hygiene counts with 0 broken links in `sefer`.
3. `moach impact yada HEAD~5..HEAD` maps real recent code changes to their citing `sefer` doc sections.
4. `moach search` returns ranked hits fused across `lexical`, `identifier`, and `vector` channels with `STALE_WARNING` where code moved ahead of docs.

---

## Slice 2 — Qwen Agent Loop, Persisted Traces & MCP / HTTP Surface

**Status:** next.

### Deliverables

| Module / File | Purpose |
| --- | --- |
| `src/moach/llm.py` | OpenAI-compatible Qwen client wrapping `/v1/chat/completions` with per-role model & `reasoning_effort` (`"none"` for fast JSON planning, `"medium"`/`"high"` for synthesis), strict `response_format` JSON Schema decoding, token/timing capture, and 1 self-correction retry on Pydantic validation error. |
| `src/moach/models.py` | Pydantic contracts: `SubQuery`, `RetrievalPlan`, `Citation`, `EvidenceItem`, `AskResponse`, `StoreSummary`, `ImpactReport`, `HygieneReport`. |
| `src/moach/agent.py` | Plain-Python bounded agent loop (max 4 steps, ~4k–6k token context budget): (1) loads compact workspace/facet primer + top-3 similar `query_examples`, (2) generates validated `RetrievalPlan` (`qwen3:14b`, `reasoning_effort="none"`), (3) runs hybrid search + optional 1–2 hop graph expansion + staleness check, (4) optionally refines or fetches full sections via `get_section`, (5) returns `mode="evidence"` or strictly cited `mode="answer"` (delimited `<source>` blocks, explicit `insufficient_evidence` abstention), and persists a row to `agent_traces`. |
| `src/moach/mcp_server.py` | `mcp 2.x` `MCPServer("moach")` exposing `ask_moach`, `describe_store`, `search_store`, `get_section`, `check_impact`, `check_hygiene`, and `sync_sources` (all with Pydantic `output_schema`, `ToolAnnotations`, stderr-only logging, lazy DB init — never connects at import). Supports `stdio` and Streamable HTTP (`127.0.0.1:8082/mcp`, `json_response=True`). |
| `src/moach/http_api.py` | Thin FastAPI router sharing the exact same service calls: `POST /v1/ask`, `POST /v1/search`, `GET /v1/store`, `GET /v1/section`, `POST /v1/impact`, `GET /v1/check`, `POST /v1/sync`, `GET /health`. |
| `src/moach/watcher.py` | Optional `watchfiles` debounced (~1 s) sync loop behind `moach serve --watch`. |
| `src/moach/cli.py` (extended) | Add `moach ask "..." [--mode evidence|answer] [--workspace ...] [--model ...]` and `moach serve [--transport stdio|http] [--port 8082] [--watch]`. |
| `tests/test_agent.py`, `tests/test_mcp_surface.py` | Offline unit tests with mock OpenAI responses (plan validation retry, abstention, `<source>` framing, trace recording, MCP schema & stdio wire check — zero Postgres/Ollama required). |

### Acceptance Gate

1. `pip install -e ".[dev,mcp]"` and `pytest -v` pass cleanly offline.
2. `moach ask "How does yada authenticate MCP requests?" --mode answer` returns a cited answer grounded in `sefer` + recent commits, attaches `STALE_WARNING` if applicable, and logs a complete row to `agent_traces` inspectable in DataGrip.
3. `moach ask "What is our Kubernetes deployment topology?" --mode answer` cleanly returns `status="insufficient_evidence"` rather than fabricating.
4. Both `stdio` (Antigravity / Claude Code) and Streamable HTTP (`127.0.0.1:8082/mcp`, Goose) pass end-to-end tool discovery and `ask_moach` calls.

---

## Slice 3 — Semantic Drift Audit, Contextual Retrieval, Requirements Traceability & Eval Bench

**Status:** planned (starts after Slice 2 gate passes).

### Deliverables

| Module / File | Purpose |
| --- | --- |
| `src/moach/auditor.py` | `moach audit <repo> [git_ref]` & MCP `audit_drift`: runs deterministic `impact()` first, reads only the affected `git diff` + targeted code slice via `RepoProvider`, and asks Qwen (`qwen3:32b` or `qwen3:14b`, reasoning enabled) for a structured `AuditVerdict` (`consistent \| drifted \| needs_human`, `doc_claim`, `code_evidence`, small `suggested_hunk`). Never writes to `sefer`. |
| `src/moach/contextual.py` | Optional offline Anthropic-style contextual chunk header generator (`chunks.context_prefix`) using local Qwen (`--contextual` flag on `moach sync`) + toggleable cross-encoder reranker (`Qwen3-Reranker`) after RRF. |
| `src/moach/loaders/requirements.py` | Pluggable flat-file requirements loader (Markdown / YAML / CSV with IDs like `REQ-RISK-04`) connecting to `code_traces` (`implements` / `verifies` / `supersedes`) for coverage, impact, and semantic drift checks. |
| `eval/questions.toml`, `src/moach/eval_bench.py` | `moach eval` benchmark suite (25–30 real `gly.fish` questions across exact lookup, paraphrase, multi-hop, unanswerable/abstention, and real historical drift pairs) comparing `qwen3:14b` vs `qwen3:30b` vs `qwen3:32b` and retrieval toggles (lexical vs. vector vs. hybrid vs. contextual vs. reranked) on plan validity, recall@k, citation faithfulness, abstention accuracy, drift precision, and latency. |

### Acceptance Gate

1. `moach audit yada <known-drift-commit>` accurately flags known doc↔code drift with exact `file:line` evidence and proposes a minimal hunk.
2. End-to-end fixture test proves flat-file requirements + `# @implements` / `# @verifies` comments detect uncovered requirements, impacted specs, and behavioral drift.
3. `moach eval` produces a reproducible comparison table across `qwen3:14b`, `qwen3:30b`, and `qwen3:32b` (persisted in `agent_traces` + Markdown/JSON summary).

---

## Future Extensions (Deferred Until Needed)

- **Live data-analysis & trading loaders:** Ingest generated `yada` analysis briefs, backtest runs, and strategy promotion records (`POST /v1/ingest` push endpoint or directory loader).
- **BI data-catalog loader:** Read-only metadata snapshot over `meida`'s `series_catalog` and `yada`'s Postgres schemas to simulate enterprise BI docs + data-dictionary routing.
- **Enterprise transport & governance:** `GitHubProvider` / bare-mirror `RepoProvider`, Postgres Row-Level Security (RLS) mapped to caller identity, and vLLM/SGLang benchmark profile.
- **Phase 4 graph lab (Zep/Graphiti pattern):** Qwen-driven bi-temporal semantic fact extraction and automatic edge invalidation on top of the existing `entities`/`edges` tables, evaluated against `moach eval`.
