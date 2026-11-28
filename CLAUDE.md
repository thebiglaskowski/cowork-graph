# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Canonical plan

The frozen Phase 1 schema and all design decisions live in the **cowork side** of this pair:
`cowork/claude-environment/cowork-graph/plan.md`.

Before writing parser code, MCP server code, or schema migrations, load that doc. The cowork side wins all design disputes — the WSL repo is the implementation of it, not the source of truth.

## Commands

```bash
# Install (dev dependencies)
uv sync --group dev

# Install with MCP server dependencies
uv sync --group dev --group mcp

# Everything SKYNET runs (adds the Phase 8 semantic layer + PII detector)
uv sync --group dev --group mcp --group semantic --group pii

# Run CLI
uv run cowork-graph

# Run tests
uv run pytest

# Run a single test file
uv run pytest tests/path/to/test_file.py

# Lint
uv run ruff check src/ tests/

# Format
uv run ruff format src/ tests/
```

## Architecture

This is a **src-layout** Python package (`src/cowork_graph/`). The CLI entrypoint is `cowork_graph.cli:main`, registered via `pyproject.toml` `[project.scripts]`.

**Dependency groups are intentionally separated:**
- Core (`python-frontmatter`) — markdown parser, always installed
- `dev` — pytest + ruff, local dev only
- `mcp` — `fastmcp`, only needed when running the MCP server; kept optional to keep the base install lean
- `semantic` — FastEmbed, sqlite-vec, PyMuPDF, python-docx, openpyxl for the Phase 8 semantic layer. Never imported by the graph CLI; `semantic/__init__.py:available()` gates every entry point
- `pii` — transformers + torch for the LFM2.5 PII detector, ingest-time only

**Runtime artifacts (`.db`, `.db-journal`, `.db-wal`, `.db-shm`) are gitignored** — the SQLite graph is derived state, rebuilt from cowork markdown on demand. Never commit database files.

**`uv.lock` is committed** — keeps builds reproducible on any clone.

### Key modules

