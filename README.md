# Mimir

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

![header](.github/header.gif)

**A small, local, shared memory service for AI agents.**

Mimir gives any number of agents (pi, Claude, scripts, a crew runner) one
place to remember facts, decisions, gotchas and procedures — with hybrid
retrieval, an automatic hierarchy of summaries, and namespace isolation.
Single Python file, SQLite storage, no daemons beyond a FastAPI process
bound to `127.0.0.1`.

Extracted from the [Forseti](https://github.com/alytaphoenix/forseti) agent
orchestrator (its Phase 10–14 memory subsystem), where it survived a full
bug-review pass and runs behind a 28-probe gate.

## Why

Flat vector stores fail the same three ways as they grow:

1. **Near-duplicates pile up** — the same fact reworded five times ranks five
   results deep. Mimir merges restatements on write (cosine ≥ 0.95) and
   supports explicit `supersedes` (old fact hidden, history kept).
2. **No abstraction level** between "one sentence" and "everything". Mimir
   builds a **MemTree**: related leaves roll up into internal summary nodes
   (arXiv:2410.14052), and retrieval can hit a summary while being answered
   with its underlying leaf facts.
3. **Pure similarity misses exact tokens** — IDs, commands, filenames. Mimir
   fuses sqlite-vec cosine with **FTS5 BM25** via RRF (k=60), behind a
   semantic pre-gate so keyword search never rescues a dead match.

## Quickstart

```bash
# python 3.11+ env with the deps (CPU inference is fine):
pip install fastapi uvicorn sentence-transformers sqlite-vec

./scripts/mimir-serve.sh start      # -> http://127.0.0.1:8752
curl -s localhost:8752/health

curl -s localhost:8752/write -H 'content-type: application/json' \
  -d '{"agent":"demo","text":"the release train freezes every second Thursday at noon UTC"}'

curl -s localhost:8752/recall -H 'content-type: application/json' \
  -d '{"agent":"demo","query":"when does the release train freeze","k":3}'

./scripts/mimir-serve.sh stop
```

The serve script is hardened for the patterns that bite a local service in
practice: boot-nonce health checks (a foreign process on the port does not
count as healthy), pid-identity verification before any kill, and stop that
waits for the process to actually die.

## Configuration

All plain env. `MIMIR_*` names are canonical; the legacy
`FORSETI_MEMORY_*` / `FORSETI_MEMTREE_*` names still work as fallbacks (the
service aliases them at boot).

| var | default | meaning |
|---|---|---|
| `MIMIR_PORT` | `8752` | listen port (always on 127.0.0.1) |
| `MIMIR_DB` | `~/.config/mimir/memory.db` | SQLite file; first run auto-copies a Forseti memory DB if one exists (disable by setting `MIMIR_DB` explicitly) |
| `MIMIR_MODEL` | `all-MiniLM-L6-v2` | embedding model (384-d); swap via env, then re-measure the dials |
| `MIMIR_RRF_K` | `60` | RRF fusion constant |
| `MIMIR_DEDUP` | `0.95` | near-dup merge gate (cosine) |
| `MIMIR_RECENCY_DECAY` | `0.995` | per-hour recency boost decay |
| `MIMIR_W_RECENCY` / `MIMIR_W_IMPORTANCE` | `0.5` / `0.5` | boost weights |
| `MIMIR_AUTOLINK` / `_SIM` / `_MAX` | `1` / `0.7` / `10` | auto-links new rows to visible relatives |
| `MIMIR_LAYA` | `1` | optional local decision endpoint (see below) |
| `MIMIR_LAYA_URL` | `http://127.0.0.1:8751` | its URL |
| `MIMIR_LAYA_PROB` | `0.65` | abstention gate: P(top label) to act |
| `MIMIR_MEMTREE` | `1` | hierarchy on/off kill switch |
| `MIMIR_MEMTREE_THETA0` / `_LAMBDA` | `0.4` / `0.5` | descent threshold theta(d)=theta0*exp(lambda*d/max_depth) |
| `MIMIR_MEMTREE_MAX_DEPTH` | `20` | tree depth bound |
| `MIMIR_MEMTREE_EXPAND_MAX` | `3` | leaves returned per summary-node hit |
| `MIMIR_MEMTREE_AGG` | `heuristic` | `llm` folds summaries through an OpenAI-compatible endpoint |
| `MIMIR_MEMTREE_AGG_URL` / `_MODEL` | `http://127.0.0.1:8731/v1` | only used when `AGG=llm`; any failure falls back to heuristic |

## API

| | |
|---|---|
| `POST /write` | `{agent, text, tags?, type?(fact\|episode\|procedure\|preference), importance?(0-1), supersedes?(id), expires_at?, links?, run?, source?, crew?}` → `{id, dedup?, supersedes?}` |
| `POST /recall` | `{query, agent?, k?, since?, type?, include_superseded?, min_score?(0.3 default), crew?}` → rows ordered by fused+boosted relevance |
| `POST /forget` | `{id, agent}` — namespace-guarded delete; collapses the tree branch if needed |
| `GET /history?memory_id=&agent=` | audit trail: add/merge/supersede/delete/revive events |
| `GET /tree?namespace=&agent=` | the MemTree, for humans |
| `GET /namespaces` · `POST /clear` | namespace cleanup (`shared` requires `confirm:true`; cleared-superseder rows are revived) |
| `POST /export` · `POST /import` | NDJSON backup, idempotent restore (tree lines rebuild) |
| `GET /health` | status, schema version, tree node count, boot nonce |

## How it works

**Write path.** Exact-dup (md5, namespace-scoped) → skip. Near-dup
(cosine ≥ 0.95) → merge, keeping history. An explicit `supersedes` beats
every heuristic (Zep semantics). Otherwise insert + auto-link visible
relatives in [0.7, 0.95) + place into the MemTree: descend from the
namespace root while the best child clears theta(d); at a leaf, the old
leaf and the new row become children of a fresh internal node (one
expansion per insert). Structure is written inside the transaction (pure
SQL); the summary text + embedding refresh happen after commit, so LLM or
encoder latency never holds the write lock — and if the process dies in
between, the tree is still structurally valid.

**Read path.** Semantic candidates (min_score floor) + FTS5 BM25, fused by
RRF, then boosted: `final = rrf_norm + 0.5·decay^hours + 0.5·importance`,
ranked and truncated *after* boosting. A parallel collapsed-tree leg
(flat cosine over all nodes) contributes hits; internal-node hits resolve
to their descendant leaves, so consumers only ever see leaf facts.

**Namespaces.** A caller sees its own rows plus `shared`. Crews (see below)
live in `crew-<name>` namespaces, invisible without the `crew` argument —
verified isolation probe.

**Optional laya adjudication.** If a laya-style endpoint answers
`MIMIR_LAYA_URL`, the gray band [0.7, 0.95) gets a binary
value-changed? verdict per top candidate (`same` → merge, `changed` →
auto-supersede) and omitted `type` values get classified — each gated on
P(top label) ≥ `MIMIR_LAYA_PROB`. Every failure mode (down, slow, abstain)
degrades to the pure-heuristic path. **Writes never fail because an
optional dependency is down.** With no laya endpoint at all, Mimir is
fully functional.

## Using it with a crew (or any multi-agent runner)

A crew namespace groups what a team of agents learns during a run:

```bash
# write scoped to the crew:
curl -s localhost:8752/write -H 'content-type: application/json' \
  -d '{"crew":"alpha","agent":"x","text":"canary ships at 09:00 UTC"}'

# visible only when the crew argument matches:
curl -s localhost:8752/recall -H 'content-type: application/json' \
  -d '{"crew":"alpha","agent":"any-node","query":"when does canary ship"}'
```

The Forseti crew runner wires this automatically (`memory:` block in
`crew.yaml`): auto-recall prepends a `## Shared memory` section to every
node prompt, auto-write posts finished node outputs back to `crew-<ns>`,
and a `.forseti/memory-crew` hand-off file tells pi panes their namespace
(the herdr socket API has no per-pane env).

## Verification

`scripts/mimir-eval.sh` is the gate (28 probes, self-contained: throws away
any DB, spawns its own service on a private port): paraphrase recall,
namespace + crew isolation, dedup/merge/supersede history, TTL, type and
importance filters, auto-links, /clear semantics, error contracts, and the
MemTree probes (internal-node formation, aggregate summary content, crew
visibility, forget-collapse). laya-dependent rows SKIP-not-fail when no
laya endpoint is up.

```
$ bash scripts/mimir-eval.sh
...
28/28 probes passed
mimir-eval: PASS
```

## Migration from Forseti

- First start with the default DB path copies `~/.config/forseti/memory.db`
  (stop the old service first; the copy uses SQLite's backup API).
- `FORSETI_MEMORY_*` / `FORSETI_MEMTREE_*` env names keep working — nothing
  else on the box needs re-pointing.
- The Forseti repo keeps its own copy under `crew/memory/` for its
  orchestration; this repo is the standalone lineage.

## Repository layout

```
serve.py               the service (FastAPI + SQLite, one process)
memtree.py             MemTree placement / refresh / collapse (pure SQL + DI)
scripts/mimir-serve.sh start|stop|status|restart supervisor
scripts/mimir-eval.sh  28-probe verification gate
```

## Name

Mimir — the Norse keeper of memory and wisdom, who paid an eye for it and
was anyway wiser for the trade.

## License

MIT — see [LICENSE](LICENSE).
