# yada — todo

---

## 1. A dark plot style

**Deferred 2026-10-11.** Goose is set to the **light** theme for now, which sidesteps both this
and the palette bug in §5.4 of `yada-mcp-migration-plan.md`. Theme support comes after a dark
style exists — the style is the hard part, the plumbing is not.

### What exists

navi ships two house styles (`navi/lib/config.py:21-22`), differing only in text size:

| style | for |
| --- | --- |
| `gly.fish.mplstyle` | notebooks, interactive display |
| `gly.fish-web.mplstyle` | PNG for embedding, where text must stay legible at fixed size |

Both are light: `figure.facecolor: white`, `axes.facecolor: white`, `grid.color: e0e0e0`, and a
12-colour cycle beginning `0067C4` (blue), `FF9500` (orange), `5600C9` (violet).

yada's three plot agents apply the web style **once, at construction**
(`bar_chart_agent.py:69`, `time_series_plot_agent.py:129`,
`time_series_report_plot_agent.py:321`).

### Why the obvious approaches are wrong

Two suggestions came from Goose's own agent. Both have problems worth recording, because they
are the approaches anyone would reach for first.

**`pyplot.style.use('dark_background')` at module level in navi** — discards the house style
entirely: the 12-colour cycle, the web text sizing, the grid treatment. It is also a global
mutation in a library that meida, alef and every notebook import, and a module-level side
effect at that.

**`pyplot.style.use(...)` per request, inside the tool** — `style.use` writes process-global
`rcParams`. The MCP server handles concurrent requests, so two overlapping plots would race and
one would render in the other's theme. Non-deterministic and very hard to reproduce.

### The shape to aim for

1. **A third style sheet**, `gly.fish-web-dark.mplstyle`, sitting beside the other two. Same
   structure, dark values. This is the actual design work: the light cycle does not invert —
   `0067C4` on a dark ground is poor contrast, so the cycle needs picking for luminance against
   dark, not flipping.
2. **Scope the application, do not mutate globally.** `pyplot.style.context(...)` around figure
   creation, or pass the style into the figure. Note even `style.context` is not safe across
   concurrent `await`s in one process, since `rcParams` is global — so either serialise plot
   rendering or set the style on the figure itself.
3. **Only then** thread a `theme` argument through the MCP tools. Default it to the host's
   `hostContext.theme` once that is trustworthy — see the caveat below.

### How the theme reaches the tool

**Only an App can know it.** `hostContext` is delivered to the app at `ui/initialize`; a plain
tool result has no view of the client's appearance. So `plot(request, theme=...)` called
directly by the model would depend on the model guessing — unreliable, and it spends tokens
carrying a UI setting.

In the App design (`yada-mcp-migration-plan.md` §5.4) the path already exists:

```text
Goose  --ui/initialize-->  app (reads hostContext.theme)
app    --tools/call-->     plot(request, theme="dark")      # zero-token, no model turn
```

The theme travels client → app → tool and never enters the model's context. This is a third
argument for the App path, alongside display control and keeping image bytes out of context.

**Trust `theme`, not the variables.** Verified on the probe: Goose reported `theme=dark`
correctly while Goose was in dark mode — that field is accurate. What was wrong was
`hostContext.styles.variables`, which carried **light-palette values** alongside it
(`--color-background-primary` at luminance 1.00). So:

| field | trustworthy |
| --- | --- |
| `hostContext.theme` | **yes** — use it to select the style file |
| `hostContext.styles.variables` | **no** — do not derive plot colours from it |

The style-file approach avoids the broken half entirely: the app reports *which* theme, and
navi's style sheet decides *what the colours are*.

### Related

Bar charts render at `dpi=300` (`navi/lib/plots/dash/curve.py:348,402`) while every other plot
function uses matplotlib's default 100 — 2529×1967 against 1000×600, ~8× the pixels for the same
information. Only `bar` and `multibar` do this; `fbar` and `positive_negative_bar` do not, which
suggests it was never a deliberate policy. It costs real bytes now that images cross the wire as
base64. Worth fixing in the same pass as the dark style, since both are edits to the same file.

---

## 2. Moving prod to the new server splits the stores from the database

**Noted 2026-10-25.** A dedicated always-on server is on order, expected around 2026-12. Prod
moves there with the database; dev stays on the laptop and reaches that database over the
network (see `meida-todo.md` §4 for the connection shape).

The Postgres half is routine. The problem is what does **not** live in Postgres:

| | size | moves how |
| --- | --- | --- |
| `.db/github` | 11 GB | copy, or re-index on the new host |
| `.db/fred` | 2.4 GB | copy, or re-fetch |
| `.db/etf` | 1.3 GB | copy, or re-fetch |
| `.db/research_library` | 120 MB | copy, or re-index |
| `.repos` | 3.2 GB | re-clone — it is a git mirror, so this is free |

### The hazard: the vocabulary describes a store it cannot see

`document_vocabulary_combination` is derived by scanning a **local** Chroma directory, and
after the move it is written to a database on **another machine**. Nothing ties a row to the
filesystem that produced it, so two machines with different `.db` contents can write vocabulary
into databases on one host, and each serves whatever it finds.

The hazard is that the **store and its vocabulary can move independently**. A store copied
without a rebuild leaves prod resolving against a stale vocabulary; rows written from a machine
whose store differs leave it resolving against values its Chroma has never held. Either way a
filter resolves cleanly and the search returns nothing, with nothing to say why.

Rebuilding on prod after every copy (below) removes the first case by construction and the
second by never copying rows at all. `is_stale` remains the backstop for the one thing left —
a copy whose rebuild was skipped — and it is cheap: one check per process on first resolution,
3.8 s on github and 69 ms on the library.

### Decided: copy the store, rebuild the vocabulary, build in dev

**2026-10-25.** Copy the stores to prod initially, keep loading in dev, and re-copy. Rebuild
on prod only when that becomes tedious.

This lasts longer than the 15 GB suggests, because size and change-rate run opposite ways:

| store | size | changes |
| --- | --- | --- |
| `research_library` | 120 MB | often — every document added |
| `etf` | 1.3 GB | on refresh |
| `fred` | 2.4 GB | on refresh |
| `github` | 11 GB | rarely — only on re-index |

So **copy per store, never the whole `.db`**. The one touched most is 1% of the total.

Three things the file layout dictates. A store is two monolithic files —
`chroma.sqlite3` (6.6 GB for github) and the HNSW `data_level0.bin` (4.5 GB) — so rsync's
delta pass saves little and each sync should be budgeted as a full transfer. Nothing may hold
the store open during the copy, or the SQLite file tears; stop the prod server first. And
`.repos` (3.2 GB) is a git mirror, so re-clone it rather than copying.

**Rebuild the vocabulary on prod after the copy; do not copy the rows.** Copying a
byte-identical store does yield an identical vocabulary, so dumping the rows would work — but
it leaves two artifacts to keep paired, and pairing is the thing that breaks. Deriving the
vocabulary where it is read makes divergence *unrepresentable* rather than merely detectable,
and it holds however the store arrived: copied, rsynced, rebuilt, or restored from backup.

Verified 2026-10-25, with no API keys set at all — the builder opens the collection without an
embedding function, so `.get()` never embeds and prod needs no credentials to do this:

| store | changes | rebuild |
| --- | --- | --- |
| `research_library` | often | **0.5 s** |
| `github` | rarely | 36.5 s |

The cost falls the right way round: the expensive rebuild belongs to the store that almost
never changes.

This also collapses the special case. The rule is **"after a store changes, rebuild its
vocabulary"** — identical in dev and prod, whether the change came from a load or a copy. Prod then
needs no copy procedure of its own, only the same rule.

**Wired 2026-10-31.** The loaders now rebuild after every write, and `is_stale` runs as the
backstop at first use — which is the case a copy produces. Two things the wiring turned up
that this section assumed away: the rows were cached *once per process*, so a rebuild in the
loader's process never reached the server's, and `rows` now revalidates against `built_at`;
and `rebuild`'s own chromadb client does see writes made through langchain in the same
process, which the copy-then-rebuild plan depends on.

**The signal to stop copying is frequency, not size** — and more sharply, the day prod needs
to accept a write of its own. While every load happens in dev, copy is strictly simpler than
keeping two stores independently correct.

### The embedding switch now needs its own pass

Copying means the stores are not rebuilt on arrival, so moving
`text-embedding-ada-002` → `text-embedding-3-small` ($8.30 → $1.66) no longer rides along for
free. Do it in dev as its own change and let the copy carry it to prod — which is the same
procedure as any other load, so it costs nothing extra beyond the one rebuild.

### Watch for, but do not pre-solve

A locally-hosted model is wanted on the new machine eventually. Chat models slot into
`llm_factory` behind the existing provider switches. **Embeddings do not** — the vector store is
tied to the model that wrote it, so changing the embedding model is a full re-index of all four
stores, not a configuration change. That makes it another reason to settle the embedding choice
at move time rather than after.

---

## 3. The plot refactor

**Deferred 2026-10-31.** Finish moving the remaining agents over to MCP first, then come
back to this. Recorded now because the reason it is deferred is also the reason it would be
easy to get wrong later: the plot path already answered the §5.6 router question by default,
and a default is harder to notice than an open question.

### What is actually there

`plot` is a router behind a tool. `mcp_server/server.py:242` delegates straight to
`PlotAgent`, which owns no tools of its own and only dispatches between `BarChartAgent`
(2 plot tools) and `TimeSeriesPlotAgent` (6). So §5.6's choice — collapse the four routers
into the client's routing, or keep them as agent-backed MCP tools — was settled for this
path by porting the router unchanged, not by deciding anything.

`plot_report` is the opposite shape, and the right one: an id in, a server-rendered image
out, zero LLM below the tool.

The cost of the first shape is visible in `plot`'s own description, which has to warn the
model away from its own tool:

> this charts whatever it is given — it does not look anything up, and the result carries no
> provenance

That is the §5.3 id-passing exception written into user-facing text. `plot` takes values from
the model and draws them, and nothing downstream can tell a fetched series from an invented
one. The Tennessee incident of §5.2 is this tool's failure mode, not the chain's.

