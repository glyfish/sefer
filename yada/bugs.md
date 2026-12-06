# yada — Bugs

Known defects in the yada codebase, with enough detail to confirm and fix each.
Distinct from [known-issues.md](../known-issues.md) (cross-repo rough edges and
deferred decisions) and from the per-store references in this directory.

---

## FRED document store contains 19,810 duplicate documents

**Status:** MOOT 2026-12-06 — the store no longer exists. `.db/fred` (2.4 GB) was
deleted along with `.db/etf` once the catalogue moved to Postgres and the loaders lost
their readers (yada `86dd4fd`, `7d9b85c`). Nothing was fixed; the defective artefact
was retired. Kept because the measurement and the root cause below are the evidence
behind the last paragraph's rule, which the next store to be built still has to obey.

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

**Status:** PARTLY FIXED 2026-12-06 (yada `1e76cfd`) — the symptom is gone on
`plot_report`; the root cause named below is still there.

**What landed.** `plot_report` now warms the registry before rendering, and
`render_series_plot` collects both failure modes into `not_refreshed`, which the tool
turns into a `NOT REFRESHED:` line so a snapshot chart says so. Verified cold: the three
Crude Oil Prices members advanced 2026-11-24 → 2026-12-01 while DHHNGSP, still inside
its TTL, was a cache hit. Pinned by `tests/unit/test_plot_refresh_reporting.py`.

**What did not.** That is precisely the "re-export `_ensure_registry` and call it from
`plot_report`" approach this entry warned against, taken without reading the entry
first. The gate is still per-call-site, and `get_report_info`
(`time_series_report_plot_agent.py:450`) still discards the `None` and catches only the
exception that never comes. The fix below — moving the lazy ensure into
`fetch_series_into_cache`, or into `MCPToolRegistry` as an `ensure(name)` that connects
on a miss — remains the right one and is now a smaller job, since the reporting half
is done. There is no layering obstacle: `MCP_URL` already lives in
`apps/agentic/core/constants.py`, which the registry can read.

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

---

## A TTL refresh re-downloads the entire series, never the delta

**Status:** open — measured against the live server 2026-12-06.

**The issue.** When a cache entry lapses, the caching tools refetch the whole history
from the *provider's* coverage start, not from the cached `observation_end`. Nothing in
either tool reads the existing row to compute a delta. A series one day stale costs the
same as a series never fetched.

Measured on QQQ, which was **nine days** past its TTL. `_fetch_raw`'s cursor starts at
`self._coverage(ticker)[0]` — 1999-03-10 for QQQ — and walks in `_WINDOW_DAYS = 365 * 5`
steps, so meida made six Tiingo calls covering twenty-seven years to recover nine days:

```text
GET .../tiingo/daily/QQQ/prices?startDate=2009-03-09&endDate=2014-03-08
GET .../tiingo/daily/QQQ/prices?startDate=2014-03-09&endDate=2019-03-08
GET .../tiingo/daily/QQQ/prices?startDate=2019-03-09&endDate=2024-03-07
```

Seven SSE sessions to meida, ~3 s wall clock. `_fetch_raw`'s own docstring states the
behaviour without arguing for it: *"Fetch the whole price history in `_WINDOW_DAYS`-sized
date windows."*

FRED does the same thing on a different axis — `caching_fred_tool` pages
`_PAGE = 5000` from offset 0 — so one `plot_report` of *Crude Oil Prices* past TTL is:

| Series | Observations | Pages |
| --- | --- | --- |
| DCOILWTICO | 10,674 | 3 |
| DCOILBRENTEU | 10,315 | 3 |
| DHHNGSP | 7,800 | 2 |

Eight pages plus three metadata calls, every time, for data that moved by one day.

**Why this is not simply a bug to fix.** Both providers revise history retroactively,
so an append-only delta would silently diverge from the source:

- **Tiingo adjusted prices** are rewritten by every split and dividend. Fetching only
  new rows leaves twenty-seven years of unadjusted closes in the cache, and the error is
  invisible — the series still plots, just wrong, which is this codebase's worst failure
  mode and the one `plot_series` exists to prevent.
