# meida — todo

Items found while planning the yada MCP migration. Verified against the installed SDKs and the
repos on the date given.

---

## 1. Align the whole project on one `mcp` version — DONE

**Done 2026-10-11, reconfirmed 2026-11-29.** Carried out from [../planning/mcp2-upgrade.md](../planning/mcp2-upgrade.md),
which superseded the action list that was here.

| repo | declared | installed |
| --- | --- | --- |
| **meida** | `mcp>=2,<3` (`requirements.in:10`) | 2.3.0 |
| **yada** | `mcp>=2,<3` (`requirements.in:35`); `langchain[mcp]` replaces `langchain-mcp-adapters` | 2.3.0 |
| **navi** | `mcp>=1.0,<3` (`pyproject.toml:35`), deliberately — `lib/mcp_client.py` reads `input_schema` or `inputSchema` | 1.29.1 in its own env; 2.3.0 inside meida's and yada's |
| **alef** | none — does not take navi's `[mcp]` extra | — |

Both servers construct `MCPServer`; meida still serves SSE (`mcp_server/server.py:990`). The
comments that said 2.0 "drops the SSE transport" are corrected in meida and navi.

---

## 2. Move off SSE to Streamable HTTP

Separate from §1, and optional. The MCP spec deprecated the two-endpoint **HTTP+SSE** transport
(`GET /sse` for the stream, `POST /messages` for requests) in favour of **Streamable HTTP**: one
endpoint, where a POST returns either plain JSON or an SSE stream, plus an optional GET for
server-initiated messages. SSE remains supported in the SDK for back-compat, so this is not
urgent.

Reasons to do it anyway:

- it is the transport the spec treats as current;
- a single endpoint passes through proxies more cleanly;
- it supports `stateless_http=True`, which came up when looking at reaching meida **from a
  browser** — that work needed CORS and a stateless server rather than a transport migration,
  but stateless mode is only available on this path;
- Goose supports it directly — its extension config carries a `StreamableHttp` variant
  alongside the SSE form.

**Keep this as its own change.** §1 was mechanical; this one is behavioural, so a failure here
should not be mixed up with anything else.

---

## 3. Stale tool count in the architecture docs

`sefer/meida/architecture.md:32` states meida "Exposes 29 tools over SSE" — inside a Mermaid node
that also hardcodes `FastMCP · SSE :8080` — stale too, since §1 renamed `FastMCP` to `MCPServer`.
`sefer/planning/mcp-integration.md:3` says **32 MCP tools over eight sources**, verified
2026-09-27. `sefer/yada/architecture.md:36` repeats the 29 figure, and its §2 diagram at `:61`
says "6 providers over SSE".

The architecture docs are a generation behind the integration plan. Not confirmed against a
running server — worth checking `tools/list` and correcting all three in one pass.

---

## 4. Split the database into dev and prod

**Verified 2026-10-25.** meida runs one database and has no concept of an environment:

| | meida | yada |
| --- | --- | --- |
| databases | `meida` | `yada`, `yada_dev` |
| selector | none | `YADA_ENV`, default `dev` (`apps/core/environment.py:38`) |
| URL | `DEFAULT_MEIDA_DB_URL` (`environment.py:34`), one constant | `ENVIRONMENTS` map (`:31`) |
| wrong-database guard | none | rejects a URL pointing at the other env (`:90-92`) |
| startup check | none | `verify_database` refuses to start off-head (`:108`) |

The data is what makes this worth doing. `series_catalog` holds 13,967 rows and
`time_series_source` 11,621, all fetched from FRED, BLS, BIS and Tiingo — so a mistake costs
API quota and keys to repair, not just time. Today there is nowhere to try a destructive
migration or a loader rewrite except against the only copy.

Copy yada's shape rather than inventing one: a `MEIDA_ENV` of `dev` | `prod` defaulting to
**dev**, an `ENVIRONMENTS` map, the cross-environment guard, and a `verify_database` on the
alembic head. The default matters more than the mechanism — it is the difference between
forgetting the variable and losing the catalog.

### The topology this has to fit

A dedicated always-on server is on order, expected around 2026-12. Prod moves there, the
database most likely with it, and dev stays on the laptop. So the connection shape inverts from
the usual one:

| | runs on | reaches the database by |
| --- | --- | --- |
| **prod** | the new server | `localhost` — app and database co-located |
| **dev** | the laptop | over the network, to that same server |

Both repos today hardcode `localhost` (`meida/environment.py:33`,
`yada/apps/core/environment.py:34-35`). That constant stays **correct for prod** and becomes
wrong for dev — the reverse of what a remote-prod move would normally do, and worth noting
because it makes prod the simple case. What dev gains is a host, credentials and TLS.

It also makes the cross-environment guard load-bearing rather than tidy. Both databases will
be reachable from one connection, distinguished only by a name suffix, so pointing dev at
`meida` instead of `meida_dev` becomes a one-character mistake against live vendor data.

**No staging environment**, and the new hardware argues for this rather than against it. Dev
and prod will already differ in machine, filesystem and network path — that separation is what
staging exists to simulate, and it will exist for free. A third name adds a database on the
prod host and tests nothing that dev does not already cover.

When a migration genuinely needs rehearsing against real volume, restore a prod dump into dev:
strictly more faithful than a long-lived third environment, and it cannot drift between
rehearsals. Revisit only if something outside these four repos becomes a consumer.

The cost is not neutral either. Every environment multiplies the work of each schema change,
and the catalog has to be seeded or copied per environment.

**The failure mode to design against is drift, not inadequate rehearsal.** Checked the same
day: yada's prod sat at revision `0001` while dev was at `0003`, two migrations behind, and the
only reason it surfaced was `verify_database` refusing to start. A third environment makes that
more likely, not less. Whatever is built here, make the off-head check loud and make `dev` the
default.

---

## 5. Revisit the concept registry over the data sources

**Designed 2026-11-27, then deferred** — see
[../planning/concept-registry-over-data-sources.md](../planning/concept-registry-over-data-sources.md) for the
measured inventory, the two-table design and why deriving a concept layer from the catalogs
answers the wrong question. Deferred behind the same sequence as the BLS catalogue: document
search first, then FRED over yada's MCP, then the other stores.

Four things to pick up, in this order, and the first three are not the registry:

1. **The cheap version, now.** Add a selector string per node to the gitignored coverage
   script and write a check that resolves each one against `series_catalog`, compares the
   declared spans to live bounds, and exits non-zero. No schema, no MCP tool, and the node
   list it needs already exists. Two or three hours, not one — and **it must split declared
   from stored** via `retrieval->>'tool'`, or it is worse than nothing: the Suicide node's
   catalog envelope spans 1950–2025 across 77 rows while exactly **one** of those rows is
   stored, so a naive check passes the one declaration that is provably wrong. Scope is
   about ten nodes, not 35. See §3 of the design doc.
2. **Land the series-catalog quality-fields CR — worth more than the registry.** The FBI
   client is built and its catalog entries sit in gitignored YAML; there are **no `fbi` rows
   in `series_catalog`**. Three of the nodes recorded as "available, not acquired" actually
   have data that cannot be reached, so any coverage check against the table today reports
   "still empty" and is wrong. Six further nodes are BLS-backed with no `bls` rows, the same
   error in the same direction.
3. **`git add -f` the two gitignored files, or publish a tracked table.** The one real gap
   the registry addresses is that the inventory is unreachable by anything but the author on
   this machine. Every agent class that exists today reaches files with Bash and psql, so
   this delivers more than an MCP tool would, sooner. meida registers 32 tools, zero
   `@resource`, there is no `.mcp.json` in any of the four repos, and yada's only
   MCP-consuming agent names four tools — so a 34th tool's consumer set is empty, not small.
4. **Then the registry**, if a cross-source concept question is ever actually asked. Only
   about 9 of the 35 nodes need cross-source resolution at all. If that stays true and
   nothing queries it, item 1 is the whole project.

**Before writing any selector, verify the facet filter against live data.** The first draft
specified `rate_type=crude` for the CDC homicide binding; that matches zero rows — the facet
key is `measure`, and no crude variant is stored. It had been transcribed from a prose
sentence the database contradicts.

---

## 6. Let `etf_price_series` return a field projection