### The test to decide by

Does the router encode a **sequence** that should not be improvised, or only a **dispatch**?
Dispatch is what the client-side agent does better — it has the whole thread, a stronger
model, and the option to ask a follow-up, none of which a single-shot classifier had.

| router | what it owns | leaning |
| --- | --- | --- |
| `PlotAgent` | dispatch between bar and time-series | **collapse** — pure dispatch, deletes code |
| `TimeSeriesReportAgent` | report CRUD *and* delegation of report plotting | **split** — the CRUD is tools, the delegation is dispatch |

`TimeSeriesReportPlotAgent` is the one to look at hardest. If a report plot means batch into
groups of ≤5 → pick plot type from units → render, in that order, with each step feeding the
next, that is a sequence and belongs in code. Letting a model re-derive the order on every
call is how reports come back silently different run to run. It already runs with zero LLM
(`time_series_report_plot_agent.py:141`), so the sequence is in code today — the task is to
keep it there, not to create it.

### What rides along in the same pass

Three items already queued against the same files, cheaper done together than apart:

1. **The plot App** — §5.5 step 2 of `yada-mcp-migration-plan.md`. Wrapping the chart in a
   `ui://` resource is what keeps image bytes out of the model's context, and it is also the
   only path by which `theme` can reach the tool at all (§1 above).
2. **The dark style** — §1 above. The style sheet is the design work; the plumbing arrives
   with the App.
3. **Bar-chart dpi** — §1, "Related". `bar` and `multibar` render at `dpi=300` against
   matplotlib's default 100 for every other plot function, ~8× the pixels for the same
   information, now paid in base64 across the wire.

### Not to be confused with

This is the *shape* of the plot path. The replacement of the `<img>` payloads and the custom
web UI is §5.4 and happens regardless. This item is about which agents survive underneath.

---

## 4. Showing LangSmith cost in Goose

**Raised 2026-11-01.** The web UI already displays per-request tokens and cost. The question
is how to carry that to Goose, and the answer is not "port the existing code" — the mechanism
it uses does not exist over MCP.

### What exists

`api/main.py:253-282` (and again at `:389` for the report path):

1. Yield the `result` SSE event immediately — the comment is explicit, *"do not block on
   LangSmith"*.
2. Then poll `client.read_run(root_run_id)` up to **8 times at 1 s intervals**, waiting for
   LangSmith to finish ingesting the root run, which aggregates every subagent.
3. Yield a **second** SSE event, `meta`, carrying `input_tokens`, `output_tokens`,
   `total_tokens`, `cost_usd` and `trace_url`.

`run.total_cost` is LangSmith's own figure; `estimate_cost` (`apps/agentic/core/pricing.py`)
is the local fallback when it has not been computed yet.

### Why it does not port

**The web UI can send a second message. A tool call cannot.** SSE is a stream, so the answer
goes out at once and the cost arrives up to 8 s later on the same connection. An MCP
`tools/call` is request/response: it returns once, and there is no channel to revise it. Every
option below is a way around that one fact.

| option | latency | shows | verdict |
| --- | --- | --- | --- |
| block the tool on the poll | **+1–8 s** | LangSmith's own figure | no — the search itself is ~3 s |
| local estimate in result `_meta` | none | `estimate_cost` from token usage | **start here** |
| `trace_url` in `_meta` | none | a link, not a number | **do this regardless** — it costs nothing and is always right |
| an MCP App (`ui://`) | none | LangSmith's figure, filled in late | the only path to the authoritative number |
| a `show_cost()` tool | a model turn | either | last resort; the model must decide to call it |

**Recommended:** local estimate plus `trace_url` in `_meta` now, the App later. This is a
fourth argument for the App path in `yada-mcp-migration-plan.md` §5.4, alongside display
control, keeping image bytes out of context, and `theme` (§1 above) — an App has a second
message where a tool does not, so it can poll and update itself.

### What Goose already shows, and what that implies

**Goose displays a running session total**, not a per-request figure. Two consequences,
both of which cut against the obvious design:

1. **The labelling problem is gone.** The earlier worry here was that a cost shown in
   Goose would be read as the whole cost when it covers only yada's server-side calls.
   But Goose is already showing its own total beside it, so a yada figure is *additive* —
   the two together are the real number, and neither is pretending to be it.
2. **Per-call cost is the wrong granularity.** A line of cost appended to each tool result
   is noisy and does not sum where anyone can see it. What is wanted is a **running
   backend total** that reads alongside Goose's, so the two can be added by eye.

That makes the mechanism a per-connection accumulator rather than a per-call
measurement: add each call's cost to a total keyed by the MCP session, and report the
total, not the increment. Streamable-http carries a session id, so the key exists.

### The timing problem disappears for a running total

Per-call cost does not need LangSmith at all. The token usage is already in the LangChain
response, and `estimate_cost` turns it into dollars locally — no ingest wait, no 8 s
poll. LangSmith stays what it is good for: the aggregate and the audit trail, reachable
by `trace_url`.

One blocker, and it is small. `chroma_rag_agent.py:177` builds the ranker with
`scoring_llm_model().with_structured_output(ChunkRanking)`, which returns the parsed
object and **throws the `AIMessage` away** — so `usage_metadata` is lost today. The fix
is `include_raw=True` and unwrapping `["parsed"]`, which also hands back `["raw"]` with
the token counts on it.

### Open question before building

**Verify Goose renders custom `_meta`.** Its own docs cover `_meta.ui.resourceUri`, which
it certainly reads, but that is a field it looks for by name — not evidence that arbitrary
keys are displayed. One client is already on record silently dropping custom `_meta` from
tool results. If Goose does not show it, the only reliable channels are the result **text**
(certain, ~20 tokens a call) and the **App** (full control). One probe settles it.

### Defect found while looking — fixed 2026-11-01 (`3a578ed`)

`AGENT_LLM_MODEL=claude-opus-4-8` was not in the pricing table at all, so `estimate_cost`
returned `None` for the model doing nearly all the work, silently. Two prices that *were*
present were also wrong: `claude-opus-4-6` carried 15.00/75.00 against a real 5.00/25.00,
and `claude-haiku-4-5` carried 0.80/4.00 against 1.00/5.00 — and that one is
`SCORING_LLM_MODEL`, so **every ranker cost reported before today was about 20% low**.

Fixed, with the Claude 4 and 5 families added, a once-per-model warning when a price is
missing, and `unpriced_models()` plus a test that reads the configured models and asserts
they are priced. The failure here was never a wrong formula — it was a table going stale
by sitting still while the configured model changed around it.

### Decided: session-scoped, not monthly

**2026-11-01.** The total reported to Goose resets with the connection. It is not a
monthly figure, and the server should not try to keep one.

Two separate numbers, and only one belongs here:

| | lifetime | where it lives |
| --- | --- | --- |
| the figure shown beside Goose's | the connection | an in-process accumulator |
| monthly spend | the billing month | LangSmith, and the provider's billing page |

**Why not monthly in the server.** The displayed figure exists to be added to Goose's by
eye, and Goose's resets with its session — a monthly total summed with a session total is
not a number of anything. Beyond that, an in-memory monthly counter cannot survive the
restarts this server gets during development, so it would silently under-report; making it
survive means persisting to Postgres, which duplicates what LangSmith already stores with
real time-range queries behind it.

**Label it `since connect`, not `this session`.** yada can only observe its own MCP
connection. If Goose holds one connection across several conversations, yada's total keeps
climbing while Goose's resets, and the two quietly stop being addable. Naming the actual
measurement keeps that honest, and reporting the increment next to it makes any divergence
visible rather than silent:

```text
yada backend: $0.0043 this call, $0.0871 since connect
```

Worth one probe when this is picked up: whether Goose opens a fresh MCP connection per
conversation. If it does, `since connect` and the session coincide and nothing is lost.

---

## 5. Discovery must write to a database, not to files

**Raised 2026-11-01.** Every catalogue in this project reaches its database the same way:
a discovery pass writes YAML, and a loader reads the YAML back. The file in the middle
earns nothing and loses things. Discovery should write to the owning app's database
directly, and the app that owns the database should be its only writer.

### What the file hand-off actually cost

Measured on the FRED export while building `fred_series`:

| fact | value |
| --- | --- |
| YAML on disk | `yada/clients/fred/{series,categories}/`, 13 files each, **207 MB** |
| tracked by git | **0 files** — `.gitignore:10` ignores `clients/fred/` |
| last written | **2026-01-04** — ten months stale, with no symptom |
| what regenerates it | **nothing in the repo**; `clients/bin/fred.py` only *consumes* it |
| silently absent from Chroma | `fred_international_countries_32264.yaml`, **80 MB**, 39% of the corpus, ~61,800 series |

The 80 MB miss is the whole argument. A file hand-off has no transaction, no row count and
no `built_at`, so a load that skips its largest input looks exactly like a load that
succeeded. The vocabulary then answered "no such value" for 61,800 series that exist. A
direct write either commits or raises.

### This is already built, in the right place, in meida

`meida/CLAUDE.md` states it owns "the vendor data clients (`clients/`)" and "builds the
metadata catalogs (FRED, Tiingo, BLS, BIS)". It has the schema and the tools:

- **`series_catalog`** (`alembic/versions/8f31c0a4e7d2`) — `source`, `series_id`,
  `dataset_id`, **`concept`**, `title`, `description`, `units`, `frequency`, `is_active`,
  **`facets`** JSONB, **`retrieval`** JSONB, `observation_start/end`, unique on
  `(source, series_id)`.
- **`db_import/load_catalog.py`** — upsert preserving `catalog_id`/`created_at`, prunes
  orphans, and guards description loss with `DescriptionLossError`.
- **Three MCP tools** — `series_catalog_search`, `series_catalog_entry`,
  `series_catalog_concepts`.

`source` defaults to `"cdc"` because CDC is the only source loaded.

### But the pattern was built for sources with no API, and FRED has one

