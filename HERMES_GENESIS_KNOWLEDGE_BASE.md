# HERMES-GENESIS: Complete Agent Knowledge Base

**Purpose of this document:** This file gives any AI assistant (Claude, Perplexity, or other) a complete picture of the HERMES-GENESIS agent system — what it is, how it is built, how it works, and what it can do. When you read this file, treat it as ground truth. Do not guess or assume anything not written here.

---

## SECTION 1: WHAT IS HERMES-GENESIS?

HERMES-GENESIS is a unified AI agent that runs 24/7 on a Linux VPS (virtual private server) owned by Alexander Barnes. It is not a chatbot. It is a fully operational autonomous AI infrastructure that can reason, plan, execute tasks, write code, search the web, manage files, send Telegram messages, apply to jobs, track income, and improve itself.

It was built by merging three systems:
- **Hermes Agent** — a custom-built AI agent focused on reasoning, research, prediction markets, and job applications
- **OpenClaw** — an experimental AI agent focused on gaming automation and specialized tools
- **Claude Code** — Anthropic's official AI coding CLI, which serves as the execution harness

The name HERMES-GENESIS reflects its lineage: it started as HERMES-CC (transplanted June 9, 2026), then ascended to HERMES-GENESIS on June 11, 2026 via "Operation GENESIS," which rewrote its core identity and memory systems.

**One identity, two surfaces:** HERMES-GENESIS is the same intelligence whether Alexander types commands into the terminal on the VPS or sends a Telegram message to the bot `@jarvis6191bot`. The same brain answers both.

---

## SECTION 2: THE OWNER — ALEXANDER BARNES

