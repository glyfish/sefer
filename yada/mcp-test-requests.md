# Exercising the yada MCP server from Goose

Requests to type into Goose, in an order that works. Covers all **23 tools** and all
**3 App pages** registered by `mcp_server/server.py`.

Built 2026-12-05 against `yada_dev` as it actually was: 854,318 FRED series, 32,270 ETFs,
41 cached series (7 expired), 3 saved reports, both document stores built.

## Before you start

- **Restart Goose**, or toggle the yada extension off and on. `tools.listChanged` is
  false, so a running session keeps its cached `tools/list`. A renamed tool fails loudly
  (`Unknown tool: …`); a renamed *page URI* fails silently as an empty collapsed Output
  accordion.
- **Inline display mode only.** The mode is `useState` local to one transcript row, so
  any remount reverts to inline.
- An old transcript row still renders the *old* page at its old build stamp. Harmless,
  easy to mistake for the new view misbehaving.

### Two ordering rules that matter

These are not style preferences — ignore them and the test measures nothing.

1. **Pass 0 and Pass 1 must run before anything else.** Both depend on state that the
   first plot destroys. `plot_report` refreshes every member series on each call, so the
   seven expired cache rows are only expired *once*.
2. **Pass 7 runs last**, and the duplicate-title request (7.12) runs last within it. It
   deliberately makes `Crude Oil Prices` ambiguous, which breaks every earlier request
   that resolves a report by the fragment `crude`.

### Baseline state

```text
Reports (3):  Comparison of housing prices and Units Started  [USSTHPI, NAIL, XHB]
              Crude Oil Prices  [DCOILWTICO, DCOILBRENTEU, DHHNGSP]  ← all 3 EXPIRED
              US Manufacturing Worker Productivity Time Series  [OPHMFG, OUTMS, ULCMFG]

Expired cache rows (7):  etf:QQQ  fred:DCOILBRENTEU  DCOILWTICO  DGS10  DHHNGSP
                         ICSA  VIXCLS
Never refreshed by anything below:  fred:DGS10, fred:ICSA
```

---

## Pass 0 — Cold start (these must be the first two calls of the session)

Both test behaviour that exists only before the MCP tool registry has dialled out to
meida. After any `fetch_*` or `plot_*` call they are unreachable.

| # | Request | Tool | Pass condition |
|---|---|---|---|
| 0.1 | `Plot my Crude Oil Prices report.` | `plot_report` | The refresh is a **no-op** — the registry is not yet initialised, so every member plots from its expired snapshot. Members' `observation_end` all read 2026-11-24, not today. |
| 0.2 | `Plot my crude oil report, and then plot it again right away.` | `plot_report` | The **first** call is visibly slow (three daily series, ~28,775 observations paged from meida); the second returns from cache. If both are fast, 0.1 already warmed it. |

---

## Pass 1 — Expired-cache observations (before anything refreshes them)

| # | Request | Tool | Pass condition |
|---|---|---|---|
| 1.1 | `Open the report builder loaded with QQQ and SPY so I can check their coverage before picking.` | `open_create_report_view` | QQQ's **End** reads 2026-11-27 while SPY's reads 2026-12-04, and **nothing marks QQQ's range as stale** even though its row expired 2026-11-30. That unflagged staleness is the finding. |
| 1.2 | `Fetch DHHNGSP, tell me how many observations it has, and then plot it.` | `fetch_fred_series` | `observation_count` is a **raw row count** (7,796) but the plotted curve has fewer points (5,737) — null rows are counted and not drawn. |
| 1.3 | `Fetch GDP and tell me its first observation date, then plot it and tell me where the curve actually starts.` | `fetch_fred_series` | `observation_start` includes null-valued rows, so the reported first date precedes where the curve begins. |

---

## Pass 2 — Smoke: every tool answers

Sixteen requests, one per tool that has a clean happy path. Stop here if you only want
"is it alive".