**Corrected 2026-11-01.** `series_catalog` exists for data assembled from downloaded PDFs
and spreadsheets — CDC WONDER/NVSR, Clio-Infra, voteview — which cannot be enumerated at
all. FRED can: `fred_category_children` and `fred_category_series` already walk its tree
live. So FRED is not the case the pattern was built for, and whether it should reuse it is
a real question rather than a relocation.

Measured on the 13,967 rows actually loaded:

| | meida's catalogue | FRED |
| --- | --- | --- |
| rows | 13,967 (clio 11,042, cdc 2,526) | **184,953** — 13x the whole catalogue |
| `concept` | **primary**, from source table columns; 86 + 13 values | **does not exist** |
| `facets` | **primary**; `state`, `sex`, `race`, `country`, `kind` | **does not exist** |
| `title` | **derived** — `"alcohol binge (state=MA, sex=male, crude)"` | **primary** — FRED's prose, 133,163 distinct |
| `series_id` | **constructed** — `cdc/alcohol_binge/hksd-2xuw/state=ma/sex=male/crude` | FRED's own opaque id |
| `description` | **121 distinct of 13,967 — 0.9%** | `notes`, 28.8% distinct, 80.7% shared |

**The direction of dependency is inverted.** In meida's catalogue concept and facets are
primary and the title is rendered from them, which is why facet filtering works and why
the description can be boilerplate. In FRED the prose is primary and concept and facets
would have to be recovered *from* it — and lexical recovery was measured and fails: a
trailing-geography rule collapses 184,953 series to only 72,281 topics, 82.4% of them
singletons, with a "place" vocabulary that fills up with `2 to 30 Days, All Commercial
Banks (DISCONTINUED)`.

So the honest reading: FRED fits the `retrieval` half of the pattern exactly, and the
`concept`/`facets` half not at all without manufacturing them.

**Which reframes the topic layer.** Clustering plus LLM naming (~$0.36 one-time, measured;
three of four conceptual queries to first place) is not a search nicety bolted onto FRED —
it is the adapter that produces the `concept` column FRED lacks and CDC got for free from
structured sources. If FRED is to reuse this pattern, that is the step that makes it
possible, and both repos then share one search surface instead of two.

**The gap it would close.** meida's FRED tools tree-walk one category at a time; nothing
searches across FRED at all. That is the same "takes ids rather than listing" problem
`series_catalog` was built to solve, arrived at from the other direction.

### Decided: FRED-specific now, generalised when the others come over

**Decided 2026-11-01 (user).** Build something specific to FRED rather than bending it into
`series_catalog`. BLS, BIS and CDC Socrata are also API sources and will follow a similar
route; **FRED gets updated when they are brought over**, not before. `series_catalog` keeps
the file-derived sources — CDC NVSR, CDC WONDER, Clio-Infra, voteview.

**What the four genuinely share is the contract, not the schema.** Each has a catalog whose
metadata carries the information needed to retrieve the data. Beneath that they are
architected very differently, and the differences do not reduce to API versus files — CDC
Socrata is an API and **2,346 of its series are already in `series_catalog`** with full
facets.

meida already separates these two levels. The `retrieval` block is the uniform part — a row
says which tool fetches it and with what arguments — while its *content* differs completely
by source: `{'tool': 'cdc_series_data', 'concept': …, 'facets': {…}}` for live Socrata
against `{'tool': 'timeseries_source_data', 'source': 'clio', …}` for a stored one. Same
contract, unrelated shapes. That is the part worth standardising across FRED, BLS, BIS and
Socrata; the catalog behind it can be shaped by whatever metadata each source actually
publishes.

**Where they diverge is discovery** — what makes a series findable once catalogued:

| source | fetched | discovery metadata | shares `series_catalog`'s shape |
| --- | --- | --- | --- |
| BIS | API (SDMX) | **native** — `BisSeries.dimensions: Dict[str,str]`, with `codelists` declaring the allowed values per dimension | fits as-is |
| CDC Socrata | API | dataset columns — `state`, `sex`, `race`, `rate_type` | **already loaded**, 2,346 rows |
| CDC NVSR / WONDER / clio / voteview | spreadsheets, PDFs | the sheet's own columns | the case it was built for |
| BLS | API | **partial** — `Catalog` gives `survey_name`, `seasonality`, `measure_data_type`; the rest is positionally encoded in the series id and needs a per-survey decoder | partial |
| **FRED** | API | **nothing** — prose titles only | **does not fit** |

**So FRED is the hardest of the four on discovery, not the template for them.** BIS would
drop into `series_catalog`'s shape today with no derivation at all. That does not argue for
one table — it argues that a shared *retrieval* contract plus per-source catalogs is the
thing to generalise, and that FRED's catalog needs a discovery layer the others get for
free. Worth settling which of the two is being standardised before FRED is revisited.

**It also converged on the same conclusions this session reached independently for FRED.**
`series_catalog_concepts` is described as "the coarse map to pick a concept before
searching within it" — the two-level topic browse measured in
`yada-fred-etf-postgres-design.md`. And `series_catalog_search` already warns:
*"Descriptions are shared across series that differ only by facet value, so filter on
facets rather than trying to pick a series out by its prose."* Measured on FRED: **80.7%
of series share their `notes` with another series**, 19,332 of them sharing one identical
sentence. Same finding, reached twice, from two directions.

### Superseded: "the FRED catalogue is in the wrong repo"

**Reversed 2026-11-15 by the decision below.** Kept because the reasoning was sound on the
premise it had, and the premise is the thing that changed: this section treats the download
as a vendor mirror, which is the one thing it is not.

`b9f7ff6` built `fred_series`, `fred_category`, `fred_series_category` and
`fred_frequency_class` in **yada's** database, with yada as the writer. That duplicates
`series_catalog` and makes yada a writer of data meida owns. The schema work holds up —
`frequency_class`, the per-class currency cutoffs, the period-overlap predicate — but it
should land as columns and facets on `series_catalog`, reached over MCP, not as four
yada-local tables.

Nothing is lost by leaving it in place meanwhile: it is behind no tool yet, and the Chroma
`fred` store still serves `FredDataInfoAgent` — and, less obviously,
`series_metadata.catalog_metadata("fred", ...)`, which copies four fields out of Chroma into
every FRED cache row. That second consumer means retiring Chroma is a cutover, not an agent
swap; the order is in [data-store-fred.md](data-store-fred.md).

### Decided: yada owns the download, because presentation drives it

**Decided 2026-11-15 (user).** yada owns the FRED download *and* the derived layer. meida
keeps the FRED MCP APIs, and **no meida code changes are needed**. This reverses the section
above.

**The reason is coupling, not territory.** Requirements developed for the presentation are
changing what gets downloaded, so the download has to sit with the thing that knows those
requirements. The architecture also moved underneath the earlier argument: the download is
now step one of building the **FRED document store**, which is unambiguously yada's, rather
than a second copy of meida's catalogue. Automation is what did it — what was a manual
export is now a paced, resumable, reconciled pull, and the derived tree on top of it goes
beyond the original design by design.

The evidence is the week's own changes. Every one of these was driven by what a presentation
needs, and none by what FRED has:

| change | the presentation requirement behind it |
| --- | --- |
| `page_limit` removed (0012) | a browsable catalogue cannot have concept-shaped holes — the cap kept `DEU*` and dropped `LFU*`, `NGDP*`, `PRC*` whole |
| the derived tree exists at all | FRED's taxonomy bottoms out above browsable size: 206 categories hold 500+ series directly, the largest 53,187 |
| `concepts` | search needs a vocabulary bridge: `joblessness` reaches 1,767 derived nodes and **zero** of 854,318 raw titles |
| `currently_relevant` | a flat date cutoff keeps 0.3% of annual series against the per-class rule's 73.7% — a filter that would quietly mislead |
| the facet finding (§4.5 of the procedure) | a parent whose children cannot be told apart is **only** a defect if something reads it |

The last row is the clearest case: that defect is invisible from the data side, was found by
browsing the built tree, and its fix reaches back into how the tree is constructed. Under the
earlier ownership it would have had to cross a repo boundary to change anything.

**The missing consumer, which this also explains.** Nothing in `apps/`, `mcp_server/` or
`api/` imports `fred_discovery`, `fred_catalogue` or `fred_subcategory`, and the reason is
not that the catalogue is unwanted — it is that `FREDChromaDocumentLoader` still reads the
YAML export from `clients/fred/` (`FRED_LOCAL_PATH`). The Postgres work replaced the
*download* and nothing replaced the *document-store build*, which is why the Chroma `fred`
store covers 123,119 series against Postgres's 854,318. **Re-pointing that loader at Postgres
is the work that closes the loop**, and it comes in two sizes:

1. **Rebuild the Chroma `fred` collection from Postgres** instead of YAML. Both existing
   consumers keep working untouched. Small and safe.
2. **Replace Chroma `fred` with Postgres-backed search plus MCP tools.** This is the cutover,
   and `catalog_metadata("fred", ...)` is why — it is not an agent, so it is easy to miss.

**Three things that follow, and should be treated as rules rather than current facts:**

- **Keep `fred_category_scan`'s reconciliation strict.** It is what makes a volatile download
  safe: every change either reconciles or reports a fault, and since 0012 no column can
  record a gap as intentional. The contract is load-bearing *because* the download now moves.
- **meida must not depend on yada's FRED schema.** If presentation drives these tables they
  will keep moving, and a consumer across the repo boundary would turn every UI requirement
  back into the cross-repo negotiation this decision removes.
- **These tables are presentation-shaped, not a neutral vendor mirror.** That is a chosen
  cost: if meida ever wants a catalogue, this is not one it can adopt as-is. Recorded here so
  it is not rediscovered later as a defect.

**Settled 2026-11-15 (user): meida owns the FRED *interface* API, not the FRED *document*
API.** Generalised, because it has to decide BIS/BLS/FBI too:

> Whoever wraps the vendor owns the interface API. Whoever built the corpus owns the
> document API over it.

So `search_fred` / `describe_fred` go on **yada's** MCP server. The worry that it would be
*heard* as a FRED API is answered by a mechanical test rather than a principle: across
meida's 32 tools the FRED namespace and the search verb do not intersect.

