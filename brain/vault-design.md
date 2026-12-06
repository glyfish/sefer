# sefer as a second-brain vault

A design for running `sefer` as an AI-maintained knowledge base, a "second
brain". It covers:

- what to adopt from the usual Obsidian + LLM tool chain, and what to skip;
- what that tool chain leaves out for a corpus like this one;
- how the pieces work together.

The mechanism, an MCP server for coding agents, is specified in
[mcp-design.md](mcp-design.md).

**Spans:** sefer (the vault itself, plus the brain under `tools/brain/`),
meida, yada, alef and navi, whose coding-agent sessions query the brain and run
`record`.

yada's MCP stays the public application API and is not part of this design.

**Status: proposed, 2026-12-05; revised the same day.**

- Search and tooling now live in the brain, a separate MCP server in sefer for
  coding agents. An earlier draft put sefer search into yada's MCP. §6 says why
  that changed.
- Frontmatter and a generated `index.md` are deferred behind triggers.
- The corpus figures in §1 were measured on 2026-12-05.
- The tool figures in the appendix come from each project's repo or plugin
  listing on the same date. Star and download counts are snapshots.

| Phase | Owner | Work |
| --- | --- | --- |
| 0 | sefer | Optional: an Obsidian vault on `sefer/` and its `.gitignore` entries (§2.3) |
| 1 | sefer | The brain, v1: index, three tools, lint CLI, `record` skill, plugin, golden-question eval ([mcp-design.md](mcp-design.md)) |
| 2 | sefer | Fix today's findings (§1) with lint and `record`; a small `sefer/CLAUDE.md`; one line in `overview.md` |
| 3 | sefer | Triggered additions only ([mcp-design.md](mcp-design.md) §9): frontmatter, a human `index.md`, more skills, vectors |

---

## 1. The finding that reframes the tool chain

The conversation this responds to assumes a pile of raw documents that needs
RAG on top of it. sefer is not that. It is already the **wiki layer** of
[Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f):