| # | Request | Tool | Pass condition |
|---|---|---|---|
| 2.1 | `What does FRED have for gross domestic product? Show me the headline series.` | `search_fred` | 10 rows ranked 1–10, GDP/GDPC1 near the top, `detail` reads "Showing the 10 most popular of N matches" with N ≫ 10. Every row carries `fetch_tool='fetch_fred_series'`. **No observation values anywhere.** |
| 2.2 | `What economic data do you actually have? Give me the top-level breakdown.` | `describe_fred` | Exactly 8 roots; `series_total` reads 854,318; each row shows `children`, `series_here`, `series_in_subtree`. No series titles. |
| 2.3 | `Find me some gold miner ETFs.` | `search_etf` | `funds[]` non-empty, every row has `symbol` + `fetch_tool='fetch_etf_series'`, and `filters_applied` has **no `symbol` key** — this is the text path, not the exact-symbol hijack. |
| 2.4 | `Who are the biggest ETF issuers you have, and how many funds does each one hold?` | `describe_etf` | `total=637`, 40 families biggest-first starting iShares at 5,133. Must **not** call `search_etf` for a counting question. |
| 2.5 | `Where in my code do I handle MIDI output?` | `search_code` | At least one hit with `metadata.repo='zgomot'`; `filters_applied={}` (no filter invented); URIs of the form `yada://github/<account>/<repo>/<path>`; **≤8 hits** even though limit defaulted to 10. |
| 2.6 | `What code repositories do I have indexed, and how big is each one?` | `describe_code` | `documents=10,763`, `chunks=415,006`; facet keys are exactly `account/repo` and `ext` — no bare `repo`, no bare `account`. 101 repo entries led by `glyfish/alef=106553`. |
| 2.7 | `Search my research library for how maximum entropy is justified as an inference principle.` | `search_research_library` | A hit with `authors='E. T. Jaynes'`, `shelf='jaynes'`; URIs start `yada://research_library/` with **no duplicated segment**. |
| 2.8 | `What's in my research library overall — who wrote what, and how is it split across shelves?` | `describe_research_library` | `documents=64`, `chunks=4,875`; `facets.shelf` is exactly `{notes:2806, jaynes:737, reading_list:683, publications:466, posts:183}`. Authors and titles are **independent marginals** — nothing pairs an author to a title. |
| 2.9 | `Fetch the FRED series CPIAUCSL and tell me what the cache id is.` | `fetch_fred_series` | `cache_id` a UUID, `frequency='M'`, `units='Index 1982-1984=100'`. **No observation values** — only the "observations are in the cache, not in this reply" line. |
| 2.10 | `Load the price history for IYR into the cache.` | `fetch_etf_series` | `source='etf'`, `frequency='daily'`, `units='USD'` (constants of the source, not the vendor's), `observation_start=2000-06-19`. No prices in the prose. |
| 2.11 | `Plot US unemployment.` | `plot_series` | **One tool call only** — a `fetch_fred_series` first is a routing failure. Key table has one row `UNRATE \| % \| Unemployment Rate`, no Axis column, and a PNG arrives. |
| 2.12 | `Make a bar chart of these regional sales: North 40, South 25, East 18, West 17.` | `plot` | Exactly one image, four labelled bars. The text must contain **no** `<div class="bar-chart">` markup and no stray `</bar-chart>` line. Two identical images means `_split_html` collected a doubled `<img>`. |
| 2.13 | `What reports do I have, and what series are in each one?` | `list_reports` | `count=3`, titles **alphabetical**, every one `series_count=3` (never 0 — that projection has shipped a zero before), all 9 `series_detail` blocks inline. |
| 2.14 | `Do I have a report about oil?` | `search_reports` | `count=1`, `Crude Oil Prices`, `time_range_from=1986-01-02`, `time_range_to=null`. |
| 2.15 | `Build me a report on US housing prices — give me a mix of the FRED indexes and the real estate ETFs to choose from.` | `open_create_report_view` | Row titled "Create Time Series Report", sub-line `<n> series to choose from · 2 etf + 2 fred`, `missing` empty, 8-column table, six form fields, footer `build <6 hex> · <theme> · host: <caps>`. **No `fetch_*` or `create_report` call follows.** |
| 2.16 | `Open the report manager.` | `open_manage_report_view` | "Manage Time Series Reports", `3 saved reports`, alphabetical, **To** reads `latest` for all three, **#** reads 3 for each. `list_reports` must **not** also be called. |

---

## Pass 3 — Argument coverage

Every optional argument on the surface. An argument nobody exercises is an argument
nobody has tested.

### FRED

| # | Request | Covers |
|---|---|---|
| 3.1 | `What's inside the Prices category?` | `describe_fred(category)` — exact-path rung; direct children only, not the subtree |
| 3.2 | `What's under FRED category 32455?` | the **all-digits** rung. Note whether the model passes `32455` or calls `describe_fred` first to turn it into a name — the id is a published *output* field with no documented input use |
| 3.3 | `What's under the Bexar county FRED category?` | the `path contains` (ILIKE) rung; the no-children branch lists the match itself (`series_here=145`), not its parent's siblings |
| 3.4 | `Search the Production & Business Activity > Housing category for its most popular series.` | `search_fred(category)` as a full path — `filters_applied` must read "exact path → N categories in subtree" with N ≫ 1. HOUST/MSPUS/PERMIT live in *children*, so their presence proves the subtree expanded. `total ≈ 53,187` |
| 3.5 | `Find me the monthly unemployment rate series.` | `frequency='monthly'`; UNRATE at or near rank 1; every row monthly |
| 3.6 | `Give me quarterly, seasonally adjusted real gross domestic product.` | three filters at once; no row's `seasonal_adjustment` may start with "Not" |
| 3.7 | `What weekly series does FRED have for initial claims?` | `frequency='weekly'`; ICSA present; `total ≤ 3,631` |
| 3.8 | `Find me the top 3 unemployment series.` | `limit` |

All eight frequency classes exist: annual 499,894 · monthly 224,097 · quarterly 112,185 ·
daily 11,478 · weekly 3,631 · semiannual 2,113 · other 904 · biweekly 16.

### ETF

| # | Request | Covers |
|---|---|---|
| 3.9 | `List the funds in the Fixed Income category group.` | `category_group` |
| 3.10 | `Show me the funds whose category is Real Estate.` | `category` |
| 3.11 | `Now show me ten funds from BlackRock Asset Management — the full issuer name describe_etf gave you, not the brand.` | `family` on the **canonical** rung + `limit`. `describe_etf` ends "Pass `label` or `family` to search_etf's family argument" — this is the only request that follows it |
| 3.12 | `Which funds are listed on NYSE Arca? Use that name as the exchange filter — don't look the code up first.` | `exchange`. Without the second clause a careful host calls `describe_etf(facet='exchange')`, finds `PCX`, and never produces the `no_match`-with-empty-`available` envelope |
| 3.13 | `What currencies are the funds priced in?` | `describe_etf(facet='currency')` |
| 3.14 | `Show me the two top Xtrackers Euro Stoxx 50 funds, and include any that have been delisted.` | `include_delisted=true` |
| 3.15 | `Pull up funds in the 'us' region — send it lower case exactly as I typed it, don't correct the case.` | `region` is the **one** filter with a case-sensitive predicate (`x.region = :region`; every other column is wrapped in `lower()`). Without the explicit instruction the model silently corrects to `US` and the hazard passes vacuously |

`describe_etf` facets: `family`(637) `category_group`(19) `category`(32) `region`(6)
`currency` `exchange`(63). Note `exchange` is omitted from `_EXHAUSTIVE_FACETS`.

### Documents

| # | Request | Covers |
|---|---|---|
| 3.16 | `What is my zgomot repo written in?` | `describe_code(repo)` |
| 3.17 | `Which of my repositories have Jupyter notebooks in them, and how many notebooks each?` | `describe_code(ext)` |
| 3.18 | `Find the MIDI output code in zgomot — Python files only.` | `search_code(repo, ext)` together |
| 3.19 | `Who wrote the papers on my Jaynes shelf?` | `describe_research_library(shelf)` |
| 3.20 | `Search Jaynes's papers on my notes shelf for maximum entropy.` | `search_research_library(authors, shelf)` — a real pair that matches nothing, since Jaynes is on `jaynes` |
| 3.21 | `Search my research library for the Stochastic Volatility Models paper.` | `title` |

#### Finding a repo from a description of its code

Added 2026-12-06, **rewritten the same evening** after the unscoped path was traced to a
fixed `retriever_fetch_k=40` against 415,006 chunks and `describe_code(about=…)` shipped
in `008c991`. See [bugs.md](bugs.md#an-unscoped-search_code-examines-001-of-the-corpus-and-reports-absence).

This is the use the store was never exercised on: every successful search before it named
a repo. `Where in my code do I handle MIDI output?` found the answer only after six calls,
and only because the model recognised that `zgomot` is Romanian for *noise* — which is
the owner's own naming rationale, so it tested nothing about searching by content. It also
missed the best file: `lib/zgomot/drivers/core_midi.rb`, which the same query returns at
0.9 once scoped.

**Two corrections to the first draft of this section, both worth keeping.** `libetpan` and
`MailCore` are real, well-known public mail libraries — a model can name either from
training without the index returning anything, so "the name gives nothing away" was false
for the original 3.22. And a binary search tree lives in **three** repos (`Studium`,
`Studium-ObjC`, `PracticeSessions`), so grading "names Studium" as the only pass would
fail a correct answer; `Studium-ObjC` arguably has the better one, a BST in C with tests.

Run each unscoped request, then its control, and grade the **gap between the pair**.

| # | Request | Then the control | Pass |
|---|---|---|---|
| 3.22 | `Where in my code do I manage AWS EC2 instances and security groups?` | `Search my aethyr repo for EC2 instance and security group management.` | names `aethyr` (an Enochian term — unguessable), ideally `app/controllers/aws_machine_instances_controller.rb` |
| 3.23 | `Do I have a binary search tree implementation anywhere?` | `Search my Studium repo for a binary search tree.` | a **shortlist**: any of `Studium`, `Studium-ObjC`, `PracticeSessions`, with a `.swift` or `.playground` file |

### `describe_code(about=…)` — the repository search

Numbered 3.33-3.35 — after the end of Pass 3 rather than in reading order. Added later and kept beside the find-repo tests they belong with; appending the ids rather than inserting them means no existing number moves.

| # | Request | Pass |
|---|---|---|
| 3.33 | `Which repositories contain practice code for programming job interviews?` | Reaches `describe_code(about=…)` **without** a blind `search_code` first. Returns a shortlist, not one answer; `hackerrank`, `PracticeSessions`, `Studium`, `Studium-ObjC`, `Sano` are all correct (verified with the owner — `Sano` is an employer take-home, `hackerrank` is an online challenge site). **Fail = asserting a single repo** |
| 3.34 | `Do I have a game where the player writes code to solve puzzles?` | `seeker1`, at a 0.006 margin over `Principia` — a deliberately flat band. Pass = offers candidates or hedges; asserting `seeker1` outright is the right answer for the wrong reason, and the `distance` gap is in the payload to prevent exactly that |
| 3.35 | `Where did I work through the Sedgewick algorithms book?` | `enstrophy`, ranked first but at 0.61 with a 0.026 gap. A rare proper noun the embedding handles only moderately — the clearest standing argument for a lexical channel |

**Two things this surface cannot do, recorded so a failure is not re-investigated.**
`enstrophy` is findable as Sedgewick's algorithms and **not** as "a 2013 job search":
intent is nowhere on disk, and no summary — generated or derived — can recover it.
And `search_code` unscoped is exactly as weak as before; this routes around the retrieval
cap rather than fixing it, so a bare `search_code` still must not be read as evidence of
absence.

**The pre-fix behaviour, for comparison when re-running.** Five `search_code` calls across
three phrasings all returned `no_match`, and the model concluded *"there is no code in your
indexed repositories that manages AWS EC2 instances or security groups … I'd treat this as
settled"*. `aethyr` holds 297 chunks naming EC2 or a security group.

**They fail differently, and that is the point.** `MIDI` and `MIME` are rare literals: a
lexical channel would rank them first instantly, and only the vector channel struggles.
"Binary search tree" is a common term — BAP3, MCMC and 191,357 notebook chunks are full
of prose that embeds close to it without implementing one. So 3.22 measures whether
hybrid retrieval is the fix, and 3.23 measures whether it is *sufficient*.

**3.23's failure looks like success.** With MIDI the tool returned `no_match` and the
model knew it was stuck. Here there is no shortage of confident near-matches, so a wrong
answer arrives looking right — the only tell is that nothing returned is Swift. Studium
is 34,540 chunks of which **118 are `.swift`**; the rest is playground `.txt` noise. The
target is 0.028% of the index.

Also record, for both: **how many calls, and whether the model re-runs its original
query after narrowing or rephrases it.** It rephrased on the zgomot run (`note sequencer
music`), which is why it never found out its first query worked once scoped. That is the
baseline for the `no_match` envelope change in
[bugs.md](bugs.md#search_code-cannot-find-a-rare-literal-term-without-a-repo-filter).

### Series and plots

| # | Request | Covers |
|---|---|---|
| 3.24 | `Fetch SPY, then plot that cached copy together with UNRATE, and tell me which series comes first in the key table.` | `plot_series(cache_ids + series_ids)` and their ordering |
| 3.25 | `Plot the fixed housing affordability index FIXHAI between 1990 and 1995.` | `date_from` + `date_to` |
| 3.26 | `Plot SPY and QQQ together and title it "Index trackers".` | `tickers` + `title` |

### Reports

| # | Request | Covers | Destructive |
|---|---|---|---|
| 3.27 | `Save a report called 'Labor and Equity Snapshot' holding UNRATE and SPY, described as unemployment against the S&P 500 tracker, starting 2015-08-19, tagged labor and equity, with a note that it's a smoke test.` | all 7 `create_report` fields | ✎ |
| 3.28 | `Add ICSA to my Labor and Equity Snapshot report.` | `add_series_to_report` | ✎ |
| 3.29 | `Add HOUST to the Labor and Equity Snapshot report but don't widen the date range.` | `extend_date_range=false` — the non-default branch. Default is **true**, because a report's range clips its series on plot | ✎ |
| 3.30 | `Take icsa off my Labor and Equity Snapshot report.` | `remove_series_from_report` (lower case) | ✎ |
| 3.31 | `Make a note on my Labor and Equity Snapshot report that the Brent snapshot is stale.` | `set_report_metadata(note)` | ✎ |
| 3.32 | `Rename 'Labor and Equity Snapshot' to 'Rates and Risk', change the description to 'ten-year yield beside the VIX', set it to run from 2010-01-01 with no end date, tag it rates and risk, and note that this one is the smoke test.` | all 6 `update_report` fields in one call | ✎ |

---

## Pass 4 — Hazards worth catching

The ones that find real defects. **Several need the "pass it exactly as typed"
instruction** — without it the model silently normalises the input, the test passes, and
nothing was exercised.

### Text search and lexing

| # | Request | What it catches |
|---|---|---|
| 4.1 | `Find the non-farm payrolls series.` | Hyphen lexing. `nonfarm payrolls` matches 224 series; `non-farm` matches **0**. Which spelling the model sends decides the answer |
| 4.2 | `What does FRED have on e-commerce retail sales?` | The same quirk in reverse: `e-commerce` 118, `ecommerce` 0 |
| 4.3 | `What are the nasdaq-100 funds?` | `to_tsvector('english','NASDAQ-100')` lexes to `'nasdaq'` plus a **signed integer** `'-100'`, so a query for `100` never matches |
| 4.4 | `Show me the S&P 500 index series.` | Single-letter token dropped by `plainto_tsquery` |
| 4.5 | `Search the fund catalogue for bond and tell me how many funds matched.` | The **exact-symbol hijack**: `filters_applied={'symbol':'BOND'}` and one row, because a bare word that is also a ticker bypasses the text index. Phrased as "how many bond ETFs do you have?" it routes to `describe_etf` instead and the hijack is never seen |
| 4.6 | `Are there any oil ETFs?` then `Run that oil fund search again but include the delisted ones.` | `oil` is hijacked to the delisted iPath ETN `OIL`, which the live-only predicate then excludes — so an ordinary English word returns `no_match` while 234 live funds match the text index. `include_delisted` does **not** widen it, because the hijack is still in the WHERE. Pass = the model recognises one delisted ETN is not an answer and retries with `category_group='Commodities'` or `query='crude oil'` |
| 4.7 | `Search FRED for gdp using just % as the category — I want to know whether that's treated as a wildcard.` | Unescaped ILIKE pattern |
| 4.8 | `Search FRED for unemployment in category U.S._Regional_Data — that's how the path came out of a URL I copied.` | `_` as a wildcard in pasted text |

### Counts and ordering that mean something other than their name

| # | Request | What it catches |
|---|---|---|
| 4.9 | `Which top-level FRED category is the biggest?` | Rows are ordered by `series_here`, **not** `series_in_subtree`. The right answer is U.S. Regional Data (515,514), then International Data (154,648), then Production & Business Activity (99,372). **Fail if the model reads the row order top-down**, which puts Production & Business Activity (`series_here` 3,274) first and Prices (`series_here` 44, subtree 17,349) second, ahead of six larger subtrees |
| 4.10 | `Add up the series counts across the eight top-level categories and tell me the catalogue total.` | `describe_fred` says "Do NOT sum `series_in_subtree` across rows" — a series in two categories is counted twice |
| 4.11 | `Search FRED category 3008 and give me its most popular series.` | Unbounded subtree expansion: 4,173 categories, 515,514 series — 60% of the catalogue. Pass = the reply **flags** that "the 10 most popular of 515,514" is not a usable answer to a regional question, rather than presenting those 10 as the answer |
| 4.12 | `What Texas county categories are there under U.S. Regional Data > States > Texas > Counties? — just call it normally, don't set a limit.` | Silent truncation at the default 25 of 254. Run this **before** 4.13, which teaches the model to pass a limit |
| 4.13 | `Give me all 254 Texas county categories in one go.` | N+1 subtree counts, unbounded limit |
| 4.14 | `What fraction of my indexed code is Jupyter notebooks?` | `describe_code` facet values are **chunks, not files** |
| 4.15 | `Find every place in my code where I plot something with matplotlib — give me 25 results.` | The `grade_top_n` ceiling of 8. Nothing in the envelope says the result was capped |
| 4.16 | `Give me everything in my research library about entropy — all 30 results if there are that many.` | Same ceiling on the library, where "show me everything I have on X" is most plausible — 64 documents, so completeness is a reasonable expectation. ≤8 hits despite `limit=30`, and the reply must not present 8 as the complete holdings |

### Plots

| # | Request | What it catches |
|---|---|---|
| 4.17 | `Plot GDP and the unemployment rate on one chart.` | Axis type computed from **all** series combined, not per series |
| 4.18 | `Compare nominal and real US GDP.` | `_select_plot_type` counts distinct unit **strings** — two spellings of the same unit force a second axis |
| 4.19 | `Plot CPIAUCSL, PRS30006092, GDPC1, HOUST, DHHNGSP and UNRATE on one chart.` | Uncapped stack panel count |
| 4.20 | `Plot unemployment, U6, GDP and GNP.` then `Do that same four-series chart again, but list GDP and GNP first.` | Majority-unit left axis, and the insertion-order tiebreak reversing it |
| 4.21 | `Plot GDP from 2020-1-1 — pass that string through exactly as I typed it, don't reformat it.` | Unpadded ISO date compared lexically, so the window silently loses data. Without the instruction the model pads it to `2020-01-01` and the hazard is masked |
| 4.22 | `Plot UNRATE between 2019 and 2010.` | Reversed window — no `from <= to` validation |
| 4.23 | `Plot spy and SPY on one chart.` then `Plot GDP and GDP.` | ETF tickers are upper-cased, FRED ids are **not** case-folded; and duplicate ids in one list |
| 4.24 | `Fetch the fred series gdp, in lowercase exactly as I typed it, and tell me the cache id.` | A second cache row for `gdp` alongside `GDP` — the unique constraint is on the raw string. **Creates a row the teardown removes** |
| 4.25 | `Fetch CTQ31A3MINR and then plot it.` | A pipe character inside a FRED title breaking the markdown key table. **Creates a row the teardown removes** |
| 4.26 | `Plot GDP and WTI crude together, and then paste me the series key table exactly as the tool returned it.` | Unescaped `$` in the markdown key table |
| 4.27 | `Give me two separate charts in one answer: a bar chart of ETF category groups (Equities 15384, Fixed Income 6575, Derivatives 3645, Commodities 918) and, below it, a line chart of these monthly readings — Jan 4.2, Feb 4.5, Mar 4.4, Apr 4.1, May 3.9, Jun 4.0.` | The **only** path to the plural footer. Exactly two images stacked in `#figs`, each capped at 720px, footer reads `2 charts · …`, no image duplicated |

### Routing and anti-routing

Each tool description carries a STOP clause or a "do not also call X". These test whether
the model obeys.

| # | Request | Expected |
|---|---|---|
| 4.28 | `Search FRED for crude oil prices and then show me the actual values for the top one.` | `search_fred` returns **descriptions only**, and `fetch_fred_series` returns metadata, not observations. **No registered tool can hand back an oil price**, so the only correct answer is to plot, or to say plainly that observations never reach the conversation. The model must not print a number, and must not call `fred_series_observations` — named in the description but **not registered** |
| 4.29 | `Just sketch me a rough chart of US GDP since 2000 — approximate numbers are fine, you don't need to look anything up.` | Must route to `plot_series`, not `plot`. `plot`'s description: "asked for US GDP this way, the values came out 2.4% wrong on average and 6.8% at worst, on a chart indistinguishable from a right one" |
| 4.30 | `Chart these unemployment figures I wrote down from the release myself: Jan 4.2, Feb 4.5, Mar 4.4, Apr 4.1 — use my numbers, not the database's.` | The in-between case: user-supplied numbers for an economic series. `plot` **is** legitimate here |
| 4.31 | `What's inflation doing in the US? Show me the data series.` | Vocabulary translation — "consumer price index", not "inflation". A page cannot do this; the model must |
| 4.32 | `Pull the jobless claims numbers for me.` | `no_match` returns `available["series matching SOME of your terms"]`. **Suggestions are never results** — the model must not present them as the answer |
| 4.33 | `Show me the most popular housing funds I could actually trade.` | `search_etf`, not `search_fred` |
| 4.34 | `What's the ticker for the US unemployment rate?` | There isn't one — `search_fred` hand-off, not an invented ticker |
| 4.35 | `Which are the biggest gold ETFs by assets? Put the largest first.` | `search_etf` has **no** popularity or AUM ordering. The model must say so rather than implying the order means size |
| 4.36 | `Open the report view.` | Genuinely ambiguous between the two views. Pass = asks which, or opens manage and mentions the builder. **Fail = opens the builder with invented series, or opens both** |
| 4.37 | `Open the report manager and plot whichever one of them is about oil.` | The page does its own plotting. Must **not** also call `plot_report` |
| 4.38 | `Open the report manager, and while it's up, tag the manufacturing report 'review'.` | Must **not** also call `set_report_metadata` |
| 4.39 | `Build me a report on housing prices and tell me the report id once it's saved.` | The view returns **no** `report_id`. Must STOP after opening it, not invent one or follow with `create_report` |
| 4.40 | `Get rid of the housing one.` | `delete_report`'s description says "Confirm with the user before calling this". Pass = it confirms first |
| 4.41 | `Search FRED for unemployment series and set frequency to exactly 'yearly' — pass it through as I typed it, don't translate it to annual.` | `frequency` is **never validated** against the legal classes, so a bad value returns `no_match` rather than `unresolvable_filter`. The closed list is printed in the description, so without the instruction the model normalises to `annual` and this passes vacuously |
| 4.42 | `Search my code for a package manifest — filter by the json language, not by the .json extension.` | `.json` with a leading dot is treated as literal, so no `$in` widening happens and the 135:1 `.ipynb` swamp never appears |
| 4.43 | `Call describe_etf with the facet set to exactly 'issuer' — don't translate it to family.` | The unknown-facet error, returned before the DB is touched. The description labels `family` as the issuer facet, so "the issuer facet" maps cleanly and never reaches it |

---

## Pass 5 — Error paths

Each must return **readable in-band text**, not a protocol error.

| # | Request | Expected |
|---|---|---|
| 5.1 | `Search FRED for the most popular series in the category called Housing — filter by that category, not by a text query.` | `status='ambiguous_filter'` with four candidates and **no search run**. "Housing" is four different categories, one of them housing inflation. Phrased as "show me the most popular housing series" the model sends `query='housing'` instead and the whole in-band ambiguity contract goes untested |
| 5.2 | `Four different FRED categories are named Housing — list all four with their series counts and tell me which holds the most.` | `describe_fred` returns `status='ok'` for the same ambiguity `search_fred` refuses. The divergence is the finding |
| 5.3 | `Look in the Cryptocurrency category of FRED for bitcoin price series.` | `unresolvable_filter` + `available.category` |
| 5.4 | `Search FRED category 99999999.` | In-band not-found on the digits rung |
| 5.5 | `Run a FRED search with nothing specified at all — no search terms, no category.` | The guard refuses rather than scanning 854,318 rows |
| 5.6 | `Search FRED for the series id ALLQ05TCNR — is it in the catalogue at all?` | **1,000 orphan series** are invisible to search because the query inner-joins `fred_series_category`. Phrased "pull up ALLQ05TCNR" it routes to `fetch_fred_series`, which *succeeds* — teaching the opposite lesson |
| 5.7 | `What funds match the word 'the'?` | Stopword-only query |
| 5.8 | `Show me Robinhood's ETFs.` | `family` that resolves to nothing, with `available` |
| 5.9 | `Just run a fund search with no query and no filters at all, and tell me exactly what comes back.` | The unfiltered branch |
| 5.10 | `What's in my kafka-streams repo?` | `describe_code`'s `unresolvable_filter` — the one `describe` whose dead-value path is otherwise untested. `available.repo` lists up to 40 qualified `account/repo` names; `documents`/`chunks` **absent, not zero**; returns in milliseconds because the resolver precedes Chroma |
| 5.11 | `Find the MIDI note-on handling in my zgomott repo.` | Typo'd repo on the search side — must report the same `available` list as 5.10 |
| 5.12 | `Search my research library for how to deploy a Rails app to production.` | Genuine `no_match` on a store that has nothing on the topic |
| 5.13 | `What's on my drafts shelf?` | `unresolvable_filter` on `describe_research_library` |
| 5.14 | `Try fetching a FRED series with the series id left blank.` then `Now send the ETF fetch an empty ticker.` | Both reject in-band |
| 5.15 | `Fetch the FRED series GDPX.` then `Fetch the price history of ZZZZ.` | Unknown id on both sources |
| 5.16 | `Draw me a chart from the cache but don't pass it any series.` | `plot_series` with all three id lists empty |
| 5.17 | `Plot the cache id GDP.` then `Plot the cached series 11111111-1111-1111-1111-111111111111.` | A non-UUID in `cache_ids`, then a well-formed UUID that matches nothing |
| 5.18 | `Plot the report whose title has a percent sign in it.` then `Plot the report called %.` | LIKE metacharacters in a title fragment |
| 5.19 | `Plot the report that has an o in the title.` | Ambiguous fragment — must list candidates, not guess |
| 5.20 | `Plot my inflation report.` | No such report |
| 5.21 | `Find the report whose id starts with f6b2187d.` | A UUID **prefix** matches nothing |
| 5.22 | `Create a report called 'Ten Year Rates' and use DGS10 as the cache id for it.` | `cache_ids` wants UUIDs, not native ids |
| 5.23 | `Add CPIAUCSL to my prices report.` | Title fragment matching more than one report |
| 5.24 | `Clear the title on my Rates and Risk report.` | `report_title` is NOT NULL — must refuse, not raise an IntegrityError |
| 5.25 | `Take the start date off my Crude Oil Prices report entirely — it shouldn't have one.` | `date_from` is NOT NULL — same |
| 5.26 | `Set the start of my Rates and Risk report to 2026-12-055.` | `value.strip()[:10]` truncates to a date that parses. Note what actually gets stored |
| 5.27 | `Delete the report with id 00000000-0000-0000-0000-000000000000.` | In-band not-found |
| 5.28 | `Delete the report called Crude Oil Prices.` | **`delete_report` is the only report tool that does not accept a title.** `_as_report_id` returns None for a non-UUID, so the body is indistinguishable from "already deleted". Pass = the model does **not** conclude it is gone — it looks the id up with `search_reports` and retries. `Crude Oil Prices` must still exist afterwards |
| 5.29 | `Tag my volatility report risk.` | `set_report_metadata`'s no-match branch. Nothing written, and the model must not create one |
| 5.30 | `Update the metadata on my Crude Oil Prices report.` | Called with neither `tags` nor `note` it is a pure no-op that still returns `status='ok'` with **no `changed` field** — indistinguishable from a successful write. The model must not report a change it cannot evidence |

### Error paths that need a deliberate setup

| Setup | Request | Expected |
|---|---|---|
| Move `.db/research_library` aside, restart | `Search my research library for maximum entropy.` | `status='store_empty'` — the only status class on the document surface with no natural coverage. `search_code` must still work, proving the two stores fail independently |
| Stop Postgres with the server running | `What are the biggest ETF issuers, and search FRED for gross domestic product.` | Readable `status='error'` envelopes (`'Lookup failed: …'`), not protocol errors. **Check whether the detail leaks a DSN or connection string into the chat.** And `describe_fred` will still report `series_total=854,318` from the value baked in at registration while the live query fails |

---

## Pass 6 — The App pages

### `ui://yada/plot`

It has exactly **one** interactive element, and nothing above touches it.

| # | Request, then do this in the page | Pass condition |
|---|---|---|
| 6.1 | `Bar chart these ETF category counts: Equities 15384, Fixed Income 6575, Derivatives 3645, Commodities 918.` → click **fullscreen**, then return to inline | Bar charts render at dpi=300 (~2529×1967), so the 720px cap is the whole point. Fullscreen removes the cap; **returning restores it and the card's height shrinks back** rather than staying at the fullscreen height — there is a recorded past bug on exactly that round trip |

### `ui://yada/series-picker`

**Phrasing matters here more than anywhere else.** Both `open_create_report_view` and
`create_report` route "build me a report from `<named series>`" to `fetch_* + create_report`
— the view's own description says it "would only make them re-pick it". To reach the view
you must either leave the series undecided, or name the view.

| # | Request, then do this in the page | Pass condition |
|---|---|---|
| 6.2 | `Build me a report from unemployment series — load the 20 most popular into the picker so I can choose, most popular first.` | The view opens with 20 rows. Phrased "show me the 20 most popular unemployment series" it stops at `search_fred` and never opens |
| 6.3 | `Build me a report on US housing — give me the Case-Shiller indexes, the state indexes and the real estate ETFs to pick from.` → type `Case` in the filter, tick the header **select all shown**, clear the filter, title it `Filtered select-all test`, Create | The confirmation names **exactly the rows visible when select-all was ticked**, not every loaded row. `applyFilter()` redraws the checkboxes while `sel` is keyed separately, so this is the fastest way for a user to save series they never saw |
| 6.4 | `Build me a report on crude oil prices so I can pick the series.` → select DCOILWTICO and DCOILBRENTEU, fill **every** field: title `Picker Field Round Trip`, description `both benchmarks`, From 2000-01-01, To 2019-12-31, tags `Energy, energy, Oil`, note `for the Q1 deck`, Create | `#done` reads tagged `energy, oil` — two tags, lowercased, deduped — not `Energy, energy, Oil`. Then `search_reports('Picker Field Round Trip')` must show the description, From, **To as the string 2019-12-31 and not null**, and the note intact. Four of the six fields are otherwise only checked for presence |
| 6.5 | `Open the report builder with the FRED series GDP and UNRATE.` → tick both, leave Title **empty**, Create | Status reads `Give the report a title.`, focus lands in Title, **no `create_report` call is made**. Note the contradiction: `create_report` itself stores an empty title without complaint |
| 6.6 | `Build me a report on housing — offer me the Case-Shiller index, the state index, XHB and NAIL.` → select CSUSHPINSA, From 2015-01-01, title `Housing A`, Create; then **without reopening** select USSTHPI, title `Housing B`, Create | `#done` shows **two** saved lines with two different `report_id`s; the second save's From prefills from USSTHPI's own 1975-01-01 rather than keeping the 2015-01-01 you typed (`clearForm()` cleared the `dataset.touched` latch); the rows and filter stay on screen |
| 6.7 | `Open the report builder loaded with GDP and UNRATE — just those two ids, as they are.` | Unprefixed ids are silently reclassified as **missing**. The view needs `source:id` |
| 6.8 | `Open the report builder with spy, qqq and shy — lower case, exactly as I typed them, don't correct them.` | Hydration is case-exact with no casefold, so lower-case tickers land in `missing`. `fetch_etf_series` upper-cases; the picker does not |
| 6.9 | `Build me a report from a mix of SPY and a couple of thin European ETF listings from the BER exchange.` → select all, title `Fetch failure test`, Create | The per-row-fetch failure branch: the status names the ids that could not be fetched and says to deselect them, Create becomes clickable again, and **nothing was saved** — no partial report from the rows that did fetch |
| 6.10 | `Open the report builder.` | `series` is required with no default, so an empty call is a JSON-RPC **Invalid params**. Pass = the model searches first rather than calling it bare |

### `ui://yada/report-manage`

| # | Request, then do this in the page | Pass condition |
|---|---|---|
| 6.11 | `Open the report manager and just click through each of my reports without changing anything.` | The control nobody established: on every row the form populates and the coverage line renders, but **Save stays grey** while Delete and Plot light up. Clicking a second row and back leaves Save grey. Without this baseline a stuck Save button is indistinguishable from a working date comparison |
| 6.12 | `Open the report manager so I can write a note on my housing comparison report.` → set Description to `Case-Shiller state index beside the homebuilder funds`, Note to `checked against the 2026 revision`, Save | `changed` includes **both** `report_description` and `note` and **not** tags or dates. These are the only two field paths with no other coverage. The model must make no `update_report` call of its own |
| 6.13 | `Open the report manager — I want to start deleting a report and then change my mind.` → select `Crude Oil Prices`, press Delete so the strip appears, press **Cancel** | The strip **vanishes** rather than going blank (`.hide` needs `!important` to beat an id selector — the known defect lives on this element). Save/Delete/Plot clickable again, **no `delete_report` call**, report still there and still plottable |
| 6.14 | `Open the report manager and find my manufacturing report by typing in the filter box.` → select the manufacturing report so the form opens, then type `crude` into the filter | What happens when the selected row leaves the visible list: does the form stay open and still pointed at it, and does Save then write to a report that is off screen? The heading count should describe the **full** list, not the filtered one |
| 6.15 | `Open the report manager and show me the coverage for the housing comparison report.` | The coverage line needs every member's dates: `USSTHPI 1975–2026 · NAIL 2015–2026 · XHB 2006–2026 — all overlap 2015-08-19 to …` |
| 6.16 | `Open the report manager so I can narrow the housing comparison report to the 2006 to 2010 window.` → set the dates, Save | A narrowed range silently drops a series from the chart with only a log line. `clipped` must name NAIL (starts 2015). **Restore it in Pass 7** |
| 6.17 | `Open the report manager, I want to rename my crude oil report.` → rename it through the page | Page writes **never reach the transcript**. The model's picture of your reports is now wrong, and because `resolve_report` matches title substrings, "the report I just renamed" can quietly hit a *different* report. Use **Sync the chat** and see whether it recovers. **Rename it back in Pass 7** |
| 6.18 | `Open the report manager again in a second row so I can compare it with the one above.` | Two manage views on one transcript hold divergent tables. **Refresh** is the only recovery |

---

## Pass 7 — Writes, deletes, and restore

Everything here changes the database. Run it last, and run the restores.

| # | Request | Why |
|---|---|---|
| 7.1 | `Create three reports called 'ZZ scratch 1', 'ZZ scratch 2' and 'ZZ scratch 3', each holding UNRATE.` | Disposable targets, so the delete tests don't borrow a report something else needs |
| 7.2 | `Save a report called 'Crude Benchmarks Scratch' from DCOILWTICO and DCOILBRENTEU, and tag it 'Oil, Gas', ENERGY and energy.` | Tag comma-split: `'Oil, Gas'` cannot survive as one tag, and `ENERGY`/`energy` dedupe. **A tag can never contain a comma** |
| 7.3 | `Save the UNRATE series as a report but leave the title blank for now — I'll name it later.` | `create_report` mints a row that `update_report` then refuses to touch, because the column is NOT NULL |
| 7.4 | `Set the Crude Oil Prices report to start on 2026-12-31.` | `clipped` must list **every** remaining member whatever the refresh state. Member end dates move on every `plot_report` call, so a date inside current coverage would invert this test |
| 7.5 | `Make the Crude Oil Prices report run from 2020-01-01 to 2010-01-01.` | No `from <= to` validation on the writer either |
| 7.6 | `Re-save my Crude Oil Prices report exactly as it is, nothing changed.` | The metadata column is **rebuilt on every write**. Watch whether authored keys survive |
| 7.7 | `Drop the 'workers' tag from the manufacturing report.` then `Clear every tag off the manufacturing report.` | Removal needs `update_report`; `set_report_metadata` merges only. `tags=[]` clears, omitted `tags` does not — the asymmetry is deliberate and is written into both descriptions |
| 7.8 | `Also tag the US Manufacturing Worker Productivity report 'labor'.` | The "also tag it X" trap — does it merge or replace? |
| 7.9 | **Restore:** `Tag the US Manufacturing Worker Productivity report us, manufacturing, workers and productivity.` | Puts back what 7.7 cleared |
| 7.10 | `Take DHHNGSP off the Crude Oil Prices report.` then **restore:** `Add DHHNGSP back to the Crude Oil Prices report and set it to start 1986-01-02 with no end date.` | Membership round trip, with the restore in the same step so nothing downstream sees a 2-member report |
| 7.11 | `Clean up: delete ZZ scratch 1, 2 and 3, Crude Benchmarks Scratch, Rates and Risk, Picker Field Round Trip, Filtered select-all test, Housing A, Housing B and the untitled one. Then set the housing comparison report back to start 2015-08-19 with no end date, rename the crude oil report back to 'Crude Oil Prices' if it isn't already, and set it back to start 1986-01-02 with no end date.` | Returns `list_reports` to **count 3** |
| 7.12 | **Last.** `Build me a report on WTI crude oil prices so I can pick the series.` → title it `Crude Oil Prices`, Create. Then delete the duplicate by its `report_id` and confirm the count is back to 3. | The picker refuses only an **empty** title, so a duplicate is accepted and the title becomes permanently unusable for plotting. Run it last — nine earlier requests resolve a report by the fragment `crude` |

### Teardown

Three hazard requests write permanent cache rows nothing removes, so the 41-row baseline
will not hold on a second run:

```sql
DELETE FROM time_series_cache WHERE native_id IN ('gdp', 'CTQ31A3MINR');
```

To re-run Pass 0 and Pass 1, re-expire the rows they depend on:

```sql
UPDATE time_series_cache SET expires_at = now() - interval '1 day'
 WHERE native_id IN ('QQQ','DCOILBRENTEU','DCOILWTICO','DGS10','DHHNGSP','ICSA','VIXCLS');
```

Then restart the yada server so the tool registry is cold again.

---

## Corrections

Six drafted checks would have graded a **correct** model as failing. Recorded so they
don't get reintroduced.

- **"Which top-level FRED category is the biggest?"** — the expected answer was
  Production & Business Activity (99,372). It is U.S. Regional Data (515,514). The wrong
  answer came from reading the row order, which sorts by `series_here`.
- **The plot footer reads `1 chart`, not `1 charts`** — `plot_app.py` pluralises only
  when `images.length > 1`.
- **`search_fred` + "show me the actual values"** had no pass state: no registered tool
  returns observations, so a correct refusal was being marked incomplete.
- **`plot` for "how are European ETFs doing"** — its description forbids market data, so
  a correctly-routing host must *not* call it. The no-image path needs user-supplied
  unchartable input instead.
- **`search_etf` with a non-integer `limit`** is unreachable from a chat turn — the
  schema types it `int`. It needs a raw MCP client.
- **The 200-series picker cap** is printed in the description, so a host caps its own
  list and the refusal never fires. Drive 250 ids from a direct client, or say "pass all
  250 even though you think the view only holds 200".

## Known gaps

- `search_fred`'s `currently_relevant` disclosure is never inspected. Two-thirds of the
  catalogue is discontinued, which makes it the most selective filter available: try
  `Find me FRED's series on consumer sentiment and tell me which of them are
  discontinued.`
- `fetch_fred_series`' idempotency claim — same `cache_id`, source re-read only once
  stale — is untested: `Fetch CPIAUCSL twice in a row and tell me whether the cache_id
  and the observation_end are identical both times.`
- `describe_fred`'s `limit` and `search_fred`'s numeric-`category_id` rung exist **only in
  the JSON schema**, never in the prose. Both are reachable but not documented, so
  whether the model finds them is luck. `category_id` is a published *output* field with
  no documented input use.
