# gly.fish — Independent Codebase & Claude Performance Evaluation

**Status:** recorded 2026-12-12 (audit snapshot measured 2026-12-06).

**Spans:** `alef`, `navi`, `meida`, `yada`, `sefer`, `datagrip`, `website`.

An independent review of the `gly.fish` workspace at the `yada` MCP cutover milestone (~101k Python LOC, 43 shared architecture/planning docs, ~3,000+ tests), evaluating the system architecture, implementation quality, concrete bugs and security findings, fail-safe server-side rendering, and Claude's engineering performance across all repositories.

---

## 1. What This System Is — and the Final Product Taking Shape

`gly.fish` has evolved from the 2018 statistical-physics blog (`website/about.md`) into a **personal, AI-operated quantitative research, socio-economic modeling, and algorithmic trading platform** built around **MCP (Model Context Protocol)** and **fail-safe server-side rendering**.

### How the Directories Fit Together

| Directory | Role | Snapshot State (2026-12-06) |
| --- | --- | --- |
| `alef` | Model lab (14.7k Python LOC, 34 notebooks, ~1,658 tests) | Prototypes and validates stochastic-process & cointegration models on **simulated data first** (BM, fBM, OU, ARIMA, VAR, VECM, ECM, mean reversion). Owns the test suite for `navi`. |
| `navi` | Shared library (`lib`, 15.1k Python LOC, 36 modules) | Reusable math/stats models, hypothesis tests, trading metrics, and matplotlib plotting primitives (`gly.fish.mplstyle`). Declares the shared scientific stack (`navi/pyproject.toml`) so consumers do not drift. |
| `meida` | Data-access MCP API (39.8k Python LOC, 915 passing tests) | MCP 2.x data server (32 tools over SSE on `:8080`), 7 async vendor HTTP/XML clients (FRED, de-vendored ETF/Tiingo, BLS, BIS, CDC Socrata, CDC WONDER, FBI CDE), plus Postgres `time_series_source` (11.6k stored series: WONDER, NVSR, Voteview, Clio-Infra) and `series_catalog` (14k unified discovery rows). |
| `yada` | Analysis pipeline & public MCP surface (31.2k Python LOC) | Public MCP 2.x server (23 tools + 3 interactive MCP App UIs for Goose), Postgres catalogues (**854k FRED series** + 58k LLM-clustered subcategories, **32k ETFs**), Postgres `time_series_cache` & `time_series_reports`, ChromaDB RAG over indexed GitHub repos (415k chunks) & research library (4.9k chunks), and the dormant `backtrader` trading schema (`backtest`/`paper`/`live`). |
| `sefer` | Institutional memory (43 tracked docs + private research note) | Cross-repo ADRs, conventions, data-source API references, bug ledger, and plans — plus the then-proposed `brain` dev-only stdio MCP design (`brain/mcp-design.md`, since retired in favor of [moach/design.md](../moach/design.md)). |
| `datagrip` | SQL audit scratchpad | Inspection queries for `yada` FRED tables (`datagrip/yada/fred_overview.sql`) and `meida` catalog/source tables (`datagrip/yada/media_overview.sql`). |
| `website` | Legacy 2018 Jekyll blog | Original `gly.fish` posts on Monte Carlo / Markov chains (untouched since 2018; 0 Claude commits). |

### The Final Product

Reading across the code, data pipelines, and [planning/](../planning/) + `research/`, the finished system is an **always-on personal quant & cliometrics workstation** (slated for a dedicated home server) where **Goose** acts as the conversational front end over `yada`'s MCP Apps, strictly prevented from hallucinating data via **id-passing** (the LLM passes IDs/UUIDs; Postgres and matplotlib hold and render the numbers). It serves three concrete tracks:

