# Convergence Playbook — why ARTEX scans do (and don't) produce findings

This is the hard-won core of operating ARTEX. The engine pipeline is sound; convergence is almost always
about the **worker model** and **rate pacing**, not the plumbing.

## The root cause of non-convergence: worker exploitation capability

Early runs all ended `status=timeout, goals_met=0, findings=0`. Isolating the cause against a deliberately
vulnerable target (OWASP Juice Shop) instead of a hardened site proved the pipeline works end-to-end:
the planner decomposes goals, dispatches one exploit-oriented intent per vuln class, and workers run real
Bash/WebFetch and write facts. **The gap was the last mile: workers never called `report_finding`.**

In ARTEX, goals are met only when the **planner judges them met and calls `goal_met`/`finish`** — they are
NOT auto-satisfied by recon facts. No findings → the planner never concludes → it keeps spawning intents
and re-listing the (growing) asset graph every round → it runs to the cap → timeout.

**Why a shallow worker model doesn't report:** a fast 30B worker surfaces recon then *bails*. Real evidence
(Juice Shop): the injection worker GET-ed guessed endpoints (login is actually `POST /rest/user/login`),
got 401/500, and logged *"No injection vulnerabilities tested yet due to authentication requirement"* as a
**fact, not a finding** — treating a 401/500 as a dead end (mis-applying the "stop after first failure"
rule). It lacks the depth/persistence to land a PoC.

## The fix: a capable worker model

Swap the worker model to a deep one (Ultra 550B, or Super 120B):
- **Convergence proven (Juice Shop, profile 4 / 550B):** within ~2 min, three parallel workers did correct
  exploitation — `POST /rest/user/login` (right method; the 30B used GET and bailed), persisted through a
  shell-quoting error instead of giving up, checked `/rest/products/search` XSS reflection, enumerated
  IDOR endpoints. A worker called `report_finding` → the findings table got its **first ever row**
  (`sqli | critical | unverified`). The planner then did the correct gate move: instead of marking the
  goal met on an unverified claim, it spawned a "Verify SQL injection" intent.
- **Outcome:** 7 findings (3 critical, 3 high, 1 medium), goals_met 2/4 — vs **0 findings** on every prior
  30B run. The worker-model swap is the whole difference.

**Takeaway:** default to profile 5 (Super 120B) for balance; profile 4 (Ultra 550B) for maximum depth.
For a split, `[5,4]` + rotate. Never rely on Lightning 30B for exploitation. See `llm-profiles.md`.

## The second failure mode: free-tier 429 storms (and no auto-recovery)

On a real (not toy) target the asset context grows (~100k+ tokens/request) and planner + 3 workers on a
big model burst past NIM's ~40 RPM free-tier cap → **HTTP 429**. Built-in short retries can't clear it;
intents fail `model_error`, the planner round fails `planning error: status 429`, and the task goes
`engine_mode=idle, running=false` — and **does not resume on its own**. `rerun-blocked` reopens the
intents but the run loop often won't reclaim them; a container restart triggers the resume-mode bug.

**Recovery:** set the rate limiter on the active profile (see `llm-profiles.md`), then **abandon the stuck
task and create a FRESH one** (a new exploration = a fresh run loop) with pacing already in place so the
storm never starts.

## Standing rules that keep scans healthy

1. **Fresh tasks after every restart.** Restart marks non-terminal tasks "started" → resume mode → 0 goals
   → instant "done". Always delete stale tasks first.
2. **Purge the global asset graph before a new target.** Assets are shared across tasks and re-sent every
   planner round; stale ones are pure cost (worse on bigger planners).
3. **Unlimited tokens, turns as the circuit-breaker.** `TOKENS=0`, `TURNS=2500`. A token cap kills healthy
   runs; NIM is $0/token.
4. **Bake heavy tooling into the image.** Workers once burned ~1M tokens re-downloading Playwright + Chrome
   mid-run. Baking Python Playwright (pinned to the baked browser version) makes browser PoCs ~free.
5. **The adversarial gate is strict — and that's correct.** Only verified findings satisfy a goal. A
   thoroughly-tested-but-not-exploitable class is a valid negative result; a hardened target converging
   with zero confirmed findings is a *successful* scan, not a broken one. DOM-XSS and similar need a real
   browser to prove runtime execution before the gate will pass them.

## Convergence proof target

Keep an OWASP Juice Shop handy (`docker run -d --name juice-shop -p 3000:3000 bkimminich/juice-shop` on
the ARTEX host) to validate engine/model changes against a vuln-rich target before testing a hardened real
site. It's deliberately vulnerable — keep it internal-only and tear it down when done.