**Measured 2026-11-29**, while fixing the 1 MiB SSE overflow on yada's ETF path. Optional,
and yada is already unblocked without it — but it fixes the *cause* rather than working
around it, and it pays off for every consumer, not just yada.

`ETFPriceRow` has 13 fields and one row serializes to **264 bytes**. One SSE event is
capped at 1 MiB (`max_event_size` defaults to `1024 * 1024` in `sse_within_origin`,
`mcp/shared/_httpx_utils.py:163`, and `mcp/client/sse.py:70` does not override it), so a
single reply holds about **3,970 rows — roughly 15.8 years of daily data**. Past that the
event is refused.

Almost none of that payload is read. Grepped across yada's `apps/`, `mcp_server/` and
`api/`, outside the one tool that writes them:

| field | uses |
| --- | --- |
| `open`, `high`, `low` | 0 |
| `adj_open`, `adj_high`, `adj_low`, `adj_volume` | 0 |
| `div_cash`, `split_factor` | 0 |
| `volume` | 0 on this path — its six hits are `apps/backtrader/db/trading_db.py`, a separate schema |

The series value is `adj_close`. Trimming a row to `date` + `adj_close` takes it from 264
to **43 bytes**, so the same 1 MiB holds **24,385 rows — about 97 years of daily data**, a
6x widening for one argument. Today those twelve unread fields are also written into every
`time_series_cache` row in yada.

### What to build

Add an opt-in projection to `get_etf_price_series`
(`meida/mcp_server/server.py:314`):

```python
fields: list[str] | None = None,   # None = every field, as today
```

**Opt-in, never a silent narrowing.** Goose and `meida/notebooks/etf/utils.py` call this
tool directly and may legitimately want OHLCV; and it is a published tool, so a changed
output shape hits a running Goose with a cached `tools/list`, the same hazard the yada
migration plan treats carefully for its own renames. Validate the field names against the
model and report an unknown one rather than dropping it, so a typo is not a silently
narrower series.

Worth doing at the same time: the FRED tool's `_PAGE` sizing in yada
(`apps/agentic/agents/data/caching_fred_tool.py:28`) measures ~75 bytes per observation
against the ETF tool's 264. That asymmetry is entirely field count, and a projection would make
the two paths comparable.

meida's own notebooks already hit it: the cell in `notebooks/etf/walkthrough.ipynb` that
fetches `AAPL` from 2010 to the latest day (about 4,200 rows) fails with `Server-sent event
exceeded the 1048576 byte limit` — found 2026-11-29 while re-running the notebooks after
§7, and independent of it (the rename does not change the payload).

### Why it is not urgent

yada now windows the date range instead — `_WINDOW_DAYS = 365 * 5` in
`apps/agentic/agents/data/caching_tiingo_tool.py`, with a `_MAX_WINDOWS` backstop
mirroring FRED's `_MAX_PAGES`. That is unbounded in range, so no amount of history fails;
it just carries 6x the bytes it needs on every call. The projection and the windowing are
complementary, not alternatives: windowing removes the ceiling, the projection removes the
waste.

Related: §2's move to Streamable HTTP does not make this unnecessary. That client caps SSE
events too — configurably, as `max_sse_event_size` (`mcp/client/streamable_http.py:482`) —
so the projection is worth having on either transport.

---

## 7. De-vendor the ETF price tools — DONE in meida

**Done 2026-11-29.** The other half of §7 in [../yada/yada-todo.md](../yada/yada-todo.md), which has the
owner's rule in full: Tiingo is the *current* provider, picked because it is free and lets
development proceed, and nothing may encode it. The rule is now in
[conventions.md](../conventions.md) and meida's `CLAUDE.md`.

Renamed in one change, with **no alias** — the published names went straight to the neutral
ones, so meida's code holds no vendor name at all:

