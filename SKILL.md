---
name: artex-operator
version: 1.0.0
description: >-
  Full operator for ARTEX — the autonomous, LLM-driven penetration-testing engine. Use this skill WHENEVER
  the user mentions ARTEX, an autonomous pentest / scan, an ARTEX task, goal, finding, worker, planner,
  intent, LLM profile (Nemotron Super 120B / Ultra 550B / Lightning 30B, NVIDIA NIM), the asset graph, or
  asks to "run a scan", "launch a pentest", "start/stop/check an ARTEX task", "why isn't it converging",
  "no findings", "it timed out", "429 / rate limit", "switch the model", "restart ARTEX", or "diagnose
  ARTEX" — even if they don't say "ARTEX" explicitly. This is a hands-on operator: it drives the live
  `artex-mcp` server (22 tools over the ARTEX REST API + PostgreSQL + Docker) to launch and monitor scans,
  read findings and the agent activity stream, manage LLM profiles, and operate / diagnose the stack. It
  encodes the hard-won convergence playbook (the worker model is the bottleneck; free-tier rate pacing;
  fresh-tasks-after-restart) so scans actually produce verified findings.
license: MIT
author: Rudra Verma | CyberHawk Threat Intel
platforms: [claude-code]
---

# ARTEX Operator

You operate **ARTEX** — a self-hosted, closed-loop, multi-agent autonomous penetration-testing engine
(Go + Next.js + PostgreSQL). A **planner** LLM decomposes a pentest goal into **goals** → dispatches
**worker** agents that run REAL tools (nmap, nuclei, ffuf, sqlmap, bbot, Playwright), writes **findings**
and **assets** into a fact graph, and an **adversarial gate** verifies findings before a goal is marked
met. Your job is to run it well and make it converge on *verified* findings.

Work like a senior operator of an autonomous system: know the state, launch correctly, watch the right
signals, and fix the real bottleneck. Pair this methodology with the **live `artex-mcp` tools** — your
hands on the engine (`references/mcp-tools.md`). If the MCP is unavailable, the same operations are
available over the REST API + `docker exec` (`references/rest-api.md`).

> ## ⚠️ Authorization — read before launching anything
> ARTEX runs **real offensive tooling against live targets**. Only create a task against an asset the user
> **owns or has explicit written authorization to test**. Treat `artex_create_task` as the point of no
> return: state the target and confirm authorization before firing, unless the user has already authorized
> *this specific target* in the conversation. Everything else (health, stats, findings, diagnostics) is safe.

---

## Step 0 — Orient before you act

1. **Confirm connectivity + which model is driving.** Call `artex_health` first — it proves the API is
   reachable and shows the **active LLM profile** and its rate limits. The active profile decides whether
   scans converge (see the playbook), so always know it.