1. **Socio-Economic / Cliometrics Research ("Structural Demographic Theory" & *The Enforcement Cycle*)**: Cross-source empirical modeling combining historical macro/institutional data (Clio-Infra 1500–2018, Voteview polarization, FBI CDE crime/enforcement/arrests, CDC WONDER/NVSR mortality, FRED/BLS/BIS) into a quantitative feedback-loop model of elite overproduction, enforcement hysteresis, and urban cycles ([structural-demographic-theory.md](../planning/structural-demographic-theory.md), `research/enforcement-cycle.md`).
2. **Algorithmic Mean-Reversion Trading Pipeline**: Developing cointegrated pairs/triples models in `alef` → graduating code to `navi` → LLM-assisted candidate screening (*"the LLM proposes, statistics dispose"*, [llm-pairs-triples-screening.md](../planning/llm-pairs-triples-screening.md)) → running strategies through `yada`'s `backtest → paper → live` promotion pipeline (`yada/apps/backtrader/db/trading_db.py`).
3. **Short-Horizon Prediction-Market Calibration**: A 50k-market settled corpus across Polymarket/Kalshi/IEM (prototyped in `meida/notebooks/prediction_markets/`) pivoted toward ≤30-day watchlists and Kalshi macro settlement benchmarks ([polymarket-event-probabilities.md](../meida/polymarket-event-probabilities.md)).

### Milestone Reached (2026-12-05 / 2026-12-06)

The **`yada` MCP cutover** has crossed its functional gate:

- Upgraded the ecosystem to `mcp 2.x`, migrated FRED (854k series) and ETF (32k funds) discovery off 3.7 GB of ChromaDB into Postgres, de-vendored Tiingo to `etf` on the wire/DB, and **deleted the old LangGraph orchestrator, FastAPI REST API, and standalone web UI** (`yada` commit `5df624d`).
- Brought up the complete **23-tool + 3-MCP-App** surface (`ui://yada/plot`, `ui://yada/series-picker`, `ui://yada/report-manage`) and began live end-to-end acceptance testing from Goose ([yada/mcp-test-requests.md](../yada/mcp-test-requests.md)).

---

## 2. Implementation & Functionality Evaluation

### Live Test Suite Verification (Run 2026-12-06)

- **`alef` (`pytest`)**: **~1,658 passed, 0 failed, 0 xfails.** Rigorous quantitative test suite with analytic closed forms, multi-hundred-seed Monte Carlo tolerance sweeps, and independent reference implementations.
- **`navi` (`python scripts/check_imports.py`)**: **Passed** — all 36 `lib` modules import under declared dependencies.
- **`meida` (`pytest`)**: **915 passed, 2 skipped** (live Postgres JSONB tests) in 48.3s — though **35s (72%)** of total runtime is spent in one unmocked `asyncio.sleep` retry test (`meida/tests/test_fbi_client.py:526-535`).
- **`yada` (`pytest`)**: **437 offline unit tests passed**, while **10 of 35 unit test files errored at collection** because importing `mcp_server.server` executes `_initialize()` → `verify_database()` at module import time (`yada/mcp_server/server.py:545`), requiring a live Postgres connection even for pure JS/HTML parsing tests.

### Standout Engineering Strengths

- **Fail-safe provenance architecture (`yada`)**: Proving experimentally why prompts, JSON schemas, and Goose Stop hooks fail *open* ([yada-mcp-migration-plan.md](../yada/yada-mcp-migration-plan.md) §5.2–5.4) and locking in **id-passing + server-side chart rendering + MCP Apps** is strong applied AI systems engineering.
- **Empirical data engineering (`meida` & `yada`)**: Clean wire-vs-contract model separation (`clients/models/` vs `mcp_server/responses/`), schema-derived `Literal` CDC facets preventing SoQL hallucination (`meida/mcp_server/cdc_query.py`), custom `_etf_dehyphen` Postgres FTS, `DISTINCT ON` + window-function cross-listing aggregation (`yada/mcp_server/etf_tools.py`), and reconciled FRED tree crawling with p95 recency cutoffs (`yada/apps/agentic/db/fred_discovery.py`).
- **Zero-build MCP App UI testing (`yada`)**: Executing the actual inline MCP App JavaScript against a stub DOM under `pytest` (`yada/tests/unit/app_page_harness.py`) with reverse-engineered Goose `app.asar` wire compatibility is clever and practical.
- **Statistical & plotting craft (`alef` & `navi`)**: The August 2026 quant bug-fix wave and November 2026 twin-axis/stack layout work (`navi/lib/plots/comp/plot_utils.py`) show real mathematical and visual discipline.

---

## 3. Concrete Bugs & Security Defects Found (Beyond `sefer/yada/bugs.md`)