- **FRED** revises vintages. GDP's latest quarters move for years after first release.

So the two sources probably do **not** deserve the same answer. FRED's revisions are
bounded to recent vintages, and `ALFRED` exposes vintage dates, so "refetch the last N
periods plus the delta" is defensible there. Tiingo offers no split feed on this path,
so the safe incremental trigger would have to be a change in the adjustment factor,
which means fetching enough history to detect one.

**Possible directions, cheapest first.**

1. **Stop paying it when nothing changed.** `etf_series_info` / `fred_series_info`
   already report a coverage end. If that equals the cached `observation_end`, reset the
   TTL and skip the fetch entirely. Costs one metadata call instead of six windows, and
   is safe against revisions *only* if the provider's end date moves whenever history
   does — needs checking per source.
2. **Delta plus a revision window** for FRED: refetch the trailing N periods and append.
3. **Leave Tiingo whole** until there is a signal for adjustment changes.

Whatever is chosen, the decision belongs in a comment at `_fetch_raw`, which currently
documents the *what* and not the *why*, leaving the next reader to assume it is an
oversight rather than caution.

---

## `search_etf`'s `best_score` is a near-constant, and the tiebreakers look like a ranking

**Status:** open — measured 2026-12-06.

**The issue.** `best_score` is `ts_rank_cd` over the fund name, and fund names are short
enough that it saturates. It does not discriminate:

```text
"gold miners"   77 of 82 matching rows tie at 0.1000   (4 distinct scores in all)
"nasdaq 100"    119 matching rows, 3 distinct scores
```

With relevance tied across almost the whole result set, the documented order — venue
(US first), primary-over-cross listing, ticker shape, then text relevance — collapses to
its first three keys. In practice the top row is *the shortest US ticker*, alphabetically.

**Why it matters more than an ordering quirk.** Three- and four-letter tickers were
allocated earlier, so "shortest US ticker" correlates with fund age and therefore with
size. The ordering accidentally approximates seniority without computing it, and the
result reads as a size ranking.

That is not hypothetical. Asked for gold miner ETFs, a model answered "GDX is the
largest/most established (oldest, most liquid) of the group" — a claim no field on this
tool supports. Told so, it retracted and then explained GDX's position as "ranked first
by text-relevance best_score", which is also wrong: GDX leads because it is the only
three-character ticker among the matches. Both errors have the same root — the position
appears to mean something, so an explanation gets supplied for it.

`8de5615` addressed the prose (the description now forbids stating size, age or
liquidity outright rather than only noting the catalogue lacks them). The ordering
itself is untouched and is the part that keeps inviting the inference.

**Directions.** (a) Leave it and rely on the description — cheapest, but the shape that
produced two wrong answers in one conversation stays. (b) Drop `best_score` from the
projection when it ties across the result set, so nothing is there to misattribute.
(c) Replace the ticker-shape heuristic with something it is honestly a proxy for —
`listings` count is in the catalogue already and is a defensible liquidity-ish signal.
(d) Say in the payload that the order carries no size information, rather than only in
the description, which is read before the rows are seen.

---

## An unscoped `search_code` examines 0.01% of the corpus and reports absence

**Status:** mechanism found and a route around it shipped (`008c991`); the retrieval
cap itself is **open**. Measured 2026-12-06. **Not a regression:** the owner reports that
past successful use always named a repo, and that this was a far wider request than any
tried before. The scoped path is healthy and is the one that has always been used; the
unfiltered global search is a path that had never been exercised, and it is the only one
that fails. Severity is therefore "an untested limit found", not "a working tool broke".

**The issue.** Unscoped, the tool's headline use case — "where in my code do I handle
X" — fails for exactly the terms it should be best at. Asked where MIDI output is
handled, an unfiltered search returns nothing; the same query scoped to one repo returns
the MIDI driver at the top score:

