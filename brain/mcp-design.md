# brain — an MCP server over sefer, for coding agents

The brain is a development tool. It is a local MCP server that lets the coding
agents working in meida, yada, alef and navi (Claude Code first, Codex if
wanted) find two things: what sefer records (decisions, plans, status,
data-source references), and what the commit history says about when and why.
This doc is the mechanism. [vault-design.md](vault-design.md) is the purpose:
what the vault is for, and the use cases.

**Spans:** sefer (server code, plugin, these docs), plus meida, yada, alef and
navi, whose coding-agent sessions call the brain.

yada's and meida's MCP servers neither call the brain nor are called by it.

**Status: proposed, 2026-12-05.** Nothing is built. Sources for the figures:

- **Performance.** Build time, freshness cost, index size and query time come
  from a prototype of this design run over the real corpus on that date. It
  was reproduced twice, independently.
- **SDK.** Facts were checked against mcp 2.3.0 in the `meida-3.14.7` env.
- **Clients.** Claude Code and Codex behaviour comes from their documentation
  on that date.

§12 lists what still needs checking on first install.

| Step | Owner | Work |
| --- | --- | --- |
| 1 | sefer | Env `sefer-3.14.7`; package skeleton in `tools/brain/`; parser, index and freshness, with tests |
| 2 | sefer | The three tools and the server instructions; schema, size and stdio round-trip tests |
| 3 | sefer | Plugin and local marketplace; install; the §12 checks |
| 4 | sefer | `sefer-lint`; `record` skill |
| 5 | sefer | Golden-question eval; keep, change or remove each tool per §8 |

---

## 1. The decision, in short

**Two servers, two audiences.**

- yada's MCP is the public application API. Goose is its only client today,
  because Goose renders MCP UI.
- The brain is internal. It serves coding agents during development.
- The two share no code, no index and no process.
- This replaces the earlier idea of adding sefer as a third store in yada's
  document MCP (vault-design.md §6), which put a developer convenience on a
  public API.

**Three read-only tools.**

- `describe_sefer`: the map. Every doc, with its status, scope, uncommitted
  state, size and where to resume.
- `search_sefer`: ranked sections.
- `search_commits`: ranked commit messages across sefer, meida, yada and navi.

There is no read tool. A hit carries a file and a line range, and the agent
reads it with its own file tool, the one it already uses for everything else.

**A lexical index, refreshed from the working tree on every call.**

- The index is SQLite FTS5 from the standard library, held in memory, one per
  server process.
- A full build over sefer plus four repos' commits took 0.3–0.45 s in the
  prototype, git included.
- After that, a call that finds nothing changed costs about 0.2 ms of checking.
  The first call after an edit adds a `git status` (about 10 ms), and the first
  call after a commit adds that repo's `git log`.
- An edit an agent made a minute ago is searchable on its next call. An index
  built nightly or at commit time cannot do that.
- There are no embeddings and no LLM calls on the server.

**The agent writes; the brain never does.** Edits go through the agent's own
tools, so they land in a diff a person reviews. That is the existing workflow.

**Shipped as a Claude Code plugin from sefer.**

- One install reaches sessions in every repo, and it carries the `record`
  skill and a `sefer-lint` command.
- The plugin loads in place from the sefer checkout, so editing the server
  means editing sefer.

**Nothing more until measured.** Every later addition in §9 has a trigger.
Most triggers come from the golden-question eval in §8.

---

## 2. Boundary

| Capability | brain | yada (public API) | meida | Why |
| --- | --- | --- | --- | --- |
| sefer docs: map, search, status, resume | **owner** | never | — | Different audiences (§1) |
| Commit history of sefer, meida, yada, navi | **owner** | — | — | sefer's commit messages are its decision log |
| `sefer/research/` (private) | not in v1; opt-in later (§9) | never | — | Deliberately gitignored (`.gitignore:48`) |
| Research library | no | **owner**: `search_research_library`, `describe_research_library` | — | One owner per corpus. A second index would mean a second embedding stack over the same text |
| Code | no; grep the working tree | `search_code` indexes each repo's default branch | — | During development the working tree is the truth |
| FRED / ETF catalogue discovery | no | **owner** | live API tools | [yada-fred-etf-postgres-design.md](../planning/yada-fred-etf-postgres-design.md) |
| Series data and meida's catalogue | no | consumes meida | **owner** | Agents that need it connect to meida directly |
| Reports, plots, MCP App pages | no | **owner** | — | They change user state and are built for Goose |

When a coding agent needs yada or meida, it registers that server itself
(§6.5). The brain does not proxy them, for three reasons:

- A proxy would freeze yada's descriptions, which yada generates from live
  data at registration (`yada/mcp_server/document_tools.py:17-24`).
- A proxy would duplicate meida's 32 tool schemas and have to track every
  rename.
- A proxy would fail whenever either server is down.

**The brain never depends on:**

- yada's or meida's packages, databases, `.db/`, `.repos/`,
  `research_library/`, `.env` or keys;
- either service being up;
- MCP Apps or Goose.

**yada and meida never:**

- read sefer at runtime;
- build tool descriptions from it;
- grow tools shaped for coding agents.

A request to "search sefer" from yada's public API belongs here.

---

## 3. Architecture

### 3.1 Process and transport

**stdio, one process per client session, spawned by the client.** There is no
port, no daemon and no auth surface. The server is constructed as
`MCPServer("brain", version=VERSION, instructions=INSTRUCTIONS)` and started
with `server.run(transport="stdio")`.

**`VERSION`.**

- It is the short sha of the last commit that touched the server's code
  (`git log -1 --format=%h -- tools/brain`), with `+dirty` when
  `git status --porcelain -- tools/brain` is non-empty. It is computed once,
  at startup.
- It is scoped to `tools/brain`, so edits and commits to the docs don't change
  it. That lets `freshness.server` (§4.2) show that a process is running older
  code than the checkout.
- yada's `VERSION` is still the literal `"0.1.0"`
  (`yada/mcp_server/server.py:141`), so every build reports the same version.
  As a result, nothing showed that the process Goose talked to, started
  2026-10-11 18:28, served only the plot tools
  ([yada-document-mcp-design.md](../planning/yada-document-mcp-design.md) §8).

**Startup logging.** At startup the server logs its own version and the mcp
version.

**Logging goes to stderr.**

- It is configured in `__main__` before any import that logs. On stdio, any
  stdout byte that is not JSON-RPC corrupts the stream.