Verified directly against code on 2026-12-06 and not yet tracked in [yada/bugs.md](../yada/bugs.md):

### Security & Auth (`yada`)

1. **Disabling request logging silently disables ALL authentication** (`yada/mcp_server/request_log.py:184, 232-239`): `identity.bind(headers)` executes inside `RequestLogMiddleware.__call__`. Setting `YADA_MCP_LOG_REQUESTS=0` returns early from `install()` and never attaches the middleware — turning off bearer-token auth completely. Also, `identity.release(reset)` is not in a `finally:` block, so `asyncio.CancelledError` leaks the `ContextVar`.
2. **Disabling the last active user fails OPEN** (`yada/apps/core/identity.py:114-119`): Auth-on is checked via `SELECT count(*) FROM app_user WHERE disabled_at IS NULL`. Disabling the sole user drops `users` to `0` and returns `ANONYMOUS` (`user_id=None`), which disables owner scoping in `ReportCache._owned_by(None)` (`yada/apps/agentic/db/report_cache.py:112-113`) and exposes **all** users' reports unauthenticated. Should count total rows in `app_user`.
3. **Unredacted DB URLs logged at startup** in `yada/apps/agentic/db/series_cache.py:123`, `yada/apps/agentic/db/report_cache.py:42`, and `yada/apps/agentic/db/vocabulary.py:209`.

### Functional Bugs in `yada`

4. **`plot_report` leaks a contradictory old prompt into user-visible text** (`yada/mcp_server/server.py:515, 532-535`): Commit `6dff18b` added the assistant-only `NOTE` (`"Cite those; state no other figure"`), but left the older line 515 (`"No observation values are in this reply. Describe the chart's shape and name no figures..."`) inside user-visible `summary` — both leaking model instructions to the UI and contradicting `NOTE`.
5. **`report_manage_app.py` erases date coverage on Save** (`yada/mcp_server/report_manage_app.py:524-525, 859-872`): `ROW_KEYS` omits `'series_detail'`, so saving an edit strips `series_detail` from `all[i]` and immediately blanks `#coverage`.
6. **`series_picker_app.py` "Select all" (`#all`) never enables `Create`** (`yada/mcp_server/series_picker_app.py:460-464`): The `#all` listener omits `refresh()`, leaving `Create` disabled, count stale, and `#from` unpopulated. The picker also lacks `report_manage_app`'s `busy` guard (allowing duplicate submits), misses `rawOutput`/empty-reply handling in `callTool()`, and keys `sel` by bare `native_id` instead of `source:native_id`.
7. **`plot_app.py` lacks dark-mode CSS** (`yada/mcp_server/plot_app.py:54-103, 273`): Reads `hostContext.theme` only to print `"dark"` in the footer, rendering `#1a1a1a` text on a dark transparent host background.
8. **`Vocabulary` cross-process staleness check is bypassed on search** (`yada/apps/agentic/db/vocabulary.py:292-336`): `_built_at` freshness only runs inside `rows()`; once `values()`/`aliases()` populate `_cache`, `search_code` / `search_research_library` never re-check Postgres after an out-of-process rebuild (`test_vocabulary_freshness.py` missed this by calling `rows()` directly).
9. **Additional `yada` bugs**:
   - `search_etf` exact-symbol shortcut intercepts delisted tickers before `delisted IS NOT TRUE`, returning `no_match` instead of FTS results (`yada/mcp_server/etf_tools.py:213-220`); `region` is the lone case-sensitive filter (`:200`).
   - `yada/apps/plots/*.py` hardcode relative `"./html/plots"` at 7 sites, breaking `server.py`'s CWD-independence guarantee.
   - `ReportCache._update_report_sync` never updates `updated_at` (`yada/apps/agentic/db/report_cache.py:292-303`).
   - `search_fred`'s tool description still tells the model to call `fred_series_observations` (raw values) instead of `fetch_fred_series` / `plot_series` (`yada/mcp_server/fred_tools.py:488`).
   - `picker_tools.py` `_HYDRATE` can duplicate rows when `time_series_cache` has multiple frequencies for one `(source, native_id)` (`yada/mcp_server/picker_tools.py:189-203`).

### Functional Bugs in `meida`