| layer | before | after |
| --- | --- | --- |
| tools | `tiingo_series_info`, `tiingo_price_series` | `etf_series_info`, `etf_price_series` |
| published models (schema titles) | `TiingoSeriesInfo`, `TiingoPriceRow`, `TiingoPriceSeries` | `ETFSeriesInfo`, `ETFPriceRow`, `ETFPriceSeries` |
| client | `TiingoClient`, `TiingoAPIError` (`clients/tiingo.py`) | `ETFDataProvider`, `ETFDataProviderError` (`clients/etf.py`) |
| wire models | `TiingoMeta`, `TiingoPrice`, `TiingoPriceSeries` | `ETFDataMeta`, `ETFDataPrice`, `ETFDataPriceSeries` (`clients/models/etf.py`) |
| config | `TIINGO_API_KEY`, `TIINGO_BASE_URL` (with a default URL) | `ETF_DATA_API_KEY`, `ETF_DATA_BASE_URL` (both required, no default) |
| notebooks, tests | `notebooks/tiingo/`, `test_*tiingo*` | `notebooks/etf/`, `test_*etf*` |

Verified: 917 tests pass; the in-process `tools/list` shows `etf_*` and no `tiingo_*`, and the
two tools' published schemas contain no vendor name; live calls succeed through the renamed
variables; the ETF notebooks re-run cleanly except the pre-existing §6 failure. The only
remaining mentions in meida are documentation naming the current provider (`README.md`,
`.env.example`) and the configured base URL that `notebooks/etf/mcp.ipynb` prints.

`series_catalog` still holds no ETF rows. When one is added its `retrieval` names
`etf_price_series`, so the vendor stays out of meida's Postgres without further care.

### Still to do — in yada, and now required

meida no longer serves the old names, so yada's ETF path fails with `Unknown tool` until
these are updated: `SERIES_SOURCE_SPECS` in `series_fetch.py`, the `by_name[...]` lookups and
prompt text in `time_series_data_fetcher_agent.py`, and `CachingTiingoTool.name`. A running
Goose also needs restarting (or the meida extension toggled), since `tools.listChanged` is
false and it holds the old `tools/list`. See [../yada/yada-todo.md](../yada/yada-todo.md) §7.

### Related

§6 (the field projection) touches the same tool and is still open.

---

## 8. Retire the FRED YAML export — awaiting a decision

**Found 2026-12-05 while removing yada's side. Nothing in meida has been edited.**

`notebooks/fred/utils.py` holds a two-stage exporter that crawls FRED's category tree over
the MCP server and writes YAML: `find_leaf_categories()` → `category_data/` (204 KB), then
`export_finance_category_series()` → `series_data/` (206 MB). Those files were copied into
yada's `clients/fred/` and read by `fred_catalogue.build()` into Chroma.

**The exporter now has no consumer.** yada collects the catalogue straight from the FRED
API into Postgres (`fred_discovery.py`, driven by `clients/bin/fred_metadata.py`);
`build()`, its four readers and the Chroma collection are deleted in `7d9b85c`/`08c5838`,
and `clients/fred/` is off the disk.

The file list, the line numbers and three options are written up in
[`meida-fred-export-removal.md`](meida-fred-export-removal.md). The shape to know before
reading it: the eight `categories/*.ipynb` notebooks are **not** export drivers — each is a
hand-written exploration of FRED's category tree that happens to end with a
`find_leaf_categories()` call, and `finance.ipynb` alone is 41 code cells. Deleting them to
retire the exporter would throw away the mapping work. `series/series_info.ipynb` is the
opposite: nothing but the driver.

| | Scope | Cost |
| --- | --- | --- |
| **A** (recommended) | Drop the 206 MB series stage only; keep the category walk, which is a general-purpose utility over `fred_category_children` | −71 lines, 1 notebook deleted, 2 files edited |
| **B** | Retire the whole exporter | −144 lines, but nine notebooks edited to remove one function, and the category walk has to be rewritten if ever wanted again |
| **C** | Documentation only | Leaves a 206 MB generator that looks live |

Both output directories are gitignored and **stay on disk** either way — the user kept them
when yada's copies were deleted.

Out of scope for all three: `fred_category_children` and `fred_category_series` in
`mcp_server/server.py` stay. The export was their only programmatic consumer, but
`mcp.ipynb` and `walkthrough.ipynb` exercise both as tool demos and they are a published
MCP surface. Narrowing that is a separate decision.

**Verification:** nothing under `tests/` references either function (checked — no hit
outside `notebooks/` and `README.md`), so meida's suite is unaffected, which also means it
does not protect these edits. The notebooks are the only check that matters.
