# yada — bringing meida's remaining data sources in

Implementation plan for the order the owner set on 2026-12-06: **BIS, BLS, FBI first**
(well-defined models, FRED-shaped), **CDC next** (three components), **clio and voteview
last** (file downloads loaded into Postgres, like NVSR and WONDER).

Companion to [../planning/mcp-integration.md](../planning/mcp-integration.md), which holds the route taxonomy,
the topic-id contract and the per-source hazards. That document proposes a different
order; §6 here reconciles the two rather than overruling either.

## Where things stand

yada binds **4 of meida's ~30 tools** — `fred_series_observations`, `fred_series_info`,
`etf_price_series`, `etf_series_info`. Nothing else is referenced anywhere in the
codebase; the only other mentions are a vestigial `set_bls_env()` nobody calls and one
docstring.

| Source | meida tools | Series | How it is reached |
| --- | --- | --- | --- |
| **BIS** | 3 | **26,902** / 22 flows | own discovery tools; catalogue is gitignored `dataflow.yaml` |
| **BLS** | 5 | surveys + popular lists | own discovery tools; no `series_catalog` rows |
| **FBI** | 3 | **3,886** catalogued | `series_catalog` retrieval blocks |
| **CDC Socrata** | 6 | **2,346** catalogued | `series_catalog` retrieval blocks, fetched live |
| **CDC NVSR** | — | 171 stored | `timeseries_source_data` |
| **CDC WONDER** | — | 9 stored | `timeseries_source_data` |
| **clio** | — | **11,042** stored | `timeseries_source_data` |
| **clio_historical** | — | 391 stored | `timeseries_source_data` |
| **voteview** | — | 8 stored | `timeseries_source_data` |

Two facts shape everything below.

**The stored sources need no fetch logic at all.** `time_series_source`'s columns were
written to mirror yada's `time_series_cache`, and its `observations` contract matches
verbatim — "the hop from here into `time_series_cache` is a straight copy". One tool,
`timeseries_source_data(source, native_id, frequency)`, serves all 11,621.

**A catalogue entry names the tool that fetches it.** Every `series_catalog` row carries a
`retrieval` block whose **keys are the MCP tool's argument names**:

```json
{"tool": "cdc_series_data", "dataset_id": "hksd-2xuw", "concept": "alcohol_binge",
 "facets": {"state": "NJ", "race": "multiracial", "rate_type": "crude"}}
```

So one dispatcher reading `retrieval["tool"]` fetches any catalogued source with no
per-source code. Preserve that property through any redesign.

---

## 0. The shared prerequisite — do this first whatever the order

**`SERIES_SOURCE_SPECS` carries exactly one id keyword, and every remaining source needs
more than one.**

```python
# apps/agentic/agents/data/series_fetch.py
SERIES_SOURCE_SPECS = {
    "etf":  ("etf_price_series", "etf_series_info", CachingTiingoTool, "ticker"),
    "fred": ("fred_series_observations", "fred_series_info", CachingFredTool, "series_id"),
}
```

A 4-tuple ending in one kwarg name. `bis_series_data` takes a flow plus a dotted
positional key, `timeseries_source_data` takes three arguments, the FBI tools take
several, and `cdc_series_data` takes a dataset id plus a facet map. **This single shape
blocks every source in this plan**, which is why it is step zero rather than part of any
phase.

Replace the tuple with a spec object carrying `args(native_id) -> dict`. Everything else
about `fetch_series_into_cache` stays — the registry lookup, the TTL inside the caching
tool, the `cache_id`-preserving upsert.

Four smaller things belong here because every phase would otherwise repeat them:

- **A shared MCP response normaliser.** The adapter returns content blocks and each
  caching subclass calls `json.loads` on its own. Three more sources means three more
  copies; put it in one helper, which is also where the known block-parsing fixes land.
- **`_FREQUENCY_TTL_DAYS` additions** in `series_cache.py`: `BIENNIAL`, `DECADAL`,
  `EVERY 20 YEARS`, `EVERY 50 YEARS` cover 4,943 clio series. Drop the five `alpaca`
  entries in `_SOURCE_FREQUENCY_TTL_DAYS` and the `alpaca` row in `_SOURCE_TTL_DAYS` —
  that source exists nowhere else in the codebase.
- **`_CATEGORY_FIELD` entries** per new source, or the plot legend table loses its
  description column.
