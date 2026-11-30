# yada — Bugs

Known defects in the yada codebase, with enough detail to confirm and fix each.
Distinct from [known-issues.md](../known-issues.md) (cross-repo rough edges and
deferred decisions) and from the per-store references in this directory.

---

## FRED document store contains 19,810 duplicate documents

**Status:** open — confirmed by measurement, not yet fixed.

**The issue.** `.db/fred/chroma.sqlite3` holds **145,679 documents** covering only
**125,869** distinct `(series_id, category_id)` pairs. **19,810 documents are exact
repeats.** 9,905 pairs are affected and each appears exactly **three times**, so the
ingest was run three times over part of the corpus.

Not every extra document is a bug. A FRED series legitimately belongs to several
categories, and the loader deliberately emits one document per *(series, category)*
join so each carries its own category breadcrumb — that accounts for
125,869 − 123,119 = **2,750 correct extras** over the 123,119 distinct series. The
remaining 19,810 are true duplication.

Measured with:

```python
import sqlite3, collections

con = sqlite3.connect("file:.db/fred/chroma.sqlite3?mode=ro", uri=True)
rows = con.execute("""
    SELECT id, key, COALESCE(string_value, CAST(int_value AS TEXT))
    FROM embedding_metadata WHERE key IN ('series_id', 'category_id')
""").fetchall()

doc = collections.defaultdict(dict)
for doc_id, key, value in rows:
    doc[doc_id][key] = value

pairs = {(d["series_id"], d.get("category_id")) for d in doc.values() if "series_id" in d}
series = {d["series_id"] for d in doc.values() if "series_id" in d}

print(len(doc), len(pairs), len(series))   # 145679  125869  123119
```

**Root cause.** Two things combine, both in
`apps/agentic/core/document_loaders/fred_document_loader.py`:

1. Documents are added with **no IDs** (lines 194–196), so `langchain_chroma`
   generates a fresh `uuid4` per document on every run. Nothing can match an
   existing row, so a re-run always appends.
2. `load_document` never calls `self.delete_document(filename)` before loading.

Both sibling loaders get this right, and either pattern would fix it:

- `research_library_document_loader.py:53` — deletes by `filename` first.
- `etf/finance_database_loader.py:146-165` — `reload_all_documents()` wipes the
  collection, then reloads.

**Impact.** MMR retrieval can return the same series up to three times in one result
set, wasting slots in a `k=50` window and crowding out distinct matches. A full
rebuild also embeds ~16% more documents than necessary, which is real money and
time given the corpus size.

**Documentation drift — fixed 2026-11-07.** [data-store-fred.md](data-store-fred.md) had
enshrined the inflated number in two places. Both now state the three counts and the grain
explicitly and link here. The counts were re-measured independently against
`.db/fred/chroma.sqlite3` and reproduce this entry exactly: **145,679 rows / 125,869 distinct
`(series_id, category_id)` / 123,119 distinct series.**

The code defect below is **not** fixed — only the documentation of it. What the correction
changes in practice: the Chroma store covers 123,119 series against the Postgres catalogue's
854,318, so the gap between the two FRED stores is **6.9x, not the 5.8x** a naive row-count
comparison gives.

**To reproduce.** Open `.db/fred/chroma.sqlite3`, join `embedding_metadata` on `id`
to collect each document's `series_id` and `category_id`, then compare three counts:
total documents, distinct `series_id`, and distinct `(series_id, category_id)`. The
gap between the first and third is the duplication. Re-running
`python clients/bin/fred.py` grows the first count while leaving the third unchanged.

**The fix.** Preferred: pass explicit IDs to `add_documents`, keyed on
`f"{series_id}/{category_id}"`, which makes ingest an idempotent upsert and needs no
delete pass. Alternative: add a `reload_all_documents()` mirroring the ETF loader.

The general lesson for the coming document-store redesign: **every source needs a
stable natural document key.** CDC already has one (`series_id` embeds the dataset,
so all 2,502 are unique); FRED needs the compound `(series_id, category_id)`.

---

## `plot_report` never refreshes a stale series — every chart is the persisted snapshot

**Status:** open — proven against the live server 2026-11-28, not yet fixed.

**The issue.** The cache gives each series a TTL from its frequency (daily 1 day,
weekly 7, monthly 30, quarterly 90, annual 365) and `render_report_plot` is written to
refresh each member before drawing. On the MCP `plot_report` path that refresh is a
**silent no-op**, so the chart is drawn from whatever was last persisted, however old.

Measured. The *Crude Oil Prices* report holds three daily series, all past their TTL:

```
BEFORE  DCOILBRENTEU  end=2026-11-24  expires=2026-11-26 16:37:24
BEFORE  DCOILWTICO    end=2026-11-24  expires=2026-11-26 15:55:24
BEFORE  DHHNGSP       end=2026-11-24  expires=2026-11-26 16:53:49
```

`plot_report` was then called through the running server and returned a chart
successfully. Afterwards:

```
AFTER   DCOILBRENTEU  end=2026-11-24  expires=2026-11-26 16:37:24  stale=True
AFTER   DCOILWTICO    end=2026-11-24  expires=2026-11-26 15:55:24  stale=True
AFTER   DHHNGSP       end=2026-11-24  expires=2026-11-26 16:53:49  stale=True
```

Byte for byte unchanged. Nothing was fetched.

**Root cause.** `fetch_series_into_cache` (`apps/agentic/agents/data/series_fetch.py`)
needs `MCPToolRegistry` populated with meida's tools. Initialising it is async and
cannot happen at import, so `mcp_server/series_tools.py` added a lazy
`_ensure_registry()` — and calls it from exactly two places, `fetch_fred_series` and
`plot_series`, both in that module. `plot_report` is defined in `mcp_server/server.py`
and calls `render_report_plot` directly, which calls `fetch_series_into_cache` at
`time_series_report_plot_agent.py:222` (and again at `:430`) against an empty registry.
That returns `None` rather than raising, and the caller wraps it in
`try/except Exception` and logs at warning only on an exception that never comes.

Three things conspire to hide it: the function returns `None` instead of raising, the
caller swallows, and the chart still renders — correct-looking, just old.

**Order-dependent, which is why it looks intermittent.** `MCPToolRegistry` holds
class-level `_tools`/`_initialized`, so it is process-wide. If anything calls
`fetch_fred_series` or `plot_series` earlier in a server's life, the registry is
populated and `plot_report` *does* refresh from then on. A server that has only ever
served `plot_report` never refreshes at all.

**Documentation drift.** `mcp_server/series_tools.py`'s module docstring says the lazy
initialise fixes `render_report_plot`'s refresh "as a side effect of being the first
caller that needs the registry to work". That is true only for calls that pass through
that module. The sentence should be narrowed when the fix lands.

**To reproduce.** Pick a report whose series are past their TTL
(`SELECT native_id, expires_at, expires_at < now() FROM time_series_cache`), restart the
MCP server so the registry is empty, call `plot_report` on that report, and re-read
`expires_at` and `observation_end`. Both are unchanged. Calling `plot_series` first and
then `plot_report` refreshes, which confirms the registry is the variable.

**The fix.** Move the lazy ensure into `fetch_series_into_cache` itself, since that is
the function that actually requires the registry. One place instead of per-call-site, and
it covers `plot_report`, both `render_report_plot` call sites, and the chat agents at
once. Re-exporting `_ensure_registry` and calling it from `plot_report` would fix the
symptom while leaving the next caller to rediscover it.

Consider also making the failure visible: `fetch_series_into_cache` returning `None`
for "the registry has no such tool" is indistinguishable at the call site from "this
source is unknown", and both are currently swallowed.
