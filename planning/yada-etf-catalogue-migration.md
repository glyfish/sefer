# yada — ETF catalogue into Postgres

Moving the ETF catalogue out of Chroma, following the FRED pattern where it fits and
deliberately diverging where it does not.

Planned 2026-11-28, revised 2026-11-29 after the ordering question was settled by
measurement. Figures marked **(m)** were measured on 2026-11-29 against
`financedatabase` 2.4.0, the live `.db/etf` store, and a 32,270-row prototype built in
`yada_dev` and dropped afterwards. Where this disagrees with
[yada-fred-etf-postgres-design.md](yada-fred-etf-postgres-design.md) §4.2 or
[../yada/data-store-etf.md](../yada/data-store-etf.md), those predate the package pin and
this document wins; step 8 fixes them.

No migration is written yet. Two decisions remain open (§Open), one of which changes the
DDL.

---

## 1. What the source actually is

`fd.ETFs().select()` returns one static DataFrame from a pinned pip package — not an API.
**(m)** 32,270 rows keyed on `symbol`, zero duplicates, and exactly ten columns:

```text
name  currency  summary  category_group  category  family  exchange  mic  isin  delisted
```

That single fact sizes the work. There is no tree, no many-to-many, no paced crawl and
nothing to resume: the whole load is one DataFrame into one table inside one transaction.

What the ten columns do **not** contain, which shapes everything downstream: no AUM, no
volume, no expense ratio, no inception date, and **no country**.

Measured shape **(m)**:

| | |
|---|---|
| rows / duplicate symbols | 32,270 / 0 |
| `delisted` true / false | 1,716 / 30,554 |
| null `name` | 8 (all 8 also null family, group and category) |
| distinct family / group / category | 637 / 19 / 32 |
| distinct exchange / mic / currency | 63 / 60 / 33 |
| `category` coverage | 26,402 (82%) |
| rows with no `family` | 2,040 |
| `summary` non-null | 28,112 — median 314, p95 812, max 2,750 chars |
| `isin` non-null / distinct / max reuse | 24,969 / 12,760 / 16× |
| literal `"N/A"` anywhere | 0 — the sentinel is an invention of the readers |

## 2. Why this is not a FRED-shaped problem

### 2.1 The taxonomy is two flat facets, not two levels

**(m)** `category` is *not* nested under `category_group`: 20 of 32 categories appear in
more than one group, across 117 distinct pairs. So none of FRED's tree machinery has an
analogue — no `parent_id`, `category_path`, `walked_at`, `rebuild_paths`,
`WITH RECURSIVE`, `_subtree_ids`, `MAX_DEPTH`, or `series_here` vs `series_in_subtree`.

Also not copied, each for its own reason:

- **Membership tables.** Each fund has exactly one value per facet. No
  `etf_series_category`, no `DISTINCT ON (series_id)` provenance.
- **The derived subcategory subsystem** (`fred_subcategory*`, centroids, `PROMPT_VERSION`,
  `LEAF_CAP`). It exists because FRED's taxonomy bottoms out at 134 categories holding
  500+ series with zero children. 19 groups × 32 categories need no clustering or LLM
  naming.
- **`fred_category_scan`.** A per-unit reconciliation table exists because FRED collection
  is ~10,400 fallible HTTP calls. Here reconciliation is `len(df)` against rows written —
  one row, not a table.
- **`fred_frequency_class` and `refresh_derived`'s p95 currency cutoff.** `delisted` is
  given by the source; there is nothing to derive.

What *does* transfer: the generated `tsvector` + GIN, the partial-index idiom,
raw-for-display beside derived-for-filtering, `_RESOLVERS`-style reported ambiguity,
facet vocabularies generated from live counts, and the whole outcome envelope
(`filters_requested` vs `filters_applied`, `total` beside `limit`, ambiguity under
`available` rather than guessed).

### 2.2 The loader truncates, and that is the FRED pattern — not a departure

An earlier draft of this plan said to "invert FRED's never-delete rule". That was wrong.
There is no single rule to invert; yada has three FRED write patterns, and
`fred_discovery.py`'s own docstring states the criterion for choosing between them:

| Module | Semantics | Precondition it names |
|---|---|---|
| `fred_catalogue.build()` | `DELETE` all, then batched `INSERT`, one transaction | source is a local file read in one pass |
| `fred_discovery.py` | upsert only, never deletes | source is ~1,100 paced HTTP requests, any of which can fail |
| `fred_subcategory.clear_category()` | scoped delete of one category's derived rows | a rebuild that appended would double every node |

`fd.ETFs().select()` satisfies the first precondition exactly, so `etf_catalogue.build()`
copies `fred_catalogue.build()`. The legacy Chroma loader's `reload_all_documents()`
already did truncate-then-insert, so this *preserves* ETF behaviour; it only gains
atomicity, which Chroma could not offer — `reset_collection()` followed by a failed
ingest leaves an empty store.

Record in the migration docstring that `fred_catalogue.build()` is the precedent, and why
upsert would be wrong here: `fred_discovery.surplus_categories()` documents the cost of
never-delete under upsert — category 34111 held 2,398 memberships against FRED's 1,398,
the surplus 1,000 being a retired `ALLQ*` family left by a superseded loader. That
function is reporting-only; pruning is still unimplemented. Copying never-delete would
permanently strand symbols the package drops between releases, with no scan table able to
notice.

### 2.3 One hazard the FRED loader structurally cannot have

`fd.ETFs().select()` accepts filters, and the legacy `reload_all_documents()` passes them
through *after* an unconditional `delete_all()`. **(m)** `exchange="PCX"` wipes 32,270 and
writes back 3,269 — a 90% catalogue loss that logs as success.
`fred_catalogue.build()` cannot do this because `read_source()` takes no arguments.

**`etf_catalogue.build()` must either take no filters, or refuse to delete when one is
set.** Truncate-and-rewrite is only safe when the read is unconditionally whole, which is
a tighter condition than "one pass".

## 3. The decided design

### 3.1 Filters

`family`, `region`, `exchange`, plus the existing `category_group`, `category`,
`currency`. `country` is stored but not advertised (§3.3).

`category` is **never** required or defaulted — 5,868 funds have none, so a category
filter is also a completeness filter and `filters_applied` must say so. `family` likewise
cannot be required: 2,040 rows have none, so every family join stays `LEFT`.

### 3.2 Ordering — the question that blocked this plan

The earlier draft concluded no principled order existed, since the dataset has no
popularity analogue. That was wrong; the signal is just not the one anyone expected.

```sql
ORDER BY (region = 'US')       DESC,   -- venue, via etf_exchange
         (symbol !~ '\.')      DESC,   -- a primary listing, not a cross-listing
         (length(symbol) <= 3) DESC,   -- empirical: flagship tickers are short
         rank                  DESC,   -- ts_rank_cd
         symbol
```

**(m)** Scored over 20 queries with a known-correct answer (QQQ for "nasdaq 100", HYG for
"high yield bond", TLT for "treasury bond", …):