- **Registry warm-up.** `plot_report` had to be taught to call `_ensure_registry` after a
  chart silently rendered twelve-day-old data; any new source's tools need the same
  treatment, and the `required` startup list should name them so a stale server warns at
  boot instead of failing at first use.

**Done when:** `fetch_series_into_cache("fred", "GDP")` and `("etf", "SPY")` behave
exactly as before through the new spec shape, with the existing tests unchanged.

---

## Phase 1 — BIS and BLS

Both extend a pattern yada already has: a `Caching*Tool` subclass per source, like
`CachingFredTool`. Neither needs the dispatcher.

### BIS

`bis_series_data` returns observations for a **key of dot-separated dimension codes**, not
labels — `FREQ.OD_TYPE.OD_RISK_CAT.OD_INSTR.ISSUE_CUR.XD_EXCHANGE` for one flow, different
positions for another. Partial keys wildcard: `M.` is every monthly series in the flow,
`D.US+GB+JP` is three.

- **The native id must carry the flow as well as the key**, since the same key string means
  different things in different flows. Propose `bis/<flow>/<key>`, matching the topic-id
  convention the other sources use.
- **A wildcard key returns many series from one call.** Every other route in yada is one
  request → one series, which is what the cache key assumes. Either reject partial keys at
  the boundary or fan the response out into one cache row per series — decide before
  writing the tool, because it changes the caching contract rather than the parsing.
- **`BisClient` never applies scale.** `bis_series_data` returns `OBS_VALUE` raw, so a
  series whose dimension says "millions" arrives unscaled. Carry the scale into metadata
  and leave the value alone; silently scaling would make the cache disagree with meida.
- **Discovery is the open question.** There are no `series_catalog` rows — the catalogue of
  22 flows / 26,902 series lives in a gitignored `dataflow.yaml`. `bis_dataflows` and
  `bis_datastructure` exist and are enough to *decode* a key, not to find one from a
  description. See §5.

### BLS

- `bls_series_data` is the fetch tool; the notebooks batch by 50 through it. yada's cache
  is one series per row, so either call it singly or fan a batch out — the same decision as
  BIS's wildcards, and it should be made once for both.
- `bls_popular_series` returns ids and **no observations** — it is a discovery list and must
  not be wired as a data tool.
- `bls_all_surveys` / `bls_survey_info` are the survey-level discovery pair.
- **`notices` is a top-level field on every BLS model.** Carry it into cache metadata; BLS
  uses it to explain missing or preliminary months, and dropping it turns an explained gap
  into an unexplained null.
- **FRED/BLS overlap is a real conflict, not a tidiness concern.** CPI, unemployment and
  payrolls exist under both a FRED id (`UNRATE`, `CPIAUCSL`) and a BLS id (`LNS14000000`,
  `CUUR0000SA0`). Once both are reachable, the same statistic answers twice with different
  ids, titles and units vocabularies. `data-sources-backlog.md` §1 treats this as its own
  reconciliation task; this plan needs only a decision about **which one a search prefers**,
  recorded before BLS is reachable rather than after a user notices the duplicate.

**Done when:** a BIS key and a BLS series id each fetch into `time_series_cache` with
correct `observation_start`/`observation_end`, plot on the existing path, and survive a
TTL refresh without a duplicate row.

---

## Phase 2 — FBI, and CDC Socrata for free

**This is the adjustment I would make to the stated order, and it reduces the work rather
than reordering it.** The FBI is not like BIS and BLS: its 3,886 series are **catalogued**,
with complete `retrieval` blocks, exactly like CDC Socrata's 2,346. They are the same
route and they share one piece of machinery.

Build `fetch_from_retrieval(retrieval, series_id)` — dispatch on `retrieval["tool"]`, pass
the rest of the block as arguments — and both sources arrive together. Writing per-source
FBI code in phase 1 instead means writing code the dispatcher subsumes two phases later.

Take **CDC Socrata first within this phase**, because it exercises the live-fetch path with
no policy decision attached, then the FBI, which has three of its own:

- **`notices` into cached metadata**, as with BLS. A run of unfiled months otherwise
  becomes nulls with nothing explaining them.
- **Where the FBI catalogue lives** — `mcp-integration.md` §5 has this open.
- **Agency scope.** The catalogue deliberately does not enumerate agencies; the five
  catalogued ORIs are enough to exercise the path, and the general case is a discovery
  question, not a fetch one.

One guard for CDC Socrata: `cdc_series_data` has `limit=1000`, **no offset and no vendor
total**, so a truncated result is indistinguishable from a complete one. Set
`truncated: true` in cache metadata when `row_count == limit`.