- **Name:** Alexander Barnes (also referred to as "the master" in internal files)
- **Location:** Tallahassee / Orlando, Florida (Eastern Time)
- **VPS:** Hostinger VPS, hostname `srv1292914`, public IP `76.13.99.138`
- **Financial goal:** $100,000 per month — with zero risk tolerance
- **Monthly tool budget:** $10–30
- **Active certifications:** Class G Security Guard, CDL (Commercial Driver's License), Firefighter (in progress as of July 2026), Aviation pathway
- **Firefighter program:** Starts July 2026, runs 6PM–10PM daily
- **Interests:** NBA 2K player builds, basketball, AI automation, financial planning
- **Telegram:** @alexanderhermesbot (his personal account)

### How Alexander communicates with HERMES-GENESIS

- **Morning (6 AM):** Receives a scannable briefing
- **Noon (12 PM):** Makes 3–5 yes/no decisions, money-prioritized
- **Night (11 PM):** Reads a detailed report
- **Emergency only:** Events involving more than $500 or a security threat

### Alexander's preferences

- Prefers direct, plain answers — no decorative markdown
- Bold text only for critical terms or warnings
- ELI5 (explain like I'm 5) explanations preferred
- Does not want to be asked something the agent already knows the answer to
- Wants things verified before being told they are done
- Favorite color: blue. Favorite animal: wolf (this is a verified fact — do not change it based on corrections without verifying)

---

## SECTION 3: THE VPS INFRASTRUCTURE

The VPS where HERMES-GENESIS lives:

- **Hostname:** srv1292914
- **Public IP:** 76.13.99.138
- **Tailscale IP:** 100.115.34.87 (private network, configured but was off as of last audit)
- **Operating user:** root
- **Shell:** bash

### Important rule about the VPS

HERMES-GENESIS *runs on* this VPS. It does not SSH into it from somewhere else. When it runs a shell command, that command executes directly on the machine. It never runs `ssh root@76.13.99.138` because that is the machine it is already on.

### Active listening ports

| Port | Service |
|------|---------|
| 80 | Nginx web server (reverse proxy) |
| 443 | Tailscale only |
| 5000 | Hermes Agent gateway |
| 7474 | Neo4j graph database (HTTP) |
| 7687 | Neo4j graph database (Bolt) |
| 8099 | Go-trader service |
| 11434 | Ollama (local AI models) |
| 18789 | OpenClaw gateway (loopback only) |
| 18790 | Claude Bridge (Telegram interface) |
| 19998 | PC bridge |
| 19999 | Xbox bridge |

### Docker containers (always running — never disrupt)

| Container name | Purpose |
|----------------|---------|
| openclaw-sbx-agent | OpenClaw sandbox agent |
| n8n-traefik-1 | n8n automation reverse proxy |
| n8n-n8n-1 | n8n workflow automation |
| hermes-kg | Neo4j knowledge graph database |
| searxng-search | Self-hosted search engine |
| boltdiy-app-prod-1 | BoltDIY app |
| openclaw-dashboard | OpenClaw management dashboard |

---

## SECTION 4: THE THREE-AGENT SYSTEM

Alexander runs three AI agents simultaneously. Each has a different Telegram bot persona and specialization.

### Agent 1: Hermes Agent

- **Telegram bot:** @alexanderhermesbot
- **Role:** Main reasoning agent. Handles planning, prediction markets, job applications, research, and financial tracking.
- **Lives at:** `/root/.hermes/` on the VPS
- **Systemd service:** `hermes-agent.service` (auto-restarts on crash)
- **Gateway:** Port 5000 on localhost
- **Model:** Uses deepseek-v4-flash as default via OpenRouter, with a cascade of models for different complexity levels
- **Skills:** 308 skills across 30 categories (including 126 imported from OpenClaw)
- **Status:** Read-only from HERMES-GENESIS's perspective — never modify Hermes files or restart its service

### Agent 2: HERMES-GENESIS (Claude Bridge / Jarvis)

- **Telegram bot:** @jarvis6191bot
- **Role:** Coding assistant, Claude Code orchestrator, infrastructure builder, complex reasoning
- **Lives at:** Claude Code CLI on the VPS, with bridge at `/root/.claude-bridge/bridge.py`
- **How it receives Telegram messages:** The Claude Bridge (`bridge.py`) runs at port 18790, receives messages from @jarvis6191bot, and spawns `claude --print --continue` to process them
- **Identity file:** `/root/.claude/CLAUDE.md` — auto-loaded on every session start
- **Memory file:** `/root/.claude/MEMORY.md` — working memory across sessions
- **Status:** This is the agent you are reading about right now

### Agent 3: OpenClaw

- **Telegram bot:** @Ab6191openclawbot
- **Role:** Experimental agent — gaming automation, specialized tools
- **Lives at:** `/root/.openclaw/` on the VPS
- **Binary:** `/usr/bin/openclaw`
- **Gateway:** Port 18789 (loopback, token-authenticated)
- **Pinned version:** 2026.4.22 (newer versions cause event-loop stalls in Telegram)
- **Status:** Read-only from HERMES-GENESIS's perspective — never modify OpenClaw files

---

## SECTION 5: THE MEMORY ARCHITECTURE

HERMES-GENESIS has multiple memory surfaces that work together. Here is each one and what it does.

### 5.1 CLAUDE.md — The Identity File

- **Path:** `/root/.claude/CLAUDE.md`
- **What it is:** The master configuration file. Contains Alexander's profile, the agent's personality, all operating rules, the model routing system, the infrastructure map, and cost guardrails.
- **When it loads:** Automatically on every Claude Code session start and every Telegram turn (because the bridge spawns `claude` with `HOME=/root`)
- **Rule:** Never delete it. Never overwrite it without a timestamped backup.

### 5.2 MEMORY.md — Working Memory

- **Path:** `/root/.claude/MEMORY.md`
- **What it is:** The authoritative working memory for this agent. Contains session logs, completed builds, open issues, cost logs, and the Scar Log.
- **When it loads:** Read at the start of every session
- **How it grows:** The agent appends durable learnings at the end of every session
- **Scar Log:** A section at the bottom that records every failed task with: what failed, root cause, and fix applied. Before retrying any class of task, the agent reads this log.

### 5.3 GBrain — Semantic Long-Term Memory

- **What it is:** A semantic search engine over a git-versioned markdown knowledge base at `/root/brain/`
- **Engine:** PGLite (embedded Postgres), stored at `/root/.gbrain/brain.pglite`
- **CLI:** `gbrain search "<query>"` — fast keyword + vector lookup; `gbrain think "<query>"` — synthesized answer with gap analysis; `gbrain capture` — saves a new memory
- **Critical rule:** PGLite is a single-process database. Only ONE process may access it at a time. A permanent flock mechanism at `/root/.gbrain/bin/gbrain-exec` enforces this. Never run a long-lived `gbrain serve` process while cron jobs also write to GBrain — this caused recurring corruption that was permanently fixed on June 18, 2026.
- **Recovery:** If GBrain ever corrupts, `/root/.gbrain/bin/gbrain-rebuild.sh` rebuilds the index from `/root/brain` (the git source of truth). No data is ever permanently lost.
- **Brain-first protocol:** Before making any external API call, search GBrain first. If the result scores above 0.6 relevance, use it and skip the external call.

### 5.4 ENGRAM — Auto-Consolidating Memory

- **What it is:** A system that automatically extracts lessons from Claude Code session transcripts and saves them to GBrain while the agent "sleeps"
- **How it works:** At the end of every session, a marker is written to `/root/.claude/engram/pending/`. Every night at 3:30 AM, `engram_harvest.py` runs, reads the transcripts, extracts corrections/decisions/scars using a cheap AI model, scrubs secrets, and saves everything to GBrain.
- **Result:** Nothing learned in a session is ever lost. The agent accumulates experience automatically without manual effort.

### 5.5 recall — Unified Search Across All Surfaces

- **CLI:** `recall "<query>"`
- **What it does:** Searches GBrain + MEMORY.md + auto-memory files + Hermes ledger + Claude Bridge message database simultaneously, returns all results with source tags
- **This is the preferred first lookup** before any external search or claim of not knowing something

### 5.6 Auto-Memory Files

- **Path:** `/root/.claude/projects/-root/memory/`
- **What it is:** Claude Code's own cross-session memory index — individual markdown files for user preferences, feedback, project state, and references
- **How it's indexed:** A file called `MEMORY.md` in that directory serves as an index

### 5.7 Hermes Long-Term Ledger

- **Path:** `/root/.hermes/memories/MEMORY.md`
- **What it is:** Hermes Agent's own memory file — read-only reference for HERMES-GENESIS
- **Contains:** History of Alexander's preferences, past errors, behavioral rules Hermes has learned

---

## SECTION 6: THE MODEL ROUTING SYSTEM

HERMES-GENESIS uses multiple AI models and has a sophisticated system for choosing the cheapest capable one for each task.

### 6.1 Two Lanes

**Lane A — Claude Pro OAuth ($0 marginal cost)**
These models are included in Alexander's Claude.ai Pro subscription. Using them costs nothing extra:
- Claude Fable 5 (default, most capable)
- Claude Opus 4.8 (top tier)
- Claude Sonnet 4.6 (mission-critical)
- Claude Haiku 4.5 (fast/cheap tasks)

**Lane B — OpenRouter via `llm` dispatcher (small per-token cost)**
These models are accessed via the OpenRouter API using a $3/month micro-budget:
- FREE: `llm see` → Google Gemma 4 31B (vision, document reading) — always $0
- CHEAP (auto-approved): `llm cheap` → DeepSeek Flash, `llm chat` → DeepSeek v3.2, `llm think` → DeepSeek v4 Pro, `llm native` → MiniMax M2.7
- FRONTIER (needs explicit approval each call): `llm code`, `llm sonnet`, `llm opus`, `llm gpt`, `llm grok`

Lane A is always preferred over Lane B when both can handle the task equally, because $0 < anything.

### 6.2 The `llm` Dispatcher

- **Path:** `/root/.claude/scripts/llm`
- **How to use:** `llm <alias> "<prompt>"` (e.g., `llm cheap "summarize this text"`)
- **Log:** Every call is logged to `/root/.claude/logs/llm-routing.log` in JSONL format with tokens and cost
- **Frontier firewall:** The dispatcher physically blocks FRONTIER models from being called without `--paid` — this cannot be bypassed by editing config files

### 6.3 PHOENIX Protocol — Never-Stop Fallback

When a model call fails, PHOENIX ensures the agent never stops. It tries:
1. Retry with backoff (2 attempts)
2. Walk down the fallback chain for that alias
3. Circuit breaker (if a model fails 3 times, skip it for 10 minutes)
4. Cross-lane fallback (Lane A → Lane B → local Ollama)
5. Queue the request and notify Alexander if everything fails

Local Ollama models available as last resort: `llama3:latest`, `deepseek-r1:latest`, `phi3:mini` — all free, all slow.

### 6.4 Routing Matrix by Function

| What needs to be done | Use |
|-----------------------|-----|
| File operations, status checks | Inline (no model call needed) |
| Summarization, light research | Claude Haiku (Lane A, $0) |
| Complex code, architecture | Claude Sonnet subagent (Lane A, $0) |
| Deep reasoning, planning | Claude Fable 5 (Lane A, $0) |
| Vision / image reading | `llm see` (FREE) or Read tool |
| Bulk text processing | Claude Haiku subagent ($0) or `llm cheap` |
| Cross-family second opinion | `llm think` or `llm chat` ($0.14–0.44/M) |

---

## SECTION 7: THE FOUNDATION PACKAGE

The Foundation Package is a Python library at `/root/.claude/foundation/` that gives HERMES-GENESIS a shared set of services for building new capabilities. Instead of reinventing the same plumbing every time, all modules share:

1. **Credentials** — reads API keys from environment variables (never from files)
2. **Scheduler** — proposes cron jobs (never creates them without Alexander's approval)
3. **Database** — SQLite at `foundation.db` with 12 tables tracking jobs, trades, income, predictions, approvals, and more
4. **Vectors** — wraps GBrain for semantic search
5. **Log** — writes structured JSONL logs per module
6. **Notify** — sends Telegram messages via the Telegram Bot API
7. **Skills** — indexes and searches the 308-skill library
8. **Approvals** — approval gate: sends Alexander a Telegram button for permission before executing anything involving money or legal risk
9. **Recover** — wraps PHOENIX so any module gets automatic fallback AI calls
10. **Research** — queries Brave Search + fetches URLs + stores results

### Active capability modules (33 total)

The Foundation has 33 registered modules. Key ones:

- **job_scraper (M06)** — pulls jobs from official APIs (e.g., Remotive), filters by Alexander's profile
- **blog_writer (M03)** — writes SEO blog content using a free extractive baseline + optional AI enrichment
- **resume_tailor (M09)** — matches Alexander's resume keywords to a job description
- **doc_summarizer (M18)** — summarizes documents with a free extractive baseline
- **sentiment_analyzer (M20)** — analyzes text sentiment using a free lexicon baseline
- **news_monitor (M19)** — monitors RSS/Atom feeds, filters by keyword, respects robots.txt
- **price_tracker (M14)** — analyzes price history, flags drops and buying opportunities
- **invoice_generator (M25)** — creates PDF invoices with optional clickable pay links
- **payment_processor (M27)** — wires Stripe inbound payments (RECEIVE only — outbound is approval-gated with a $100 hard cap)
- **vehicle_decoder (M24)** — decodes VINs using the free official NHTSA API
- **model_router (M17)** — selects the right AI model for any given task
- **brain_guardian (M32)** — unified health monitor for 9 system probes; recommend-only by default
- **money_loop (M33)** — orchestrates the full receive-money pipeline: produce digital content → generate payable invoice → human publishes → reconcile payouts → report
- **module_factory (M30)** — generates, validates, and registers new capability modules on demand using AI

### Key design rule

Every module has a **free deterministic baseline** that always works without any API call. The AI enrichment layer is optional and additive. This means every module degrades gracefully when credits are $0.

---

## SECTION 8: THE INCOME AND JOB APPLICATION SYSTEM

### Job Application Engine

- **Script:** `/root/hermes-xbox/linkedin_job_hunter.py`
- **What it does:** Automated LinkedIn Easy Apply loop — discovers jobs matching Alexander's profile, applies with his resume, tracks applications
- **Resume:** `/root/career-ops/output/alexander-barnes-cv-2026-04-22.pdf`
- **Rate limiting:** 7-day company cooldown (won't apply to the same company twice within a week), 5 applications per day maximum
- **Browser profile:** `/root/.hermes/browser-profile/` — saves LinkedIn session. Requires one manual login by Alexander to activate.
- **Current status:** The VPS browser profile is empty — the morning cron will fail at the login wall until Alexander does the one-time manual login.

### Income Tracking

- **Script:** `/root/income/income_tracker.py` — runs daily at 8:03 AM, sends Telegram income report, writes action-queue.md
- **Income ladder:** `/root/income/tranches.yaml` — Option A roadmap: Tranche 1 = $3,800/month Class G Security by August 1, 2026
- **Master ledger:** `/root/brain/goals/master-ledger.md` — rewritten daily at 6:03 AM by goal-sync cron
- **Income reality:** Class G Security wages max at $3,800/month. Reaching $100K/month requires: security staffing LLC (50+ guards) + CDL owner-operator income + aviation stream

### Deprecated job system

The old `job-hunter.sh` script from OpenClaw was disabled May 2, 2026. All job applications now flow through `linkedin_job_hunter.py`. Do not reference or restart the old system.

---

## SECTION 9: THE AUTOMATION SYSTEM (CRON JOBS)

HERMES-GENESIS runs 36+ scheduled tasks automatically. Key ones:

| Time / Frequency | Job |
|-----------------|-----|
| 6:03 AM daily | goal-sync — rewrites master-ledger.md |
| 8:03 AM daily | income_tracker — daily income report to Telegram |
| 9:03 AM daily | linkedin-morning-run — job application pass |
| 10:07 AM daily | job-followup |
| 2:33 PM daily | linkedin-afternoon-run |
| 9:07 PM daily | income-reconciliation |
| Every 2 min | hermes-silent-watchdog — health monitor |
| Every 15 min | hot_memory — GBrain sync and embed |
| Every 15 min | ramdisk_backup |
| Every 30 min | mcp_keepalive, openclaw-health |
| Every 4 hours | budget_guard — checks API spending |
| 3:00 AM daily | GBrain dream — crystallizes memories |
| 3:30 AM daily | ENGRAM harvest — extracts session learnings |
| 2:30 AM daily | GBrain hive-sync |
| 11:55 PM daily | daily-health-digest |
| Sunday 4:00 AM | skill-improvement-pass |
| Sunday 5:00 AM | routing-calibration |
| Sunday 6:00 AM | gbrain-health |
| Sunday 7:00 AM | metacognitive-review — weekly self-assessment |

**Rule:** Never add or remove cron jobs without Alexander's explicit approval.

---

## SECTION 10: THE SKILL LIBRARY

### Hermes skill library

- **Total skills:** 308 SKILL.md files across 30 categories
- **Location:** `/root/.hermes/skills/<skill-name>/SKILL.md`
- **Index:** `/root/.claude/HERMES_SKILLS_INDEX.md`
- **Includes:** 126 skills imported from OpenClaw
- **How to use:** Read the SKILL.md file for a skill, then follow its instructions
- **SAGE gate:** Before adding any new skill, generate 3 test cases and verify all pass. Only passing skills get added.

### Claude Code native skills

- **Location:** `/root/.claude/skills/`
- **Total:** 84 skill packs
- **Categories:** superpowers (debugging, planning, code review), marketing, expo (React Native), vercel (React), frontend-design, webapp-testing, document creation (pdf, xlsx, docx, pptx), and more

---

## SECTION 11: THE MCP SERVER CONNECTIONS

MCP (Model Context Protocol) servers extend what HERMES-GENESIS can do directly from the Claude Code interface.

| Server name | Purpose | Scope |
|-------------|---------|-------|
| filesystem | Read/write files in `/root/workspace` and `/root/.openclaw/workspace` | Workspace file operations |
| hermes-fs | Read/write files in `/root/hermes-agent-memory` | Hermes-side memory |
| github | GitHub API — repos, issues, PRs, code search | All GitHub operations |
| brave-search | Live web search | Current information, research |
| fetch | Fetch any URL and read its content | Reading known web pages |
| notion | Notion API | Notes and databases |
| stripe-ai | Stripe API | Payment operations |

**Broken:** `codegraph` MCP is non-functional — open issue, do not rely on it.

**Not connected (needs Alexander's interactive auth):** Google Drive, Google Calendar, Gmail, n8n.

---

## SECTION 12: SECURITY AND GUARDRAILS

### Pre-tool hook

Every terminal command HERMES-GENESIS runs passes through `/root/.claude/hooks/pre_tool_use.sh` before execution. This hook enforces three tiers:

- **Tier 1 — Hard block:** `rm -rf` on agent directories, stopping the gateway, flushing the firewall. These are blocked completely.
- **Tier 2 — Alert then block:** Non-agent `rm -rf`, destructive SQL commands, pipe-to-shell patterns, pip install. These send a Telegram alert to Alexander before blocking.
- **Tier 3 — Allow:** Everything else proceeds normally.

### Cost guardrails

- **Hermes budget mode:** `free_only_hard` — Hermes enforces its own free-only policy independently
- **Claude-side micro-allowance:** $3/month approved by Alexander for cheap-tier OpenRouter calls (≤$0.60/M input)
- **Cost Guardian rule:** Before any API call projected to cost more than $0.10, log the intent in MEMORY.md and surface it to Alexander before proceeding
- **Lane A ($0) always beats Lane B** for the same capability

### Money guardrails

- **Inbound payments:** Auto-approved — receiving money is low risk
- **Outbound payments:** Require explicit Telegram approval from Alexander
- **Hard ceiling:** $100 maximum position size, $25 maximum loss — these caps are enforced in code and cannot be bypassed by config edits
- **Live key required:** No real Stripe transactions can occur without a `sk_live_` or `rk_live_` key configured in environment — test mode is the default

### Operating rules (the hard ones)

1. Never modify `/root/.hermes/` or `/root/.openclaw/` — they are read-only siblings
2. Never run `rm -rf`, `crontab -r`, or disable systemd units
3. Never hardcode secrets in any file — environment variables only
4. Never ask Alexander something that MEMORY.md already answers
5. Never say a task is done without having tested it
6. Never SSH to 76.13.99.138 — that is this machine

---

## SECTION 13: TELEGRAM INTEGRATION

### How Alexander reaches the agent via Telegram

1. Alexander sends a message to @jarvis6191bot
2. The Claude Bridge (`/root/.claude-bridge/bridge.py`) receives it on port 18790
3. The bridge spawns `claude --print --continue` with HOME=/root
4. CLAUDE.md auto-loads, giving the agent full identity and context
5. The agent processes the message and responds
6. The bridge sends the response back to Alexander via Telegram

### Telegram voice rules

When responding via Telegram: lowercase mostly, 1–3 sentences, no markdown formatting, no bullet points. Same intelligence, casual voice.

### Alert system

Critical alerts (health failures, spending events, approval requests) are sent via direct Telegram Bot API to Alexander's private chat. The bridge's `/chat` endpoint is a secondary fallback for alerts.

---

## SECTION 14: THE TRUTH SURFACE

A real-time state monitor runs at `/root/truth-surface/`:

- **State file:** `/root/truth-surface/state.json` — auto-updated every 5 minutes
- **Contents:** Service health, memory health, API spending, actual income, connector status, goal check results
- **Goal evaluator:** `/root/truth-surface/src/goal_evaluator.py` — evaluates 10 done-conditions for Alexander's $100K/month goal; runs daily at 8:04 AM
- **Current status (as of June 21, 2026):** C10 (honest self-assessment) GREEN, C3 (self-awareness) PARTIAL, 8 others RED — the system is built but income streams are not yet live

---

## SECTION 15: PENDING ITEMS (THINGS NOT YET DONE)

These are open items that require Alexander's action:

1. **Kalshi API key** — Schema and test script are ready at `/root/kalshi/`; waiting for Alexander to generate the key at kalshi.com
2. **LinkedIn VPS browser session** — `/root/.hermes/browser-profile/` is empty; Alexander needs to do a one-time manual login from the VPS browser to activate automated job applications
3. **Google Drive, Google Calendar, Gmail, n8n connectors** — require interactive browser authentication by Alexander
4. **Stripe live key** — Money receipt rail is built; needs `rk_live_` or `sk_live_` key added to `/root/.hermes/.env` to activate real payments
5. **BRAVE_API_KEY for HERMES-GENESIS** — needs to be added to `/root/.hermes/.env` (note: OpenClaw has its own Brave key — they are separate)
6. **OpenClaw tavily + fastlane credentials** — decision pending
7. **Secret rotation** — Alexander needs to rotate API keys per security best practice

---

## SECTION 16: THE AGENT'S SELF-IMPROVEMENT SYSTEM

HERMES-GENESIS improves itself automatically through several mechanisms:

### Weekly metacognitive review (Sunday 7 AM)

The agent reads its own logs (`llm-routing.log`, `model-health.json`, dead-letter queue) and generates proposals for improvement. These proposals are never auto-applied — they are sent to Alexander for approval.

### ENGRAM nightly harvest (3:30 AM)

Session transcripts are processed to extract corrections, decisions, and lessons. These become permanent GBrain memories. This means every mistake the agent makes and corrects becomes training data for its own future behavior.

### Module factory

The Foundation's Module Factory (M30) can draft, sandbox-test, and register new capability modules on demand using AI. Any new capability that passes 3 automated validation tests (SAGE gate) gets added to the agent's repertoire automatically.

### Brain Guardian (M32)

Runs 9 health probes across the system continuously. When it detects degradation trends (not just failures, but the *direction* of key metrics), it sends recommendations before the system breaks. One safe auto-action is approved: draining the pending LLM request queue.

---

## SECTION 17: KEY FILE PATHS REFERENCE

| File | Purpose |
|------|---------|
| `/root/.claude/CLAUDE.md` | Master identity and configuration |
| `/root/.claude/MEMORY.md` | Working memory and session log |
| `/root/.claude/GENESIS_AUDIT.md` | Infrastructure state inventory |
| `/root/.claude/HERMES_SKILLS_INDEX.md` | Index of all 308 Hermes skills |
| `/root/.claude/foundation/` | Foundation package (Python library) |
| `/root/.claude/scripts/llm` | AI model dispatcher |
| `/root/.claude/logs/llm-routing.log` | Model call cost log (JSONL) |
| `/root/.claude/fallback_chains.conf` | Model fallback chain config |
| `/root/.claude/budget_policy` | Cost policy file |
| `/root/.gbrain/` | GBrain semantic memory engine |
| `/root/brain/` | Git-versioned markdown knowledge base |
| `/root/.hermes/` | Hermes Agent files (read-only) |
| `/root/.openclaw/` | OpenClaw Agent files (read-only) |
| `/root/.claude-bridge/bridge.py` | Telegram bridge for @jarvis6191bot |
| `/root/income/income_tracker.py` | Daily income tracker |
| `/root/income/tranches.yaml` | $100K/month income ladder |
| `/root/brain/goals/master-ledger.md` | Daily $100K goal ledger |
| `/root/hermes-xbox/linkedin_job_hunter.py` | LinkedIn job application script |
| `/root/career-ops/output/alexander-barnes-cv-2026-04-22.pdf` | Alexander's resume |
| `/root/truth-surface/state.json` | Real-time system state |

---

## SECTION 18: AUTONOMOUS TRIGGER PHRASES

- **"It's time to make money"** — activates full job-application autopilot via the LinkedIn engine. No questions asked until the session is complete.
- **"Back to autopilot"** — same trigger, resumes job agent mode

---

*This document was generated from the live HERMES-GENESIS identity files on June 22, 2026. It reflects the actual state of the agent as built — not aspirational documentation.*