| Ordering | top-3 | top-5 | top-10 | median rank |
|---|---|---|---|---|
| `ts_rank_cd` only | 3/20 | 3/20 | 7/20 | 215 |
| + US venue first | 3/20 | 3/20 | 7/20 | 35 |
| + plain ticker, ticker ≤3 | **9/20** | **10/20** | **16/20** | **6** |
| + family size, raw `DESC` | 11/20 | 12/20 | 15/20 | 3 |
| + family size, banded ≥300 | 9/20 | 14/20 | 16/20 | 4 |

Family size is **not** in the final ordering, by decision: family is a filter with a
listable vocabulary, and sorting rows by issuer size reorders results for a reason the
caller did not ask about. (Raw family size also breaks badly where the answer is not
BlackRock's — it drops VTI from #1 to #29 for "total stock market", because BlackRock has
5,133 funds against Vanguard's 897.)

**(m)** `region = 'US'` — pink sheets included — scores identically to a hand-maintained
four-MIC set (`ARCX, BATS, XNAS, XNYS`): top-3 9/20, top-10 16/20, median 6. The
ticker-length tier already excludes the OTC noise, whose tickers are five characters
(`VPLCF`, `ISTXF`, `HZNSF`). So **no MIC literals appear in tool code**; all venue
knowledge lives in the seeded table, which is the same principle that keeps
`category_group` generated rather than hardcoded.

#### The ticker-length tier is empirical, and its justification is unknown

This must be written into the tool description honestly, because two plausible
explanations are wrong or untestable:

- **Scarcity is disproven. (m)** Only 827 of 17,576 possible three-character tickers are
  in use by live US dotless ETFs, so the space is not exhausted and issuers are not
  rationing it.
- **Age is untestable.** There is no inception date in the source.

**(m)** What is measured is the distribution and the result:

```text
US region, live, dotless: 6,047 funds
  2 chars:    35   (0.6%)
  3 chars:   827  (14.3% cumulative)
  4 chars: 4,944  (96.0% cumulative)   <- the modern default
  5 chars:   241
```

The tier selects 862 of 6,047 (14%). **Known risk:** if it does track listing age, a
recently launched fund gets four characters and sorts below all 862 regardless of
relevance, and at `limit=10` any query matching ten or more short-ticker funds shows
nothing else — which broad queries will do. Two mitigations, in order of preference:

1. It is the *third* tier, so it only reorders within US dotless matches, and `rank`
   still sorts inside it.
2. **Recorded alternative, not implemented:** make it a multiplicative boost
   (`ts_rank_cd(...) * CASE WHEN length(symbol) <= 3 THEN 1.5 ELSE 1 END`) so a strongly
   matching four-character fund can beat a weakly matching three-character one. Adopt
   this if the first week of real use buries new launches.

Never describe this ordering as "most popular first". It ranks venue, listing shape and
match quality — publish that rule in the generated description, the way `search_fred`
publishes "ranked by FRED's own popularity score".

### 3.3 Country is a rollup of exchange, and Europe is one bucket

There is no country column, and the obvious derivation is a trap. **(m)** The listing
venue barely predicts domicile outside North America:

| Listing venue | Funds | Domicile by ISIN prefix |
|---|---|---|
| `XETR` Frankfurt | 3,731 | IE 63% · LU 26% · **DE 6%** |
| `XLON` London | 2,982 | IE 66% · LU 17% · XS 10% (GB <3%) |
| `XSWX` Swiss | 2,662 | IE 72% · LU 21% · **CH 3%** |
| `XAMS` Amsterdam | 664 | IE 81% · LU 10% · **NL 3%** |
| `ARCX`/`BATS`/`XNAS` | 6,530 | **US 100%** |
| `XTSE` Toronto | 1,913 | **CA 100%** |

Europe is overwhelmingly Irish and Luxembourg UCITS funds cross-listed onto local venues,
so splitting it into 30 countries is noise. **(m)** The region rollup:

| Region | Rows | Distinct funds | Venues | Listings per fund |
|---|---|---|---|---|
| **Europe** | 19,911 | 7,794 | 30 | **2.55** |
| **US** | 6,894 | 6,840 | 7 | **1.01** |
| Asia-Pacific | 2,339 | 2,217 | 15 | 1.06 |
| Canada | 2,023 | 1,952 | 2 | 1.04 |
| Latin America | 890 | 759 | 3 | 1.17 |
| Middle East & Africa | 202 | 189 | 5 | 1.07 |

Europe is 62% of the store but only 7,794 actual funds; the 30 European venues contribute
~12,100 rows of pure redundancy. Every other region is ~1.0, so cross-listing is almost
entirely a European artifact.

Three distinct meanings of "country" exist and must not be conflated. The tool
description says **listing venue country**, explicitly, because someone filtering
`region='Europe'` expecting European funds gets Irish UCITS listed in Frankfurt:

| Meaning | Source | Coverage |
|---|---|---|
| where it trades | `exchange` → `region` / `country` | 100% (8 rows null) |
| where it is domiciled | ISIN prefix, 31 countries | 77%, and 45% of the store is IE+LU |
| what it invests in | `category_group` / `category` / `summary` | 82% for category |

### 3.4 Collapse granularity

**(m)**

```text
rows                              32,262
distinct (name, family)           19,202
distinct (name, family, region)   19,803   <- the key
distinct (name, family, exchange) 30,953   <- barely collapses
```

`DISTINCT ON (name, family, region)` crushes the eight-German-venue noise while keeping a
US listing distinct from its European twin — which matters because only the US one is
likely fetchable through Tiingo. The 601-row difference from `(name, family)` is funds
genuinely listed in more than one region.

Why this is needed at all: **(m)** `query="gold"` is 611 rows over 392 names and the top
five names carry 9–10 symbols each, so an uncollapsed `limit=10` returns *VanEck Vectors
Gold Miners UCITS ETF* ten times and no second fund.

## 4. Steps

### 4.0 Done

The stray `Next` token in `mcp_server/series_tools.py` is repaired; the tree is
byte-identical to `HEAD`, 584 tests pass, the live server serves 20 tools.

### 4.1 Tiingo date-windowing — DONE 2026-11-29

`apps/agentic/agents/data/caching_tiingo_tool.py` now windows the date range instead of
asking for the whole history in one request: `_WINDOW_DAYS = 365 * 5`, `_MAX_WINDOWS = 40`
as the backstop mirroring FRED's `_MAX_PAGES`, and coverage bounds from `get_meta` rather
than walking to today — because 1,716 catalogue funds are delisted, and walking backward
from today would stop at the first empty window, which for those is the first one tried.
An empty window is deliberately **not** read as the end of the series, the inverse of
FRED's "a short page is the last page". 28 unit tests, no live call yet.

Two things in it are worth knowing before reading the code. A degenerate coverage range
(bounds transposed, or a start in the future) discards **both** bounds and walks the floor
instead of repairing one, because repairing either end bets on an unobservable guess about
which field the vendor got wrong, and guessing wrong loses the recent end. And
`_fetch_metadata` returns `frequency`/`units` unconditionally: they are constants of this
source, and returning `{}` on an info-tool failure filed the series under
`(tiingo, SPY, 'unknown')` instead of `'daily'` — `frequency` is part of
`uq_tsc_source_native_frequency`, and that duplicate row made the ticker stop caching
entirely.

Six defects in the first version were found by adversarial review after the author's own
tests passed on three of them; see the commit for the mutation-tested set.

### 4.2 `alembic/versions/0017_*.py`

Head is `0016_consolidated_schema`, so this catalogue is 0017. The chain was squashed
on 2026-11-29: fifteen revisions became one baseline, because `0001` had created 29
tables, 8 views and 4 schemas of which only two tables survived to head — the trading
domain and `price_series` were built and then dropped again, having never held a row.
`0016` is the schema as it is, and it is also where the pattern to copy now lives: the
generated-tsvector-plus-GIN shape that `0005` introduced for `fred_series` is in there
verbatim (`title_tsv`, `idx_fred_series_title_tsv`), as is `fred_subcategory`'s
two-column variant. Keep the house habit of a docstring recording the measurement that
justifies each column.

```sql
CREATE TABLE etf_fund (
  symbol      text PRIMARY KEY,   -- 32,270, zero dups; leading zeros exist (0050.TW)
                                  -- so text, never numeric
  name        text,               -- NULL for 8 rows
  family      text,               -- 637 values; NULL for 2,040 rows
  category_group text,            -- 19 values, closed
  category    text,               -- 32 values, closed; 82% coverage
  exchange    text,               -- yfinance code, 63 values; FK to etf_exchange
  mic         text,               -- ISO 10383, 60 values; display and cross-reference
  currency    text,               -- 33 values
  isin        text,               -- NOT unique: 12,760 distinct over 24,969, one reused 16x
  summary     text,               -- 28,112 non-null
  delisted    boolean NOT NULL DEFAULT false,
  search_tsv  tsvector GENERATED ALWAYS AS (
      setweight(to_tsvector('english', _dehyphen(name)),   'A') ||
      setweight(to_tsvector('english', _dehyphen(family)), 'B') ||
      setweight(to_tsvector('english', coalesce(category_group,'') || ' ' ||
                                       coalesce(category,'')),  'C') ||
      setweight(to_tsvector('english', _dehyphen(summary)), 'D')) STORED
);
CREATE INDEX idx_etf_fund_tsv    ON etf_fund USING GIN (search_tsv);
CREATE INDEX idx_etf_fund_family ON etf_fund (family);
CREATE INDEX idx_etf_fund_catgrp ON etf_fund (category_group, category);
CREATE INDEX idx_etf_fund_live   ON etf_fund (symbol) WHERE NOT delisted;

CREATE TABLE etf_exchange (
  exchange text PRIMARY KEY,      -- 63 rows, seeded from measured data
  mic      text NOT NULL,
  name     text NOT NULL,
  country  text NOT NULL,         -- ISO 3166 alpha-2, 44 values
  region   text NOT NULL          -- 6 values: the advertised facet
);

CREATE TABLE etf_family (
  family   text PRIMARY KEY,      -- 637 rows
  brand    text,                  -- hand-seeded; NULL where family IS the brand
  funds    int NOT NULL,          -- derived, rebuilt in the loader transaction
  us_funds int NOT NULL
);

CREATE TABLE etf_load (           -- the whole reconciliation, one row
  source text PRIMARY KEY, package_version text NOT NULL,
  fund_count int NOT NULL, delisted_count int NOT NULL,
  loaded_at timestamptz NOT NULL DEFAULT now()
);
```

#### The hyphen normalisation is not optional

**(m)** `to_tsvector('english', 'NASDAQ-100 Index')` yields `'nasdaq'`, **`'-100'`**,
`'index'` — Postgres lexes `NASDAQ-100` as a word followed by the *signed integer* `-100`,
so a query for `100` can never match it. QQQ was therefore **absent from the candidate
set** for `"nasdaq 100"` despite its summary reading "NASDAQ-100 Index®".

`_dehyphen(c)` above stands for:

```sql
regexp_replace(coalesce(c, ''), '([A-Za-z])-([0-9])', '\1 \2', 'g')
```

**(m)** `regexp_replace` **is** permitted in a generated column — unlike `unaccent()`,
which fails as "generation expression is not immutable". Apply the same normalisation to
the query string. Scope: 290 rows by name, 376 by summary — `Nasdaq-100`/`NASDAQ-100`
(487 occurrences), `TOPIX-17`, `TA-35`, `TA-125`, `LIF-600`, `Growth-100`. With the fix,
`"nasdaq 100"` finds QQQ at #7.

Do **not** install `unaccent`: non-ASCII names are 3% of rows and all have ASCII tickers.

The four-weight vector roughly doubles recall over name-only (`inverse treasury` 7→33,
`dividend growth` 98→315, `emerging markets small cap` 15→83) while `setweight` keeps
name dominant.

**Done when:** `alembic upgrade head` and `downgrade -1` both clean on `yada_dev`.
**(m)** the prototype of the same 32,270 rows measured **39 MB** total relation size,
against Chroma's 1.3 GB.

### 4.3 The loader

`apps/agentic/db/etf_catalogue.py` with `build()` copying `fred_catalogue.build()`'s
shape: one transaction, `DELETE` then batched `INSERT` at 5,000 rows. `clients/bin/etf.py`
as a thin argparse shell with `status` / `load`, mirroring `fred_metadata.py`, where
`status` compares `etf_load.package_version` against
`importlib.metadata.version("financedatabase")`.

- **No filter arguments**, per §2.3.
- Load **all 32,270 rows, including the 8 with a null name.** Skipping them is why Chroma
  holds 32,262.
- Write SQL `NULL`, never the string `"N/A"`. **(m)** there are no literal `"N/A"` values
  in the source; the `N/A` special-casing in `series_metadata.py` and the ETF agent's
  `val()` goes away in steps 4 and 7.
- Rebuild `etf_family` inside the same transaction, so its counts cannot go stale.
- Seed `etf_exchange` from the corrected 63-row table (§4.3.1), **not** from
  `exchange_metadata.py`.

#### 4.3.1 `exchange_metadata.py` is wrong in four ways and gets deleted

**(m)** It holds 50 entries against the 63 codes the data uses:

- **15 codes missing entirely — 1,481 rows with no country:** `NSE` 387, `HKG` 249,
  `SHZ` 166, `STU` 115, `BSE` 104, `SGO` 102, `SHH` 91, `JNB` 89, `SAO` 60, `JKT` 45,
  `NZE` 39, `KLS` 14, `WSE` 12, `IOB` 7, `ISE` 1.
- **2 wrong, 3,020 rows, both moving US funds offshore:** `BTS` labelled Slovakia is
  **Cboe BZX (US)**, 1,814 rows including ARKK; `NGM` labelled Sweden is **Nasdaq (US)**,
  1,206 rows including **QQQ and TLT**. This is why the US universe reads 3,874 instead
  of 6,894.
- **2 entries matching zero rows:** `ASE`, `NIM` — the same two `llm_filter_extractor`
  advertises.
- **`location` is free text, not a code** — one value is `'UK / Europe'`, which is not a
  country and cannot be filtered on.

Net: country is wrong or absent for 4,501 of 32,270 rows (14%), concentrated in the
venues that matter most. Its `CURRENCIES` dict has the same problem: 24 entries against
33 currencies in the data, missing `BRL CLP HKD IDR INR MYR NZD PLN ZAC`.

**(m)** The corrected seed resolves every code in the data: 63 venues, 44 countries,
6 regions. US 6,894 (`BTS NCM NGM NMS NYQ PCX PNK`), GB 3,045 (`AQS IOB LSE`),
CH 2,662 (`EBS`), CA 2,023 (`NEO TOR`), DE ~10,375 across eight venues
(`GER FRA BER DUS MUN HAM STU HAN`), then 39 more.

#### 4.3.2 `etf_family.brand`, and why it is hand-seeded

**(m)** `iShares` appears **0 times** in the `family` column and 4,841 times in fund
names. `SPDR`: 0 and 1,148. So `family="iShares"` returns nothing today, and the
`_RESOLVERS` relaxation cannot rescue it because no family *name* contains the string
either.

**(m)** Do not auto-derive it. The obvious rule — dominant leading token of the family's
fund names at a 70% floor — gets both critical cases right (iShares 90%, SPDR 77%) and
then mangles a dozen others by truncating multi-word brands: `Global X Funds` → `Global`
(92%), `First Trust Advisors` → `First` (73%), while `UBS` (61%) and `JPMorgan` (53%) fall
below the floor. A wrong alias silently resolves a filter to the wrong issuer, which is
worse than a `no_match` that lists candidates.

Hand-seed roughly ten: BlackRock→iShares, State Street→SPDR, LGIM→L&G,
Nomura→NEXT FUNDS, Global X Funds→Global X, First Trust Advisors→First Trust. Most top
families already carry their own brand (Xtrackers, Invesco, Vanguard, WisdomTree, Amundi
all ≥93%).

**Done when:** `etf_fund` = 32,270 rows, `delisted` = 1,716; a second `build()` leaves
both unchanged; `etf_load` holds one row naming `2.4.0`.
`tests/unit/test_etf_catalogue.py` mirrors `test_fred_catalogue.py`: second build is a
no-op on counts, the 8 null-name rows survive, `0050.TW`-style symbols round-trip, FTS
finds a fund by family and by a summary-only term, no column holds `"N/A"`, and a
`build()` with a filter argument is refused.

### 4.4 Enrichment cutover — same commit as the first full load

`catalog_metadata("etf", ticker)` becomes
`SELECT family, category_group, category, exchange FROM etf_fund WHERE symbol = :t` — a PK
lookup. Delete `_CATALOG` and `_loader()`; that removes the last Chroma import from
`series_metadata.py`. Collapse the field list hand-duplicated between `series_metadata`
and `apps/agentic/db/metadata_filter.py` into one definition.

Backfill risk is nil, but no longer because the table is empty: as of 2026-11-29
`time_series_cache` holds 34 `fred` rows and **2** `etf` rows in `yada_dev` (SPY and QQQ,
cached while verifying §4.6), and zero of any source in `yada` — the namespace was the
vendor's until 2026-11-29, see §5.2. The count grows with every ticker tested in Goose.
It stays nil anyway because the ETF rows carry `ttl_days = 1`: a cached row's
Chroma-derived metadata is replaced from Postgres on the next fetch after the cutover,
within a day, with no backfill step. Keep the four fields exactly as they are so
cached-row metadata shape does not change; `mic` and `region` join later or not at all
(§Open).

Safety: **(m)** a bare ticker with no dot is *set-identical* to the US-MIC set, both
6,894 rows, so enrichment by symbol cannot hit a cross-venue collision. But this function
returns `{}` on any failure by design, so a dead store and an unlisted ticker are
indistinguishable — the shape that hid a 15% FRED enrichment rate. **Count the miss and
log it.**

**Done when:** `catalog_metadata` has its first-ever test; a fresh ETF fetch produces a
cache row whose `metadata->'etf'` carries the four fields; a miss is logged, not silent.

### 4.5 `mcp_server/etf_models.py` + `mcp_server/etf_tools.py`

Own models, not an import from `fred_models` — and open the docstring the way
`fred_models.py` does, by naming the deliberate divergences: no `popularity` (so
`best_score` from `ts_rank_cd` *is* meaningful here and is deliberately absent there);
`include_delisted=False` by default, the inverse of `currently_relevant`, because nothing
sinks a delisted fund; and `available` carrying an **exhaustive** vocabulary for
`category_group` (19), `category` (32), `currency` (33) and `region` (6), versus
candidate-shaped for `family` (637).

```python
search_etf(query=None, family=None, region=None, exchange=None,
           category_group=None, category=None, currency=None,
           include_delisted=False, limit=10)
```

#### 4.5.1 Three orderings, in three places

This is the part most easily got wrong. **`DISTINCT ON` forces its own leading
`ORDER BY`**, so dedup and rank cannot live in one statement — written as one query the
rows come back ordered by *name*, with ranks in no relevance order at all. (Verified: the
single-statement form returned ranks 0.306, 0.309, 0.063 in that order.)

**(a) The family vocabulary** — `etf_family` alone, `etf_fund` untouched:

```sql
SELECT coalesce(brand, family) AS label, family, funds, us_funds
  FROM etf_family ORDER BY funds DESC, family LIMIT 40;
```

This is the only place family size orders anything. **(m)** The tail is long — 182
families hold exactly one fund, 390 hold ≤5 — so return the top 40 (77% of rows, ~1.1 KB)
plus the total and how to narrow; the full list is ~15.6 KB. Top 20 is 67% of rows.

**(b) Family resolution** — the order is the *ladder*, in Python, not SQL. Each rung is a
separate query; the first non-empty one wins; `ORDER BY funds DESC` breaks ties within a
rung. `filters_applied` reports which rung matched, so the model learns the canonical
name.

```python
_FAMILY_RESOLVERS = (
    ("exact family", "lower(family) = lower(:v)"),
    ("brand",        "lower(brand)  = lower(:v)"),
    ("contains",     "family ILIKE '%'||:v||'%' OR brand ILIKE '%'||:v||'%'"),
)
```

**(c) The row results** — family appears only in `WHERE`; the row order has no family
term. Two stages:

```sql
WITH qq AS (SELECT websearch_to_tsquery('english',
              regexp_replace(:q,'([A-Za-z])-([0-9])','\1 \2','g')) AS q),
cand AS (
  SELECT DISTINCT ON (f.name, f.family, x.region)
         f.symbol, f.name, f.family, x.region,
         ts_rank_cd(f.search_tsv, qq.q)                                  AS rank,
         count(*)            OVER (PARTITION BY f.name,f.family,x.region) AS listings,
         array_agg(f.symbol) OVER (PARTITION BY f.name,f.family,x.region) AS other_symbols
    FROM etf_fund f
    LEFT JOIN etf_exchange x USING (exchange)
    LEFT JOIN etf_family   m USING (family), qq
   WHERE f.search_tsv @@ qq.q
     AND NOT f.delisted
     AND (:family IS NULL OR m.family = :family)
   ORDER BY f.name, f.family, x.region,         -- mandatory: the DISTINCT ON key
            (f.symbol !~ '\.') DESC,            -- then: which listing represents the group
            length(f.symbol), f.symbol)
SELECT * FROM cand
 ORDER BY (region = 'US')       DESC,           -- the actual result order
          (symbol !~ '\.')      DESC,
          (length(symbol) <= 3) DESC,
          rank                  DESC,
          symbol
 LIMIT :limit;
```

The inner and outer tiers do different jobs: inner picks which listing represents a fund
(and needs no region tier, since region is in the dedup key), outer decides which fund
comes first. `listings` and `other_symbols` come free from window functions, which run
before `DISTINCT ON`, so the counts cover the whole group though one row survives.
**(m)** ~20 ms on the broadest query tested.

#### 4.5.2 The rest of the tool surface

- Reuse `fred_tools`' limit clamp (1..`MAX_LIMIT`) and the `empty_request` guard verbatim;
  keep `total` beside `limit`, the relaxed any-word suggestion on `no_match`, and
  `_tool_call` logging. `series_picker_app` already renders `available` as re-running
  buttons, so identical field names inherit that behaviour free.
- `query` matches exact `upper(symbol)` **or** `search_tsv @@ websearch_to_tsquery`. Say
  in the description that tickers are **literal** — `SPY` is one fund; `"SPDR S&P 500"`
  by name is 1,029.
- One `exchange` argument resolving against both the yfinance code and the MIC, reporting
  in `filters_applied` which column matched.
- Every default that trims — `include_delisted`, the one-row-per-fund collapse, the
  US-venue preference — must report the trimmed count in `filters_applied`, or funds
  vanish without a trace.
- Generate `region`, `category_group` and `category` inline from live `GROUP BY` at
  registration (the `FREQUENCY_CLASSES` / `_roots()` precedent). This **replaces** the
  hand-written lists in `llm_filter_extractor.py`, whose US exchange list
  (`ASE, NCM, NIM, NMS, NYQ, PCX, PNK` at lines 102 and 491) becomes `region`. Its
  `extract_etf_filters` also never calls `_with_stored_values`, which is the mechanism of
  that drift.

`describe_etf` is facet-shaped, not tree-shaped: `GROUP BY` is cheap enough that nothing
is precomputed. It must publish per-facet **coverage**, and state that facet counts
**under**count — a null-category fund is in no bucket — the exact inverse of FRED's
"do not sum `series_in_subtree`" overcounting warning, which a reader who learned FRED
will otherwise correct in the wrong direction.

#### 4.5.3 Both discriminators ship in this change

A one-sided discriminator teaches one door and not the boundary.

`search_etf`'s: tickers, funds, families, exchange-traded products and "what has X done"
come here; FRED holds no traded instruments — `SPY` there is **0 rows**, and `"ETF"` there
is 249 series whose top three are all CBOE ETF *volatility indexes*, hits that look right
and chart implied volatility.

`search_fred`'s counter-paragraph: economic measures only, no ticker, no fund, no
prospectus; tickers and ETFs go to `search_etf`.

`"oil"` is 2,409 FRED rows (top `DCOILWTICO`) and 294 ETF rows — both correct, so prose
cannot settle it. Settle it with a cross-reference count under `available` ("also in the
FRED catalogue: N"). After this migration both tables live in one Postgres, so that is one
extra count query, not a cross-server call.

Also in this change, one clause on `open_create_report_view`: **FRED only** — an ETF
report goes `search_etf` → `fetch_etf_series` → `create_report`; this view's table has no
ticker column and its Create button fetches from FRED. Without it, "build me a report of
gold ETFs" opens the picker on a FRED search for "gold".

**Done when:** unit tests over a seeded fixture cover the five statuses, the collapse, the
clamp, the `empty_request` guard, `family="iShares"` resolving through `brand`, and an
unresolvable `category_group` returning all 19 under `available`.

### 4.6 `fetch_etf_series` + `plot_series` — DONE 2026-11-29

`fetch_series_into_cache` already dispatches on source and already passes `ticker` for the
`etf` source; nothing changes there. All changes are in `mcp_server/series_tools.py`:

- Factor `fetch_fred_series`' body into one
  `_fetch(source, native_id, *, id_label, search_tool)` — it is already source-generic
  apart from the literal `"fred"`, the "Check the id with `search_fred`" text and the
  source default.
- Split `_ensure_registry`'s readiness check **per tool**, so a meida without
  `etf_price_series` disables ETF fetch and not FRED fetch.
- Give `plot_series` a `tickers: list[str]` beside `series_ids` rather than a `source`
  argument, because a `source` argument makes "UNRATE against SPY" impossible.
- Rewrite `plot_series`' description and error text, which say FRED five times, and the
  three report-tool descriptions that say "ids from `fetch_fred_series`" — text only, but
  wrong for half their callers the day this ships.

**Done when:** `fetch_etf_series("SPY")` yields a cache row enriched from `etf_fund`;
`plot_series(tickers=["SPY"], series_ids=["UNRATE"])` renders one chart; FRED fetch still
works with the ETF tool absent from the registry.

**Done.** All four items landed, plus two things the list did not anticipate:

- The readiness gate is now `_ensure_registry(source)`, keyed on that source's own
  observations tool from `SERIES_SOURCE_SPECS`. The old global flag was wrong in both
  directions, not one: it keyed on `fred_series_observations`, so a meida serving ETF and
  not FRED reported ETF unavailable, *and* a meida serving FRED and not ETF reported ETF
  ready — the ticker then failed inside the fetch instead of at the gate. It keeps a
  pre-lock fast path, so a ready registry costs no contention, and a failed connect is
  retried rather than latched for the process' life.
- `MCPToolRegistry.has(name)` was added, because the gate needs a *silent* predicate:
  `get` warns and lists every tool it does hold on a miss, which is right for a caller
  that needed the tool and wrong for a gate asking on every fetch.

- **A review caught a regression in the first cut of that gate, and it is worth keeping
  on the record.** It keyed the retry on "has a connect happened", via an
  `is_initialized()` predicate. But `initialize` marks the registry initialised on *any*
  successful `list_tools()` — a missing `required` name only logs a warning — so a
  connect that succeeded without publishing the source's tool **latched** the
  "unavailable" verdict: meida could be fixed and restarted and this server would go on
  refusing that source until restarted itself. The module-global flag it replaced did
  not have this fault, because it stayed False until `get` found its tool, so it
  re-dialled on every call. The gate now keys on the tool, not the connect.

  The trigger is live rather than hypothetical: meida's ETF rename is its newest commit,
  so the version before it publishes the old tool name, and "a meida without
  `etf_price_series`" is the exact case this gate exists to handle gracefully.

  How it got through is the instructive part. The first cut shipped with a test named
  `test_a_failed_connect_is_retried_rather_than_latched` whose docstring asserted the
  very property the code lacked — but its fake left the registry *uninitialised*, so it
  only ever exercised the connect-**failure** branch. Four mutations were run against
  that suite and all were caught; none of them touched this axis. Separating "connect
  failed" from "connect succeeded, tool absent" is what the tests were missing, and
  three mutations that reintroduce the latch verbatim now fail seven tests each.
- **An unknown id does not reach the `entry is None` branch.** Measured live with
  `NOT_A_TICKER`: the provider's error body fails to parse and arrives as
  `Expecting value: line 1 column 1 (char 0)`. That was `fetch_fred_series`' behaviour
  before this change too — the detail was the bare parse error. `_fetch`'s except branch
  now leads with the per-source id-shape hint and keeps the parse error after it as the
  reason, which is what §5.1's rule asks for.
- The id-shape hints are per source (`_ID_HINT`) and **do not name `search_etf`**, which
  this server does not publish yet; they name the shape instead. Same correction applied
  to the windowing tool's empty-result `ValueError`, which did name it.

Verified live against both servers: `fetch_etf_series("QQQ")` → 6,974 rows, 1999-03-10 to
2026-11-27, `units=USD`, title from the provider; `fetch_etf_series("NOT_A_TICKER")` → an
actionable error; `plot_series(series_ids=["UNRATE"], tickers=["SPY"])` → **one twinx
chart**, UNRATE on the left in `%` and SPY on the right in `USD`, 945 and 8,516 points, an
86 KB PNG with a correct two-row key. 640 tests pass, 28 of them new in
`tests/unit/test_series_tools_sources.py`, and four mutations were confirmed to break
them: a global gate, tickers routed to `fred`, a shared hint, and reversed fetch order.

Not done, and deliberately: the cache row is enriched from the **Chroma** `.db/etf` store,
not from `etf_fund`, because that table does not exist yet. `catalog_metadata("etf", …)`
reads `FinanceDatabaseLoader`'s vectorstore, which is why the live SPY row carries
`family`, `category` and `exchange` today. 0017 changes where enrichment is read from, not
whether it happens — so this step never needed O2.

### 4.7 Retire Chroma — same branch, not "later"

This is the step the FRED migration skipped, and the reason the Chroma `fred` store is
still live and still 2.4 GB after three well-made commits.

Delete in one reviewable commit: `ETFDataInfoAgent`, the two `document_agent` paths (the
chat delegate and `search_series_rows`), `etf_metadata_values`' full-collection batch scan
in `data_info_agent.py` (becomes `SELECT DISTINCT`), `load_etf_data` / `reload_etf_data` in
`document_loader_agent.py`, and `finance_database_loader.py`.

One Postgres query must serve both the chat delegate's 8-field markdown and
`search_series_rows`' 5-keys-plus-4-extras projection — `exchange` and `currency` are the
fields at risk of quietly vanishing from one surface. `ETFFilters`,
`etf_filters_to_where`, the regex qualifier path and the `/api/reports?filter=` path never
touch Chroma and survive unchanged.

Before deleting `.db/etf`: **(m)** the collection holds **36,475** documents from an older
package release, so 4,205 are funds the current package no longer ships. Check
`time_series_cache` and `time_series_reports` for tickers absent from `etf_fund`; the
Postgres catalogue cannot re-enrich those.

Independently and immediately: **(m)** `.db/etf/746a5d56-cb95-449d-a9cc-90e620f5c1ba` is
**668 MB** and is **not referenced** by the store's `segments` table (which names only
`f8e59c03…` VECTOR and `fbba2bdc…` METADATA). It is a safe delete, invisible to git
because `.db` is ignored. Check the other `.db` stores for the same orphans.

**Done when:** no module under `apps/` imports the ETF Chroma loader; the
vocabulary-freshness test still asserts ETF gets no rows; `.db/etf` gone or archived
(§Open).

### 4.8 Docs, in this branch

Rewrite [../yada/data-store-etf.md](../yada/data-store-etf.md): no `mic`, `summary`,
`delisted`, `region` or `country` in its schema table; "~36,500 funds" is now 32,270; and
**(m)** its US exchange set (`ASE, NCM, NIM, NMS, NYQ, PCX, PNK`) selects 3,874 rows where
the US MIC set selects 6,894 — it misses 44% of the US universe, and `ASE` and `NIM` do
not occur in the data at all.

Put a stale banner on [yada-fred-etf-postgres-design.md](yada-fred-etf-postgres-design.md)
§4.2 saying its figures were measured against the Chroma snapshot, which is *why* they
drift. Anyone implementing from either doc today builds the wrong columns and the wrong
indexes.

## 5. Resolved

| Question | Resolved as |
|---|---|
| What orders `search_etf`? | region → listing shape → ticker shape → match quality (§3.2) |
| Family's role | filter + listable vocabulary; never a row-ranking term |
| Country | derived from exchange, rolled to 6 regions; Europe one bucket |
| `etf_exchange` | 63 rows, corrected seed, five columns (`region` was added after the "four columns" answer); `exchange_metadata.py` deleted |
| `etf_family` | counts derived in the loader transaction + ~10 hand-seeded brand aliases |
| Collapse key | `(name, family, region)` |
| Semantic search | FTS only; pgvector by `ALTER TABLE` if and when measured |
| `delisted` | `include_delisted=False` plus an explicit argument |
| Facet vocabularies | `GROUP BY`, not `document_vocabulary` |
| Per-source tables | yes — `etf_fund`, not a shared `series_catalogue` |
| Catalogue scope | **all 32,270**, unconditionally (§5.1) |
| The spine | **FinanceDatabase alone**; provider coverage is not a catalogue property (§5.1) |
| No `fetchable` column | the current provider's plan must not reach the schema (§5.1) |

### 5.1 Scope — the data provider is temporary, so nothing may encode it

**Owner's directive, 2026-11-29**, and it governs this section:

> Eventually I will switch to a better data provider or plan. This one is free and it will
> allow development. I don't want to add any restriction that may not be valid in the
> future. If a request is made for a series that does not exist it should fail with an
> appropriate error. I do not want to do any restrictions on data just to accommodate the
> tiingo plan currently used.

So: **store all 32,270 rows, filter on nothing that depends on the provider, and let a
request for a series the provider cannot serve fail with an error.** Tiingo is the
development provider, not a design input.

**An earlier draft of this section got this wrong** and is corrected here. It proposed a
`fetchable boolean` column populated by joining Tiingo's `supported_tickers.csv` at load
time, and reporting it on every row. That is precisely the restriction the directive
forbids: it freezes one plan's coverage into the schema, every value in it becomes wrong
the day the provider changes, and as a reported field it teaches callers a boundary that
is an artifact of billing rather than of the data. **There is no `fetchable` column.**

The spine question dissolves with it. FinanceDatabase alone decides which symbols exist,
and supplies names, families and facets for all 32,270. No second source is consulted at
load time.

#### What replaces the flag

Nothing in the catalogue. The failure is reported where it happens:

- `fetch_etf_series` attempts the fetch. A ticker the provider does not cover fails with a
  message naming the ticker and pointing at `search_etf` — the provider 404s, the client
  raises, and nothing is cached.
- A ticker that resolves but yields no rows **raises** rather than caching an empty
  series. This matters because the base class does not validate what a fetch returns: an
  empty list is stored with NULL bounds and a count of 0, and at a one-day TTL every
  subsequent call is a cache hit on that row, so the caller sees a blank chart instead of
  an error. Implemented in `caching_tiingo_tool._fetch_raw`.
- `fetch_tool` may appear on the row envelope. It says how a row *would* be fetched, not
  that the fetch will succeed, and it is the same tool for every ETF row.

#### Coverage as context, not as design

These figures describe what today's free plan happens to reach. They are recorded so a
future reader knows what was true, and must **not** be turned into filters, flags or
defaults.

**(m)** 2026-11-29, catalogue joined against Tiingo's public `supported_tickers.zip`
(808 KB, no key; 109,430 rows / 107,010 distinct — 10,016 ETFs, 49,882 mutual funds,
49,532 stocks):

| Region | Rows | Priceable today | |
|---|---|---|---|
| US | 6,894 | 6,676 | 96.8% |
| Europe | 19,914 | 0 | 0.0% |
| Asia-Pacific | 2,339 | 0 | 0.0% |
| Canada | 2,023 | 0 | 0.0% |
| Latin America | 890 | 0 | 0.0% |
| Middle East & Africa | 202 | 0 | 0.0% |
| **total** | **32,270** | **6,676** | **20.7%** |

Tiingo is a US-market provider: 102,224 of its 109,430 rows are USD and only 13 of its
tickers carry a dot suffix. At fund level, 6,662 of 19,202 distinct funds (34.7%) have a
priceable listing, and **0 of 7,831 European funds** have one — cross-listing rescues
nothing. This is the single strongest argument for the directive: two-thirds of the
catalogue is informational *under this provider*, and a schema built around that number
would have to be rebuilt the moment it changes.

The earlier "~3,277 US-and-live" figure that a trim option was weighed against was itself
an artifact of the broken exchange mapping — 3,874 under the bad
`ASE/NCM/NIM/NMS/NYQ/PCX/PNK` set, minus delisted. Corrected (§4.3.1) it is 6,047.

#### One rule the measurement does leave behind

**Any symbol join against a provider's reference file must be an exact match.** Stripping
suffixes to improve the hit rate finds 3,336 matches of which only 25 are the same market
and **3,311 are cross-market collisions** — `159800.KS` (Korean) onto a Shenzhen ticker in
CNY, `AAPU.TO` (Toronto) onto a NASDAQ instrument in USD, `AAPE.L` (London) onto a BATS
one. A fuzzy join would chart a different instrument's prices under a fund's name, which
is the failure `series_tools.py`'s docstring exists to prevent. This rule outlives the
provider.

Incidental, and still useful: the CSV carries per-ticker `startDate`/`endDate`, the same
coverage bounds `caching_tiingo_tool` asks `get_meta` for. `get_meta` stays — it is live
where the CSV is a snapshot — but the bounds have a second source if the info tool is ever
absent.

### 5.2 The source namespace is `etf`, not the vendor — DONE 2026-11-29

The same directive, applied to the one place it was already being violated. The cache
namespace was `"tiingo"`, so the vendor's name became `time_series_cache.source` — a
column inside `uq_tsc_source_native_frequency` — the top-level key of the `metadata`
JSONB, the key `metadata_filter` builds WHERE clauses against, and the derived catalogue
key merged into `time_series_reports.metadata`. A provider change would have orphaned
every cached series and every report's metadata block.

It is `"etf"` now, and the change **removed** code rather than adding it: every other
layer already said `etf` and translated at the boundary — `api/main.py` held
`{"etf": "tiingo", "fred": "fred"}`, `data_info_agent` held
`("tiingo", extract_etf_filters)`, `document_agent` accepted `source in ("etf", "tiingo")`.
Those existed only because the storage key carried the vendor.

It was free because **both databases held zero rows under that namespace** (verified on
`yada_dev` and `yada`), and it stops being free the moment the first ETF series is cached
— which is why it was not deferred with the rest of the de-vendoring. FRED keeps `fred`,
and the asymmetry is deliberate: a FRED series id is meaningless outside FRED, so there
the provider *is* the identity, whereas `SPY` is `SPY` whoever prices it.

What named the vendor and no longer does: meida renamed the tools **in place on
2026-11-29, with no alias**, so `tiingo_price_series` / `tiingo_series_info` became
`etf_price_series` / `etf_series_info`, and yada followed the same day. The plan's earlier
judgement — that renaming needed a neutral alias published upstream first — was not what
happened, and the predicted `Unknown tool` failure did not occur either; see §7 of
[yada-todo.md](yada-todo.md) for the silent failure that happened instead. What remains
deferred is local only: the `CachingTiingoTool` class, its module, and the test module.
Nothing outside yada names them, so that half needs no upstream coordination.

On semantic search: today's "semantic search" is MMR k=100/fetch_k=200 with
`score_threshold=None` and **no grading node** — it returns up to 100 funds whether or not
any is relevant, diversified *away* from the query. Lexical AND is both non-empty and
precise: "emerging market debt" 204 of 28,112, "covered call" 239, "gold bullion" 80, and
98.8% of summaries carry English function words. What is genuinely lost is paraphrase
recall, and it is measurable: **(m)** `"junk bond"` and `"long term treasury"` return
**zero** rows — "junk" appears nowhere in JNK's record, and TLT is named "20+ Year
Treasury Bond". OR-relaxation recovers both (TLT #12 of 4,157; JNK #41 of 6,179), so it
works as the `no_match` fallback but not as the primary. An LLM re-rank over FTS
candidates on the ~3,151 US-and-live funds with a summary is cheaper than 1.3 GB of
vectors.

### 5.3 O2 — one `security` table keyed on `asset_class`, not `etf_fund`

**Resolved 2026-11-29, against this plan's own premise.** §6 argued O2 on the claim that
the seven `financedatabase` collections "share the *same* ten columns on the same `symbol`
key". **(m)** They do not — measured directly against the pinned 2.4.0 package:

| collection | rows | columns | against ETF's 10 |
| --- | --- | --- | --- |
| ETFs | 32,270 | 10 | — |
| Funds | 57,761 | 8 | **subset** — lacks `delisted`, `isin` |
| Indices | 82,411 | 7 | **subset** — lacks `delisted`, `family`, `isin` |
| Moneymarkets | 1,225 | 5 | **subset** |
| Equities | 97,211 | 21 | shares 7; **14 of its own** (`country`, `sector`, `industry`, `industry_group`, `market`, `market_cap`, `city`, `state`, `zipcode`, `website`, `cusip`, `figi`, `composite_figi`, `shareclass_figi`), and lacks `category`, `category_group`, `family` |
| Cryptos | 6,025 | 6 | shares 4; adds `cryptocurrency`, `website` |
| Currencies | 2,516 | 5 | shares 3; adds `base_currency`, `quote_currency` |

So a single table over all seven is ~28 columns with most NULL on any row, and the
generated tsvector would have to cope with `category` and `family` being absent for a
third of its content. That option is rejected on the measurement, not on taste.

But **four of the seven fit inside ETF's ten columns exactly** — ETFs, Funds, Indices and
Moneymarkets, 173,667 rows between them, no NULL sprawl and no new columns. Equities,
Cryptos and Currencies each carry their own shape and need their own tables whenever they
arrive, so an ETF-only table does not avoid a future migration; it only guarantees an
extra one for the three that would have fitted.

**The decision: one `security` table, ETF's ten columns plus `asset_class text NOT NULL`,
loaded with ETFs alone for now.** `search_etf` filters `asset_class = 'etf'`. This follows
the owner's standing rule from §5.1 — no restriction that may not be valid in future —
at a cost of one column and one index.

Two consequences for §4.2's DDL:

- `delisted` becomes **nullable**. ETFs carry it; Funds, Indices and Moneymarkets do not,
  and `NOT NULL DEFAULT false` would assert of 141,000 future rows that they are listed
  when the source says nothing. NULL means unknown; `WHERE NOT delisted` becomes
  `WHERE delisted IS NOT TRUE`, and the partial index follows.
- `idx_etf_fund_*` become `idx_security_*`, and every index that `search_etf` uses gets
  `asset_class` as its leading column, since every query it serves is scoped to one class.

Not in scope here: loading the other three compatible collections. The table admits them
without a migration, which is the entire point, but each needs its own ordering and
filter vocabulary and none is asked for yet.

## 6. Open

**O2 is resolved — see §5.3.** Only the deferrable items below remain; O1 and O3 are
resolved in §5.

Lower-stakes and deferrable: whether `mic`/`region`/`delisted` widen cache metadata
(§4.4); whether `.db/etf` is tarballed before deletion, since it is the only copy of the
snapshot the design doc's numbers were measured against; and what form the SSE 1 MiB
entry in [../yada/bugs.md](../yada/bugs.md) takes — the ETF *defect* is fixed by the
windowing in §8, but the 1 MiB per-event cap is a standing constraint on all 32 of
meida's SSE tools, only two of which (FRED, Tiingo) have been sized against it.

### Not reopened

O2 was **not** a reversal of the per-source-tables decision in §5. That decision was about
FRED series and ETF funds sharing one table — they share almost no columns, so they do
not. O2 was about the `financedatabase` collections sharing one table, which is a
different question with a different answer; §5.3 settles it.

## 7. Verification

**Unit (`pytest`, no external services):** as named in each step's *Done when*, plus
`tests/unit/test_etf_tools.py` covering the five statuses, the clamp at 0 and above max,
`empty_request` on neither query nor filter, the collapse (`query="gold", limit=10`
returns 10 distinct names), `family="iShares"` resolving through `brand` to BlackRock, and
`family="Vanguard"` returning candidates with counts while running no search.

**Against the real store** (after `clients/bin/etf.py load`):

```sql
SELECT count(*), count(*) FILTER (WHERE delisted) FROM etf_fund;        -- 32270, 1716
SELECT count(*) FROM etf_fund WHERE name IS NULL;                       -- 8
SELECT count(*) FROM etf_fund WHERE family IS NULL;                     -- 2040
SELECT count(DISTINCT category_group), count(DISTINCT category),
       count(DISTINCT exchange), count(DISTINCT mic),
       count(DISTINCT currency), count(DISTINCT family) FROM etf_fund;  -- 19,32,63,60,33,637
SELECT count(*) FROM etf_fund WHERE category IS NOT NULL;               -- 26402
SELECT count(*) FROM etf_fund WHERE symbol NOT LIKE '%.%';              -- 6894
SELECT count(*) FROM etf_fund f JOIN etf_exchange x USING (exchange)
 WHERE x.region = 'US';                                                 -- 6894, set-identical
SELECT count(*) FROM etf_fund WHERE exchange IS NOT NULL
   AND exchange NOT IN (SELECT exchange FROM etf_exchange);             -- 0
SELECT region, count(*) FROM etf_fund JOIN etf_exchange USING (exchange)
 GROUP BY region ORDER BY 2 DESC;      -- Europe 19911, US 6894, APAC 2339, CA 2023, …
SELECT * FROM etf_fund WHERE symbol = 'SPY';
  -- SPDR S&P 500 ETF Trust / State Street Global Advisors / PCX / ARCX / USD
  -- / Equities / Large Cap / delisted false
SELECT * FROM etf_fund WHERE symbol IN ('QQQ','TLT','ARKK');  -- QQQ,TLT on XNAS; ARKK on BATS
SELECT * FROM etf_load;                                                 -- one row, 2.4.0
SELECT count(*) FROM time_series_cache c                                -- expect 0
 WHERE c.source = 'etf'
   AND NOT EXISTS (SELECT 1 FROM etf_fund f WHERE f.symbol = c.native_id);
```

Then re-run `build()` and re-check the first query: identical counts, one `etf_load` row
with a new `loaded_at`.

**Needs the live MCP server:** `search_etf(query="SPY")` → one row, exact-symbol branch.
`search_etf(query="nasdaq 100")` → QQQ present, which fails without the hyphen
normalisation. `search_etf(query="gold", limit=10)` → 10 distinct names, no fund repeated.
`search_etf(query="junk bond")` → `no_match` with OR-relaxed candidates including JNK.
`search_fred(query="SPY")` → still 0 rows, which is the discriminator's evidence.
`describe_etf()` → 19 groups with coverage, 6 regions, and the undercount warning in its
text.

**Needs Goose** (routing, which no test can pin): "plot SPY" → `search_etf`, not
`search_fred`. "gold miner ETFs" → `search_etf`. "unemployment rate" → `search_fred`.
"oil prices" → either, with the cross-reference line visible. "build me a report of gold
ETFs" → the model does *not* open `open_create_report_view` on a FRED search. Check
`request_log` for which tool actually ran, since a proxied call never reaches the
transcript.

Restart Goose, or toggle the yada extension: `tools.listChanged` is false, so a running
session's cached `tools/list` will not show the new tools.

## 8. Out of scope

- **A field projection on meida's `etf_price_series`.** The windowing in §4.1 removed
  the 1 MiB ceiling; this removes the waste behind it. One `ETFPriceRow` is 264 bytes
  across 13 fields and **none of the twelve besides `adj_close` are read** anywhere in
  yada's agentic or plot path — `volume`'s only hits are the unrelated `backtrader`
  schema. A `date` + `adj_close` projection is 43 bytes, so the same 1 MiB holds ~24,385
  rows instead of ~3,970. Filed as §6 of [meida-todo.md](meida-todo.md), because it is an
  opt-in argument on a *published* tool and therefore meida's change, not yada's.
- **A picker App binding for ETF.** This pass stops at `search_etf`/`describe_etf` plus
  the FRED-only clause. When the deferred add-series view is picked up, generalise the
  picker's **row shape** (`native_id`, per-row `fetch_tool`, re-search tool name from the
  envelope, envelope-named columns) rather than adding a source mode — the page hardcodes
  the FRED shapes in four places, and the add-series view needs the same four.
- **pgvector / embeddings over `summary`.** Deferred with the measurement that would
  reopen it: FTS recall on the ~3,151 US-and-live funds that have a summary.
- **The multiplicative short-ticker boost** (§3.2). Recorded, not implemented.
- **Widening cache metadata** to `mic` / `region` / `delisted` — touches
  `series_metadata`, `metadata_filter` and the extractors together, and leaves old cache
  rows carrying the old tuple.
- **The Chroma `fred` store.** Still live, still 2.4 GB, still read by `FredDataInfoAgent`
  through the same two surfaces ETF has. It is the evidence for doing step 7 in this
  branch, but retiring it is its own commit.
- **Per-series observation bounds in the row projection.** A pre-save "this would clip
  UNRATE" warning would need them and would inflate every report tool's payload.