| | meida | yada |
|---|---|---|
| verb | `category_children`, `category_series`, `release_series`, `series_info`, `series_observations`, `series_updates` | `search_fred`, `describe_fred` |
| reads | FRED's API | what yada built |

meida's only search tool is `series_catalog_search`, and `series_catalog` holds no FRED —
checked live, it returns cdc/clio/fbi rows. So `search_*` is free in the FRED namespace and
the name cannot collide with anything meida publishes now.

The name keeps the source word rather than taking a content word as `search_code` does.
That convention does not reach this case: `search_code` is named for content *because* its
store is named for its source (`GITHUB_DB_NAME = "github"`). FRED has no store and no Chroma
collection any more — it has Postgres tables — so there is no second name to be consistent
with, and `search_fred` keeps the yada/meida pairing legible.

**The split spans two servers and that is fine.** Goose searches on yada and fetches on
meida. The `series_catalog` retrieval-block pattern already closes that seam: every row
names the tool that fetches it, so `search_fred` rows naming `fred_series_observations`
compose the two servers with no coordination.

**Pending:** a todo on the meida side recording this, once the design is clear. The user's
read is that no meida code changes are needed; the todo is a record, not work.

### New requirement: meida exposes its data over MCP, not files

**Raised 2026-11-15 (user).** meida should expose **all** of its data through MCP rather
than through files beside its notebooks. The user will make the meida-side changes; this
subsection is the measured inventory so the requirement is clear before that starts, and so
the blast radius is known rather than guessed.

**The rule it overturns** is stated outright in meida's own docs
(`sefer/meida/api/fbi.md`):

> The catalog is **not** loaded into `series_catalog` and is not meant to be: a live API
> source keeps its catalog as files for the document store, and Postgres holds only the
> sources whose observations are stored.

So the current split is deliberate — stored observations in Postgres, live-API catalogues in
files — not an accident to be tidied up.

#### Where each source stands

| Source | Observations | Catalogue | Fully on MCP? |
| --- | --- | --- | --- |
| CDC Socrata | live, 6 tools | `series_catalog`, 2,346 rows | **yes** |
| CDC WONDER | stored, 9 series | `series_catalog` | **yes** |
| CDC NVSR | stored, 171 series | `series_catalog` | **yes** |
| Clio-Infra | stored, 11,042 | `series_catalog`, 11,042 | **yes** |
| Clio-Infra historical | stored, 391 | `series_catalog`, 391 | **yes** |
| Voteview | stored, 8 | `series_catalog`, 8 | **yes** |
| FRED | live, 7 tools | **files**, 206 MB / 220,401 series | observations only |
| BLS | live, 5 tools | **files**, 148 MB / 288,085 series | observations only |
| BIS | live, 3 tools | **files**, 18 MB / 26,902 series | observations only |
| FBI | live, 3 tools | **files**, 3,886 entries | observations only |
| Tiingo | live, 2 tools | **none at all** | observations only |

`series_catalog` holds 13,967 rows and `time_series_source` 11,621 series. Every catalogue
row carries a `retrieval` block naming its fetch tool, which is what lets one listing span
the live and stored routes.

**So the work is four catalogues, not eleven sources** — and clio, clio_historical and
voteview are already done. Voteview is the proof case: it "needed **no server code** at all,
no client module and no `source`-specific branch." The files under `notebooks/*/data/` for
those three are raw acquisition artefacts, not a serving path.

#### The four, ranked by what is actually in the way

1. **BIS — easiest; pure re-wiring.** `export_bis_catalog()` makes exactly three calls and
   each already has a matching MCP tool with matching arguments: `get_dataflows()` →
   `bis_dataflows`, `get_datastructure()` → `bis_datastructure`, and `get_data(flow, "all")`
   → `bis_series_data`, whose `key` parameter *defaults to* `"all"`. Using `BisClient`
   directly was a choice, not a necessity. That it is REPL-only (no notebook calls it) makes
   this *smaller*, not larger — there is no caller to migrate.
2. **FBI — blocked, but by something named.** The catalogue is built from `FbiClient`,
   mirroring its three MCP tools, and `db_import.load_catalog.load(DATA_DIR, "fbi")` would
   work today because the loader is source-generic. What blocks it is that loading now would
   **silently discard the five measured fields** the 2,736 arrest entries carry — the subject
   of `sefer/meida/series-catalog-quality-fields.md`.
3. **BLS — genuinely hard, and the only structural case.** The BLS API **cannot enumerate
   series** (25 "popular" per survey, no coverage dates, no index bases), so the flat-file
   pipeline cannot be replaced by MCP — only re-pointed at a different destination. Note the
   survey layer *is* already on MCP (`bls_all_surveys`, `bls_survey_info`), but the catalogue
   does not use it: `survey.yaml` joins `overview.txt` with per-survey `.series` stats and the
   fetch manifest, because the MCP version carries two fields where the catalogue needs ten.
   **Designed 2026-11-22, then deferred** — see
   [../planning/bls-catalogue-over-mcp.md](../planning/bls-catalogue-over-mcp.md) for the measured inventory, the
   two-tool contract and why `series_catalog` is the wrong target. Deferred until FRED is
   working over yada's MCP and the other stores have been worked through.
4. **FRED — superseded, not migrated.** meida's catalogue is 220,401 series in 944 categories
   and deliberately partial, skipping `27281 States`, `32071 Federal Reserve Districts` and
   `32233 Freddie Mac Regions`. Its named consumer is **yada's `fred_document_loader`**. yada's
   own catalogue is 854,318 series across 5,201 categories and includes exactly those skipped
   branches, so meida's FRED export is obsolete rather than pending — 206 MB of the ~400 MB
   comes off the board.

That leaves roughly **319k rows** (BLS 288,085 + BIS 26,902 + FBI 3,886) against
`series_catalog`'s current 13,967.

#### One convention, three sources

In BLS, BIS and FBI alike the *notebook helpers* call MCP and the *exporters* call the vendor
client directly. BLS states the reason: `fetch_popular_ids` "uses the BLS API **directly (not
the MCP server)**, so it fits the otherwise offline generation flow." That is a single
deliberate convention, not three oversights, so the requirement should say explicitly that it
overrides it — and what replaces the offline property, since a 75-minute gentle pull against
`download.bls.gov` was built to run without the MCP server up.

#### A contradiction already inside meida's docs

Both of these are in `sefer/meida/series-catalog.md`, and they cannot both stand:

- `series_catalog` is "deliberately **not** CDC-specific … so the BIS and BLS catalogs can
  load here later **without a migration**."
- "some catalogues **would not fit it anyway** — BLS alone is 288,085 series."

Nothing measured sits behind "would not fit"; it reads as a volume intuition, and 288k rows
is unremarkable for Postgres. The real question is shape, not size: whether `series_catalog`
suits BLS's per-survey `catalog.additional_fields` (the key set varies by survey) and BIS's
SDMX dimensions. Answer that before writing the meida requirement.

#### Open, and worth deciding explicitly

- **Transport for a bulk catalogue — a BLS problem, not a general one.** A document-store
  build wants the whole corpus, and 288,085 BLS series through MCP tool calls is an awkward
  shape: it needs either a resumable paginated cursor (what `fred_category_scan` exists to
  make safe for FRED) or a bulk-export tool returning a location, which is a file again, just
  one meida controls. **Deferred 2026-11-15 (user): settle it when BLS is taken up.** It does
  not block BIS or FBI — at 26,902 and 3,886 entries, ordinary pagination is unremarkable, and
  nothing else in the requirement depends on the answer. Order the work BIS → FBI → BLS and
  the question arrives last, with two worked examples behind it.
- **Tiingo has no catalogue at all.** A gap rather than a file problem, so "everything over
  MCP" does not by itself say what to do. Scope it in or out explicitly.
- **CDC stops being provisional.** `series-catalog.md` says its Socrata rows are there only
  because "its document store has not been built yet … read CDC as work in progress rather
  than as the pattern to copy." Under this requirement CDC *becomes* the pattern.
- **A stale figure to fix when meida is touched.** `meida/architecture.md` says FBI has
  "1,150 catalogue entries across 11 files"; `meida/api/fbi.md` says 3,886, after the arrest
  harvest of 2026-10-11 added 2,736. The architecture table predates the harvest, and 1,150
  against 3,886 would mis-size the load.

**Pending:** the meida-side todo, once the design is settled. No meida code has been changed.

### What is still missing even in meida

1. **`load_catalog.py` reads YAML.** The same file hand-off, one repo over. Discovery
   writing to Postgres directly is the actual change, and it is meida's change to make.
2. **No full-text search.** `series_catalog_search` says "Filters are exact, not fuzzy."
   The measured FRED work — FTS over topic name plus generated concepts, which took three
   of four conceptual queries to first place — has no home yet.
3. **`is_active` is NULL on every row**, because no exporter writes it. The code comment
   says the filter was removed rather than left to silently empty every result. The FRED
   equivalent (`currently_relevant`, with per-frequency cutoffs) is computed and could
   populate it.

### Open questions

- ~~**Does yada keep any writable store?**~~ **Answered 2026-11-15: yes, including FRED.**
  The document stores (`github`, `research_library`) are yada's own content and have no
  other owner; the FRED catalogue joins them, because it is how the FRED document store gets
  built. The rule is one writer per database, not one database.
- ~~**How does discovery run?**~~ **Answered 2026-11-07: a CLI.** `clients/bin/fred_metadata.py`
  (`status` / `walk` / `fetch` / `all` / `resync`, with `--limit`, `--revisit`,
  `--dry-run`). A notebook cannot resume, and a 45-minute paced pull that dies at 40 needs
  to; the completeness record lives in `fred_category_scan` rather than in cell output.
  `notebooks/data/fred/fred_meta_data.ipynb` illustrates the API and proves the idempotency
  properties, which is the part a notebook is good for. Whether it also wants a *schedule*
  is still open — `resync` exists and is safe to run repeatedly, but nothing runs it.