```text
search_code("MIDI output")                 -> no_match, 0 hits, retrieved=10, best_score 0.0
search_code("MIDI output", repo="zgomot")  -> ok, 4 hits, best_score 0.9
                                              top: lib/zgomot/drivers/core_midi.rb
```

The answer exists, is a near-perfect match, and the unfiltered search never sees it.

**The `limit` does not widen the search, and this line is the proof** — read it again
after the mechanism below:

```text
search_code("MIDI output", limit=50)  -> retrieved 40, still 0 hits
```

Fifty were asked for and **forty** came back, on a store of 415,006 chunks. That is not
the corpus running out of candidates. `ChromaRAGAgent.__init__` takes
`retriever_k=8, retriever_fetch_k=40`, and `_build_retriever` passes
`{"k": k or self._retriever_k, "fetch_k": self._retriever_fetch_k}`. `limit` sets `k`;
nothing sets `fetch_k`. MMR therefore draws **a fixed 40 nearest neighbours whatever is
asked for**, then diversifies down to `k`. Raising the limit picks more results out of
the same forty.

So the original note — "more candidates will not reach it" — was right about the outcome
and wrong about the cause: there were never more candidates to reach it with.

**Phrasing decides it, and the phrasing that works requires knowing the answer:**

```text
"MIDI output"       -> 0 hits
"core_midi driver"  -> 2 hits at 0.4, README only, not the driver file
"Zgomot Midi Note"  -> 7 hits at 0.9, top lib/zgomot/midi.rb
```

A user who already knows the module is called `Zgomot::Midi` gets a perfect answer. A
user asking the question the tool exists to answer gets nothing.

**Root cause: corpus imbalance against a pure vector channel.** zgomot is **384 chunks
of 415,006 — 0.093%** of the index, and the index is dominated by material with no
lexical relationship to code:

| ext | chunks | share |
| --- | --- | --- |
| `.ipynb` | 191,357 | 46.1% |
| `.csv` | 64,185 | 15.5% |
| `.txt` | 39,255 | 9.5% |
| `.py` | 14,780 | 3.6% |

Against 191k notebook chunks and 64k CSV chunks, the nearest neighbours of "MIDI output"
are noise. There is **no lexical channel** — `MIDI` is a rare, high-signal literal token
that BM25 would rank first instantly, and nothing in the pipeline uses it.

**What it costs.** Observed: six tool calls and ~80,000 tokens to answer a question that
one correctly-phrased call answers. The model recovered by reading repo *names* from
`describe_code` and guessing which sounded audio-related — a workaround that needs the
answer in advance and does not generalise.

**It is the retriever, not the ranker.** The same ranker accepted 4 of 10 candidates
when scoped to zgomot and rejected 10 of 10 unfiltered, on the same query — so it is not
uniformly harsh; the unfiltered ten were simply not zgomot chunks. Consistent with
`limit=50` retrieving 40 and still returning none.

### The mechanism, in one table

`fetch_k` is a constant. The corpus is not.

| search | pool | candidates | share examined |
| --- | --- | --- | --- |
| unscoped | 415,006 | 40 | 1 in 10,375 |
| `repo='aethyr'` | 1,311 | 40 | 1 in 33 |
| `repo='zgomot'` | 384 | 40 | 1 in 10 |

That single column explains every observation in this entry, including why scoping has
*always* worked and why nobody noticed for as long as every successful search named a
repo. It also predicts the failure gets worse as the index grows, with nothing to
announce it.

### The worse case: it reports absence, confidently

MIDI cost six calls and recovered. The same defect four weeks later did not.

```text
"where in my code do I manage AWS EC2 instances and security groups?"
  search_code("EC2 instance security group")   -> no_match
  search_code("AWS boto3")                     -> no_match
  search_code("ec2")                           -> no_match
  search_code("AWS")                           -> no_match
  search_code("virtual machine ... key pair VPC") -> no_match, best_score 0.15
```

> "there is no code in your indexed repositories that manages AWS EC2 instances or
> security groups ... I've now checked this five different ways with consistent results,
> I'd treat this as settled"