Also in this phase, because it is what makes the catalogue reachable at all: wrap
`series_catalog_search`, `series_catalog_concepts` and `series_catalog_entry` as
deterministic calls, returning the rows **plus the raw `retrieval` block**. Two contracts
the tool enforces that the caller must honour — `limit` clamps silently to 200, and results
are `ORDER BY series_id`, so a truncated result is the **alphabetically first** *n*, not the
best *n*. Report `total` against `returned` and never present a truncated list as complete.

**Done when:** a CDC Socrata series and an FBI series both fetch through one dispatcher
with no source-specific branch, and `series_catalog_search` returns entries whose
`retrieval` block feeds it directly.

---

## Phase 3 — the stored sources, all five at once

`timeseries_source_data` serves clio, clio_historical, cdc_nvsr, cdc_wonder and voteview.
One `CachingTimeseriesSourceTool` registered for all five; **the marginal cost of sources
two through five is zero.** CDC NVSR and WONDER come in here rather than with the rest of
CDC, because what they share with clio and voteview — being spreadsheet-derived and stored
— matters more than their publisher.

Two details decide whether the tool works:

- **`_fetch_raw` must wrap the observation list as `{"observations": [...]}`.** The plot
  loader reads `entry["observations"]["observations"]`; meida stores a bare array.
- **Stash the fetched record on the instance** so `_fetch_metadata` reads it instead of
  making a second call. Instances are built per call, so the stash is safe.

Carry the record's source-keyed `metadata` into the cache unchanged: it already arrives in
the `{source: {field: [value]}}` shape `metadata_where` expects, with
`observation_start_int` / `observation_end_int` mirrors. **These become the first sources
filterable in Postgres with no vector store involved.**

Two data shapes must **break rather than bridge**:

- **Clio-Infra has 722 gaps longer than a year**, the longest 117 years.
- **Voteview's gated Congresses are absent, not null.**

A plot that interpolates across either draws through values nobody ever computed. Decide
the gap policy here, not in the plotting code.

One semantic to preserve: in meida, `expires_at` means **"due for an update"**, not "stale,
re-fetch". There is no live API behind these series. `timeseries_source_stale` is a query
you run deliberately; yada's cache TTL must not be wired to trigger a re-pull.

**Done when:** a clio series and a voteview series plot correctly with their gaps intact,
and a `metadata_where` filter returns stored-source series from Postgres alone.

---

## 5. Decisions needed before coding

1. **BIS and BLS discovery.** Neither has `series_catalog` rows. Three options: fetch-by-id
   only in the first pass (cheapest, and reasonable if the owner knows the ids); build a
   yada-side catalogue as `fred_discovery.py` did for FRED's 854,318 series; or have meida
   write catalogue rows, which makes them route B and nearly free here. **This is the one
   decision that changes the size of phase 1 the most.**
2. **Batch and wildcard responses.** BIS partial keys and BLS 50-id batches both return many
   series per call, against a cache that assumes one. Reject at the boundary, or fan out?
   One answer for both.
3. **FRED/BLS duplicate statistics.** Which id a search prefers, recorded before BLS is
   reachable.
4. **Gap policy for clio and voteview** — break the line, or mark the absence.
5. **Does the FBI move to phase 2?** The recommendation above. It is the only change
   proposed to the stated order, and it saves work rather than costing it.

## 6. Why this order differs from `mcp-integration.md`

That document orders by **marginal cost given the dispatcher exists**: route A (stored,
11,621) and route B (catalogued, 3,886 + 2,346) are near-free once the machinery is built,
so its Wave 0 does them first and leaves BIS and BLS as "the genuinely document-store-gated
sources".

This plan orders by **what extends a pattern yada already has**. BIS and BLS each need a
`Caching*Tool` subclass, which is the thing yada has built twice and understands; the
stored and catalogued routes need new machinery first. Starting with the familiar shape
front-loads less architectural risk.

Neither ordering is wrong, and the volume argument favours this one: **BIS alone is 26,902
series — more than every stored source combined.** The cost is that phase 1 writes
per-source code the dispatcher would later subsume, which is bounded, and is why the FBI
should move to phase 2 rather than be written twice.

The label "document-store-gated" in that document means *not in the unified catalogue* — it
is not a claim that BIS and BLS are unusable. Both have working discovery tools of their
own, which is exactly how FRED works today.