- `cli.py` — command routing; `_write_doc_to_db` is the shared per-doc write helper used by both full build and incremental update.
- `incremental.py` — incremental update logic: `git diff --name-status` parsing, rename rewiring, delete-before-reparse, SQL-based project→entity recompute. Called by `cowork-graph update --since <ref>`.
- `db.py` — schema bootstrap + upsert helpers + `delete_doc` / `rename_doc` for incremental mode.
- `parser.py` / `patterns.py` — markdown frontmatter and link parsing.
- `queries.py` — read-only query layer used by the MCP server tools.
- `audit.py` — ten drift-detection checks; returns structured findings dict.
- `audit_html.py` — HTML renderer for audit reports (a view over the markdown report, never a replacement).
- `suppressions.py` — `(rule, key)` allowlist for intentional findings, read from the cowork-side audits dir.
- `mcp_server.py` — FastMCP server exposing twelve tools (eight graph, four semantic) over stdio or shared HTTP.
- `semantic/` — Phase 8 semantic layer, its own `semantic.db` with its own `semantic/schema.sql` (the graph's `schema.sql` is untouched). `sync.py` (stat-scan, md5-confirm, re-embed only changes), `extract.py` / `chunking.py`, `models.py` (lazy FastEmbed), `pii.py` (ported masking rules + detector), `search.py` (hybrid retrieval joined to the graph, `read_document` sandbox), `memory.py` (memories as markdown under `memory/saved/`), `evaluate.py` (parity suite ported from cowork-rag-chat).

### CLI commands

```
cowork-graph build                   # Full corpus walk → SQLite graph
cowork-graph update --since HEAD~1   # Incremental re-parse of changed files only
cowork-graph reindex                 # Full rebuild alias (used by git hook on merge commits)
cowork-graph audit [--write]         # Ten drift checks; --write saves markdown report
cowork-graph mcp serve               # Start MCP server over stdio
cowork-graph mcp serve --http        # Shared HTTP server (default 127.0.0.1:8765/mcp)
cowork-graph mcp install             # Register with MCP clients
cowork-graph semantic build|sync|status|eval   # Phase 8 semantic layer
cowork-graph memory import <json>    # one-time cowork-rag-chat memory import
```

### Semantic-layer invariants (Phase 8)

Carried over from cowork-rag-chat, which these replaced:

- **Fail loud.** A file that fails extraction is recorded as `error` with its message, never silently half-indexed; a missing model or graph raises instead of returning a degraded answer.
- **One masking path.** Every tool that returns corpus text masks recorded PII through `semantic/pii.py:mask` via `search.pii_values`. Identifiers are masked, names stay servable, and the ≥6-alphanumeric substance gate stays — detector fragments once shredded amounts file-wide.
- **Never mix embedding spaces.** `store.check_models` refuses a DB built with a different embed model; changing models means deleting `semantic.db` and rebuilding.
- **Tests never touch the real index.** `tests/semantic_support.py` provides a fake model and a throwaway corpus; `semantic eval` builds an ephemeral corpus in a temp dir.
- **The parity gate.** `cowork-graph semantic eval` must report parity (exit 0) before any retrieval change ships.

### Sync hooks

`scripts/install-hook.sh [/path/to/cowork]` installs **three** hooks into the cowork repo, each backgrounding a `cowork-graph update` run:

| Hook | `--since` | Covers |
| --- | --- | --- |
| `post-commit` | `HEAD~1` | the commit just made |
| `post-merge` | `ORIG_HEAD` | fast-forward pulls (the common two-machine sync) |
| `post-rewrite` | `ORIG_HEAD` | rebasing pulls; guarded to `$1 = "rebase"` |

Once `semantic.db` exists, `update` also runs a `semantic sync`, so the search index follows every commit and pull too. The CLI detects merge commits and falls back to a full rebuild automatically. A self-healing last-indexed-SHA watermark means a missed run catches up on the next one rather than leaving a permanent gap.

`.git/hooks` is not tracked by git, so this must be run **once per clone**. Only SKYNET runs it; SKYNET-DUEX is a remote-access client into SKYNET, not a mirrored install.

### Deployment

The MCP server runs as a systemd user unit, `cowork-graph-mcp.service`, serving shared HTTP on `127.0.0.1:8765/mcp`. Claude Desktop and Cowork reach it through the `jl-graph` mcpb extension (`mcpb/`), a thin `mcp-remote` stdio→HTTP proxy — the extension bundles no Python and no fastmcp.

**Editing `src/cowork_graph/` does not ship anything.** The running unit keeps serving the code it started with until `systemctl --user restart cowork-graph-mcp`. Green tests and a clean commit are not evidence the change is live. Use `/ship-graph`, which restarts and smoke-tests the endpoint.

The HTTP transport runs `stateless_http=True` so restarts don't strand connected clients with session-not-found errors.

### Claude Code tooling (`.claude/`)

Committed and portable:

- **Skills** — `/ship-graph` (test → lint → restart the unit → smoke-test :8765) and `/add-audit-check` (wires a new drift check through all nine registration points). Both are user-invocable only.
- **Agents** — `mcp-contract-reviewer` (tool-set drift between `mcp_server.py` and `mcpb/manifest.json`), `graph-invariant-reviewer` (full-rebuild vs incremental divergence), `query-perf-analyzer` (N+1 fan-out in `queries.py`), `audit-triage` (findings → fix-corpus / fix-parser / suppress), `doc-pair-sync-reviewer` (doc drift across the WSL/cowork pair), `hook-integrity-checker` (installed sync hooks vs what `install-hook.sh` emits).
- **Hooks** — `schema-guard.sh` (PreToolUse; blocks `schema.sql` edits) and `restart-reminder.sh` (Stop; advisory when the running unit is older than `src/`).

**Hook registration is per-machine.** The scripts are committed, but they are wired up in `.claude/settings.local.json`, which is gitignored because it carries absolute paths. On a fresh clone the hooks exist but are inert until registered there — same once-per-machine discipline as the git sync hooks.

## Phase status

- **Phase 1** (schema design) — complete 2026-05-05.
- **Phase 2** (parser v0) — complete. Full corpus walk populates the SQLite graph.
- **Phase 3** (MCP server v0) — complete. Eight tools, FastMCP, `mcp serve` / `mcp install` CLI.
- **Phase 4** (audit module) — complete. Ten drift checks, CLI subcommand, MCP tool, 48 tests.
- **Phase 4.5** (suppressions) — complete 2026-05-06. `(rule, key)` allowlist in `suppressions.py`, read from the cowork-side audits dir, so intentional findings stop counting as drift.
- **Phase 5** (sync hook) — complete. `cowork-graph update --since <ref>` for incremental builds; `scripts/install-hook.sh` installs the post-commit hook.
- **Phase 6** (parser cleanup Round 1) — complete. Four fixes: link-with-title regex, path normalization (`posixpath.normpath`), ABOUT_DECISION broadened to all decision fields, ghost-project resolution via hub-doc TAGGED-edge query. Baseline audit 2026-05-06: 195 total findings (from 170 on stale DB; corpus grew during session). ghost_projects: 8→4.
- **Audit HTML reports** — complete 2026-05-09. `audit_html.py`: dark theme, SVG count bars, relpath links. `--write` emits HTML by default alongside the markdown report. The HTML is a regenerable view; the markdown stays canonical.

### Post-Phase-6 hardening (2026-05-25 – 2026-07-31)

Shipped during the passive trust window, outside the numbered phases:

- **Cross-surface hooks** (69993f6, 6696bf2) — the cowork repo is committed from both WSL git and Windows git, so hook blocks route through `wsl.exe` when `/home/joe/...` won't resolve. Later broadened from one hook to three (`post-commit`, `post-merge`, `post-rewrite`) and the idempotency guard fixed — it had grepped for a string the block never emitted, so re-running double-appended.
- **Shared HTTP serve mode** (#1, 70717a9) — `mcp serve --http`, one server for many clients instead of a process per client.
- **Self-healing watermark** (7db86da) — last-indexed-SHA in `schema_meta`; a missed or failed run leaves it unadvanced so the next run covers the gap.
- **Bounded list responses** (15985f5) — `limit` / `count_only` on every list tool plus a `_bounded()` envelope, after ~498 active docs caused 60-second `list_active` timeouts.
- **Stateless HTTP transport** (1002d4b) — `stateless_http=True`, so restarting the service no longer strands clients in a session-not-found loop.
- **Hub-derived status** (002236d; cowork 3d0d6a5 plan, 81152a2 migration, 2026-10-08) — implements the 2026-09-24 "work status lives on hubs" decision. Effective status is computed at query time (`EFFECTIVE_STATUS` in `queries.py`): a leaf tagged active or untagged takes its project hub's status. `stale_active_docs` is judged per hub. `resolve_ghost_projects` now re-resolves every project so incremental mode can't leave a stale `hub_doc`. Rules live in plan.md "Hub-derived status".
- **fastmcp 4.0.11** (efd1ffa, 2026-10-08) — MCP SDK v2. Verified against the bundled `mcp-remote` before restarting the live unit.
- **jl-graph mcpb extension** (b1ec9f7) — Claude Desktop extension source. Renamed from `cowork-graph` because Desktop reserves the `cowork` prefix and silently drops colliding extensions; the tool prefix clients see is now `mcp__jl-graph__*`.
- **Audit triage + rebuild parity** (7f94943 and follow-up, 2026-11-28) — `orphan_docs` exempts `type/journal`; `tag_drift` ignores un-namespaced tags on blog drafts; related-block labels accept qualifiers (`Siblings (strategic stack):`, `Sibling finance hubs:`), which surfaced 33 one-way sibling pairs: 32 made reciprocal in the corpus, 1 suppressed (`CLAUDE-global.md` is a paste target). Full `build` now clears each doc's previous parse and drops docs gone from disk, so it matches a fresh build. Before this, stale edges survived every rebuild.

- **Phase 8** (semantic layer) — built 2026-11-07, absorbing and retiring cowork-rag-chat. Four new MCP tools, separate `semantic.db`, eval parity 56/56 top-1 vs. the RAG's 55/56.

Do not make schema changes without first reading `plan.md` from the cowork side. A `PreToolUse` hook in `.claude/hooks/schema-guard.sh` blocks edits to `schema.sql` to enforce this.