- That rules out navi's `get_logger`, which attaches a stdout handler
  (`navi/lib/logger.py:24`).

**Paths are anchored to the code, never to the working directory,** because
the spawning client chooses the working directory.

- The sefer root is `Path(__file__).resolve().parents[3]`, or
  `SEFER_BRAIN_ROOT` when that is set.
- The sibling repos are `root.parent / name`.
- The launcher runs Python with `-P`, so the working directory is not put on
  `sys.path` either (§6.1).

### 3.2 Where the code lives

`sefer/brain/` stays documents. The code goes in `sefer/tools/brain/`:

```text
sefer/
├── .claude-plugin/marketplace.json    local marketplace "gly-fish" → ./tools/brain
├── brain/                             these docs
└── tools/brain/                       the plugin root and the Python project
    ├── .claude-plugin/plugin.json
    ├── .mcp.json                      starts bin/brain-mcp
    ├── bin/brain-mcp                  launcher: finds the env, execs the server
    ├── bin/sefer-lint                 same lookup, runs the linter
    ├── skills/record/SKILL.md
    ├── pyproject.toml                 setuptools; packages = ["sefer_brain"]
    ├── lint-allow.toml                cited paths that are proposed or placeholders
    ├── eval/questions.toml
    ├── eval/run.py
    ├── eval/results/                  dated TOML, outside the Markdown index
    ├── tests/
    └── sefer_brain/
        ├── __main__.py                serve | lint | eval
        ├── server.py                  thin shell: MCPServer, registration, instructions
        ├── tools.py                   plain functions behind the tools; tests call these
        ├── models.py                  pydantic result models
        ├── parse.py                   sections, status, spans, links, cited paths
        ├── index.py                   schema, build, refresh, query
        ├── gitlog.py                  commit ingestion
        └── lint.py
```

**Package name: `sefer_brain`.**

- Not `lib`: navi's package is `lib`, and a stray `lib/` beside it shadows it
  ([conventions.md](../conventions.md)). sefer's `.gitignore` also ignores
  `lib/` at any depth (`.gitignore:17`).
- Not `mcp`: that would shadow the SDK.
- Not `brain`: that is the docs folder.

**Packaging.**

- `pyproject.toml` uses setuptools, as navi's does, and names the package with
  `[tool.setuptools] packages = ["sefer_brain"]`.
- Without that line, flat-layout discovery also finds `eval/` and `skills/`,
  and `pip install -e` fails with "Multiple top-level packages discovered".
- `eval/run.py` is therefore not part of the package. `__main__` loads it by
  path from `Path(__file__).parents[1]`.

**Repo hygiene.**

- Both `bin/` scripts are committed executable (mode `100755`), because
  `.mcp.json` runs `brain-mcp` directly.
- `git check-ignore` matches none of the paths above. Build artefacts under
  `tools/brain` (`*.egg-info`, `__pycache__`, `.pytest_cache`) are already
  ignored.
- sefer becomes a repo with code in it, so the README's one-line description
  and its layout block each gain a line.

### 3.3 Environment and dependencies

A new pyenv env, `sefer-3.14.7`, matching the `<repo>-3.14.7` pattern in the
other four repos' `.python-version` files. Install with
`pip install -e "tools/brain[dev]"`.

| Dependency | Why | Python 3.14 |
| --- | --- | --- |
| `mcp>=2,<3` | The SDK. Same pin as meida and yada, with meida's comment | 2.3.0 runs on 3.14.7 in `meida-3.14.7` and `yada-3.14.7` |
| stdlib `sqlite3` | The index | SQLite 3.54.0. FTS5, porter and trigram tested |
| stdlib `tomllib`, `subprocess` | Eval and allowlist files; git | — |
| dev: `pytest`, `pytest-asyncio` | Tests, with `asyncio_mode = auto` as in meida | — |

**Not navi.** Its env is deliberately minimal
([conventions.md](../conventions.md)), still carries mcp 1.29.1, and its logger
writes to stdout.

**Not pyyaml.** TOML through `tomllib` covers what the brain reads.

**No SQLite extensions.**

- This interpreter cannot load them. It has no `enable_load_extension`,
  because the build sets `OMIT_LOAD_EXTENSION`.
- That rules out sqlite-vec under stdlib `sqlite3`.
- It matters only if the dense-vector item in §9 is triggered. Even then,
  numpy brute force is enough at this size: 0.03 ms per query over 6,000
  vectors of 384 dimensions.

### 3.4 What is indexed

**Indexed:**

- **sefer Markdown in the working tree.**
  - That is tracked docs plus untracked docs that are not ignored
    (`git ls-files -co --exclude-standard --deduplicate`), so a new doc is
    searchable before it is committed. `research/` and `tools/` are left out.
  - Today there are 43 tracked docs, or 45 with the two untracked docs in
    `brain/`.
  - The 43 tracked docs split into 707 sections: 664 `##`/`###` headings, plus
    each doc's section 0.
- **Commit messages and changed paths** from sefer, meida, yada and navi.
  - Each repo is read on its checked-out branch, unpushed commits included.
  - That is 687 commits and about 120k tokens.
  - sefer's commits read as a decision log: 84% have a body beyond the
    trailers.
  - yada's checkout is on `mcp-migration` today, so its history follows that
    branch.
- **Sibling repos' file lists,** used only to resolve code paths the docs
  cite.

**Not indexed:**

- `sefer/research/`: private (opt-in in §9).
- `sefer/tools/`: the brain's own code, skill and test fixtures.
- Eval results: TOML, kept out of the Markdown index.
- alef's history: 6% of its 394 commits have a body, and most subjects begin
  "finished" (92) or "started" (43).
- Code: grep the working tree.
- yada's research library and code store, and meida's catalogue (§2).
- Session transcripts.

### 3.5 Index schema

