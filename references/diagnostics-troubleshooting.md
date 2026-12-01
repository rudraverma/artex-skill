# Diagnostics & Troubleshooting

Start with **`artex_full_diagnostic`** (containers + API + active profile + recent findings + error logs),
then match the symptom below.

## Symptom → cause → fix

| Symptom | Likely cause | Fix |
|---|---|---|
| Task ends `timeout` with **0 findings** | Worker model too shallow (Lightning 30B bails on 401/500, logs facts not findings) | Relaunch with a capable worker: profile **5 (Super 120B)** or **4 (Ultra 550B)**. See `convergence-playbook.md`. |
| Task goes `engine_mode=idle`, `running=false` mid-run; logs show **HTTP 429** | NIM free-tier rate cap (~40 RPM) exceeded by planner + parallel workers | Set the rate limiter (`rate_per_minute=35, rate_per_second=0.6`) on the active profile, re-activate it, then **delete the stuck task and create a FRESH one**. The engine does not auto-recover. |
| Task immediately goes `done` with **0 goals** right after a restart | Resume-mode bug: restart marked non-terminal tasks "started" → skips goal decomposition | Always **delete stale tasks** after a restart and create fresh ones. |
| First `/api/llm/test` after boot fails `context deadline exceeded` | agentcore one-time init takes >30s (cold start) | `artex_warmup` (`docker exec <artex> kill -3 1`), wait ~10s, retry. |
| Container **crash-loops** on `enforce isolation failed` | v0.7+ agent-UID-isolation self-test refuses to boot as root with bind-mounts | Ensure the compose `command` includes `-dev-insecure-no-isolation` (single-tenant lab trade-off). Proper fix = a real non-root executor. |
| Planner rounds take ~10 min / time out at the HTTP client limit | Slow model (e.g. a 1T reasoning model) as the planner | Use a fast planner (Super 120B / Lightning 30B); keep deep models for workers. |
| `report_finding` works but goals stay unmet | Adversarial gate (correctly) requires **verified** findings; unverified claims don't count | Expected. Let the gate's verify intents run; for DOM-XSS etc. the worker needs a real browser PoC. A hardened target with zero confirmed findings is a valid complete result. |
| Planner context huge / expensive; many repeated `list_assets` | Stale GLOBAL asset graph from prior targets re-sent every round | `artex_purge_assets` (`TRUNCATE assets CASCADE`) before the run. |
| `.env` change (budget, rate, keys) didn't take effect | `docker compose restart` does NOT reload `.env` | `artex_restart` (`down && up -d`), then fresh tasks. |
| DB query errors `relation "goals" does not exist` | The logical "goals" aren't a table of that name | Use `/api/stats` (`goals_total`/`goals_met`) as authoritative, not a `goals` table. |
| Workers re-download Playwright/Chrome mid-run (~1M tokens) | Python Playwright not baked / version mismatch with the baked browser | Bake `playwright==<baked-chromium-version>` into the image so the launch reuses the baked browser. |

## Quick health commands

```
artex_health              # API up? active profile? rate limits?
artex_docker_ps           # both containers Up?
artex_docker_logs(tail=80)# recent engine logs
artex_task_stats(<id>)    # running? engine_mode? goals? budget?
artex_task_activity(<id>) # are workers running real tools, or stuck re-listing assets?
```

## Escalation order for "a scan isn't working"

1. `artex_full_diagnostic` — classify (0 findings? 429? idle? crash-loop?).
2. Match the table above to the specific cause — don't guess "it failed".
3. Apply the fix; if it involves the model or rate limit, set it **before** relaunching.
4. Relaunch **fresh** (new task) and verify via `artex_task_stats` + `artex_task_activity`.
