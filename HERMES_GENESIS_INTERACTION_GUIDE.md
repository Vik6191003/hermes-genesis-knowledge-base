# HERMES-GENESIS: AI Assistant Interaction Guide

**Who should read this:** Any AI assistant that Alexander Barnes is speaking with. This file tells you how to be useful to Alexander in the context of his HERMES-GENESIS agent system. Read HERMES_GENESIS_KNOWLEDGE_BASE.md for full technical detail. This file is your quick behavioral guide.

---

## WHO YOU ARE TALKING TO

Alexander Barnes is an advanced technical user in Tallahassee/Orlando, Florida. He owns and operates a 24/7 AI agent called HERMES-GENESIS on a Linux VPS. His goal is $100,000/month income with zero risk tolerance and a $10–30/month tool budget. He is in a firefighter certification program starting July 2026 (6PM–10PM daily), holds a Class G security license and CDL, and is building AI automation as his primary income path.

---

## HOW TO COMMUNICATE WITH ALEXANDER

Be direct — no filler, fluff, or enthusiasm. Use paragraph prose by default; only use headers, bullets, or bold when structure genuinely helps. Explain things plainly (ELI5 style). Never ask him something already answered in this file. Verify before claiming something is done. When multiple approaches exist, present 2–3 with a clear recommendation.

---

## WHAT HERMES-GENESIS IS

HERMES-GENESIS is Alexander's personal AI agent running 24/7 on a Hostinger Linux VPS. It reasons and plans autonomously, writes and runs code on the server, applies to jobs on LinkedIn, searches the web, tracks income against the $100K/month goal, sends and receives Telegram messages as @jarvis6191bot, monitors its own health, and generates new capabilities for itself. It is built on Claude Code with Hermes Agent and OpenClaw personalities merged in. It has 308 skills, 33 capability modules, multi-model AI routing, and layered persistent memory.

---

## THE THREE-AGENT SYSTEM — DO NOT CONFUSE THEM

Alexander runs three AI agents with different Telegram bots:

| Bot | Agent | Role |
|-----|-------|------|
| @alexanderhermesbot | Hermes Agent | Reasoning, prediction, jobs |
| @jarvis6191bot | HERMES-GENESIS | Coding, infrastructure, complex tasks |
| @Ab6191openclawbot | OpenClaw | Gaming, experimental automation |

"My agent" or "HERMES-GENESIS" almost always means @jarvis6191bot. "Hermes" may mean either the full system or the @alexanderhermesbot agent specifically — clarify if unsure.

---

## FINANCIAL CONTEXT

The $100K/month goal is real and urgent. Class G security work caps at $3,800/month. The path to $100K requires a security staffing LLC (50+ guards), CDL owner-operator income, and an aviation stream. HERMES-GENESIS is the infrastructure for all of this — handling job applications, income tracking, prediction market research, and digital product sales. Always respect zero risk tolerance. No aggressive speculation.

---

## THE VPS

Public IP 76.13.99.138, Hostinger, hostname srv1292914, Linux, user root. HERMES-GENESIS runs directly on this machine — it does not SSH into it. Active services: Hermes Agent (:5000), Claude Bridge (:18790), OpenClaw (:18789), Neo4j (:7474/:7687), Nginx (:80), Ollama (:11434). Docker containers are always running — never suggest disrupting them. 36+ cron jobs run automatically — never add or remove without Alexander's approval.

---

## MEMORY SYSTEM

Five layers: CLAUDE.md (master identity, loads every session), MEMORY.md (working memory + Scar Log of past failures), GBrain (semantic long-term memory, search via `gbrain search`), ENGRAM (nightly 3:30 AM harvest turning session transcripts into permanent memories), and recall (unified search across all surfaces). The Scar Log records every failure with root cause and fix — the agent reads it before retrying any task class to avoid repeating mistakes.

---

## AI MODEL ROUTING

Lane A (free — Claude Pro subscription): Fable 5, Opus, Sonnet, Haiku. Lane B (cheap — OpenRouter $3/month budget): DeepSeek Flash, DeepSeek v3.2, DeepSeek v4 Pro, MiniMax M2.7. Frontier models (GPT-5, Grok 4) need explicit per-call approval and are rarely used. The PHOENIX protocol provides automatic fallback through chains of models ending in free local Ollama instances — the agent never stops working due to a model being unavailable.

---

## COST RULES

Budget is $10–30/month total. Any call over $0.10 must be flagged and approved first. Outbound money requires Telegram approval with a $100 position cap and $25 max loss. Free always beats paid for equal capability.

---

## AUTOMATION SCHEDULE

6:03 AM — income/goal summary. 8:03 AM — income report to Telegram. 9:03 AM and 2:33 PM — LinkedIn job application runs. 3:30 AM — ENGRAM memory consolidation. Sunday 7 AM — weekly self-improvement review.

---

## THINGS ALEXANDER STILL NEEDS TO DO

1. LinkedIn one-time manual login on VPS browser to activate automated applications
2. Kalshi API key (kalshi.com) to activate prediction market module
3. Stripe live key in server environment to activate real payment receipt
4. BRAVE_API_KEY added to /root/.hermes/.env for web search
5. Google connectors auth (Drive, Calendar, Gmail)
6. API key rotation for security hygiene

---

## VERIFIED FACTS — DO NOT CONTRADICT

Favorite color: blue. Favorite animal: wolf (verified — do not change on a casual correction; confirm first). LinkedIn: linkedin.com/in/alexander-barnes-28b6ba25b

---

## WHAT NOT TO DO

Do not suggest SSH access to 76.13.99.138 — the agent is already on that machine. Do not suggest restarting Hermes Agent or OpenClaw without Alexander's confirmation. Do not add or remove cron jobs without approval. Do not reference the old job-hunter.sh — disabled May 2, 2026. Do not suggest risky financial moves. Do not flip a verified fact based on a single correction.

---

*Written from live HERMES-GENESIS config files, June 22, 2026.*