```sql
create table doc (
  path text primary key,            -- sefer-relative
  area text,                        -- top-level directory, or "(root)"
  title text,
  mtime_ns integer, size integer, sha1 text,
  state text,                       -- committed | modified | untracked
  status text, status_raw text, status_line integer,
  spans text, spans_raw text,       -- JSON list, and the marker's text
  last_commit text, last_commit_date text,
  tokens integer, sections integer, inbound_links integer
);
create table section (
  section_id integer primary key,   -- also the rowid in both FTS tables
  path text, line integer, end_line integer, subtree_end integer,
  level integer,
  heading_path text,                -- JSON list
  slug text,                        -- GitHub rule, -1/-2 on repeats
  number text,                      -- "4.8" when the heading is numbered
  section_status text, status_raw text,
  resume_kind text                  -- check_first | open | null
);
create virtual table section_fts using fts5(
  title, heading, body, tokenize = 'porter unicode61 remove_diacritics 2');
create virtual table section_tri using fts5(
  heading, body, tokenize = 'trigram');
create table link (
  src_path text, src_line integer, dst_path text, dst_anchor text,
  kind text);                       -- markdown | backtick
create table cited_path (
  src_path text, src_line integer, cited text, repo text, resolved text,
  match text);                      -- exact | suffix | ignored_file | pattern | placeholder | missing | repo_absent
create table git_commit (
  commit_id integer primary key,    -- also the rowid in both FTS tables
  repo text, sha text, date text, subject text, body text,
  files text, files_total integer, unique (repo, sha));
create virtual table commit_fts using fts5(
  title, heading, body, tokenize = 'porter unicode61 remove_diacritics 2');
create virtual table commit_tri using fts5(
  heading, body, tokenize = 'trigram');
create table repo_state (repo text primary key, branch text, head text, stamp text);
create table stamp (key text primary key, value text);  -- directory and .gitignore stats
```

**Plain FTS tables, not external-content ones.**

- Each FTS row's rowid is its `section_id` or `commit_id`, so removing a doc is
  an ordinary delete:
  `delete from section_fts where rowid in (select section_id from section where path = ?)`.
- External-content tables would need the old values passed back through
  FTS5's `'delete'` command.
- The duplicated text costs little. In the prototype, built in memory over 45
  docs and 687 commits, the index came to about 15 MB:
  - trigram indexes 7.2 MB;
  - porter indexes 2.2 MB;
  - the FTS tables' own copies of the text 4.5 MB;
  - the plain tables 1.1 MB.

There are no prefix indexes, because §3.7 issues no prefix queries.

### 3.6 Parsing

- **Sections.**
  - Split at `##` and `###`, outside code fences. Text before the first `##`
    is section 0.
  - `subtree_end` is the line before the next heading of the same or a higher
    level, so a range can include its subsections.
  - The largest section in sefer today is 3,030 tokens, "## 4. Resolution" in
    yada-document-mcp-design.md, so no fallback splitter is needed.
  - Splitting at `##` alone would leave a 9,079-token section in
    `planning/yada-todo.md`.
- **Slugs.**
  - GitHub's rule, including `-1` and `-2` for repeated headings.
  - There are two repeats today: "What exists" in yada-todo.md and "Identity"
    in yada/data-store-fred.md.
  - All 42 anchor links in sefer resolve under this rule.
- **Numbers.** A heading like `### 4.8 Docs, in this branch` gets number `4.8`.
  That is how the 332 `§` references across 24 docs can be resolved.
- **Status.** A bold status line takes one of three shapes:
  - `**Status:** …`;
  - `**Status: …**`;
  - a `> **Status: …**` blockquote.

  How a line is assigned:
  - A status line before the first `##` heading sets the doc's status. One
    under a `##` or `###` heading sets only that section's status.
  - Today there are 17 such lines in 11 tracked docs. 8 are doc-level. 9 are
    per-entry or per-section: one in `known-issues.md`, two in `yada/bugs.md`
    and six in `planning/data-sources-backlog.md`.
  - Values normalise to `proposed | in-progress | deferred | open | built |
    complete | evaluated | other`. "done" and "COMPLETE" normalise to
    `complete`.
  - The raw text and the line number are always kept, so a wrong parse never
    hides its source.
- **Spans.**
  - A `**Spans:**` marker before the first `##` heading gives the repos it
    names.
  - Names are read up to any sentence beginning "Not" or "No", so "No navi or
    alef work" does not add navi.
  - The raw text is kept in `spans_raw`.
  - There are six markers today. Three are past line 15, and some sit inside
    the status line.
- **Resume sections.**
  - A `##` or `###` heading whose text, after any section number, starts with
    "Check this first" or "Open" sets `resume_kind`.
  - Its range runs to `subtree_end`.
  - There are 14 such headings in 11 docs today.
