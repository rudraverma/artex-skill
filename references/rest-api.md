# ARTEX REST API + DB (no-MCP fallback / deep control)

Everything the `artex-mcp` tools do maps to these raw calls. Use them directly when the MCP is
unavailable, or for operations the tools don't wrap. The API base in-lab is `http://127.0.0.1:8787`
(localhost on the ARTEX host). Auth is JWT.

## Auth

```bash
JWT=$(curl -s -X POST http://127.0.0.1:8787/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"<admin-user>","password":"<password>"}' \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['token'])")
```
Send `-H "Authorization: Bearer $JWT"` on every subsequent call. On HTTP 401, log in again.

## Tasks

```bash
# Create + auto-start (minimal = goal). goal MUST name a target OR be >=80 chars (goal gate).
curl -s -X POST http://127.0.0.1:8787/api/tasks \
  -H 'Content-Type: application/json' -H "Authorization: Bearer $JWT" \
  -d '{"goal":"Full penetration test of https://<target>: enumerate subdomains and services, find and verify vulnerabilities, report all findings.","llm_profile_ids":[5],"llm_rotate":false}'

curl -s http://127.0.0.1:8787/api/tasks              -H "Authorization: Bearer $JWT"   # list
curl -s http://127.0.0.1:8787/api/tasks/<id>         -H "Authorization: Bearer $JWT"   # one task
curl -s "http://127.0.0.1:8787/api/stats?task=<id>"  -H "Authorization: Bearer $JWT"   # live stats
curl -s -X DELETE http://127.0.0.1:8787/api/tasks/<id> -H "Authorization: Bearer $JWT" # delete
curl -s -X POST http://127.0.0.1:8787/api/tasks/<id>/intents/rerun-blocked -H "Authorization: Bearer $JWT"
```

`createTask` body fields (most are optional): `goal` (required), `llm_profile_ids` ([]int — first drives
the planner), `llm_rotate` (bool), `description`, `name`, `category_id`, `timeout_seconds`,
`plan_heartbeat_seconds`, `plan_quiet_mode`, `coverage_enabled`, `target_gate`, `credentials`.

## LLM profiles

```bash
curl -s http://127.0.0.1:8787/api/llm            -H "Authorization: Bearer $JWT"   # active + settings (rate limits)
curl -s http://127.0.0.1:8787/api/llm/profiles   -H "Authorization: Bearer $JWT"   # all profiles
curl -s -X POST http://127.0.0.1:8787/api/llm/profiles/active \
  -H 'Content-Type: application/json' -H "Authorization: Bearer $JWT" -d '{"id":5}' # set active
```

Set the client-side rate limiter (the real 429 fix) directly in the DB, then re-activate the profile so
the provider rebuilds with it:
```sql
UPDATE llm_profiles SET rate_per_minute=35, rate_per_second=0.6,
  retry_stream_attempts=5, retry_stream_interval_ms=3000 WHERE id IN (3,4,5);
```

## DB (findings / activity / assets)

The API doesn't expose findings/activity directly — query PostgreSQL:
```bash
# inside the postgres container
docker exec artex-postgres-1 psql -U artex -d artex -t -c \
  "SELECT id,task_id,vulnclass,severity,verification_status,LEFT(name,60) FROM findings ORDER BY id DESC LIMIT 50;"

docker exec artex-postgres-1 psql -U artex -d artex -t -c \
  "SELECT worker,kind,tool,LEFT(summary,90),to_char(created_at,'HH24:MI:SS') FROM activity WHERE exploration_id=<id> ORDER BY id DESC LIMIT 20;"

# lean restart — purge the GLOBAL asset graph (findings/explorations/activity preserved)
docker exec artex-postgres-1 psql -U artex -d artex -c "TRUNCATE assets CASCADE;"
```

> The `findings`/`activity`/`assets` physical tables are what the engine writes; `activity.exploration_id`
> is the task id. A `goals` table name is not guaranteed — trust the API's `goals_total`/`goals_met`
> (from `/api/stats`) as authoritative.

## Lifecycle

```bash
# Restart (reloads .env — `restart` alone does NOT). Afterward delete stale tasks + create fresh.
cd <ARTEX_PROJECT_DIR> && docker compose down && docker compose up -d
sleep 10 && docker exec artex-artex-1 kill -3 1    # warm up agentcore (cold-start LLM-test fix)
```