- ~~**Which app owns the topic layer?**~~ **Answered 2026-11-15: yada.** It was already the
  odd one out — "neither a vendor fetch nor a mirror of one" — and that is precisely why it
  belongs with the presentation that shapes it. It is also no longer ~$0.36 one-time: the
  built tree is 58,227 nodes and $11.85, and the facet split will rebuild part of it.

### Status 2026-11-09 — collection and derivation are both finished

The FRED catalogue is complete in yada's Postgres, collected from the API with no files in
the middle, and the derived browsable tree now covers all of it. This does not resolve the
ownership question above; it makes the handoff to meida concrete, since the procedure is now
measured rather than proposed.

| | |
| --- | --- |
| series | **854,318** (the figures earlier in this section — 184,953, 13x — were the YAML export's) |
| categories | 5,201, 0 unreachable |
| memberships | 1,052,462 (after pruning 1,000 retired rows, below) |
| scans not `ok` | **0** |
| reconciliation | `sum(api_series_count)` and `sum(fetched_series_count)` both 1,052,462 — difference **0**, no column needed to explain a gap |
| coverage | 853,318 of FRED's 853,320 series — **inferred**, not re-measured; the release enumeration was run once on 11-07 |
| known shortfall | **2 series**, undiagnosed, 0.0002% of FRED |
| cost | 10,809 paced requests, 74 minutes across three runs, $0 (FRED is free) |
| derived tree | **58,227** nodes over **4,606** categories (47,263 leaves, max depth 4); 313 categories skipped as under the cap, 282 hold no series |
| derived assignments | 1,049,892 — every membership in a built category in exactly one leaf; the 2,570 unassigned are all in skipped categories |
| derived cost | **$11.85**, 9 h 48 m, 58,265 model calls across two runs (2026-11-08 non-regional, 2026-11-09 regional) |
| derived pending | **0** in every scope |
| unnamed nodes | **52**, of which 50 predate the retry fix; `verify` exits non-zero while any exist |

What changed in the argument above:

- **The file hand-off is gone for FRED.** `fred_discovery.py` writes to Postgres in the same
  pass that reads the API. `fred_catalogue.py`'s YAML readers (`source_files`, `iter_source`,
  `read_source`, `build`) now have no callers and are dead code to remove; its helpers
  (`frequency_class`, `currency_cutoffs`) are still live.
- **`is_active` has its answer.** `currently_relevant` is computed for all 854,318 series
  (587,138 true) from per-frequency p95 cutoffs, so meida's always-NULL column has a
  populated equivalent to copy the method from.
- **The derivation is complete.** Both halves are **built**: 4,606 categories, **58,227
  names**, **$11.85**, 9 h 48 m at 8 concurrent calls, finished 2026-11-09, no cap violations,
  0 pending in any scope. The regional half was held back pending the facet question in
  [yada-fred-subcategory-procedure.md](yada-fred-subcategory-procedure.md) §4.4; building it
  answered that question against §4.4 (next bullet but one). BIS's SDMX dimensions are still
  what the right shape looks like, which strengthens the "shared retrieval contract,
  per-source catalogs" reading rather than the one-table one.

  **The time estimate was the one that failed: 9 h 48 m against ~3.5 h projected.** Cost and
  node counts landed within 7% and 0.01%, but names-per-minute was scaled from the
  non-regional run and it is not a property of the pipeline. Concurrency is 8 calls within one
  level of one tree, so non-regional's wide trees ran at 216 names/min and regional's, which
  average 7.4 nodes in total, at 63. Scale a future run's wall-clock from categories of
  comparable size, or model the concurrency.
