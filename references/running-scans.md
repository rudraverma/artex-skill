# Running a Scan

## Pre-flight checklist

1. **Authorization.** Confirm the target is owned by / authorized for the user. ARTEX runs real exploit
   tooling — never launch against a third party without written authorization.
2. **`artex_health`** — API reachable? Which profile is active? Is its `rate_per_minute` set (~35)?
3. **Clear the decks.** `artex_list_tasks` — delete any stale/idle tasks (especially after a restart;
   resume-mode bug). `artex_purge_assets` — the asset graph is global; purge it for a clean planner
   context on a new target.
4. **Pick the profile** (see `llm-profiles.md`). Default **5 (Super 120B)**; **4 (Ultra 550B)** for depth.
5. **Craft the goal** so it passes the goal gate (below), then `artex_create_task`.

## The goal gate (why a task gets rejected)

ARTEX validates the goal before accepting it: it must **name a concrete target** (a URL, domain, IP, or
path the gate can extract) **OR be at least ~80 characters**. A vague short goal ("test my site") is
rejected. For a deliberately target-less task the engine uses a literal `[targetless]` marker — but normal
scans should always name the target.

**Good goal template:**
```
Full penetration test of https://<target>: discover subdomains, enumerate open ports and services,
identify vulnerabilities, attempt exploitation of any critical findings, verify them, and report all
security issues. If a vuln class is thoroughly tested and not exploitable, record that as a completed
negative result.
```
The trailing "record negative results" clause lets the strict adversarial gate converge on a hardened
target (zero confirmed findings is then a valid, complete outcome rather than an endless loop).

## Profile chain + rotation

`artex_create_task(goal, profile_ids, rotate)`:
- `profile_ids` is an **ordered chain**; the **first** entry drives the **planner**.
- `rotate=False` (default): every agent (planner + workers) uses `profile_ids[0]` (or the active profile
  if omitted).
- `rotate=True` (`llm_rotate`): worker intents rotate **across** the chain — use for a fast-planner /
  deep-worker split, e.g. `[5, 4]` with rotate = Super 120B plans, Ultra 550B does some workers.

> Caveat: with rotate, workers are distributed across the *whole* chain. Don't put a shallow model
> (Lightning 30B) in a rotate chain for exploitation — half the exploit intents would go to the model
> that bails. For pure depth, run a single capable profile with `rotate=False`.

## Monitoring signals

- `artex_task_stats` — `running`, `engine_mode` (watch for `idle` = stalled), `goals_met/goals_total`,
  in-flight intents, assets, budget (`tokens unlimited, turns N of 2500`).
- `artex_task_activity` — the live tool-call stream. Healthy = workers running real tools (curl/POST,
  sqlmap, ffuf, source grep). Unhealthy = repeated `list_assets` with no exploitation, or workers logging
  "couldn't test due to auth" as a fact and stopping.
- `artex_list_findings` — watch `verification_status`: `unverified` → the gate will try to verify;
  `verified` → counts toward a goal.

## Terminal states

- **`status=done`** — all goals met before the cap. The ideal outcome.
- **`status=timeout`** — the settle sequence ran at the turn cap (2500) and finalized findings + any
  provable goals. **This is NOT a failure by itself**: a 7-finding timeout is a strong run; a 0-finding
  timeout means the worker model bailed (wrong profile) or a 429 storm stalled it. Judge by findings, not
  the label.

## After the scan

Summarize: task id, status, goals met/total, findings by severity + verification, and the notable
verified findings. Offer the raw activity/findings on request. Tear down any throwaway target
(e.g. a local Juice Shop) when done.