10. **All 7 vendor client errors lose their error text under MCP 2.x** (`meida/mcp_server/server.py:62-123`): Commit `81d9dfa` made 3 internal errors subclass `ToolError`, but none of `FredAPIError`, `ETFDataProviderError`, `BlsAPIError`, `BisAPIError`, `CdcAPIError`, `FbiAPIError`, or `WonderAPIError` do — so MCP 2.x strips every actionable vendor/validation error down to `"Error executing tool"`.
11. **`FbiClient.get_offenses` picks agency labels by longest string length** (`meida/clients/fbi.py:571-578`): `keep = max(agency_names, key=len)` silently drops any agency whose name is shorter than its state's name (e.g., `"Apex PD"` in `"North Carolina"`) and keeps the *state's* series instead — despite `get_arrests` (`:668`) fixing this properly with `set(actuals)`.
12. **`cdc_query` silent wrong-query bugs**:
    - `_stratified` checks `crude_only` *before* defaulting `rate_type` to `"age_adjusted"` (`meida/mcp_server/cdc_query.py:206-217`), silently returning 0 rows instead of raising when `rate_type` is omitted.
    - Quarterly dataset `489q-934x` compares `year <= '2023'` against `"2023 Q1"`..`"2023 Q4"`, silently dropping the entire `year_end` year (`meida/mcp_server/cdc_query.py:317-320`).
13. **`responses/fred.py` breaks on dict inputs** (`meida/mcp_server/responses/fred.py:335-405`): Despite `_items()` promising dict support, inner comprehensions crash with `AttributeError` on category/series/release dicts and **silently blank every `FredObservation` to `date="", value=None`**.
14. **Contradictory FBI employment aggregation**: Client model `meida/clients/models/fbi.py:164-169` refuses partial male/female years to avoid fake half-strength totals, while MCP mapper `meida/mcp_server/responses/fbi.py:1978-2001` sums partial halves anyway.
15. **`WonderClient._post` & `db_import/descriptions.py`**: `WonderClient._post` crashes unhandled (`ET.ParseError`) on non-XML HTTP 403/500 pages and has no `asyncio.Lock` on `_throttle_wait()` (`meida/clients/wonder.py:270-300`). `meida/db_import/descriptions.py:119-122` crashes with `TypeError` on `None` observation dates.

### Functional Bugs in `navi` (Mostly in Untested `lib/plots`)

16. **Guaranteed crashes in `lib/plots` (0 automated tests)**:
    - `twinx_bar_line_comparison` crashes with `AttributeError: 'NoneType' object has no attribute 'get_label'` whenever `labels` is passed because `__plot_curves` returns `None` (`navi/lib/plots/comp/bar.py:338-346`).
    - `dash.curve.scatter_comparison` calls `comp.scatter` instead of `comp.scatter_comparison` (`navi/lib/plots/dash/curve.py:903`).
    - `comp.bar.hist` puts the title at `y=0.05` (bottom) and overwrites caller `xlim` (`navi/lib/plots/comp/bar.py:399, 425-429`); `comp.line.stack` reads `get_ylim()` before plotting (`navi/lib/plots/comp/line.py:244-252`); `dash.regression.mean_reversion_halflife` swaps left/right coordinates (`navi/lib/plots/dash/regression.py:314-320`); `colored_scatter_contour` crashes on `PlotType.XLOG` (`navi/lib/plots/comp/surface.py:364-372`).
17. **Other `navi` defects**: `OUEstReport.mu_error` is missing `abs(self.offset_est)` and crashes on ndarray `.iloc` (`navi/lib/data/reports.py:157-175`); `hyp_test.py` serializes private double-underscore mangled JSON keys (`_GrangerCausalityTestResult__pvalue`) that break `from_dict()` (`navi/lib/data/hyp_test.py:488-516`); `MCPClient.connect()`/`disconnect()` leak SSE transport context managers on error (`navi/lib/mcp_client.py:37-55`).

---

## 4. Deep Dive: Fail-Safe Server-Side Rendering

In traditional web development, "server-side rendering" means generating HTML on a server for speed or SEO. In `gly.fish` — specifically [yada-mcp-migration-plan.md](../yada/yada-mcp-migration-plan.md) §5.2–5.4 and `yada/mcp_server/series_tools.py:1-25` — it means something sharper: **making data fabrication structurally impossible rather than merely asking the model not to do it.**