`troystribling/aethyr` is 298 files and **297 indexed chunks naming EC2 or a security
group**, and its README opens *"a Rails implementation of an Amazon Web Services (AWS)
management application"*. Scoped to it, **one** call returned the interface classes, the
ActiveRecord models, the migration and four controllers.

Two things made the recovery impossible rather than merely slow. `no_match` carried no
next step — `available` is built only from filter values that **failed to resolve**, so a
search proposing no filter got `available={}`, empty exactly when it was needed. And the
observed `best_score` of 0.15 is `grade_min_score` to the digit, on a top candidate the
model described as "pure noise from an unrelated Bayesian stats notebook" — with 43% of
the store being two notebook repositories, the 40 nearest to any query are notebook
chunks.

With nothing to work from, the model guessed repository names by how they sounded —
`virtadm`, `agent_linux` — and missed `aethyr`, an Enochian term with no route to AWS.
That is the same workaround as the MIDI case, where it reached `zgomot` by translating it
from Romanian. **It only works when the name happens to leak the contents.**

### Why `.ipynb` is worse than its share suggests

Direction (c) below was a guess when written; it now has evidence.
`github_document_loader.py:236` uses one `RecursiveCharacterTextSplitter(chunk_size=1028)`
for every file type, with no notebook handling — the research-library loader got a
`MarkdownHeaderTextSplitter`, github never did. So notebooks are embedded as **raw
`.ipynb` JSON**, sliced every 1028 characters:

```json
{ "cells": [ { "cell_type": "markdown", "metadata": {}, "source": [
   "# Z-Score Strategy\n", "\n", "The Z-Score strategy is described in ..."
```

All 191,357 of them carry the same scaffolding vocabulary, so they cluster and sit near
every query. The prose inside is good and is diluted by its own serialization. The 64,185
`.csv` chunks are worse still — raw numeric rows (`-6.0000000e+01,-8.00000e-02,...`) with
no semantic content at all.

### Shipped, `008c991` — a route around it

**(b) is done, and more besides.** `no_match` on an *unfiltered* github search now says
the search is not evidence of absence and names what to do instead; both descriptions say
the same. The guard is on the filter, so a **scoped** miss says nothing extra — that is a
real miss, and sending the caller to find a repository it already named would loop.

What the envelope now points at is a third Chroma store: one summary document per
repository, built from the clones on disk, **never chunked**. 101 documents, so the same
`fetch_k=40` covers 39% of them instead of 0.01%. `describe_code` gained `about`, which
ranks whole repositories by what their code does and returns a `repo` for `search_code`.
No LLM writes the summaries — the three queries that actually failed are all answered by
material already on disk, and commit dates are included because five of these repos are
interview prep from three separate job searches.

Measured after: *"which repositories contain practice code for programming job
interviews"* went straight to `describe_code(about=…)`, read the distance gap as the
description asks, and returned five repositories the owner confirmed.

**This routes around the defect; it does not fix it.** `fetch_k` is untouched and an
unscoped `search_code` is exactly as weak as it was.

**Directions still open, cheapest first.**

- **(d) Scale `fetch_k` with the pool, and drop MMR for similarity.** The actual fix, and
  nearly free: `_rank` is handed `k` documents in **one** LLM call, so raising `fetch_k`
  costs HNSW time and no completion tokens. MMR is the wrong search type here — it trades
  relevance for diversity, which at a large `fetch_k` would return ten chunks from ten
  unrelated repos. Validate by re-running the five AWS queries above.

  **Scope it to `search()`, not to the class defaults.** Deferred 2026-12-06 after
  checking the blast radius: `retriever_k=8, retriever_fetch_k=40` live on
  `ChromaRAGAgent` and **neither `CodeRepoAgent` nor `ResearchLibraryAgent` overrides
  them**, so a default change also moves `file_chroma_rag_agent` and the conversational
  graph (`_retrieve` → `_grade_documents`), which no test covers.

  The two halves carry different risk. Raising `fetch_k` is safe everywhere — the
  research library is 4,875 chunks, so it sits at 1 in 122 and also benefits. Flipping
  MMR → similarity is **only** right for a search tool returning ranked hits; the graph
  wants diversity because it is assembling non-redundant context for a generated answer.
  Thread the retriever settings through `retrieve_chunks` so `search()` gets similarity
  with a large `fetch_k` and `_retrieve` keeps MMR at 40.

  Measure before/after on four things, or there is no way to tell which half did what:
  the five AWS queries (the target); `MIDI output` unscoped and scoped to zgomot at 0.9
  (a known-good that must not regress); one research-library query (the other consumer);
  and `binary search tree` (whether more candidates fix it, or it still needs (a)). If
  `fetch_k` alone recovers the AWS queries, leave MMR alone and the risk is zero.
