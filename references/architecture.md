# ARTEX Architecture

**ARTEX** is a self-hosted, LLM-driven autonomous penetration-testing platform — a closed-loop
multi-agent system, not a chat wrapper. Upstream: an open-source Go + Next.js engine
(see `github.com/BaaRai/ARTEX`), backed by PostgreSQL.

## The engine loop

```
          goal (natural language)
             │
             ▼
   ┌───────────────────┐   decomposes goal into GOALS, then dispatches
   │     PLANNER LLM    │   one or more INTENTS per goal/vuln-class
   └─────────┬─────────┘
             │ intents
   ┌─────────▼─────────┐   each worker runs REAL tools: nmap, nuclei, ffuf,
   │   WORKER AGENTS    │   sqlmap, bbot, curl/WebFetch, Playwright (headless Chrome)
   │   (parallel)       │   → writes FACTS + ASSETS, and calls report_finding
   └─────────┬─────────┘
             │ findings
   ┌─────────▼─────────┐   planner judges goals; adversarial gate VERIFIES a finding
   │ ADVERSARIAL GATE  │   (often spawns a dedicated "verify X" intent) before a goal
   └─────────┬─────────┘   is marked met. Only verified findings satisfy a goal.
             │
             ▼
     goal_met / finish  → task status=done (all goals met) or =timeout (budget/turn cap)
```

Key consequences for the operator:
- **Goals are met only when the planner calls `goal_met`/`finish`** — recon facts alone never satisfy a
  goal. If workers never call `report_finding`, the planner never concludes and the task runs to the cap.
- **The adversarial gate is strict by design.** Unverified findings don't count; a thoroughly-tested but
  non-exploitable vuln class is a valid negative result.

## The fact graph (assets + findings)

- **Assets** (hosts, subdomains, endpoints, services) form a GLOBAL graph shared across all tasks via an
  `assets.task_ids` array — not per-exploration. Stale assets from prior targets bloat every planner
  request. Purge before a new target (`artex_purge_assets` → `TRUNCATE assets CASCADE`).
- **Findings** are per-task rows (`vulnclass`, `severity`, `verification_status`, `name`). History is
  preserved across purges.
- **Activity** is the per-task stream of worker/planner tool calls and reasoning (`exploration_id`).

## Deployment topology (reference lab)

- ARTEX runs in **Docker Compose** on a dedicated host (set via your own env/config, never committed):
  - `artex-artex-1` — the Go engine + embedded Next.js UI, REST API + UI on **:8787**
  - `artex-postgres-1` — PostgreSQL 16
  - MITM traffic proxy on **:8788** (localhost only)
- The engine requires a `-dev-insecure-no-isolation` flag in single-tenant lab setups (v0.7+ added a hard
  agent-UID-isolation self-test that crash-loops under root + bind-mounts). This is a lab trade-off; a
  production deployment should run a real non-root executor instead.
- **LLM backend:** NVIDIA NIM (OpenAI-compatible), e.g. Nemotron Super 120B / Ultra 550B / Lightning 30B.
  See `llm-profiles.md`.

## How the operator reaches it

Two planes, both handled by the `artex-mcp` server:
1. **REST API** (JWT) for engine control — tasks, stats, LLM profiles.
2. **PostgreSQL + Docker** (`docker exec`) for findings, activity, assets, and lifecycle.

Either locally (MCP on the ARTEX host) or over SSH (MCP remote; API tunnels through the SSH channel).
See `mcp-tools.md` and `rest-api.md`.