### Why "Fail-Safe" vs. "Fail-Open" Matters

When the custom LangGraph orchestrator (whose `passthrough` node forbade the router LLM from rewriting tool output) was replaced by a general-purpose MCP client (Goose), that guardrail disappeared. The live experiments in [yada-mcp-migration-plan.md](../yada/yada-mcp-migration-plan.md) §5.2 proved that **every model-facing guardrail fails open**:

- **Prompting / web search fails open:** Asked for Tennessee population 2004–2024, Goose found a link to FRED `TNPOP`, never fetched it, and emitted a 21-row table with linear `+0.05M/yr` interpolation between two Census anchors — carrying an authoritative FRED citation it never read.
- **JSON schemas fail open:** Requiring a `source_cache_id` field created fabrication pressure — the model invented `cache_00000000` to satisfy the regex and emitted rows anyway.
- **Goose `Stop` hooks fail open:** Capped at 8 retries, and when pressured for provenance, the model escaped by reciting `md5:5d41402abc4b2a76b9719d911017c592` (the MD5 of `"hello"` from training data).
- **Generic plotting fails open:** Asked for US GDP before `plot_series` existed, the model called `plot` with 22 GDP values recalled from memory (2.4% avg error, 6.8% worst) and returned a chart visually indistinguishable from real data (`yada/mcp_server/series_tools.py:6-11`).

In all four cases, **failure still produces a plausible, authoritative-looking answer** — the worst possible failure mode for quantitative or socio-economic research.

### How `yada` Implements It

Instead of asking the LLM to transcribe numbers faithfully, **`yada` removes the numbers from the LLM's custody altogether** and lets the server dereference IDs and render both the visual artifact and its verified summary directly:

1. **Id-passing on the read/plot chain:**
   - `search_fred` / `search_etf` return catalogue IDs (`UNRATE`, `SPY`) — no observations.
   - `fetch_fred_series` / `fetch_etf_series` fetch from `meida` into Postgres `time_series_cache` and return only a UUID (`cache_id`) and metadata — no observation arrays.
   - `create_report` dereferences every `cache_id` against Postgres (`yada/apps/agentic/agents/data/reports.py`); a hallucinated ID hard-fails (`ValueError`) instead of silently building a fake report.
   - `plot_report` / `plot_series` read observations directly from Postgres, render the PNG via matplotlib, and compute the `First / Last / Low / High` summary table server-side from the exact filtered arrays drawn (`yada/mcp_server/server.py:237-302`).
2. **Server-controlled display via MCP Apps (`ui://yada/plot`):**
   - Because Goose collapses plain `ImageContent` tool results behind an expander and lets the model narrate around them, the MCP App renders the server-built markdown key table and PNG directly in the UI card, filtering out assistant-only instructions via `annotations.audience` (`yada/mcp_server/plot_app.py:236-264`).
3. **Model-bypassing writes in interactive Apps (`ui://yada/series-picker`, `ui://yada/report-manage`):**
   - Selecting series, editing dates/tags/notes, and deleting reports happen via App-proxied `tools/call` straight to `yada` — never round-tripping through an LLM turn where the model could silently drop one of $N$ `cache_id`s or reformat a date (`yada/mcp_server/series_picker_app.py:65-72`, `yada/mcp_server/report_manage_app.py:45-52`).

### Remaining Seams Where the Implementation Is Not Yet Fully Fail-Safe

1. **The PNG bytes still enter the model's vision context:** §5.4 envisioned the tool returning a tiny handle and `plot_app.py` fetching the PNG over a zero-token `tools/call` so pixels never reach the model. Today, `plot_report` (`yada/mcp_server/server.py:532-535`) and `plot_series` still return `ImageContent` directly in the tool result — costing vision tokens on subsequent turns and letting the model "read" (recall) unverified peaks off the image, requiring the prompt-level `NOTE` / `_NO_VALUES_NOTE` guardrails.
2. **The `plot` tool is a live escape hatch:** `yada/mcp_server/server.py:402-452` still exposes free-form `plot(request)` for user-supplied numbers. Nothing structurally stops Goose from routing a macro/market question there and feeding recalled numbers — only the tool description warns against it (fail-open).
3. **Prose around the chart is unconstrained:** The chart and key table are verified, but surrounding commentary relies on prompt discipline (and is currently undermined by the contradictory line at `yada/mcp_server/server.py:515`).
4. **Silent staleness is server-side failing open:** When `list_reports` or `open_create_report_view` displays stale snapshot/cache dates without flagging them ([yada/bugs.md](../yada/bugs.md)), the *server itself* presents outdated bounds as current truth — breaking the same trust invariant from the other side.

