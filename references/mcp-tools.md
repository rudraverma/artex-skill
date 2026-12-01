# Driving the artex-mcp Tools

The `artex-mcp` server exposes **22 tools** — the control plane for an ARTEX deployment. It reaches ARTEX
over the REST API (JWT) for engine control and over PostgreSQL / Docker (`docker exec`) for findings,
activity, and lifecycle, in either `local` or `ssh` mode. Loads as `mcp__artex-mcp__*`.

## Tool catalog

**Health & LLM profiles**
- `artex_health` — API reachability + active LLM profile / rate limits. **Call first.**
- `artex_list_profiles` — all profiles (id, model, provider, rate_per_minute/second, active flag).
- `artex_set_active_profile(profile_id)` — set active profile (persists; rebuilds provider).

**Tasks (run / use)**
- `artex_create_task(goal, profile_ids?, rotate?)` — create + auto-start. **Write — confirm target first.**
- `artex_list_tasks` — all tasks with status / goals / findings.
- `artex_get_task(task_id)` — one task's full record.
- `artex_task_stats(task_id)` — live: running, engine mode, goals met, in-flight, assets, budget.
- `artex_delete_task(task_id)` — delete (clear stale tasks after a restart). **Write.**
- `artex_rerun_blocked_intents(task_id)` — reopen blocked intents (prefer a fresh task after a 429 storm). **Write.**

**Findings / activity / DB (inspect)**
- `artex_list_findings(task_id?, limit?)` — findings with vulnclass / severity / verification_status.
- `artex_task_activity(task_id, limit?)` — real-time worker/planner activity stream.
- `artex_db_query(sql)` — raw SQL against the ARTEX DB. **Write if not a SELECT.**
- `artex_purge_assets` — TRUNCATE the global asset graph for a lean fresh run. **Write.**

**Operate**
- `artex_docker_ps` — containers on the ARTEX host.
- `artex_docker_logs(container?, tail?)` — tail logs (default the ARTEX server).
- `artex_warmup` — `kill -3 1` agentcore warm-up (cold-start LLM-test fix). **Write (harmless).**
- `artex_restart` — `docker compose down && up -d` (reloads `.env`) + warm-up. **Write — terminates tasks.**

**Diagnose**
- `artex_full_diagnostic` — one-shot: containers + API + active profile + findings + error logs.

**VM ops (gated / files)**
- `run_command(command, timeout?)` / `run_sudo_command(...)` — host shell. **Gated** (`ARTEX_ALLOW_SHELL=true`). **Write.**
- `read_file(path)` / `write_file(path, content)` — host file I/O. `write_file` is a **Write**.

## Read vs write

Reads are safe and need no confirmation: `artex_health`, `artex_list_profiles`, `artex_list_tasks`,
`artex_get_task`, `artex_task_stats`, `artex_list_findings`, `artex_task_activity`, SELECT-only
`artex_db_query`, `artex_docker_ps`, `artex_docker_logs`, `artex_full_diagnostic`, `read_file`.

Writes change engine/host state — name the action and confirm: `artex_create_task` (launches live
offensive tooling — also confirm target authorization), `artex_delete_task`, `artex_set_active_profile`,
`artex_rerun_blocked_intents`, `artex_purge_assets`, `artex_restart`, non-SELECT `artex_db_query`,
`run_command`, `run_sudo_command`, `write_file`.

## Operator recipes

**Pre-flight a fresh scan**
```
artex_health                      # reachable? which model is active?
artex_list_tasks                  # any stale/running tasks to clear?
artex_purge_assets                # clean planner context for a new target
artex_set_active_profile(5)       # pick worker-capable model (see llm-profiles.md)
artex_create_task("Full pentest of https://<authorized-target>: enumerate ... find and verify ... report")
```

**Monitor a running task**
```
artex_task_stats(<id>)            # running? goals met? budget?
artex_task_activity(<id>, 25)     # what workers are doing right now
artex_list_findings(<id>)         # verified vs unverified
```

**Recover a stuck task (429 storm → engine idle)**
```
artex_full_diagnostic             # confirm 429 in logs, engine_mode idle
artex_list_profiles               # confirm rate_per_minute set on the active profile (should be ~35)
artex_delete_task(<id>)           # the engine does NOT auto-recover; abandon it
artex_purge_assets                # optional, lean restart
artex_create_task(... same goal ...)   # fresh exploration = fresh run loop
```

**Switch depth**
```
artex_set_active_profile(4)       # Ultra 550B for deepest exploitation
# or launch with a chain: artex_create_task(goal, profile_ids=[5,4], rotate=True)
```