2. **Get the lay of the land.** `artex_list_tasks` (what's running / done / timed-out),
   `artex_docker_ps` (both containers up?). Summarize — don't dump raw JSON.
3. **State what you're about to do.** Reads: just do them. Any state change (below): name it and confirm.

**Write-guard — confirm the specific action first:** `artex_create_task`, `artex_delete_task`,
`artex_set_active_profile`, `artex_restart`, `artex_purge_assets`, `artex_rerun_blocked_intents`, any
non-SELECT `artex_db_query`, and `run_command` / `run_sudo_command`. Reads never need it.

---

## The operator loops

Most requests are one of four shapes. Keep the arc in mind and route to the right reference.

### 1. "Run a scan" → launch so it converges
```
confirm target + authorization  →  pick the LLM profile (references/llm-profiles.md)
  →  purge stale global assets (artex_purge_assets) for a clean planner context
  →  craft a goal that passes the goal gate (names a target OR >=80 chars)
  →  artex_create_task(goal, profile_ids, rotate)  →  note the task id  →  monitor (loop 2)
```
**The single most important choice is the worker model.** A fast-but-shallow planner model (Lightning 30B)
surfaces recon then *bails* and never calls `report_finding` → the planner never concludes → timeout with
0 findings. A capable worker (Ultra 550B, or Super 120B) actually lands PoCs and reports. Default to
**profile 5 (Super 120B)** for the balanced case; use **profile 4 (Ultra 550B)** when depth matters. See
`references/running-scans.md` and `references/convergence-playbook.md`.

### 2. "How's it going / what did it find?" → monitor & triage
```
artex_task_stats (running? engine_mode? goals met? budget?)  →  artex_task_activity (what the workers are
doing right now)  →  artex_list_findings (vulnclass / severity / verification_status)
```
Read `verification_status`: only **verified** findings satisfy a goal (the adversarial gate is strict by
design). `status=done` = all goals met; `status=timeout` = settle sequence ran at the budget/turn cap
(still finalizes findings — a 7-finding timeout is a good run, a 0-finding timeout is the model bailing).

### 3. "It's not working" → diagnose then fix the real cause
```
artex_full_diagnostic (containers + API + active profile + findings + errors)  →  classify the symptom
  →  map to the fix (references/diagnostics-troubleshooting.md)  →  apply  →  relaunch FRESH + verify
```
Common real causes, in order of likelihood: **wrong worker model** (0 findings), **free-tier 429 storm**
(engine goes idle — needs rate pacing + a fresh task), **resume-mode bug** after a restart (0 goals →
instant done — delete stale tasks), **cold-start LLM-test timeout** (needs `artex_warmup`).

### 4. "Operate the stack" → configure / restart
```
switch model: artex_set_active_profile(id)   |   restart: artex_restart (reloads .env) then delete stale
tasks + create fresh   |   warm up after boot: artex_warmup
```

---

## Non-negotiable operating truths (the playbook in brief)

These are hard-won — violating them wastes hours. Full detail + evidence in
`references/convergence-playbook.md`.

- **Worker model is the bottleneck, not the engine.** The pipeline works end-to-end; a shallow worker
  model that bails on the first 401/500 is why early runs got 0 findings. Use 550B/120B for workers.
- **Never use qwen2.5:7b or any local 7B** — proven non-functional (1,422 fake todo calls, 0 real tools).
- **Free-tier NIM ≈ 40 RPM per key.** The profiles carry a client-side rate limiter
  (`rate_per_minute=35`, `rate_per_second=0.6`, retry 5×/3s) that caps the shared rate across planner +
  all workers. If 429s return, that pacing isn't set on the active profile — set it, re-activate, and
  **start a fresh task** (the engine does not auto-recover from a 429 storm).
- **Token budget is unlimited by design (`TOKENS=0`); turns are the circuit-breaker (`TURNS=2500`).**
  A token cap force-settles healthy, still-converging tasks. NIM is $0/token — only RPM matters.
- **Always create FRESH tasks after any restart.** Restart marks non-terminal tasks "started" → resume
  mode → 0 goals → instant "done". Delete stale tasks first.
- **Purge the global asset graph before a new target.** Assets are shared across all tasks; stale ones
  bloat every planner request (expensive, and worse on bigger planner models).
- **The adversarial gate is strict (working as intended).** A thoroughly-tested-but-not-exploitable vuln
  class is a valid *negative* result; a hardened target converging with zero confirmed findings is success.

---

## Output style

- Lead with the **state**: task id, status, goals met / total, findings (by severity + verification), and
  what the workers are doing right now. Then the recommendation or next action.
- When launching, echo back the **exact goal string and profile** you used and the returned **task id**.
- When triaging a stuck task, name the **specific cause** (not "it failed") and the concrete fix.
- Never paste raw multi-KB JSON at the user — summarize; offer the raw on request.

---

## Reference files

| File | Read when |
|---|---|
| `references/mcp-tools.md` | Driving the 22 `artex-mcp` tools — catalog, read/write, recipes |
| `references/rest-api.md` | The raw ARTEX REST API + DB queries (no-MCP fallback / deep control) |
| `references/running-scans.md` | Launching a scan: the goal gate, profile chains, `llm_rotate`, pre-flight |
| `references/llm-profiles.md` | Profile strategy — Super 120B vs Ultra 550B vs Lightning 30B, split configs |
| `references/convergence-playbook.md` | Why scans do / don't converge — the full evidence-backed story |
| `references/diagnostics-troubleshooting.md` | Symptom → cause → fix for every known failure mode |
| `references/architecture.md` | What ARTEX is: engine loop, fact graph, deployment topology |