- It is compiled and interlinked rather than raw.
- An agent writes it and a human reviews the diff.
- Every repo's `CLAUDE.md` imports the overview and conventions.
- Claude Desktop reads it through the Filesystem connector.
- Commit messages already read as a decision log ("Defer the concept registry,
  because the node list already exists").

| Measure (2026-12-05) | Value |
| --- | --- |
| Tracked Markdown docs | 43, plus one gitignored research note |
| Size | ~159k words, ~264k tokens |
| Sections at `##`/`###` | 707; the largest is about 3k tokens |
| Commits | 123 in sefer (2026-08 to 2026-12); 84% have a body |
| ISO dates written into the text (outside code blocks) | 308 |
| "Check this first" or "Open…" sections | 14, in 11 docs |
| Claims marked *unverified* or *(carried, unverified)* | 9, in 3 docs, plus 10 `[recalled]` claims in `research/` |

At this size, retrieval is not what is missing. Claude Code already greps and
reads 43 files well. Three things are missing:

1. **A map.** Nothing lists the 43 docs with what each is for and where it
   stands. [README.md](../README.md) names 3 of the 16 planning docs.
2. **Machine-readable state.** Status lives in 17 bold lines across 11 of the
   43 docs. It comes in two markups: `**Status:** …` or `**Status: …**` lines,
   and `> **Status: …**` blockquotes. Nine of the 17 sit under a heading and
   give that section's or entry's status. The wording is free ("deferred, by
   decision 2026-11-22", "COMPLETE — reconfirmed", "open — confirmed by
   measurement"). No tool can ask "what is in progress?"
3. **Maintenance.** Corrections get recorded in one doc and never applied to
   the doc they correct. Measured today:
   - **navi's clients.** [yada/architecture.md](../yada/architecture.md) line
     35 says navi provides "data-source API clients (FRED, Tiingo, BLS)".
     [conventions.md](../conventions.md) says those clients moved to meida.
   - **The tool count.** Five lines say meida has 29 tools: four in
     [meida/architecture.md](../meida/architecture.md) (lines 11, 32, 110 and
     381) and one in [yada/architecture.md](../yada/architecture.md) (line 36).
     meida registers 32.
     [meida-todo.md](../planning/meida-todo.md) §3 and
     [yada-mcp-migration-plan.md](../planning/yada-mcp-migration-plan.md) §4
     both record the error, and neither fix has been applied.
   - **The ETF store.** [yada/data-store-etf.md](../yada/data-store-etf.md)
     still describes the Chroma store and was last touched 2026-08-01.
     [yada-etf-catalogue-migration.md](../planning/yada-etf-catalogue-migration.md)
     §4.8 lists the rewrite it needs. That rewrite is scheduled but not yet
     applied.
   - **Unlinked docs.** Nine tracked docs have no inbound Markdown link.
     - Four are mentioned only as backticked filenames, so neither a link
       checker nor Obsidian's graph sees the reference:
       `document-search-tasks.md`, `mcp-integration.md`,
       `yada-document-mcp-design.md` and `yada-mcp-migration-plan.md`.
     - Five are never named by filename: `alef/architecture.md`,
       `meida/api/etf.md`, `meida/api/fred.md`, `yada/data-store-github.md`
       and `yada/data-store-research-library.md`.
   - **Missing code paths.** The docs cite 272 distinct code paths, and 14 of
     them are in no repo's working tree. Some are proposed files
     (`clients/kalshi.py`). Others are old names, such as `clients/tiingo.py`
     from before the ETF de-vendoring, or `lib/db/backtest_db.py` from before
     backtrader was removed.

So every tool below is judged by one test: does it help with the map, the
state, or the maintenance, or does it only add another chat window?

---

## 2. Tool-chain review

### 2.1 Verdicts

| Component (from the conversation) | Verdict | Why |
| --- | --- | --- |
| **Obsidian** (the app) | **Keep, as a lens** | Good for reading, backlinks and the graph. Open `sefer/` as the vault, not `gly.fish/`, and configure it to write Markdown links (§2.3). Optional: nothing in the design depends on it. |
| **Karpathy LLM Wiki** (raw, wiki, schema; ingest, query, lint) | **Adopt** | It describes what sefer already is. The brain supplies the missing parts: the map (`describe_sefer`), search, and lint. Git log serves as `log.md`. |
| **Claude Code + `CLAUDE.md`** | **Keep, as the only writer** | It is already the authoring tool. Every operation in §4 runs through it, using the brain's tools and the `record` skill. |
| **MCP exposure of the vault** | **Build the brain** | A stdio MCP server in sefer, for coding agents in every repo ([mcp-design.md](mcp-design.md)). Claude Desktop keeps its Filesystem connector. yada's MCP is not involved (§6). |
| **Copilot** plugin (4.2M downloads; runs Claude Code, Codex and OpenCode as agents) | **Skip** | It is real and accurately described, but it duplicates Claude Code in VS Code with a second set of settings, keys and permissions. |
| **Claudian** / **Agent Client** (missed by the conversation) | **Optional** | They run the *same* Claude Code inside Obsidian, so the brain plugin and its skill still apply. Use one only if you end up working in Obsidian. |
| **Smart Connections** | **Optional, low value now** | Local embeddings and a related-notes pane. Chat has moved to a separate "Smart Chat" plugin, and cloud models are paid. It writes `.smart-env/` into the vault, which needs gitignoring. At 43 docs, the brain's search plus links does the same job. |
| **Smart Second Brain**, **Vault Brain**, **AI-Vault**, **Vault Retrieval**, **OmniChat** | **Skip** | Each is another RAG chat with its own embedding store over a corpus the agent can read directly. Several have 0–9 stars. AI-Vault and OmniChat are not MCP plugins, despite the conversation's framing. |
| **Obvec**, **Agentage Sync** | **Reject** | Both are hosted services that copy the vault to a third party (rag.10xboost.org, memory.agentage.io). That would include the deliberately gitignored `research/`. |
| **obsidian-second-brain** skill | **Borrow ideas, do not install** | It is real and active (v0.21). It assumes its own folder layout and a personal-life vault (people, tasks). Its 10 PM consolidation job edits unattended, which breaks the review-the-diff workflow. Its `/obsidian-save` shape is what `record` copies (§4.2). |
| **Embedding RAG over sefer** | **Not now** | Embedding ~264k tokens with `text-embedding-3-small` would cost under a cent, so cost is not the reason. The reasons: it is another index to keep in sync, and another place answers come from without citations. The brain starts lexical, following [yada-fred-etf-postgres-design.md](../planning/yada-fred-etf-postgres-design.md) §7: "FTS now, pgvector only if measured". Vectors have a measured trigger ([mcp-design.md](mcp-design.md) §9). |
| **qmd** (missed) | **Not for v1** | [tobi/qmd](https://github.com/tobi/qmd): local BM25 + vector + LLM rerank over Markdown, with an MCP server; MIT, ~32k stars; the search tool Karpathy's gist names. Against it here: it needs Node ≥ 22, Homebrew SQLite and ~2 GB of models; it re-indexes only on an explicit `qmd update` / `qmd embed`, not per call; and its lexical index is whole-document, not per section. |
| **Obsidian official CLI + obsidian-skills** (missed) | **Skip for now** | Shipped in 1.12.4 (2026-02). Useful for Bases and Canvas, but Obsidian must be running. Obsidian offers no official MCP server; the conversation's "official connectors" overstates what exists. |
| **Capture automation** (voice, Slack, Telegram) | **Replace** | The inputs here are coding sessions, commits and notebooks, not voice memos. Use `record` instead (§4.2). |
| **Notion AI, Mem, Reflect** | **Reject** | They conflict with "docs live in sefer", with git review, and with the `CLAUDE.md` imports. |

### 2.2 What the tool chain lacks for this corpus

None of the following appear in the conversation. The brain supplies most of
them:

1. **A map and machine-readable state.** `describe_sefer` parses the existing
   status lines, Spans markers and resume sections, so no doc needs editing
   first. Frontmatter waits for evidence that the parse is not enough.
2. **Search that sees uncommitted edits.** `search_sefer` and `search_commits`
   are refreshed from the working tree on every call.
3. **A deterministic lint.** `sefer-lint` uses the same parser as the index.
   The plugin puts it on the Bash PATH in every repo.
4. **A session `record` step.**
   - Claude Code deletes local transcripts after `cleanupPeriodDays`, which
     defaults to 30. Only 5 transcripts survive today across the gly.fish
     projects.
   - If a session's knowledge is not recorded before it ends, it is gone.
   - `record` ships as a skill in the brain's plugin.
5. **A golden-question eval**, to measure whether any of this helps. Tools that
   do not beat `git grep` are removed ([mcp-design.md](mcp-design.md) §8).
6. **A small schema file for sefer itself** (§3.2). sefer has no `CLAUDE.md`,
   and [conventions.md](../conventions.md) governs all four repos rather than
   how the vault is maintained.

### 2.3 Obsidian settings that keep it compatible

[conventions.md](../conventions.md) requires Markdown links, and the docs must
keep rendering on GitHub and passing markdownlint. So:

- **Files & links:** turn `Use [[Wikilinks]]` off. Set *New link format* to
  *Relative path to file*. Turn *Automatically update internal links* on, so
  renames inside Obsidian fix links.
- **Attachments:** *Same folder as current file*. This matches
  `research/coverage.png` sitting next to its note.
- **Excluded files:** `tools/`, so the brain's code stays out of search and the
  graph.
- **`.gitignore`:** add `.obsidian/workspace*.json`, `.obsidian/cache` and
  `.smart-env/`. Commit nothing else under `.obsidian/` unless the config turns
  out to be worth sharing across machines.
- Do **not** open `gly.fish/` as the vault. It would pull in the four code
  repos and the old `website/` repo: about 90 more Markdown files and 117
  notebooks. Obsidian skips dot-folders, so `.git` and yada's `.repos/` stay
  out either way.

---

## 3. Architecture

### 3.1 Layers

```mermaid
flowchart LR
    subgraph RAW["Raw sources: read, never edited by vault operations"]
        CODE["meida · yada · alef · navi<br/>code + 117 notebooks"]
        GITLOG["git history<br/>(serves as log.md)"]
        EXT["vendor API docs, papers"]
        SESS["Claude Code sessions"]
    end
    subgraph VAULT["sefer: the vault"]
        DOCS["authored docs<br/>planning/ · meida/ · yada/ · alef/ · brain/"]
        PRIV["research/<br/>gitignored, not indexed"]
        BRAIN["brain MCP (tools/brain/)<br/>stdio · read-only · FTS5"]
    end
    subgraph SURF["Surfaces"]
        CC["coding agents<br/>Claude Code, Codex: read + write"]
        CD["Claude Desktop<br/>Filesystem connector"]
        OBS["Obsidian<br/>browse, graph"]
    end
    subgraph APP["Not the vault: public app API"]
        YADA["yada MCP<br/>Goose · library · code store · catalogues"]
    end
    BRAIN --> DOCS
    BRAIN --> GITLOG
    CC -->|"describe · search"| BRAIN
    CC -->|"edit, then record"| DOCS
    SESS --> CC
    CODE --> CC
    EXT --> CC
    CD --> DOCS
    OBS --> DOCS
```

**Raw sources stay where they are.** Karpathy's pattern copies sources into
`raw/`. Here the sources are code repos, databases and git history that
already have homes. So the docs cite them instead:

- by path (`apps/agentic/...`);
- by table (`series_catalog`);
- by commit (`a1aa12d`).

External material (vendor docs, papers) is cited by link and access date. A
`raw/` snapshot folder is not worth having until a source changes under a doc
and the difference matters.

**Only coding agents write, and a human commits.** The brain and every other
surface only read. No scheduled job edits the vault.

**yada is outside the vault.**

- A coding agent that needs the research library or the code store registers
  yada's dev instance as its own MCP server.
- The brain neither indexes those corpora nor proxies yada
  ([mcp-design.md](mcp-design.md) §2).

**PARA without moving files.** The PARA buckets already exist as directories
and statuses:

- **Projects:** `planning/` docs that are in progress.
- **Areas:** `meida/`, `yada/`, `alef/` and `brain/`.
- **Resources:** `meida/api/`.
- **Archive:** docs whose status line says complete.

Moving archived docs into an `archive/` folder would break relative links for
no gain.

### 3.2 `sefer/CLAUDE.md`, a small schema

This file is loaded only when a session runs *in* sefer. Sessions in the other
repos get the vault rules from the `record` skill, which travels with the
plugin.

**What it holds**, kept short:

- which doc owns which topic, and when to create a doc rather than extend one
  (default: extend);
- the status-line shapes the brain parses: `**Status:** …`, `**Status: …**`
  or `> **Status: …**`. Before the first `##` such a line is the doc's status;
  under a heading it is that section's status;
- that `research/` content never goes into tracked docs;
- that lint runs before a doc change is offered for commit.

**overview.md** gains **one line** saying the brain exists and what it answers.
It is imported into every session in every repo, so it stays small: the two
imported files cost about 2k tokens today.

### 3.3 Frontmatter: deferred

The earlier draft proposed YAML frontmatter (`kind`, `status`, `spans`,
`summary`, `verified`) on every doc, migrated in one agent pass. The brain makes
that unnecessary for now, for two reasons:

- It parses the status lines (11 docs) and Spans markers (6 docs) the docs
  already carry. Together they cover 13 docs today, with the raw text kept
  beside each parsed value.
- No doc has frontmatter, and the existing lines carry their reasons
  ("deferred, by decision 2026-11-27. The same sequencing that defers…"). A
  migration would add a second copy of the status for lint to keep in
  agreement.

**Trigger:** the parsed status turns out wrong where it matters, or Obsidian
Bases views are wanted. If that happens:

- markdownlint skips frontmatter by default, so MD041 still sees the H1;
- Obsidian shows the fields as Properties.

### 3.4 The map: `describe_sefer`, not `index.md`

For agents, the map is a tool call that is current on every call:

- one row per doc, with status, Spans, uncommitted state, last commit, size and
  inbound references;
- the line ranges of the doc's resume sections.

A generated `index.md` for people (Obsidian, GitHub) waits for its trigger. If
it arrives, the brain's package writes it, and it is never hand-edited.

There is no `log.md`: the commit history is already a better log, and
`search_commits` searches it across sefer, meida, yada and navi.

---

## 4. How it works: the operations

Each operation runs in a coding-agent session in any repo, using the brain's
three tools and the agent's own file tools. [mcp-design.md](mcp-design.md) §7
has the end-to-end steps.

### 4.1 Query

1. `search_sefer` for a question, or `describe_sefer` for "what is in progress"
   or "what exists".
2. Read the line ranges the hits give.
3. Answer with `path:line` citations, stating each doc's status and whether it
   has uncommitted edits.
4. Grep the code before claiming what it does, because sefer can lag the code.

### 4.2 `record`, the session wrap-up

`/sefer:record` runs at the end of a working session in any repo. It:

1. **Reads the session's work:** this session's commits, `git status` and
   `git diff HEAD`, plus the conversation.
2. **Finds the docs that own each topic,** using `search_sefer` and
   `describe_sefer`. It extends those docs, and creates a new one only when
   nothing owns the topic.
3. **Stops** if a target doc has uncommitted hunks this session did not write.
4. **Edits:**
   - todo items marked done, with the date;
   - new entries in `known-issues.md` or `yada/bugs.md`;
   - corrections applied to the doc they correct;
   - status lines updated, with their reasons.
5. **Runs `sefer-lint`** on the touched files.
6. **Leaves the sefer diff uncommitted,** lists the files it touched, and drafts
   a commit message in the house style: imperative, saying what and why.

This is the step that would have applied the yada-mcp-migration-plan §4
corrections to the architecture doc when they were written.

### 4.3 `ingest`, a new external source

For a vendor API, dataset or paper being evaluated:

1. Pick a `meida/api/` sibling as the template. Use `describe_sefer` with
   `area="meida"`. The existing references share a shape: what is there,
   access, endpoints, traps, what the tools publish, catalog, known gaps.
2. Write the reference doc, and update its entry in
   [data-sources-backlog.md](../planning/data-sources-backlog.md).
3. Link it from the docs it relates to.
4. Run `sefer-lint`, and confirm the new doc has an inbound reference.

The source is cited, not copied. A dedicated `ingest` skill waits for the next
real evaluation.

### 4.4 Lint, in two halves

This copies the split in
[yada-fred-subcategory-procedure.md](../planning/yada-fred-subcategory-procedure.md)
§4: a cheap half that is safe to run any time, and an expensive half that is
opt-in.

**Cheap: `sefer-lint`.** No model calls. It checks:

- links and anchors resolve;
- wikilinks (one real one today);
- backticked names of sefer docs that could be links (40);
- orphans (5 never referenced at all);
- status lines that do not parse;
- cited code paths in no repo's working tree (14, before allowlisting proposed
  files and placeholders).

It becomes a pre-commit hook once the tree is clean.

**Expensive: a `lint-deep` skill, later.** It reports and never edits. It looks
for:

- contradictions across docs: counts, ownership claims, class names (the
  "29 tools" and navi-clients cases in §1);
- corrections recorded in one doc and not applied to their target;
- "Check this first" items whose answer now exists.

### 4.5 `resume`, picking a topic back up

1. `describe_sefer` gives the owning doc's status, its reason, and `resume_at`
   (the line ranges of its "Check this first" and open-question sections).
2. `search_commits`, with `since` set to the doc's last commit, shows what has
   landed since.
3. The agent reads both, then checks the code.

A `resume` skill waits until the eval shows agents skipping these steps.

---

## 5. Use cases

Each case gives the question, what runs, and what comes back.

1. **"Where does moving FRED search off Chroma stand?"** `search_sefer` finds:
   - [yada-fred-etf-postgres-design.md](../planning/yada-fred-etf-postgres-design.md);
   - Part 2 of [yada/data-store-fred.md](../yada/data-store-fred.md) ("still
     serving");
   - the 19,810-duplicate entry in [yada/bugs.md](../yada/bugs.md);
   - [yada-todo.md](../planning/yada-todo.md) §5.

   The answer gives the state, what blocks the cutover (consumers that still
   read Chroma), and dates, with a citation for each line.
2. **"Why full-text search and not pgvector for FRED?"** This is decision
   retrieval. `search_sefer` ranks
   [yada-fred-etf-postgres-design.md](../planning/yada-fred-etf-postgres-design.md)
   §7 first, and the answer gives the measured reasons, not a paraphrase of the
   conclusion.
3. **Coming back to the concept registry after a month.** `describe_sefer` and
   `search_commits` give:
   - status: deferred 2026-11-27;
   - the sequence it waits on: document search, then FRED over MCP, then the
     other stores;
   - the §8 check-first list;
   - what has landed since, from commits in meida and yada.
4. **Ending a yada session that retired the Chroma ETF store.** `record`:
   - marks
     [yada-etf-catalogue-migration.md](../planning/yada-etf-catalogue-migration.md)
     §4.7 done, with the date;
   - drafts the [yada/data-store-etf.md](../yada/data-store-etf.md) rewrite
     that §4.8 specifies;
   - updates the status line.

   You review one diff and commit it.
5. **Hygiene.** `sefer-lint` flags the backtick-only references and the 14
   cited paths in no repo's working tree, sorted into proposed and renamed. A later `lint-deep`
   reports the contradictions in §1, each with the doc that already knows the
   right answer.
6. **Evaluating Kalshi.** `clients/kalshi.py` is already cited as proposed.
   `ingest` writes `meida/api/kalshi.md` from a sibling, adds its tier to the
   backlog, and links it to
   [polymarket-event-probabilities.md](../planning/polymarket-event-probabilities.md).
   `clients/kalshi.py` leaves the lint allowlist once the file exists.
7. **Writing up the enforcement cycle.** "List every `[recalled]` claim and the
   meida series that could check it." The brain does not index `research/`, so
   the agent reads the note directly, alongside `search_sefer` over
   `meida/api/`. Nothing from `research/` goes into a tracked file unless you
   say so.
8. **Cross-corpus questions.** "What does the Jaynes shelf say about
   maximum-entropy priors, and does anything in navi use them?"
   - The research library is yada's corpus, so the agent asks yada's dev MCP,
     registered separately in that session.
   - It greps navi for the code.
   - It uses `search_sefer` for any design notes.

   Three sources, each with one owner; the brain proxies none of them.

---

## 6. Search: the brain, not yada

The earlier draft recommended adding sefer as a third store in yada's document
MCP. That is withdrawn. yada's MCP is the **public application API**: Goose is
its only client, because Goose renders MCP UI. The brain is an **internal
development tool** for coding agents. Putting one inside the other would:

- **put a developer convenience on a public surface,** and tie it to that
  surface's auth, uptime and server move;
- **make sefer search depend on OpenAI,** because every yada document search
  makes an OpenAI embedding call, plus an LLM ranking call when anything is
  retrieved;
- **force private material out of the index.** Those calls rule out ever
  indexing `research/`.
- **freshen too late.** Refreshing on commit misses the edit an agent made a
  minute ago.

The brain instead:

- runs as a stdio process spawned by each coding-agent session;
- indexes the working tree lexically (SQLite FTS5, standard library),
  refreshed on every call. That costs about 0.2 ms when nothing has changed,
  and about 10 ms more on the first call after an edit;
- adds sefer's, meida's, yada's and navi's commit history as the decision log.

qmd was the other candidate. It is a strong tool, but it brings Node and ~2 GB
of models, and it does not refresh per call (§2.1). It is not part of the
eval.

Vectors, reranking and an on-disk index each wait for a measured trigger
([mcp-design.md](mcp-design.md) §9).

---

## 7. Other things to settle

1. **Vault scope.** The vault is sefer. Two other corpora are related:
   - `research/` here: private and deliberately gitignored. The brain does not
     index it in v1.
   - yada's `research_library/`: 66 docs across five shelves, 5.2 MB,
     gitignored, and already embedded in Chroma. It is closer to a classic
     second brain than sefer is. It stays yada's corpus, reached through yada's
     MCP when a coding agent needs it (use case 8).
2. **Public or private.** sefer carries an MIT licence and a GitHub remote.
   Whether `glyfish/sefer` is public could not be checked here: `gh` is not
   authenticated. If it is public, everything `record` writes is published on
   push. Decide this before relying on `record`.
3. **Concurrent writers.** Sessions in four repos all write to one sefer
   working tree. `record` stops when a target doc already has another session's
   uncommitted edits. Commit one session's sefer changes before recording the
   next.
4. **Context budget.** `overview.md` gains one line about the brain and nothing
   is imported. Tool search defers the brain's schemas, so a session pays only
   for the tool names and the server's instructions until it uses them.
5. **Lifecycle.** Status lines, not folders, mark completed work.
   `mcp2-upgrade.md` is COMPLETE but sits beside live plans, and
   `describe_sefer` tells them apart.
6. **navi has no docs directory.** [README.md](../README.md) lists `navi/` "as
   they arrive". navi's knowledge lives in its 49-line `CLAUDE.md` and in
   [alef/architecture.md](../alef/architecture.md). That is fine if intended,
   but `overview.md` should say where navi is documented.
7. **sefer now holds code.** The brain lives under `tools/brain/`. The README's
   one-line description ("Shared documentation") and its layout block each need
   a line.
8. **Unverified claims.** There are 9 marked claims in tracked docs, plus more
   that say "unverified" in plain text. `record`
   re-verifies a claim when a session touches its area, following the existing
   standing rule to re-check before relying on one.
9. **Measure it.** The golden-question eval in [mcp-design.md](mcp-design.md)
   §8 decides what stays.

---

## 8. Build order

| Step | Work | Done when |
| --- | --- | --- |
| 0.1 | Optional: Obsidian vault on `sefer/`, settings per §2.3, `.gitignore` entries | A new link written in Obsidian passes markdownlint |
| 1.1 | Golden questions, with a `git grep` / `git log --grep` baseline | 25 questions, each with expected doc and section; baseline recorded |
| 1.2 | Brain v1 ([mcp-design.md](mcp-design.md) steps 1–3): env, index, three tools, plugin | Installed; the §12 first-install checks done |
| 1.3 | `sefer-lint` and the `record` skill (mcp-design step 4) | Each used once for real; use cases 3–5 reproduce |
| 1.4 | Eval against the baseline (mcp-design step 5) | Each tool kept, changed or removed per the result |
| 2.1 | Fix today's findings (§1) with lint and `record` | Lint is clean, apart from the allowlist |
| 2.2 | Small `sefer/CLAUDE.md`; one line in `overview.md`; README layout | Reviewed |
| 3 | Triggered additions ([mcp-design.md](mcp-design.md) §9) | Each only when its trigger fires |

---

## 9. Deliberately not built

- **Wikilinks.** They break GitHub rendering and the conventions.
- **A `raw/` copy of code or data.** The repos are the raw layer.
- **Unattended nightly edits.** Reports only.
- **Hosted vault sync or memory services.**
- **A second chat UI inside Obsidian,** with its own model and embedding stack.
- **sefer search in yada's public MCP,** or yada's corpora in the brain.
- **Embeddings over sefer before the eval asks for them.**
- **`log.md`.** Git log is the log.

---

## 10. Open questions

1. **Vault scope.** sefer only, as proposed? Or should `research/` ever be
   opted in (§7.1)?
2. **Visibility.** Is `glyfish/sefer` public (§7.2)?
3. **Obsidian.** Obsidian, or stay in VS Code? Nothing in the design depends on
   it.
4. **The brain's own decisions:** layout, distribution, reach, settings and
   Codex. See [mcp-design.md](mcp-design.md) §11.

---

## Appendix: tool check, 2026-12-05

Checked against each project's repo or Obsidian plugin listing. "Unconfirmed"
means not established either way.

| Tool | Real? | Notes |
| --- | --- | --- |
| [Copilot](https://github.com/logancyang/obsidian-copilot) | Yes | v4.1.1 (2026-12-02), ~8.1k stars, 4.22M downloads. Runs Claude Code, Codex and OpenCode as agents. A "Plus" tier is unconfirmed: the repo describes paid and supporter licences. |
| [Smart Connections](https://github.com/brianpetro/obsidian-smart-connections) | Yes | ~5.6k stars, 1.29M downloads. Local embeddings by default. Chat is now a separate Smart Chat plugin, and Pro is paid. Source-available licence, not OSI. |
| [Smart Second Brain](https://github.com/s2b-dev/smart-second-brain) | Yes | v2.7.2 (2026-11-27), ~1.4k stars. Hybrid search, plus a "Smart Graph" that groups notes into topics. Which providers it supports is unconfirmed. |
| [Vault Brain](https://github.com/savicprvoslav/vault-brain) | Yes | v0.1.4, 1 star. Fully local, using Gemma and nomic-embed on Ollama. Experimental. |
| AI-Vault, OmniChat, Vault Retrieval | Yes | All are chat or RAG plugins, not MCP plugins as the conversation implied. Each has 0–9 stars. |
| [Analogy](https://github.com/liaocaoxuezhe/obsidian-extension) | Yes | Local ONNX embeddings with a built-in MCP server. 7 stars. |
| Obvec, Agentage Sync | Yes | Hosted. They send the vault to a third-party server. |
| [obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain) | Yes | v0.21.0, MIT, several thousand stars. Its `/obsidian-init`, `/obsidian-save` and `/obsidian-find` commands are real, and it runs a nightly consolidation job. |
| [Karpathy LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | Yes | Gist from 2026-04-04. Raw, wiki and schema layers; `index.md` and `log.md`; ingest, query and lint. Names qmd for search. |
| "ModelBrain" | Not found | — |
| AgentGrid | Partly | It exists, but it is hosted, not self-hosted as the conversation grouped it. |
| [second-brain-cloudflare](https://github.com/rahilp/second-brain-cloudflare) | Yes | Self-hosted on Cloudflare (Workers, D1, Vectorize), exposed over MCP. |
| Obsidian official | CLI + skills | CLI since 1.12.4 (2026-02-27); needs Obsidian running. [obsidian-skills](https://github.com/obsidianmd/obsidian-skills). No official MCP server found. |
| [qmd](https://github.com/tobi/qmd) | Yes | v2.9.0 (2026-11-18), ~32k stars, MIT. Local hybrid search with rerank and an MCP server (stdio or HTTP). Needs Node ≥ 22, Homebrew SQLite and ~2 GB of models. |
| [Claudian](https://github.com/YishenTu/claudian) | Yes | ~16k stars, 2.9M downloads. Claude Code inside Obsidian. |
| [Agent Client](https://github.com/RAIT-09/obsidian-agent-client) | Yes | ~2.5k stars. Connects agents over ACP: Claude Code, Codex, Gemini CLI. |
| [MCPVault](https://github.com/bitbonsai/mcpvault) | Yes | ~1.7k stars. Filesystem-based vault MCP; Obsidian need not be running. Not needed once the brain exists. |
