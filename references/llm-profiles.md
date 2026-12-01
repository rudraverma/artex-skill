# LLM Profile Strategy

ARTEX is only as good as the model behind its agents. The backend is **NVIDIA NIM** (OpenAI-compatible,
`provider: openai`, base `https://integrate.api.nvidia.com/v1`). The choice of model — especially for the
**workers** — is the difference between a converging scan and a 0-finding timeout.

## Reference profiles (lab)

| id | Profile | Model | Role fit |
|---|---|---|---|
| **5** | `nim-nemotron-super-120b` | `nvidia/nemotron-3.5-super-vl-120b-a12b` | **Balanced default.** ~1.7s/call, correct tool-calls, 120B/12B-active. Good planner *and* worker. |
| **4** | `nim-nemotron-ultra-550b` | `nvidia/nemotron-3-ultra-550b-a55b` | **Deepest exploitation.** ~5s/call; proven to land PoCs and call `report_finding` (7 findings on Juice Shop). Use when depth matters. |
| **3** | `nim-nemotron-lightning-30b` | `nvidia/nemotron-3.5-lightning-30b-a3b` | **Fastest but shallow.** Great latency, but as a *worker* it bails on the first 401/500 and logs facts instead of findings → 0 findings. OK as a pure fast planner only. |

Profiles 1 (qwen) and 2 (mistral) are retired. **Never use qwen2.5:7b or any local 7B** — proven
non-functional (1,422 fake todo calls, 0 real tools over 4 days).

## How to choose

- **Default:** profile **5 (Super 120B)**, `rotate=False`. Best speed/capability balance; converges on
  most targets.
- **Max depth** (hard target, want real exploitation): profile **4 (Ultra 550B)**, `rotate=False`.
- **Fast-planner / deep-worker split:** `profile_ids=[5, 4]`, `rotate=True` — Super plans quickly, Ultra
  does the heavy worker exploitation. Do **not** include Lightning (3) in an exploitation rotate chain.
- **Never** make a shallow model the sole active profile for a real scan — that's the classic 0-finding
  timeout.

Switch the active profile: `artex_set_active_profile(5)`. Or set per-task via `profile_ids`.

## Rate limiting (free-tier NIM ≈ 40 RPM per key)

NIM's free tier caps at roughly **40 requests/minute per key**. With unpaced planner + parallel workers, a
long run bursts past that → **HTTP 429 storm** → the engine goes idle and does **not** auto-recover.

The fix is ARTEX's **client-side rate limiter**, which caps the shared request rate across planner + all
workers. Set it on the profiles and re-activate:
```sql
UPDATE llm_profiles SET rate_per_minute=35, rate_per_second=0.6,
  retry_stream_attempts=5, retry_stream_interval_ms=3000 WHERE id IN (3,4,5);
```
- `rpm=35` leaves headroom under the ~40 cap for retries/jitter; `rps=0.6` smooths sub-minute bursts.
- Apply = `UPDATE` the DB **then** re-activate the profile (`artex_set_active_profile`) so the provider
  rebuilds with the limiter. Verify via `artex_health` → `rate_per_minute: 35`.
- **Trade-off:** 35 RPM shared makes scans slower (free-tier reality). Throughput scales only with more
  keys (N dedicated keys as separate profiles + multi-LLM rotation ≈ 40×N RPM) or a paid NIM tier.
- **One key per instance** — never share a NIM key across tools, or you get cross-contention 429s.

## Budget

- `ARTEX_TASK_BUDGET_TOKENS=0` → **unlimited** (a token cap force-settles healthy, still-converging tasks;
  NIM is $0/token — only RPM matters).
- `ARTEX_TASK_BUDGET_TURNS=2500` → the real circuit-breaker (a normal scan is ~150–300 turns; 2500 ≈ 10×
  headroom catches runaway loops without killing good runs).