- **The earlier $4.29 was wrong, and agreed with its predecessor by coincidence.** It was
  presented as the cost model holding across a doubling ("$4.29 against the $4.20 estimated
  from the 424,634-series catalogue"). Two errors happened to cancel: the node count counted
  the leaf floor, which under-reports by a third, and the per-name cost was measured on
  sparse leaves. The node count now simulates the recursion instead, and held up: across the
  4,606 categories actually built it predicted **58,222 against 58,227 (-0.01%)**, exact for
  98.1% of categories individually, though with a long tail (worst case a third low) that
  makes it a total to budget from rather than a per-category guarantee. The 98.1% flatters it:
  regional scores 99.6% and non-regional 90.2%, because small categories are predicted
  exactly and most regional ones are small.
- **Three defects in the derivation, found by measuring a built tree rather than reading the
  code.** The splitter produced **depth 8** trees with singleton leaves for a 9,932-series
  category (unbalanced k-means amplifies an uneven split into depth); `BRANCH_CAP` was
  documented and unenforced, letting a node take 625 children, which affected 130 of 723
  non-regional categories; and the tree *shape* was unversioned, so the two trial categories
  would have read `ok` forever under a splitter nothing else uses. All three are fixed and
  measured — see the procedure's §2.2. Cost of finding them: $0.09 of probe runs.
- **The scope split is overturned, premise and conclusion both.** The finished tree has
  **6,526 of 58,227 nodes (11.2%) sharing a name with a sibling**, 860 of 4,606 categories
  affected, worst case 11 sibling leaves under one name. The cause is not the namer: in those
  categories the member titles are identical except for a place name at the end, so the title
  embedding is near-constant and there is no semantic axis to split on.

  §4.4 excluded the regional half for exactly this reason, as a property of the regional
  branch. Building it made that measurable, and the excluded branch is the **least** affected
  one: 6.3% against non-regional's 16.0%, and the ordering survives controlling for category
  size (2.6% vs 9.4% below 100 series, 6.4% vs 18.4% to 499, 13.0% vs 18.1% to 1,999). The
  worst offenders were never in question — `Penn World Table 7.1` at 45.0% of its nodes,
  `International Data > Indicators` at 24.3%, `Housing` with 522 collided nodes.

  Three consequences. **A facet test replaces the path prefix** — a category whose titles
  share a long common prefix is detectable from the titles alone, before any model call — but
  it is no longer a gate on spending; its job now is deciding which of the 860 collided
  categories a facet pass should rebuild. **De-duplicating names would not help**: 11
  distinguishable labels over arbitrary thirds of one undifferentiated pile is the same defect,
  better hidden. And **`SCOPES` is now only a way to split a long run** — `--scope` has no
  default, since `non-regional` silently withheld 80% of the catalogue. Written up as
  procedure §4.5; found by `yada/notebooks/data/fred/fred_subcategories.ipynb`.
- **New, smaller, and a trap for the search tooling.** The concepts bridge works, but **not
  under `websearch_to_tsquery`**, which ANDs its terms and returns zero rows for every query
  the layer exists to answer. Ranked OR matching puts a sensible node first where lexical
  title search returns nothing. Whoever wires FRED search will reach for the obvious operator
  and conclude the layer is useless.
- **Open: 52 unnamed nodes**, 3 of them a category's own root. Recorded three ways on purpose
  (placeholder name, `naming_failures`, run log), and `verify` exits non-zero while they
  exist. **50 of the 52 predate the retry fix of 2026-11-08** and clear on a rebuild of their
  39 categories. The fix is the interesting part: `Namer._call` retried a reply the model had
  *truncated* but returned immediately on one that simply was not JSON — and every observed
  failure was the second kind (0 truncations against 50 parse failures), so the retry covered
  the case that never happens. Evidence it is stochastic rather than a hard input: rebuilding
  38 countries cleared 12 failures and produced 24 elsewhere. With `NAMING_ATTEMPTS = 3`
  covering both kinds, the 3,874-category regional run produced **2 failures in 28,577 calls**
  against the old code's rate of roughly one in 215.
- **No longer true, as of 2026-11-15:** this said the catalogue should end up in meida.
  yada owns it — see the decision in §5. The observation underneath it still stands and now
  reads the other way: nothing in the application reads the catalogue yet because
  `FREDChromaDocumentLoader` still builds the FRED document store from the YAML export, and
  re-pointing it at Postgres is the work that gives the catalogue its consumer.

**New, open: 1,000 held series belong to no release.** Enumerating all 337 releases yields
853,320 series with **zero appearing in two releases**, so one-release-per-series is a measured
property and the denominator needs no correction. Against that set, 853,318 of our 854,318 held
series are accounted for and **exactly 1,000 are not listed by any release**.

**Diagnosed 2026-11-07, and it is ours.** The roundness was the clue: 1,000 is exactly `PAGE`,
the old export's page size. All 1,000 sit in **one** category — 34111,
`Money, Banking, & Finance > Banking > Senior Credit Officer Opinion Survey` — which holds
2,398 memberships against FRED's reported 1,398. The evidence is unambiguous:

| | the 1,000 surplus | the 1,398 current |
| --- | --- | --- |
| `series_id` prefix | **all `ALLQ*`** | `CTQ3`, `CTQ1`, `SFQ7`, `OTCD`, `SFQ6` |
| carry `notes` | **0 (0%)** | 1,398 (100%) |
| FRED `series/release` | **`400 Bad Request`** | resolves |
| max `last_updated` | 2025-03-27 | 2026-09-24 |

FRED retired the whole `ALLQ*` family and replaced it with differently-prefixed series. The
superseded YAML loader had written exactly 1,000 of them — its truncation limit — and
**nothing in the fetch path deletes**, so they stayed. The never-delete rule is deliberate and
correct: the source is ~10,700 paced requests and a partial run must leave the catalogue
larger, never emptier.

**The real finding is a blind spot in the reconciliation.** `fred_category_scan` compares
`api_series_count` against `fetched_series_count` — what FRED reported against what *that run
wrote*. It proves a fetch was complete and is structurally incapable of noticing rows that were
already there, so `status='ok'` is simultaneously correct and uninformative about retired
series. The missing half of the check is `held > api_series_count`.

**Implemented**: `fred_discovery.surplus_categories`, surfaced by `fred_metadata.py status` as
`surplus_categories` / `surplus_memberships`. Across 5,201 categories it returns exactly one
row, the one above — so this is the only instance in the catalogue, not the first of many.

**Pruned 2026-11-08, and `surplus_categories` now returns 0 across 5,201 categories.** The
check was deliberately reporting-only, on the argument that a surplus is evidence FRED dropped
something but a failed fetch against partial data looks identical. That argument
holds in general; it did not apply here, because the scan was complete (`scans_bad: 0`) and
five independent signals agreed on the same 1,000 rows — the surplus matched the `ALLQ%`
prefix exactly (1,000 of 1,000, 0 elsewhere in the catalogue), FRED 400s on each, none carry
`notes` against 100% of the retained, the retained prefixes are disjoint, and the retired rows
stop at `observation_end 2025-01-01` against 2026-07-01.

The delete is **reversible by construction**: only memberships were removed, so the 1,000
`fred_series` rows remain and restoring them is one insert.

```sql
INSERT INTO fred_series_category (series_id, category_id)
SELECT series_id, 34111 FROM fred_series WHERE series_id LIKE 'ALLQ%';
```

**Still open: 1,000 series now in no category.** That is the price of keeping the delete
reversible. They are unreachable by browsing and still resolvable by id, which is arguably the
right state for a retired series — but it is a state nothing checks for, and "a row no query
reaches" is how the last three of these started. Either delete them from `fred_series` too, or
add the check.

**Also open: a general prune.** One verified category is a precedent, not a mechanism. A
`resync` that notices FRED has retired a family should be able to act on it without a person
assembling five signals by hand.

### Status 2026-12-05 — the file hand-off is gone on yada's side

The thing this section was raised about is now actually removed, not just superseded.

- `fred_catalogue.build()` and its four YAML readers (`source_files`, `_load_yaml`,
  `iter_source`, `read_source`) are deleted — yada `7d9b85c`, 141 lines. What survives in
  that module is only what had nowhere else to live: `frequency_class` and
  `currency_cutoffs`, which `fred_discovery` calls on every series it writes, and
  `_engine`, shared by both collection scripts and `fred_subcategory`.
- The constants that named the two retired Chroma collections went with them —
  `FRED_DB_NAME`/`FRED_COLLECTION_NAME`/`FRED_LOCAL_PATH` in `7d9b85c`,
  `ETF_DB_NAME`/`ETF_COLLECTION_NAME` in `08c5838`. Both pairs had zero readers.
- Off the disk: `clients/fred/` (207 MB), `.db/fred` (2.4 GB), `.db/etf` (1.3 GB). All
  three were gitignored and untracked, so no commit records their removal.
- yada's README now documents the two collection scripts and names the three FRED layers
  — FRED's own categories, the derived `fred_subcategory` level, and the series — because
  conflating them is the recurring mistake.

**Still open: meida's half.** The exporter that produced the YAML is intact there
(`notebooks/fred/utils.py`, 144 of 454 lines) along with 206 MB of `series_data/`. The
file list is written up in [`meida-fred-export-removal.md`](../meida/meida-fred-export-removal.md)
and is **not** a pure deletion: the eight `categories/*.ipynb` notebooks turned out to be
hand-written explorations of FRED's category tree that merely *end* with an export call,
so retiring the exporter means editing nine notebooks rather than deleting them. That
document's Option A keeps the category walk and drops only the 206 MB series stage.

**Dead reference to fix whichever option is taken:** meida's `utils.py` lines 102–104
still say the YAML files "are what yada's `fred_document_loader` reads". That loader no
longer exists.

---

## 6. Remove the legacy stack — after the migration, not before

**Recorded 2026-11-08, deliberately as a deferral.** The MCP migration replaces whole
subsystems rather than editing them, so the repository will carry two implementations of
several things until the cutover completes. That is the intended state, and the risk it
creates is the opposite of the usual one: not that dead code lingers unnoticed, but that
something gets deleted while it is still the only thing serving traffic.

**Nothing in this section is actionable yet.** The list below is candidates, not a work
queue, and the reason it cannot be a work queue is that *what is removable is not yet
known* — several entries depend on decisions that have not been made (see the question
marks). Removal happens in one pass once the migration is finished and the client-side
agent is the only path, and each entry needs its replacement demonstrably live first.

The live path today is still LangGraph: `api/main.py:137` constructs `OrchestratorAgent`
for every request. Until that is false, none of this is legacy in practice.

### The failure mode this section exists to prevent, demonstrated

`excluded_reason` and `page_limit` were removed on 2026-11-08, and the way they survived is
exactly what this pass has to watch for. Neither was legacy code in the usual sense — both
were written *deliberately and well*, with a sound argument: a reader must be able to tell a
deliberate omission from a failed fetch. What they actually carried was two volume decisions
inherited from the YAML export being replaced, taken when the catalogue was collected by hand.

The sequence is the lesson:

1. **11-01** — both mechanisms created, to preserve the old implementation's decisions.
2. **11-07** — "collect everything" decided. Applied to one of the two. The commit lifting the
   regional exclusion does not mention the country cap, and `PAGE_LIMITS` was never edited again.
3. **11-07** — the surviving cap given a *new* justification in the docs (BIS has native SDMX
   facets) while the code comment still cited the volume reason deleted four lines above it.
4. **11-08** — found only because someone asked what the column was for, and the answer did not
   survive measurement: 69 requests saved, 7,690 series withheld, and the retained slice an
   alphabetical prefix of the series id that no reader would choose.

So the pattern is not "dead code lingers." It is **an inherited decision retained by default,
then rationalized rather than re-decided** — and the rationalization was good enough to pass
review twice. The question to ask of each candidate below is therefore not "is this used?" but
*"was this chosen for the system we are building, or for the one we are replacing?"* Something
can be live, defensible, documented, and still only exist because nobody revisited it.

### Candidates, with what has to be true before each one goes

| Candidate | Replaced by | Blocked on |
| --- | --- | --- |
| `OrchestratorAgent` and its hand-built `StateGraph` — `route_model`, `passthrough`, the `human_input` edge (`orchestrator.py:354`) | the client-side agent in Goose | the whole migration; §5.6 |
| `HumanInputNode` (`core/agents/human_input_node.py`) | MCP elicitation, `ctx.elicit()` | the `json_response` transport tradeoff — see `yada-document-mcp-design.md`, "Elicitation versus `json_response`" |
| SSE `interrupt` event (`api/main.py:242`) and `/api/request/resume` (`api/main.py:301`) | the MCP client's own form rendering | same as above |
| `api/main.py`'s custom web UI path, the `<img>` payloads | MCP Apps | §5.4 |
| `SearchAgent` | Goose's `web-search` platform extension | §5.1 says retired, not ported — closest to ready |
| The four routers: `DocumentAgent`, `TimeSeriesAgent`, `PlotAgent`, `TimeSeriesReportAgent` | **undecided** — collapse into client routing, or survive as agent-backed MCP tools | §5.6 leaves this open |
| `clients/bin/fred.py` and the Chroma `fred` collection | the Postgres catalogue plus the derived subcategory tree | §5; still wired to three agents |
| `fred_catalogue.py`'s YAML readers — `source_files`, `iter_source`, `read_source`, `build` | nothing; already callerless | **ready now**, and the cheapest one |
| **All the Chroma document loaders** — `chroma_document_loader.py`, `fred_document_loader.py`, `github_document_loader.py`, `research_library_document_loader.py`, `etf/finance_database_loader.py` | the document MCP tools (`search_code`/`describe_code`, `search_research_library`/`describe_research_library`) plus, for FRED, the Postgres catalogue | the stores they build still being read; see below |
| `DocumentLoaderAgent` (`agents/document/document_loader_agent.py`) and its five load tools | MCP elicitation plus whatever runs a load outside an agent | the loaders above, and the forms decision |
| `notebooks/data/human_in_the_loop.ipynb` steps 2–5 | whatever tests the elicitation round-trip | the forms phase. Step 1 does **not** go — see below |

### What survives that looks like it should not

- **`forms.py` is not legacy.** `LoadResearchDocumentForm`, `LoadGitHubRepoForm`,
  `validate_form` and `FORM_REGISTRY` describe *which fields a load needs*, which is a
  property of the data, not of the graph. Under MCP those schemas become the elicitation
  schema — `document-search-tasks.md` already specifies how its field titles must read.
  The only current caller is `HumanInputNode`, so a naive dead-code sweep after that node
  goes would take `forms.py` with it. It should not.
- **`human_in_the_loop.ipynb` step 1** is the executable description of those schemas, and
  is the one part of that notebook with a life after the orchestrator.

### Removing the document loaders — what makes it bigger than it looks

**Added 2026-11-15 (user): "remove all of the document loader code" once this is finished.**
The intent is clear and right — the loaders exist to turn *files* into Chroma collections,
and after the MCP migration there are no files to turn. Three things make it a pass rather
than a delete, and all three are the §6 failure mode rather than ordinary dead code.

- **`ChromaDocumentLoader` is a base class, not a utility.** `ChromaRAGAgent` takes one as a
  constructor argument (`chroma_rag_agent.py:129`), so every RAG agent built on it —
  `CodeRepoAgent`, `ResearchLibraryAgent`, `FredDataInfoAgent` — goes with the loaders. That
  is intended, but it means the unit of removal is the whole Chroma document path, and it
  cannot happen before the MCP document tools are the only reader.
- **`series_metadata.py` is the consumer nobody will look for.** It imports
  `FREDChromaDocumentLoader` directly (`series_metadata.py:4`, registered at `:20`) so that
  `catalog_metadata("fred", ...)` can copy four fields out of Chroma into every FRED cache
  row. **It is not an agent**, so an agent-by-agent sweep misses it, and retiring the Chroma
  `fred` store is a cutover rather than an agent swap because of it.
- **`fred_document_loader.py` is the one that can go first, and it is also the one holding
  the FRED work up.** It reads YAML from `clients/fred/` (`FRED_LOCAL_PATH`), which is why
  nothing in `apps/` imports `fred_discovery` — the consumer of the catalogue is still
  reading the export the catalogue replaced. Re-pointing it at Postgres is §5's "closes the
  loop" item; deleting it outright comes after the store it builds has no readers.

The ordering that falls out: **re-point the FRED loader → cut over `series_metadata` →
retire the Chroma `fred` store → remove the remaining loaders with the RAG agents.** Only the
first is worth doing before the migration completes.

### Why a single pass, and not opportunistically

Removing each piece as its replacement lands means the repository spends the migration in a
state where neither implementation is wholly present, and a rollback has nothing to roll
back to. `mcp-migration` must not merge to main until the migration completes; the same
argument says the deletions wait for the same moment, as one reviewable commit per
subsystem rather than scattered through the feature work.

Two things to do when that moment arrives, neither of which is a deletion:

1. **Grep for callers rather than trusting this table.** It was assembled by reading, and
   the `forms.py` case shows how an entry can be wrong in the direction that loses work.
2. **Check `.gitignore`d strays too.** `notebooks/data/.db/fred` is a 224K Chroma store
   left by a notebook run from the wrong working directory — invisible to `git status`, so
   it will survive any amount of source-level tidying.

### Measured 2026-12-05 — instruction 1, carried out

The table above was assembled by reading, and instruction 1 says not to trust it. This is
the grep. **The gate has been met**: nothing listens on the REST port, and every route the
browser calls has an MCP counterpart. So this section is actionable at last — but the
measurement moved twelve of nineteen entries, and the list is not a delete-set.

**Method.** A static AST import closure from each entry point over the 101 non-test Python
files, then a three-lens audit of the residue (indirect reachability including tests,
notebooks, scripts and JS; shared-code leakage a module-level walk misses; and
per-candidate *parity*), with an adversarial refutation pass on every unanimous verdict.

| entry point | reaches |
| --- | --- |
| `mcp_server.server` | 52 |
| `api.main` | 58 |
| the four `clients/bin/*` CLIs | 10, all loaders |
| **reachable only from `api.main`** | **19 — the candidates** |
| reached by nothing | 19, mostly `apps/backtrader` (§8, dormant by decision) |

There are **no dynamic imports** anywhere — zero hits for `importlib`, `__import__` or
`getattr` on a module — so the closure is sound. Its one blind spot is that it excluded
`tests/`, which matters for collateral rather than for liveness.

#### Verdicts

| verdict | files |
| --- | --- |
| **delete** (7) | `api/document_router.py`, `search_agent.py`, `etf_data_info_agent.py`, `fred_data_info_agent.py`, `time_series_agent.py`, `plots/time_series_report_agent.py`, `etf/exchange_metadata.py` |
| **refuted** (3) | `api/main.py`, `orchestrator.py`, `document_agent.py` — legacy, but not deletable as stated |
| **keep** (4) | `document_loader_agent.py`, `forms.py`, `human_input_node.py`, `pricing.py` |
| **unclear** (5) | `data_info_agent.py`, `llm_filter_extractor.py`, `query_filters.py`, `linear_agent.py`, `time_series_data_fetcher_agent.py` |

#### Three findings that change the shape of the pass

- **Deleting `html/` breaks the LIVE MCP server.** `mcp_server/server.py:213` sets
  `PLOT_DIR = ROOT / "html" / "plots"`, and `apps/plots/time_series_plots.py` hardcodes
  `./html/plots` as the savefig target at five call sites — the path every chart
  `plot_series` and `plot_report` produce goes through. `html/plots` is **gitignored**, so
  `git rm -r html/` leaves an untracked directory the server still writes to: it keeps
  working until the tree is cleaned, then fails as `FileNotFoundError` on every plot. Keep
  the directory with a `.gitkeep`, or move the path out of `html/` in the same commit.
- **There are six browser routes, not five.** `/api/series/search` (`api/main.py:734`,
  called from `html/js/forms.js:301`) was missing from the earlier count. It is backed by
  `document_agent.search_series_rows`, which is why `document_agent` came back refuted.
- **One test file aborts the whole suite.** `tests/unit/test_assemble_delegate_output.py`
  imports the orchestrator; with that module blocked, `pytest --collect-only` reports
  `Interrupted: 1 error during collection` and collects 637 of 646 — **the run stops**
  rather than reporting failures. It must go in the same commit, not afterwards.

#### The keeps, with what justifies each

- **`pricing.py` was in neither list** — not a candidate, not an exception — so a
  reachability-only pass deletes it. §4 names `estimate_cost` as the mechanism for the
  Goose cost counter and `tests/unit/test_pricing.py` holds 10 live tests. This is §6's own
  failure mode inverted: not an inherited decision retained, but a decided-and-unbuilt
  feature whose only implementation looks dead.
- **`human_input_node.py`**: `grep -rn elicit --include='*.py' .` returns **zero hits**
  repo-wide. The replacement §6 names does not exist yet.
- **`document_loader_agent.py`** holds the only code in the repository that clones or pulls
  a GitHub repo, and `search_code` is live over the corpus it feeds.
- **`forms.py`** — §6's exception confirmed, and sharper: its only Python caller is
  `human_input_node.py`, which is also a keep, and `human_in_the_loop.ipynb` step 1
  exercises the schemas directly.

Also salvage-before-delete: `api/main.py:103-130`, `:309-334` and `:443-466` hold the only
implementation of per-request tokens, cost and LangSmith trace URL. `mcp_server/` contains
no reference to `langsmith`, `pricing`, `estimate_cost` or `trace_url`.

#### The order, which the dependency chain forces

One commit per step, test suite green at each:

1. `api/document_router.py` — dead for an unrelated reason: a June 2026 removal missed it,
   and `document_library/` has not existed since `bbe21c8`, so its one route 404s today.
2. The three leaf agents: `search_agent`, `etf_data_info_agent`, `fred_data_info_agent`,
   each with its delegate block removed from its caller.
3. `time_series_agent` and `plots/time_series_report_agent`, with
   `tests/unit/test_report_id_guard.py:37-49` and the `## Report Agent` section of
   `BACKLOG.md`, which is written against the deleted file.
4. `document_agent` + `orchestrator` + `api/main.py` + the browser UI +
   `test_assemble_delegate_output.py`, **as one commit** — they are mutually load-bearing,
   and `_content_to_text` must move rather than die: `mcp_server/server.py:368` reads
   `result["messages"][-1].content` directly, and a block-list content defeats the
   div-strip regex at `:294`, leaking a repr into the tool's text.
5. `exchange_metadata.py`, which only becomes orphaned once steps 2 and 4 remove its two
   consumers. Its `CURRENCIES` dict has **no** Postgres successor — `etf_seeds.py` supplies
   `EXCHANGES` only — so whoever deletes it decides whether currency display names return.
6. Re-run the closure and see what is newly orphaned. The five *unclear* entries are
   expected to resolve here, since each is reachable only through something above.

---

## 7. Finish de-vendoring the ETF data provider

**Started 2026-11-29**, and the half that matters is already done. Tiingo is the *current*
provider, chosen because it is free and lets development proceed; the owner's rule is that
nothing may encode it:

> Eventually I will switch to a better data provider or plan. [...] I don't want to add any
> restriction that may not be valid in the future. [...] Do not reference Tiingo in
> Postgres. This way the database can survive a change.

### Done: the database no longer names the vendor

The cache namespace was `"tiingo"`, which meant the vendor's name became
`time_series_cache.source` — a column inside `uq_tsc_source_native_frequency` — plus the
top-level key of the `metadata` JSONB, the key `metadata_filter` builds its WHERE clauses
against, and the derived catalogue key merged into `time_series_reports.metadata`. Changing
provider would have orphaned every cached series and every report's metadata block.

It is now `"etf"`. This turned out to *remove* code rather than add it: every other layer
already said `etf` and translated at the boundary — `api/main.py` held
`{"etf": "tiingo", "fred": "fred"}`, `data_info_agent` held `("tiingo", extract_etf_filters)`,
and `document_agent` accepted `source in ("etf", "tiingo")`. Those translations existed only
because the storage key carried the vendor, and they are gone.

Changed: `caching_tiingo_tool.source`, `SERIES_SOURCE_SPECS`, `_SOURCE_TTL_DAYS`,
`_CATALOG_FIELDS`, `_CATALOG`, `_CATEGORY_FIELD`, the three translation sites above, and
the two affected test modules. 612 tests pass.

**It was free because both databases held zero rows under that namespace** — verified on
`yada_dev` and `yada`. It stops being free the moment the first ETF series is cached, which
is why it was not deferred with the rest.

### Deferred: the code objects

Rename to a provider-neutral `ETFDataProvider` shape, so the switch is a one-file change:

| today | after |
| --- | --- |
| `CachingTiingoTool` | `ETFDataProviderTool` (or `CachingETFTool`) |
| `apps/agentic/agents/data/caching_tiingo_tool.py` | `caching_etf_tool.py` |
| `tests/unit/test_tiingo_price_windowing.py` | `test_etf_price_windowing.py` |

### Done: the wire names, because meida removed the old ones

**Done 2026-11-29.** meida renamed its tools in place with no alias, so the old names
stopped existing and yada's ETF path was already broken before this was written. Changed:

- `tiingo_price_series` → `etf_price_series` and `tiingo_series_info` → `etf_series_info`,
  as dictionary keys and `by_name[...]` lookups in `series_fetch.py` and
  `time_series_data_fetcher_agent.py`
- the fetcher agent's prompt text, and `CachingTiingoTool.name` — mirroring the upstream
  name is *why* an upstream rename reaches yada's own tool identity
- the live call cells of `notebooks/data/tingo/tiingo_time_series.ipynb`. Its stored
  outputs were deliberately left alone: rewriting them would fabricate output that no run
  produced
- a comment citing `TiingoPriceRow`, now `ETFPriceRow` — a dangling reference otherwise,
  since the published models were renamed too

**The failure was silent, not `Unknown tool`.** This is worth recording because it is the
opposite of what the owner's rule asks for, and because the earlier prediction was wrong.
Neither call site reaches a protocol error:

- `time_series_data_fetcher_agent` guards its binding with `if "…" in by_name`, so a
  renamed tool is never bound, `wrapped` is still non-empty because FRED bound, no
  `RuntimeError` fires, and the agent simply loses ETF capability
- `fetch_series_into_cache` returns `None` after one `logger.warning`, which every caller
  reads as "no such series"

So a configuration break presents as a missing ticker. The per-tool readiness-check item in
the ETF plan fixes the first; the second needs to distinguish "unknown source" from "tool
unavailable", which it currently cannot.

Verified **live against the running meida server** — the first real ETF call in this work,
everything before it having been against fakes. `tools/list` returns 32 tools including
`etf_price_series` and `etf_series_info` and no `tiingo_*`;
`fetch_series_into_cache("etf", "SPY")` fetched **8,516 rows in 7 windows**, 1993-01-29 to
2026-11-27, ascending, no duplicates, and no year under 200 rows — so no window was
dropped. It cached as `source='etf'`, `frequency='daily'` (not the `'unknown'` that would
split the unique key), with the derived catalogue under `metadata.etf`, confirming the
namespace change against the real database rather than only in code. 612 tests pass.

Restart Goose (or toggle the meida extension) to pick up the new names: `tools.listChanged`
is false, so a running session still holds the old `tools/list`. See §7 of
[../meida/meida-todo.md](../meida/meida-todo.md) for the meida side.

### Also found: `alpaca` has the same problem, unfixed

`_SOURCE_TTL_DAYS` in `apps/agentic/db/series_cache.py` carries an `"alpaca"` namespace and
five `("alpaca", <bar>)` frequency overrides. That is a second vendor name in a source
namespace, and the same argument applies — but unlike ETF it is entangled with the
`apps/backtrader` trading schema, so it needs its own look rather than the same sweep. Check
for rows before assuming it is as free as this one was.

---

## 8. Trading lives in yada, and is not integrated yet — leave it alone

**Decided 2026-11-29.** yada is trading's home. It has not been integrated, and nothing about
it should be tidied, wired up or "fixed" until that work starts. This section exists so the
same observations stop being rediscovered and re-argued.

### Inherited from alef, and not yet integrated

`apps/backtrader/` holds the strategies, `db/trading_db.py` holds the table definitions, and
`notebooks/trading/` holds the notebooks that drive them. All of it is the right shape. None
of it runs against this database, because the tables are gone.

**This is not drift.** Drift is two things that were once in sync diverging, and it asks to
be reconciled. Nothing here was ever in sync: the code arrived from alef during the refactor
and the work of integrating trading into yada has not been started. The definitions are not a
stale copy of a live schema — they are the specification of work not yet done, which landed
here with a transplant rather than being written here.

So the question is never "how did these get out of step" and never "which side is wrong".
Both are right. Trading is a component of the system whose home is now yada and whose
integration is still ahead, and when that work starts it brings its own migration, built from
these definitions.

### What was dropped, and why it is not coming back on its own

The trading domain was created by the initial migration, **never written to in any
environment**, and dropped when the chain was squashed to `0016_consolidated_schema`:

| | |
| --- | --- |
| mode tables | `runs`, `orders`, `trades`, `positions`, `broker`, `analyzers`, `indicators`, `asset_prices` — 8 each in `backtest`, `paper`, `live` |
| shared | `trading.strategy_configs`, `trading.promotions` |
| views | the eight `trading.*_all`, each a `UNION ALL` of the three modes with a `mode` column |
| schemas | `trading`, `backtest`, `paper`, `live` |

26 tables, 8 views, 4 schemas, 0 rows. Verified across all 26 in `yada_dev` before the drop,
and prod held 0 rows in 29 tables.

`public.price_series` is the one piece **not** waiting for redesign. It was a ticker-keyed
price cache in the default schema — the only trading table outside the mode and `trading`
schemas, sitting beside the agentic tables — fed by Yahoo CSVs from a directory that is not
in the checkout, by a loader commented out at every call site. Its ORM definition,
`public_tables()`, `public_metadata()`, the `price_series` property and the three
`insert_price_series` / `insert_yahoo_price_series` / `fetch_price_series` methods were
removed with it. `time_series_cache` already holds that data per ticker, with a TTL,
provenance and a `cache_id`.

### Consequences, all known and all acceptable

- **`trading_db.py` describes 26 tables the database does not have.** Inert:
  `alembic/env.py` sets `target_metadata = None`, so autogenerate never compares the two.
  The cost is that nothing keeps them in step automatically — accepted knowingly.
- **The `fetch_*` readers fail against a live database**, as does anything in
  `notebooks/trading/`.
- **Four notebooks call `fetch_price_series`, which no longer exists** —
  `short_zscore_strategy`, `long_short_zscore_strategy`, `long_zscore_strategy` and
  `zscore_indicator_verification`. They were already dead at that cell: the loader line is
  commented out and the CSV tree is absent.
- **`_SOURCE_TTL_DAYS` still carries an `"alpaca"` namespace** plus five
  `("alpaca", <bar>)` frequency overrides — a vendor name in a source namespace, the same
  defect §7 fixed for ETF. It is entangled with this code, so it waits for this work.

### Do not raise again

The empty tables, the ORM/database mismatch, the dead notebook cells and the `alpaca`
namespace are all recorded above. None is a finding. The only thing that changes any of it is
the trading integration itself, which will bring its own migration — numbered after whatever
the ETF catalogue takes (§4.2 of
[yada-etf-catalogue-migration.md](yada-etf-catalogue-migration.md) claims 0017).

---

## 9. Make reports speak both sources, not just FRED

**Scoped 2026-12-05.** The report machinery is already source-agnostic; the surface
around it is not. This section records what was measured so the design is not re-derived.

### Already works, verified rather than assumed

An ETF-only report builds and plots. Two ETF `cache_id`s through `create_report` gave
`sources: ['etf']`, a derived `metadata.etf` block carrying `family`, `exchange`,
`category`, `category_group` and the observation ints, a range of `1993-01-29 -> None`,
and a two-series comparison chart from `plot_report`. `reports.py` carries `source` as
data with no FRED branch anywhere.

**The normalisation target already exists: the cache row.** `time_series_cache` and a
report's stored `time_series_info` entries have the same eight keys —
`cache_id, source, native_id, title, frequency, observation_start, observation_end,
metadata` — common columns plus a source-keyed JSONB for what does not generalise. ETF
rows are fully populated, including the date range: `etf | SPY | daily | 1993-01-29 |
2026-12-04` sits beside `fred | CPIAUCSL | M | 1947-01-01 | 2026-10-01`. Do not design a
new common shape; adopt this one, which is what every downstream reader already speaks.

### The actual gap is the create view

`mcp_server/series_picker_app.py` is FRED-bound in four places, three of which are code
rather than wording:

| leg | state |
| --- | --- |
| seeding | **fine** — the host pushes the opener's result via `ui/notifications/tool-result`, so whatever the opener returns is what renders |
| submit | **unnecessarily bound** — hardcodes `fetch_fred_series`, though both `FredSeries` and `ETFFund` already publish a `fetch_tool` field saying which tool fetches that row. The page has zero occurrences of `fetch_tool` |
| re-search | bound — proxies `tools/call search_fred` by name, which is what lets an in-page query edit re-render with no model turn |
| rendering | bound — `series_id` (18 uses, threaded through selection state and dedup), plus `popularity`, `frequency_class` and observation bounds. ETF rows have `symbol`, no popularity, no frequency variation |

`open_create_report_view` therefore carries FRED in its **schema**, not just its prose:
its arguments are FRED's filter vocabulary (`category`, `frequency`), where ETFs filter on
`family`, `region`, `exchange`, `category_group`, `currency`.

Direction: give the opener a source argument and let it dispatch; have the page read
`fetch_tool` off the row rather than naming a tool. A page should never name a tool it
could read from its data — every rendered App page freezes its HTML into Goose's session
store permanently, so a frozen copy keeps calling whatever names it was built with.

### The date range in the pick table: blank where unknown

FRED's catalogue has `observation_start` for **854,318 of 854,318** rows. `security` has
no date column at all, so an ETF row has no range until it is fetched.

**Show it blank for ETF rather than hiding the column.** Populate it by left-joining
`time_series_cache` on `(source='etf', native_id=symbol)` — yada's own data, no provider
call, no staleness beyond the TTL. It fills in by use: picking a row fetches it, so the
range is there next time. Thin today (3 of 32,270) and it grows where the work is.

**Do NOT store provider-sourced dates on `security`.** That is the `fetchable` column of
§5.1 wearing a different hat: the provider's ticker list covers about 10,016 of the
32,270 ETFs, so "has a range" would become a fetchability filter by the back door, and
the value would describe one plan's coverage rather than the fund's life. If
mostly-blank ever becomes intolerable, populate the **displayed page only**, on demand,
from `etf_series_info` — bounded, uncached in the schema, and costing latency rather than
correctness.

### Overlap checking — deferred, the user evaluates for now

**Decided 2026-12-05: surface the ranges, do not act on them yet.**

`create_report` takes `min(starts)` for the report's range and checks nothing else, so a
report whose members never coexist saves cleanly and plots as disjoint lines with no
warning. `add_series_to_report` has the same gap in the other direction.

The risk is not theoretical: **95,576 FRED series end before 2020 and 9,781 before 2000**,
one in 1815, while every ETF starts in the 1990s or later. "1970s inflation against SPY"
is a natural request that produces two curves sharing no window.

The check is arithmetic on data already in hand at the moment it matters — every member
is fetched before `create_report` runs, so all bounds are in the cache:
`overlap = [max(starts), min(ends)]`, empty when `max(starts) > min(ends)`.

When it is automated, two things decide whether it is useful or noise:

- **Report, never refuse.** A disjoint report is sometimes the point — two regimes side
  by side, or a series and its replacement.
- **An open end is not an end.** ETF rows and live FRED series run to "latest", so a
  naive `min(ends)` bounds every live pairing by whichever series updated least recently.
  SHY's end moved 2026-11-27 to 2026-12-04 on a refetch alone.
- **Partial overlap matters more than none.** Two series sharing 3 of 40 years are
  technically fine and practically useless, so report the fraction, not a boolean.

It belongs with `edit_report`'s `clipped` field, which solves the sibling problem of
narrowing a range until a member leaves the chart. Same family, same shape, do them
together.