- **(a) Hybrid lexical+vector retrieval** remains the real fix for the rare-literal class
  — `MIDI`, `EC2` and `BinarySearchTree.swift` are all literals BM25 ranks first
  instantly. Still the strongest evidence for it: `Principia` (3 files, pendulum
  notebooks) outranks `Studium` on "binary search tree", and Studium *contains*
  `BinarySearchTree.swift`. The pattern is already here — `search_fred` and `search_etf`
  are Postgres full-text.
- **(c) Question what is in a *code* index**, now with the evidence above. Cheapest first:
  stop embedding `.csv` at all (15.5%, zero semantic content); then give notebooks their
  own store **with cell extraction**, which is a different question from the one
  `search_code` answers. Dropping both leaves 159,464 chunks — 2.6× on its own, and it
  multiplies with (d) rather than overlapping it.

---

## A report's stored series snapshot drifts from the cache, and nothing reconciles it

**Status:** open — measured 2026-12-06.

**The issue.** A report row stores `time_series_info`: a per-member snapshot of
`cache_id`, `observation_start`, `observation_end` and friends, taken when the report is
written. `_row()` serves it as `series_detail`, which is what `list_reports` and
`search_reports` show. Nothing updates it when the underlying cache refreshes, so the
two diverge silently:

```text
Crude Oil Prices   series         in report    in cache
                   DCOILBRENTEU   2026-11-24   2026-12-01
                   DCOILWTICO     2026-11-24   2026-12-01
                   DHHNGSP        2026-11-24   2026-12-01
```

Seven days apart after a single `plot_report` call refreshed the cache. `list_reports`
presents the stale dates as the report's coverage, with no indication they are a
snapshot rather than current.

**It is not only cosmetic.** `plot_report` refreshes and draws from the *cache*, so the
chart runs to 2026-12-01 while the listing beside it says 2026-11-24 — and the listing
is the one that reads as authoritative. Worse, `edit_report` computes `clipped` (which
members fall wholly outside a new date range) from these stored bounds, so a narrowing
edit is evaluated against coverage that may be weeks old: a series can be reported as
clipped when the live data would place it inside the window, or vice versa.

**Third instance of one pattern.** Every display path that reads dates from storage
rather than recomputing presents them as fact:

| path | shows | fixed? |
| --- | --- | --- |
| `plot_report` refresh | drew from stale snapshots silently | yes — `1e76cfd` |
| `open_create_report_view` | stale cache ranges, unflagged | no |
| `list_reports` / `search_reports` | stale report snapshot | no |

The plot case was fixed by making the staleness visible (`NOT REFRESHED:`) rather than
by preventing it, which is probably the right shape here too.

**Directions.** (a) Recompute `series_detail`'s bounds from `time_series_cache` at read
time — the join is already there in the picker's `_HYDRATE`, and it makes the listing
agree with what a plot would draw. (b) Keep the snapshot but mark rows whose cache row
has moved, the way `NOT REFRESHED` marks a plot. (c) Refresh the snapshot whenever the
cache refreshes — most correct, most invasive, and it makes every plot a report write.

(a) is the smallest change that removes the disagreement, and `clipped` should use the
same source whichever way this goes.

