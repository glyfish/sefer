# meida — todo

Items found while planning the yada MCP migration. Verified against the installed SDKs and the
repos on the date given.

---

## 1. Align the whole project on one `mcp` version — DONE

**Done 2026-10-11, reconfirmed 2026-11-29.** Carried out from [mcp2-upgrade.md](mcp2-upgrade.md),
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
[concept-registry-over-data-sources.md](concept-registry-over-data-sources.md) for the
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