---

## 5. Systemic Architectural & Operational Tech Debt

1. **Database engine & lifecycle proliferation**:
   - `yada` calls `create_engine()` in **12 separate places** (8 active inside one MCP server process, each spinning up its own default 5+10 SQLAlchemy `QueuePool` — up to 120 connections from one process vs. Postgres's default 100 limit).
   - `meida` does the opposite extreme: every single MCP tool call instantiates a brand-new `httpx.AsyncClient` or a brand-new `sa.Engine` + full `pg_catalog` table reflection + `engine.dispose()`, and `list_stale()` loads all 11,042 Clio rows into Python memory despite having `idx_tss_expires_at` (`meida/mcp_server/timeseries_source.py:227-233`). `series_catalog.retrieval` also lacks a GIN index for its `@>` queries.
   - `yada` blocks the asyncio event loop with synchronous psycopg2 queries (`etf_tools`, `picker_tools`, `identity.bind` on every RPC) and matplotlib rendering.
2. **Notebook-vs-library inversion in `meida`**: **18,778 LOC** (2× the library) lives under `meida/notebooks/*/utils/`, forcing `meida/tests/notebook_modules.py` to dynamically load files via `importlib` + `sys.path` mutation (13 of 35 test files depend on it), leaving ~9,300 LOC of prediction-market code untested, and duplicating `xlsx.py` byte-for-byte between `clio/` and `clio_historical/`. Meanwhile `meida/mcp_server/responses/fbi.py` has bloated to 2,049 LOC with 3 divergent copies of the FBI filing rule across the repo.
3. **Copy-paste drift across MCP Apps**: `plot_app.py` (348 LOC), `series_picker_app.py` (633 LOC), and `report_manage_app.py` (1,157 LOC) duplicate the JSON-RPC bridge, `reportSize`, CSS theme tokens, and `callTool` helper as raw Python strings — directly causing bugs #5, #6, and #7 above.
4. **Half-finished migrations & leftover remnants**:
   - After deleting the LangGraph stack in `yada`, **8 unreachable modules (~1,932 LOC)** remain in `yada/apps/agentic/` (`document_loader_agent.py`, `forms.py`, `human_input_node.py`, `llm_filter_extractor.py`, `query_filters.py`, `pricing.py`, `prompt_mgr.py`, `utils.py`), plus dead `ChromaRAGAgent` graphs, dead `TimeSeriesReportPlotAgent`, `CachingTiingoTool` still named `Tiingo`, and `fred_subcategory` (58k Postgres rows / 1,286 LOC) with no MCP reader yet.
   - `navi/pyproject.toml:10-13` still declares `httpx`, `pydantic`, `python-dotenv`, and `curl_cffi` after `clients/` moved to `meida`.
   - `numpy.matrix` is still embedded in `navi/lib/models/{var,vecm,fbm}.py` and `navi/lib/data/impl/{var,vecm}.py`.
   - Canonical docs (`sefer/yada/architecture.md`, `sefer/meida/architecture.md`, `sefer/yada/data-store-etf.md`, `navi/CLAUDE.md`, `alef/CLAUDE.md`, `meida/README.md`, `yada/BACKLOG.md`) still carry superseded facts (29 vs 32 tools, `navi` owning clients, Chroma ETF, backtrader in `alef`) even where planning docs already recorded the corrections.

---

## 6. Evaluation of Claude's Performance

**Overall Grade: Strong B+ / A- for Architecture, Math & Forensics — B- for Finish-Through & Cross-Module Consistency.**

This is significantly stronger than typical LLM-authored codebases, largely because empirical verification was enforced throughout the collaboration.

### Where Claude Excelled

1. **Empirical, forensic root-cause analysis**: Probing live APIs (FRED, BLS, BIS, FBI, CDC), inspecting Goose's compiled `app.asar` bundle for exact MCP App wire rules, running an HTTP capture proxy (`ANTHROPIC_HOST`) to prove Goose hooks fail open, and calibrating Monte Carlo tests over hundreds of seeds rather than tuning to one seed.
2. **Pragmatic architectural restraint**: Repeatedly talking itself *out* of over-engineering once measured (deferring the concept registry, choosing stdlib SQLite FTS5 over embedding RAG for `sefer/brain/`, keeping ETF/FRED discovery in Postgres instead of Chroma, enforcing id-passing so LLMs cannot fabricate numbers).
3. **Institutional memory & candid commit hygiene**: Commit messages and `sefer` docs openly record mistakes (*"Repair the r2 assertion my bulk rewrite corrupted"*, *"correct the plot_report entry I under-fixed"*), preserve superseded reasoning, and distinguish measured counts from inferences.

### Five Recurring Failure Modes Visible in the Codebase

1. **Incomplete sibling propagation (the #1 pattern)**: Fixing a bug thoroughly in *one* place and missing its exact siblings — `ToolError` on 3 MCP errors but 0 of 7 vendor clients; `set(actuals)` in `get_arrests` but `max(len)` in `get_offenses`; `busy` + `rawOutput` + dark mode in `report_manage_app.py` but not `series_picker_app.py`/`plot_app.py`; `NOTE` added to `plot_report` while leaving contradictory line 515 in `summary`; dict handling fixed in `responses/bls.py` but broken in `responses/fred.py`; `series_detail` added to `_row()` but omitted from `ROW_KEYS`.
2. **Bolting onto existing hooks instead of isolating responsibilities**: Putting auth inside `RequestLogMiddleware` (making `YADA_MCP_LOG_REQUESTS=0` an auth bypass), stuffing 2,049 lines of statistical anomaly heuristics into `responses/fbi.py`, and duplicating `_conn()`/`create_engine()` in every new module instead of introducing one shared DB module.
3. **Copy-paste over small shared abstractions**: Especially visible in the 3 MCP App HTML/JS files, the 3 copies of FBI filing rules, and the 12 `create_engine` sites.
4. **Testing implementation internals instead of public boundaries (and skipping whole layers)**: `test_vocabulary_freshness.py` tested `rows()` instead of `resolve()`; `alef` built 14.7k lines of strong math tests while leaving `navi/lib/plots` at **0 tests** even right after fixing 8 plotting bugs; `yada/mcp_server/server.py` executes DB init at import time, breaking offline test collection.
5. **Append-only documentation & comment sprawl**: Writing rich new post-mortem docs and 80-line module docstrings while frequently forgetting to propagate updates back to canonical reference docs (`README.md`, `CLAUDE.md`, `architecture.md`, `BACKLOG.md`) — and occasionally skipping prior bug notes (e.g., implementing the exact per-call-site `_ensure_registry` workaround that [yada/bugs.md](../yada/bugs.md) warned against).

---

## 7. Highest-Leverage Next Moves

1. **Patch the 2 `yada` auth defects first** (separate auth middleware from `RequestLogMiddleware`, and gate auth on total `app_user` rows rather than `disabled_at IS NULL`) before exposing `yada` on the home server.
2. **Make `yada` server initialization lazy (`create_server()` or startup hook)** and centralize a single shared SQLAlchemy `Engine` in both `yada` and `meida`.
3. **Fix the quick high-impact bugs**: `ToolError` wrapping for `meida`'s 7 clients, `FbiClient.get_offenses` label filter, `cdc_query` `crude_only` + quarterly `year_end`, `yada` `server.py:515`, `ROW_KEYS` `'series_detail'`, `series_picker_app` `#all` + `busy`, `Vocabulary` cache invalidation, and a small shared JS/CSS base for the 3 MCP Apps.
4. **Add an Agg-backend smoke test suite for `navi/lib/plots`** in `alef/tests/` and fix the 6 guaranteed plot crashes.
5. **Run a dedicated sweep & prune pass**: delete the 8 orphaned `apps/agentic/` modules, drop the 4 unused deps from `navi/pyproject.toml`, promote stable `meida/notebooks/*/utils/` pipelines into a real package, and reconcile stale canonical docs.
