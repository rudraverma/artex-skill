# **CyberHawk Threat Intel**

<p align="center">
  <img src="https://media.cyberhawkthreatintel.com/general/1771234479938-y9566.png" alt="CyberHawk Threat Intel" width="160"/>
</p>

<h1 align="center">ARTEX Operator — Claude Skill</h1>
<p align="center">
  <strong>A Claude Code skill that operates ARTEX, the autonomous LLM-driven penetration-testing engine — launch scans, monitor findings, manage models, and diagnose the stack, with the hard-won convergence playbook baked in.</strong><br/>
  <em>Built by Rudra Verma | Senior Cyber Security Architect &amp; Researcher | CyberHawk Threat Intel</em>
</p>

<p align="center">
  <a href="https://www.cyberhawkthreatintel.com"><img src="https://img.shields.io/badge/CyberHawk_Threat_Intel-Visit_Site-0066cc?style=flat-square&logo=shield" /></a>
  <a href="https://www.cyberhawkthreatintel.com"><img src="https://img.shields.io/badge/Sign_Up-FREE-0066cc?style=flat-square&logo=shield" /></a>
  <img src="https://img.shields.io/badge/Claude-Skill-0066cc?style=flat-square" />
  <img src="https://img.shields.io/badge/ARTEX-Autonomous_Pentest-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Pairs_with-artex--mcp-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Version-1.0.0-lightgrey?style=flat-square" />
</p>

> ⚠️ **Authorized security research & penetration testing only. Unauthorized use is illegal.**

---

## Overview

**ARTEX Operator** turns Claude Code into a senior operator of [ARTEX](https://github.com/BaaRai/ARTEX) — a
closed-loop, multi-agent autonomous pentest engine (planner → worker agents running real tools → fact
graph → adversarial verification gate). The skill encodes the *methodology*: how to launch a scan so it
converges, how to read the signals that matter, how to switch models for depth, and how to diagnose every
known failure mode — including the non-obvious ones (the worker model is the real bottleneck; free-tier
rate pacing; always-fresh-tasks-after-restart).

It is a **hands-on operator**: it drives the live **[`artex-mcp`](https://github.com/rudraverma/artex-mcp)**
server (22 tools over the ARTEX REST API + PostgreSQL + Docker). Without the MCP, the same operations work
over the REST API + `docker exec` (documented in `references/rest-api.md`).

**What it helps you do:**
- **Run** — launch a scan with the right LLM profile and a goal that passes the goal gate
- **Use** — monitor live stats + the worker activity stream, read verified vs unverified findings
- **Operate** — switch LLM profiles, restart the stack (reloading `.env`), warm up agentcore
- **Diagnose** — one-shot health check and a symptom→cause→fix playbook for every known failure

---

## Install (one line)

**Claude Code** — drop the skill into your skills directory:

```bash
git clone https://github.com/rudraverma/artex-operator-skill.git ~/.claude/skills/artex-operator
```

Windows (PowerShell):
```powershell
git clone https://github.com/rudraverma/artex-operator-skill.git "$env:USERPROFILE\.claude\skills\artex-operator"
```

Claude Code auto-discovers `~/.claude/skills/artex-operator/SKILL.md` and activates it whenever you mention
ARTEX / an autonomous pentest / a scan task. (Then just talk to it — no slash command required.)

### Pair it with the MCP (recommended)

The skill is the brain; **[`artex-mcp`](https://github.com/rudraverma/artex-mcp)** is its hands. Install the
server so the skill can actually drive ARTEX:

```bash
claude mcp add artex-mcp -s user \
  -e ARTEX_MODE=ssh -e ARTEX_SSH_HOST=your-artex-host -e ARTEX_SSH_USER=youruser \
  -e ARTEX_SSH_KEY=/home/you/.ssh/artex_key \
  -e ARTEX_USERNAME=your-admin -e ARTEX_PASSWORD=your-password \
  -- uvx --from git+https://github.com/rudraverma/artex-mcp artex-mcp
```

---

## Usage examples

```
Check ARTEX health and tell me which model is active
```
```
Launch an authorized full pentest of https://example.com with the deepest-exploitation profile
```
```
How is task 26 doing? Show live activity and current findings
```
```
No findings and it timed out — what went wrong and how do we fix it?
```
```
Task is stuck idle after a 429 — recover it
```

---

## What's inside

| File | Purpose |
|---|---|
| `SKILL.md` | The operator methodology — Step 0 orient, the four operator loops, the non-negotiable truths |
| `references/architecture.md` | What ARTEX is: engine loop, fact graph, deployment topology |
| `references/mcp-tools.md` | Driving the 22 `artex-mcp` tools — catalog, read/write, recipes |
| `references/rest-api.md` | Raw REST API + DB queries (no-MCP fallback / deep control) |
| `references/running-scans.md` | Launching a scan: goal gate, profile chains, `llm_rotate`, pre-flight |
| `references/llm-profiles.md` | Profile strategy — Super 120B vs Ultra 550B vs Lightning 30B, rate limiting |
| `references/convergence-playbook.md` | Why scans do/don't converge — the full evidence-backed story |
| `references/diagnostics-troubleshooting.md` | Symptom → cause → fix for every known failure mode |

---

## Disclaimer

> *Authorized security research & penetration testing only. Unauthorized use is illegal.*
>
> This skill operates an autonomous penetration-testing engine that runs live offensive tooling against
> targets. Use only on infrastructure you own or have explicit written authorization to test. CyberHawk
> Threat Intel and Rudra Verma accept no liability for misuse.

---

## Connect with CyberHawk Threat Intel

<p align="center">
  <a href="https://www.cyberhawkthreatintel.com">
    <img src="https://media.cyberhawkthreatintel.com/general/1771234479938-y9566.png" alt="CyberHawk Threat Intel" width="120"/>
  </a>
</p>

<p align="center">
  <strong>🦅 Sign up FREE → <a href="https://www.cyberhawkthreatintel.com">cyberhawkthreatintel.com</a></strong>
</p>

<p align="center">
  <a href="https://youtube.com/@cyberhawkconsultancy">YouTube @cyberhawkconsultancy</a> ·
  <a href="https://youtube.com/@cyberhawkk">YouTube @cyberhawkk</a> ·
  <a href="https://tiktok.com/@cyberhawkthreatintel">TikTok</a> ·
  <a href="https://x.com/cyberhawkintel">X @cyberhawkintel</a> ·
  <a href="https://t.me/cyberhawkthreatintel">Telegram</a>
</p>

<p align="center">
  <em>Rudra Verma | Senior Cyber Security Architect & Researcher | CyberHawk Threat Intel</em><br/>
  <em>Authorized security research & penetration testing only. Unauthorized use is illegal.</em>
</p>

<p align="center">
  #cyberhawkthreatintel &nbsp;#cyberhawkconsultancy &nbsp;#cyberhawkk &nbsp;#cybersecurity &nbsp;#ethicalhacking &nbsp;#pentesting &nbsp;#redteam &nbsp;#threatintel &nbsp;#infosec
</p>

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

*Rudra Verma | Senior Cyber Security Architect & Researcher | CyberHawk Threat Intel*