- **Links.**
  - Relative Markdown links and backticked `*.md` names both count as edges.
  - Of 50 backticked `.md` mentions, 40 name sefer docs. The other 10 name
    files outside sefer (a repo's `CLAUDE.md`, for instance) or quote an `@`
    import.
  - So `inbound_links` counts references that Obsidian's graph and a link
    checker miss.
- **Cited paths.**
  - Backticked paths with a slash and a file extension are resolved in order:
    1. against the sibling repos' listed files, exactly and then by suffix;
    2. then by an existence check at that path in each repo, which finds
       gitignored files. yada's `.repos/` clones are skipped.
  - Today there are 272 distinct cited paths:
    - 148 match exactly and 39 only by suffix;
    - 29 are patterns and 6 absolute paths;
    - 30 exist only as gitignored files;
    - 8 are placeholders such as `clients/x.py`;
    - 2 are quoted imports;
    - 10 exist nowhere in gly.fish.
  - Four of the gitignored hits survive only in yada's stale `.repos/` clones
    of alef and navi. So 14 cited paths are in no repo's working tree.

### 3.7 Query routing and ranking

- **Quoting.** Every query token is quoted, with any `"` inside it doubled.
  That way `-`, `.`, `:` and `"` never raise an FTS5 syntax error.
- **Identifier-shaped tokens.** A token counts as identifier-shaped if it
  contains `_`, `/` or `.`, contains a digit, or is three or more capitals
  (`UNRATE`).
  - It goes to the trigram index as an exact substring, and to the porter
    index as a phrase.
  - Trigram matches nothing under three characters, so shorter identifiers go
    to porter only.
- **Other tokens.** Stopwords are dropped, and the rest become an OR of porter
  terms. Porter stemming is what makes `defer` find "deferred".
- **Fusion.** The two ranked lists are merged by reciprocal rank (k = 60).
- **BM25 weights.**
  - Sections start at `bm25(section_fts, 3, 5, 1)`: title, heading, body. The
    doc title repeats in every row, so the heading path carries more signal.
  - Commits put repo and date in `title` and the subject in `heading`.
  - The weights are tuned against the golden set (§8).
- **Separators.** unicode61's default separators stay. Adding `_./` as token
  characters made `constants` stop matching `apps/agentic/core/constants.py`.

**Prototype results** (search took 0.1–1.9 ms end to end):

- "why did we defer the concept registry" ranked the concept-registry doc's
  opening section first, and commit `540805b` ("Defer the concept registry,
  because the node list already exists") first among commits.
- "FTS now, pgvector only if measured" found §7 of
  yada-fred-etf-postgres-design.md first.
- `apps/agentic/core/constants.py`, `UNRATE` and `time_series_source` all
  resolved.

These docs quote those queries, so they also rank highly for them. That is why
the eval leaves `brain/` out (§8).

### 3.8 Freshness

Every call runs this check under the lock.

1. **Directories.**
   - Walk the sefer tree (`os.scandir`), pruning `.git`, `research/` and
     `tools/`.
   - Compare every directory's mtime, and the mtime and size of every
     `.gitignore`, against the `stamp` table.
   - If anything moved, or a directory appeared or vanished, rerun
     `git ls-files -co --exclude-standard --deduplicate -- '*.md' ':!research/' ':!tools/'`.
     That is how a new or deleted doc shows up, including one in a new
     subdirectory. `--deduplicate` keeps a file in conflict from being listed
     once per stage.
2. **Files.** Stat every listed file.
   - Hash only files whose `(mtime_ns, size)` changed.
   - Reparse only files whose hash changed.
   - Drop the rows of files that are gone.
3. **Derived data.**
   - If any doc changed, recompute links, `inbound_links` and `cited_path`.
   - If any doc changed or sefer's stamp moved in step 4, recompute every
     doc's `state` from
     `git --no-optional-locks status --porcelain=v1 -z --untracked-files=all`:
     - `??` means untracked;
     - any other code (M, A, R, D, U…) means modified;
     - no entry means committed.
   - Plain `--porcelain` would print `?? brain/` rather than the files inside
     it.
4. **Commits.** For sefer, meida, yada and navi, compare the stamp against
   the stored one. The stamp is the mtimes of `.git/HEAD`, `.git/logs/HEAD`,
   `.git/packed-refs` and `.git/refs/heads`, plus `.git/index` for sefer.
   - A commit or `git add` changes no working-tree file, so the index mtime is
     what shows it. sefer's stamp is recorded after step 3's status call,
     since `git status` can rewrite the index.
   - If a repo's refs moved and the old head is an ancestor of the new one,
     append `git log <old>..HEAD --name-only`. Otherwise reload that repo's
     commits.
   - Then refresh sefer's per-doc `last_commit`.
   - A repo that is not checked out is `absent`, not an error.
5. **Errors.** Steps 1–4 run in one transaction.
   - On any exception, roll back, which also restores the stored stamps, so
     the next call retries.
   - Then log it and set `freshness.stale` with the reason.
   - `stale` clears when a refresh completes.

**Measured costs.**

- With nothing changed, the check takes about 0.2 ms.
- The first call after a doc edit adds the reparse and one `git status`
  (about 10 ms).
- The first call after a commit adds that repo's `git log`.
- Running git unconditionally across the repos would cost 55–95 ms on every
  call, because each git spawn costs 8–11 ms.

This departs on purpose from the house rule of checking staleness once per
process
([yada-document-mcp-design.md](../planning/yada-document-mcp-design.md) §5,
"Staleness check, lazily"). Agents edit sefer mid-session, and the point of the
brain is that they can find what they just wrote.

### 3.9 Concurrency and cost

- **Within a process.** mcp 2.3.0 runs sync tools in a worker thread
  (`anyio.to_thread.run_sync`, at
  `mcp/server/mcpserver/utilities/func_metadata.py:164`). This SQLite build is
  in multi-thread mode (`sqlite3.threadsafety == 1`). So the server opens one
  connection with `check_same_thread=False`, and one `threading.Lock` covers
  refresh and query.
- **Across sessions.** Each session spawns its own server with its own
  in-memory index. The only thing shared is sefer's git index, which the brain
  only reads (`--no-optional-locks`).
- **Memory.** Each server process is about 75–80 MB for Python and the SDK,
  plus about 15 MB of index: roughly 100 MB per session.
  - An on-disk shared index would save only the 15 MB, since each session
    still spawns its own process.
  - It is a later item with a trigger (§9).

---

## 4. Tool surface

### 4.1 House rules kept, and three departures

**Kept.** These come from
[yada-document-mcp-design.md](../planning/yada-document-mcp-design.md) and the
two servers' code:

- **Names.** Tools are verb-first and carry the store: `search_sefer`, like
  `search_code`.
- **No call-sequencing.** No parameter a request would not naturally contain,
  and no prose that sequences calls.
- **Descriptions** say what the server does ("need not be exact; resolved"),
  not what the caller must do. Guidance on reading, grepping and wording lives
  in the server instructions (§4.6).
- **Filters resolve before the search runs.**
  - Free strings are resolved by case, prefix, hyphen or space, and unique
    substring.
  - A list filter resolves element by element.
  - A value that matches nothing, or matches more than one thing, returns
    `unresolvable_filter` with the values that exist, keyed by filter. No
    search runs.
  - `touching` is a path substring and is not resolved. If it matches nothing,
    the result is `no_match`.
  - Nothing is widened silently.
- **Exhaustive listings refuse rather than truncate.** If an unfiltered
  `describe_sefer` would pass the size limit, it returns the counts by area
  and status without rows, and `detail` says to filter.
- **Enums only for tiny closed sets.**
- **An outcome-style result contract** (§4.2).
- **Pydantic return annotations.**
  - The SDK publishes an `output_schema` from them, fills
    `structured_content`, and adds a JSON text block for clients that ignore
    structured content.
  - Never `-> dict`: that publishes no schema.
- **`Annotated[T, Field(description=…)]` parameters,** as meida uses, so the
  parameter descriptions land in the input schema.
- **`ToolError` only for arguments the schema cannot catch.** Any other
  exception loses its message in mcp 2.x.
- **Plain functions in `tools.py`,** so tests call them directly, as yada's
  document tools do.
  - Registration uses meida's `@server.tool(name=…, description=…)` form,
    plus `annotations=ToolAnnotations(read_only_hint=True)`, which no house
    server sets yet.
  - yada registers with `add_tool` only because its descriptions are built at
    registration.
- **Logging.** One log line per call in and one out, on stderr.
- **No LLM calls on the server.**

**Departures, each deliberate:**

1. **Freshness is checked per call, not once per process** (§3.8).
2. **Descriptions name only one closed set, the status vocabulary.**
   - Areas are top-level folders, and those change: `brain/` appeared today,
     and `navi/` is expected. So areas travel in `available` and `by_area`,
     as live values do.
   - yada generates live value lists into its descriptions, and those go stale
     once the corpus changes mid-session.
3. **No `best_score`.** Reciprocal-rank scores do not compare across queries.
   Two fields do that job instead:
   - `terms_unmatched` lists the non-stopword query terms that match nothing
     anywhere in the store. A prose term counts by its porter stem; an
     identifier counts as a trigram substring, or as a porter phrase when it
     is under three characters.
   - Each hit's `terms_matched` lists the query terms its section contains.

   Together they tell "these words are not in sefer" apart from "these hits
   match only some of the words".

### 4.2 Result contract

```python
Status = Literal["ok", "no_match", "unresolvable_filter", "store_empty"]

class Freshness(BaseModel):
    indexed_at: datetime
    stale: bool
    detail: str | None
    root: str                     # absolute path of the sefer checkout
    sefer: str                    # "main@891e1a5"
    uncommitted: list[str]        # sefer docs modified or untracked right now
    repos: dict[str, str]         # {"yada": "mcp-migration@a1d4dc3", "navi": "main@3395262"}
    server: str                   # "sefer_brain 1a2b3c4+dirty; mcp 2.3.0"

class Outcome(BaseModel):
    status: Status
    request: dict[str, Any]
    filters_resolved: dict[str, list[str]] = {}
    available: dict[str, list[str]] = {}   # per filter: the values that exist
    detail: str | None = None
    freshness: Freshness
```

Every result says how current it is:

- which commit it reflects;
- which docs are uncommitted;
- which server build answered.

An agent can therefore tell "the plan says X" from "the plan as committed says
X". It can also tell when the server process is running older code than the
checkout.

Paths come in two forms:

- `path` is sefer-relative: what to cite.
- `freshness.root` joined with `path` is what to read. A session in meida
  would resolve a bare relative path against the wrong root.
- Search hits also carry `file`, the absolute path, for convenience.

### 4.3 `describe_sefer`

```python
def describe_sefer(
    area: Annotated[str | None, Field(description=AREA)] = None,
    status: Annotated[str | None, Field(description=STATUS)] = None,
) -> SeferMap:  # Outcome + docs: list[DocRow], by_area: dict[str, int], by_status: dict[str, int]
    ...

class DocRow(BaseModel):
    path: str
    area: str
    title: str
    status: str | None
    status_raw: str | None
    spans: list[str] | None
    state: Literal["committed", "modified", "untracked"]
    last_commit_date: date | None
    tokens: int
    inbound_links: int
    resume_at: list[tuple[int, int]]   # line ranges of its resume sections, subsections included
```

> Map of sefer, the gly.fish design record: architecture, plans, todos, known
> issues and data-source references for meida, yada, alef and navi. One row per
> doc: title, area, and status from its bold Status line (normalised to
> proposed, in-progress, deferred, open, built, complete, evaluated or other,
> with the raw text). Also the repos it spans, whether it has uncommitted edits,
> its last commit date, size, inbound references, and the line ranges of its
> "check this first" and open sections. area (a top-level folder, or "(root)")
> and status need not be exact; they are resolved, and "(none)" selects docs
> with no status line. A value that matches nothing returns the values that
> exist. Lists every match; never widened. An unfiltered map too large to
> return comes back as counts by area and status.

**Size.**

- A fuller row (absolute file, status line number, sha, section count) measured
  about 24k characters for 43 docs, as the SDK sends it (indented JSON). That
  is about 550 characters per row.
- At that rate the 30,000-character limit arrives near 54 docs.
- The trimmed row above is smaller, and the size test in §8 measures it. Past
  the limit, the counts-only answer in §4.1 applies.

### 4.4 `search_sefer`

```python
def search_sefer(
    query: Annotated[str, Field(min_length=2, description=QUERY)],
    area: Annotated[str | None, Field(description=AREA)] = None,
    status: Annotated[str | None, Field(description=STATUS)] = None,
    limit: Annotated[int, Field(ge=1, le=25)] = 8,
) -> SeferSearch:  # Outcome + hits: list[SectionHit], retrieved: int, terms_unmatched: list[str]
    ...

class SectionHit(BaseModel):
    path: str
    file: str
    line: int
    end_line: int
    heading_path: list[str]
    slug: str
    number: str | None            # "4.8": resolves a § reference
    doc_status: str | None
    section_status: str | None
    state: Literal["committed", "modified", "untracked"]
    snippet: str
    terms_matched: list[str]
    matched_by: Literal["prose", "identifier", "both"]
```

> Ranked full-text search over sefer (gly.fish decisions, plans, status,
> data-store and API references), one hit per ## or ### section. Prose is
> stemmed ("defer" finds "deferred"). Identifiers (snake_case names, paths,
> series ids, ALL-CAPS) match as exact substrings. Each hit gives the absolute
> file and line range of its section, its heading path and § number, its status,
> the query terms it contains, and a snippet. terms_unmatched lists query terms
> that occur nowhere in sefer. Matching is lexical: a paraphrase that shares no
> word with the text is not matched. Code is not indexed.

**Size.** Results measured 6–8k characters at the default limit of 8, and
18–23k at the maximum of 25.

### 4.5 `search_commits`

```python
def search_commits(
    query: Annotated[str, Field(min_length=2, description=QUERY)],
    repos: Annotated[list[str] | None, Field(description=REPOS)] = None,
    since: Annotated[date | None, Field(description=SINCE)] = None,
    touching: Annotated[str | None, Field(description=TOUCHING)] = None,
    limit: Annotated[int, Field(ge=1, le=30)] = 10,
) -> CommitSearch:  # Outcome + hits: list[CommitHit], retrieved: int, terms_unmatched: list[str]
    ...

class CommitHit(BaseModel):
    repo: str
    sha: str
    date: date
    subject: str
    snippet: str | None
    terms_matched: list[str]
    files: list[str]              # capped at 20
    files_total: int
```

> Ranked full-text search over commit messages and changed paths in sefer,
> meida, yada and navi, on each checked-out branch, unpushed commits included.
> sefer's commit messages are its decision log. Answers why or when something
> was decided and what landed since a date; touching narrows to commits that
> changed a path containing that substring. Matching works as in search_sefer.
> repos are resolved; alef is not indexed, and asking for it returns the repos
> that are.

### 4.6 Server instructions

The instructions are sent at session start. They stay loaded when tool search
defers the tool schemas, because only tool names and instructions load upfront.
So they carry "when to use this" and the caller guidance the descriptions
leave out. Draft, about 870 characters, under the 4,096 cap:

```text
sefer is the gly.fish design record: architecture of meida, yada, alef and navi,
plans, todos, known issues, decisions, and data-source references. Use this
server before answering why something was decided, what a plan says, where work
stands, what a § reference points to, or what changed and when.
describe_sefer maps every doc with its status; search_sefer finds sections;
search_commits searches commit messages across sefer, meida, yada and navi.
Results reflect the working tree, including uncommitted edits. Read a hit's line
range with your file tool and cite path:line. Search is lexical: if it misses,
retry with words the docs would use. sefer describes code but can lag it: grep
the code before stating what it does. This server never writes; edit docs with
your own tools. The research library and the data catalogues belong to yada and
meida, not here.
```

### 4.7 Output size

How Claude Code handles large results:

- A text result over 50,000 characters is saved to a file. The conversation
  gets the file's path instead, and the agent reads the file when it needs the
  content.
- The transcript viewer warns above 10,000 tokens.
- The token limit defaults to 25,000 and is set with `MAX_MCP_OUTPUT_TOKENS`.

What the brain does about it:

- Results carry snippets and line ranges, never whole sections.
- A test holds every tool's result on the real corpus under 30,000 characters.
- Output schemas dominate the cost of a tool surface: 3,462 of 4,770 tokens for
  yada's four document tools
  ([yada-document-mcp-design.md](../planning/yada-document-mcp-design.md) §2).
  So a test also measures the brain's `tools/list`.

---

## 5. Outside the server

### 5.1 `sefer-lint`

`tools/brain/bin/sefer-lint` finds the env the way `brain-mcp` does, then runs
`python -P -m sefer_brain lint "$@"`.

- A plugin's `bin/` is on the Bash tool's PATH while the plugin is enabled, so
  `sefer-lint` works from a session in any repo.
- `python -m sefer_brain` would fail there, because each repo's `python` is its
  own env.
- The linter shares `parse.py` with the server, so the linter and the index
  read the docs the same way.
- It reports by default and exits non-zero only with `--strict`, so it can
  become a pre-commit hook once the tree is clean (§9).

| Check | Today |
| --- | --- |
| Relative links and anchors resolve | All resolve |
| Wikilinks outside code spans | 1: `planning/document-search-tasks.md:181` |
| Backticked names of sefer docs that could be links | 40 |
| Orphans: no inbound link or backticked mention | 5: `alef/architecture.md`, `meida/api/etf.md`, `meida/api/fred.md`, `yada/data-store-github.md`, `yada/data-store-research-library.md` |
| Status lines that parse to `other` | 1–2, depending on the final normalisation table |
| Cited paths in no repo's working tree, minus `lint-allow.toml` | 14, before allowlisting proposed files (`clients/kalshi.py`) and placeholders (`clients/x.py`) |

**Contradictions are not in the CLI.** One example: "29 tools" appears in five
lines (`meida/architecture.md:11`, `:32`, `:110`, `:381`;
`yada/architecture.md:36`), against the 32 tools meida registers. Finding those
takes judgement. The `record` skill applies a known correction when it touches
the doc, and a `lint-deep` skill is a later item (§9).

### 5.2 The `record` skill

The plugin ships it as `/sefer:record`. It also loads on description match.

```markdown
---
name: record
description: Fold what this session changed into the sefer docs. Use at the end of a working session in meida, yada, alef or navi, or when asked to record, write up, or update sefer.
---
```

Its body tells the agent to:

1. **Collect the session's work in this repo.**
   - The commits made this session: `git log --name-status`, back to the
     session's first commit.
   - The uncommitted work: `git status --porcelain --untracked-files=all` and
     `git diff HEAD`.
   - The decisions made in the conversation.
2. **Find the owning docs.**
   - Call `search_sefer` on each changed file's path and each topic, and
     `describe_sefer` for status.
   - Extend the doc that owns a topic. Create a new doc only when nothing owns
     it.
3. **Check for other sessions' edits.** For each target doc in
   `freshness.uncommitted`, read `git -C <sefer> diff -- <doc>`, or the whole
   file if it is untracked. Continue only if every hunk is one this session
   wrote. Otherwise stop and say so.
4. **Read each section, then edit it.**
   - Mark finished todo items done, with the date.
   - Add entries to `known-issues.md` or `yada/bugs.md`.
   - Apply corrections to the doc they correct, not only where they were
     noticed.
   - Update the status line, keeping its stated reason.
5. **Verify.** Re-query to confirm the edits are found, then run `sefer-lint`
   on the touched files.
6. **Hand back.** Leave everything uncommitted and list the files touched.
   Draft a commit message in the house style: imperative, saying what changed
   and why.

The body also states three limits:

- Never copy text from the research library or from `sefer/research/` into
  tracked docs.
- Never write secrets, keys, tokens, `.env` values or personal data into
  sefer.
- Never commit.

### 5.3 No hooks, MCP prompts or resources in v1

- **Hooks.** SessionEnd cannot block. Its hooks share a 1.5-second budget,
  which a longer per-hook `timeout` raises up to 60 seconds, so by default only
  a reminder fits. A Stop hook that injects "record pending" is a later item,
  triggered if lost session knowledge is actually observed (§9).
- **MCP prompts.** They appear only as explicit slash commands. A skill also
  loads on description match, which is what a wrap-up needs.
- **Resources.** Agents read the files directly.

---

## 6. Configuration and distribution

### 6.1 The plugin

`sefer/.claude-plugin/marketplace.json`:

```json
{
  "name": "gly-fish",
  "owner": { "name": "glyfish" },
  "plugins": [{ "name": "sefer", "source": "./tools/brain" }]
}
```

`sefer/tools/brain/.claude-plugin/plugin.json`:

```json
{
  "name": "sefer",
  "version": "0.1.0",
  "description": "The brain: map and search sefer and the gly.fish commit history from any repo"
}
```

`sefer/tools/brain/.mcp.json`:

```json
{ "mcpServers": { "brain": { "command": "${CLAUDE_PLUGIN_ROOT}/bin/brain-mcp" } } }
```

`sefer/tools/brain/bin/brain-mcp`. `sefer-lint` is the same, ending in
`-m sefer_brain lint "$@"`:

```bash
#!/bin/sh
PY="${SEFER_BRAIN_PYTHON:-$HOME/.pyenv/versions/sefer-3.14.7/bin/python}"
if [ ! -x "$PY" ]; then
  echo "brain: no interpreter at $PY; create the sefer-3.14.7 env (sefer/brain/mcp-design.md §6.1)" >&2
  exit 1
fi
exec "$PY" -P -m sefer_brain serve
```

`-P` keeps the client-chosen working directory off `sys.path`, so an `mcp/` or
`sefer_brain/` there cannot shadow the installed code.

Install once per machine:

```bash
pyenv virtualenv 3.14.7 sefer-3.14.7
~/.pyenv/versions/sefer-3.14.7/bin/pip install -e "$HOME/Develop/gly.fish/sefer/tools/brain[dev]"
claude plugin validate ~/Develop/gly.fish/sefer
claude plugin marketplace add ~/Develop/gly.fish/sefer
claude plugin install sefer@gly-fish
```

From the Claude Code docs:

- **In-place loading.** A plugin listed by relative path, in a marketplace
  added from a local path, loads in place. `${CLAUDE_PLUGIN_ROOT}` is the
  source directory.
- **Updates.** Plugin edits take effect in the next session or after
  `/reload-plugins`.
  - `/reload-plugins` keeps an unchanged plugin server's live connection.
  - So after a server code change, restart the server from `/mcp`.
  - `freshness.server` shows which build answered.
- **Scope.** `claude plugin install` defaults to user scope, so the brain is in
  every session in every directory.
  - Outside gly.fish, a session pays only for the tool names and the
    instructions, because tool search defers the schemas.
  - Limiting the brain to the gly.fish repos is an open decision (§11).
- **Names.** Tools are `mcp__plugin_<plugin>_<server>__<tool>`, so here
  `mcp__plugin_sefer_brain__search_sefer` and so on. The skill is
  `/sefer:record`.
- **PATH.** `bin/` is on the Bash tool's PATH while the plugin is enabled.
  That is what makes `sefer-lint` work everywhere. It also exposes
  `brain-mcp`, which waits on stdin if run by hand.

### 6.2 Permissions, which are the user's to set

A session outside sefer prompts in four places. None of them stops the brain
working:

1. calling the brain's tools;
2. reading the sefer files a hit points to;
3. `record`'s edits to sefer files;
4. the `sefer-lint` run.

Claude Code reads without asking only inside the working directory and any
additional directories.

- **Reads and edits.** Adding the absolute sefer path to
  `permissions.additionalDirectories` in `~/.claude/settings.json` (or
  `--add-dir` per session) removes the read prompts. In acceptEdits mode it
  removes the edit prompts too.
- **Tools and lint.** An allow rule `mcp__plugin_sefer_brain__*` covers the
  tools. A Bash allow rule covers `sefer-lint`.

All of these are entries in the user's own settings. Whether to make them is
the user's call.

### 6.3 Without the plugin

```bash
claude mcp add --transport stdio --scope user brain -- ~/Develop/gly.fish/sefer/tools/brain/bin/brain-mcp
```

To finish the setup:

- Symlink `~/.claude/skills/record` to `sefer/tools/brain/skills/record`.
  Claude Code follows symlinked skill folders.
- Call lint by its absolute path,
  `~/Develop/gly.fish/sefer/tools/brain/bin/sefer-lint`.

Tool names are then `mcp__brain__…`, and the skill is `/record`.

### 6.4 Codex (untested)

- **The server.** Add a `[mcp_servers.brain]` table to `~/.codex/config.toml`,
  with:
  - `command` set to the launcher's absolute path;
  - `enabled_tools` set to the three tool names.

  Codex's default timeouts (10 s at startup, 60 s per tool) are ample.
- **The skill.** Codex reads `SKILL.md` skills from `~/.agents/skills` and
  follows symlinked skill folders. So a symlink from
  `~/.agents/skills/record` to `sefer/tools/brain/skills/record` carries
  `record` too.
- **Unconfirmed:** whether Codex reads `structured_content` (the JSON text
  block covers it either way), and whether its sandbox can read `../sefer`.

### 6.5 yada and meida

These are separate registrations, made only where a task needs them, and never
routed through the brain:

- yada's dev instance over stdio, from yada sessions;
- meida (SSE today), from meida and yada sessions.

Each lives in its own repo's config, not here.

Each yada document search makes an OpenAI embedding call and, when anything is
retrieved, an LLM ranking call. So a coding agent looping on it spends against
the app's keys. That is one more reason the brain does not route sefer
questions there.

---

## 7. Operations end to end

**Query.** For example, "Why FTS and not pgvector for FRED?" asked in a yada
session:

1. `search_sefer` returns §7 of yada-fred-etf-postgres-design.md, with its
   file, line range and status.
2. The agent reads that range.
3. It answers with `path:line`, the status and `freshness.sefer`.
4. It greps the code before claiming anything about it.

Two other shapes:

- "What is in progress?" is `describe_sefer(status="in-progress")`.
- "When did X change?" is `search_commits`.

**Resume.** For example, "concept registry":

1. `describe_sefer` gives the row: `status_raw` ("deferred, by decision
   2026-11-27"), `resume_at`, and the last-commit date D.
2. Read the `resume_at` ranges in `freshness.root` joined with `path`.
3. Call `search_commits` for the topic with `since=D`, and with `touching=`
   for each path the doc cites.
4. Summarise, then check the summary against the code.

There is no skill for this until the eval shows agents skipping `resume_at`
(§9).

**Record.** `/sefer:record` at the end of a session in any repo (§5.2).

**Ingest.** For a new vendor or data source:

1. `describe_sefer(area="meida")` to pick a `meida/api/` sibling as the model.
2. `search_sefer` to find its backlog entry.
3. Write the doc and link it.
4. Run `sefer-lint`, and check that the new doc's `inbound_links` is at
   least 1.

An `ingest` skill comes with the next real evaluation (§9).

**Lint.** Run `sefer-lint`, then fix with the agent's edit tools.

---

## 8. Testing and evaluation

**Tests** use pytest, as in meida:

- **Direct calls.** Tool functions are called directly against a fixture
  corpus under `tools/brain/tests/`, which the index never reads.
- **Pins** on how today's 17 status lines, the six Spans markers and the `§`
  numbering parse. A parser change that misreads them fails.
- **Schema.** The tools are registered on a throwaway
  `MCPServer("test", version="0")`, and the test asserts the exact tool names,
  that each `output_schema` is an object, and that each description is over
  100 characters. This is yada's pattern
  (`yada/tests/unit/test_tool_output_schemas.py`).
- **Freshness.** A scratch git repo checks that an edit, a new file in a new
  directory, `git add`, a commit, an amend and a branch switch are each seen
  on the next call.
- **Wire.** One stdio round trip: launch, `initialize`, `tools/list` and one
  call. The house tests stop at in-process calls, and "in process is not on
  the wire".
- **Size.** Every result on the real corpus stays under 30,000 characters, and
  the measured `tools/list` size is recorded in this doc.

**Eval.** `eval/questions.toml` holds 25 questions, each with the doc and
section that answers it. They are seeded from the use cases in
[vault-design.md](vault-design.md) §5 and from real past questions.

1. **Retrieval.**
   - Recall@5 for `search_sefer` and `search_commits`, against `git grep -i`
     and `git log --grep` baselines.
   - The `git grep` baseline ORs the question's non-stopword terms and ranks
     files by match count.
   - Recall is scored at file level for both, and at section level for
     `search_sefer` alone.
   - `brain/` is left out of the index and the baseline for this check,
     because these docs quote the questions.
2. **Agent.** 10 questions answered in Claude Code sessions with and without
   the plugin, counting tool calls and tokens from the transcripts.

**Removal rule.**

- A tool that does not beat its baseline is removed.
- If the agent check shows no gain, the plugin is uninstalled and the brain
  stays a lint command.

Results are written as dated TOML to `tools/brain/eval/results/`.

---

## 9. Later, and what triggers each

| Addition | Trigger |
| --- | --- |
| Dense vectors: fastembed `bge-small-en-v1.5` (384 dimensions, 67 MB) and numpy, fused into the RRF | 3 or more of the 25 eval misses share no stemmed term with their question |
| Reranking: a fastembed cross-encoder over the top 30 | For 3 or more questions, the expected hit is in the top 30 but not the top 5 |
| On-disk index in `~/.cache/sefer-brain/` (WAL, `BEGIN IMMEDIATE`, schema version in the file name) | The first-call build takes over 1 s |
| `read_sefer_section(path, section)`, addressed by slug, `§` number or line | The agent check shows 2 or more extra calls per lookup on 3 or more questions, or Codex cannot read sefer files |
| `find_sefer_references(repo, paths)`: docs citing changed files | `record` misses a doc that cites a changed file, twice |
| A `lint_sefer` tool | Bash prompts block lint during `record` |
| `resume` skill | Agents skip `resume_at` in 2 of 5 trials |
| `ingest` skill | The next vendor evaluation |
| `lint-deep` skill for contradictions | A contradiction class beyond the "29 versus 32 tools" kind appears |
| Frontmatter, status filters on it, a generated `index.md` for people | The parsed status is wrong where it matters, or Obsidian Bases views are wanted |
| `research/` opt-in, with hits flagged `private` | A development question needs it, and sefer's visibility is settled |
| Pre-commit `sefer-lint --strict` | Lint is clean apart from the allowlist |
| A "record pending" Stop hook | Lost session knowledge is observed |
| alef history | A question about alef misses |
| HTTP on loopback with auth | A client that cannot spawn processes needs the brain |

**Never:** yada's stores in the brain, or sefer search in yada.

---

## 10. Risks

1. **A stale server process serves old code.** `freshness.server` carries the
   sha of the server code, and the launcher fails loudly when the env is
   missing.
2. **Status or Spans are misparsed.**
   - The raw text is always returned.
   - Tests pin today's lines.
   - Lint flags anything that parses to `other`.
3. **Output spills to a file, or stdout gets corrupted.**
   - Results carry snippets and ranges, with a size test.
   - Logging goes to stderr only, and navi is not imported.
   - `-P` stops the working directory from shadowing imports.
   - The stdio round-trip test catches stray output.
4. **The docs are wrong about the code.** 14 cited paths are in no repo's
   working tree, and five lines say "29 tools" against 32 registered. Hits
   carry status, state and last commit, and the instructions say to grep
   before claiming.
5. **Tool search hides the brain.** Only names and instructions load upfront.
   The instructions lead with when to use the brain, and the agent check in §8
   measures whether agents reach for it.
6. **Privacy.**
   - `research/` is excluded.
   - `record` refuses to write secrets or private text.
   - Whether `glyfish/sefer` is public is unconfirmed. If it is, everything
     `record` writes is published on push.
7. **Two sessions' edits mix.**
   - `record` stops when a target doc has uncommitted hunks this session did
     not write. That reduces mixing.
   - Committing one session's sefer changes before the next session records
     prevents it ([vault-design.md](vault-design.md) §7.3).
8. **Thread races.** One lock covers refresh and query, and the brain takes no
   git index lock.
9. **Scope creep in both directions.** Developer conveniences stay out of
   yada's public API, and app features stay out of the brain.

---

## 11. Open decisions

1. **Layout.** Code at `sefer/tools/brain/`, package `sefer_brain`, env
   `sefer-3.14.7`?
2. **Distribution.** The plugin from a local marketplace in sefer, or the
   user-scope `claude mcp add` plus a skill symlink (§6.3)?
3. **Reach.** Enabled in every session (user scope), or only in the gly.fish
   repos?
4. **Settings.** Add sefer to `permissions.additionalDirectories` and allow the
   brain's tools and `sefer-lint` (§6.2)? Or keep the prompts?
5. **Visibility.** Is `glyfish/sefer` public? That decides what `record` may
   write, and whether `research/` can ever be opted in.
6. **Transcript retention.** Raise `cleanupPeriodDays` above its default of
   30?
7. **Codex.** Configure it now?

---

## 12. Check on first install

**Confirmed from the Claude Code docs, 2026-12-05:**

- In-place loading, and what `${CLAUDE_PLUGIN_ROOT}` points to.
- `/reload-plugins` behaviour.
- The `claude plugin marketplace add` and `install` syntax, and its default
  user scope.
- The tool-name form and the allow-rule glob.
- The read-permission rule and the `permissions.additionalDirectories` key.
- The output limits.

**Still to check in practice:**

1. A meida session prompts on reading a sefer file, and adding sefer to
   `permissions.additionalDirectories` stops it.
2. The instructions survive tool search intact.
3. The sizes of the unfiltered `describe_sefer` result and of `tools/list`.
4. `bin/brain-mcp` and `bin/sefer-lint` keep their executable bit, and
   `sefer-lint` is on the Bash PATH in a meida session.
5. `pip install -e` succeeds with the packaging in §3.2.
6. Codex: `structured_content`, sandbox reads of `../sefer`, and loading
   `record` from `~/.agents/skills`.
