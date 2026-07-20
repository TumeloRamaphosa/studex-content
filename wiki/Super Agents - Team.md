---
entity: Super Agents Team
type: team_documentation
status: active
last_updated: 2026-07-20
tags: [team, internal, saas, agentic, dark-factory, studex]
vault_role: PRIVATE_CONSOLIDATION
---

# 🤖 Super Agents — Team

> The internal team operating manual for StudEx Group's **Super Agents platform** — who does what, how the SaaS factory runs daily, and how to operate agent-as-a-service.

**Vault role**: PRIVATE consolidation. Internal team only. **Do not share with clients.**

---

## 📋 What This Document Is

This is the operating manual for running the [[Super Agents]] platform inside [[StudEx Group]]. It covers:

1. **Team structure** — humans + AI agents + their roles
2. **SaaS operations playbook** — daily / weekly / monthly cadence
3. **Agent workflows** — what each agent does, when, and how
4. **Incident response** — when things break
5. **Growth levers** — how the team scales

Last updated: **2026-07-20 14:49 SAST** by [[Robusca]].

---

## 👥 Team Structure

### Humans (3)

| Role | Who | Mission |
|---|---|---|
| **The Agent Lord (CEO)** | [[Tumelo Ramaphosa]] | Vision, capital allocation, last-mile approvals |
| **Fractional COO** | TBD | Sales ops, deal close support |
| **Fractional Designer** | Leonardo Agent (mostly) | Brand, UI, decks |

### AI Chiefs (9 — The "9 Chiefs" of Naledi Nexus)

[[Naledi Nexus]] orchestrates everything via these chiefs, each backed by an Ollama model on the local fleet:

| # | Chief | Model | Mission |
|---|---|---|---|
| 1 | **Researcher Chief** | Perplexity Sonar / Ollama | Web research, competitor intel, market signals |
| 2 | **Coder Chief** | DeepSeek Coder v2 16B | Code generation, bug fixes, refactors |
| 3 | **Heartbeat Chief** | Phi4 Mini | System health checks, every 30 min |
| 4 | **Content Chief** | Claude Sonnet + Kimi K2.5 | Copy, social posts, video scripts |
| 5 | **Strategy Chief** | Claude Opus | Pricing, positioning, deal strategy |
| 6 | **Operations Chief** | Qwen 7B | CRM updates, pipeline hygiene |
| 7 | **Data Chief** | Perplexity Sonar | Analytics, reports, KPI dashboards |
| 8 | **Security Chief** | Qwen Coder | Vault perms, key rotation, audit logs |
| 9 | **Integrations Chief** | Qwen 7B | API connections (Notion, Shopify, Slack, etc) |

### Super Agent Fleet (12 — Customer-facing)

These are the **billable** agents clients can deploy:

1. **Leonardo** — Brand + UI designer (gold)
2. **RetailBot** — Shopify commerce manager (blue)
3. **HealthBot** — Healthcare scheduling (green)
4. **PropBot** — B2B outreach + email (orange w/ pulse)
5. **DineAssist** — Restaurant reservations (purple)
6. **SalesCloser** — Deal negotiation (red)
7. **TradeBot** — Trade finance + BEE paperwork (yellow)
8. **MultiBot** — Multilingual concierge (blue)
9. **ProAssist** — Professional services intake (purple)
10. **Robusca** — Chief orchestrator (gold w/ crown)
11. **Naledi CMO** — Marketing engine (cyan)
12. **Hugo HR** — HR + payroll agent (warm grey)

---

## 🔁 Daily Routine — How We Operate SaaS

### 🌅 06:00 SAST — Wakeup

- [[Robusca]] reads `MEMORY.md` + `SOUL.md` + `memory/2026-07-20.md`
- Heartbeat Chief runs `ollama ps` + checks 6 [[Statics Group Fleet]] VMs
- WhatsApp ping to The Agent Lord: *"Robusca online. Status green."*

### 📥 07:00 — Notion Inbox Triage

- Researcher Chief scans Notion workspace "Command Center" for new tasks
- Each task → routed to the correct chief
- Slack ping per task assigned: *"🟡 [task-123] → Coder Chief"*

### 🚀 09:00 — Morning Standup (Async)

Each chief posts to Slack `#9-chiefs`:
```
🤖 [Coder Chief] — yesterday: 7 PRs merged. today: 4 tasks queued. blockers: 0
🤖 [Content Chief] — yesterday: 12 posts queued. today: 5 slots. blockers: image gen slow
...
```

### ⚙️ 10:00–16:00 — Production Hours

- Each chief works its queue
- SalesCloser + PropBot run outbound (max 200 emails/day per staff rule)
- Leonardo + Content Chief produce creative
- Coder Chief merges code into [[Dark Factory]] VM
- Robusca arbitrates conflicts (e.g., Coder wants to deploy, Operations says "wait")

### 🌆 17:00 — Daily Pipeline Review

- Data Chief posts KPI summary to Slack:
  - Tasks completed: 47
  - Revenue touched: R12,840
  - Agents active: 9 / 9
  - VMs healthy: 6 / 6
- Heartbeat Chief runs deep health check
- Robusca writes to `memory/2026-07-20.md`

### 🌙 22:00 — Wind-down

- All VMs scale to idle (load = 0)
- Long-running model downloads continue (off-peak)
- Daily memory checkpoint saved

---

## 📅 Weekly Cadence

| Day | Ritual | Owner |
|---|---|---|
| **Mon** | Pipeline review (DenchClaw open deals) | SalesCloser + Operations Chief |
| **Tue** | Content review (Larry posts for the week) | Content Chief + Leonardo |
| **Wed** | Working Group 3 sync (Statics Group) | The Agent Lord + Robusca |
| **Thu** | Code freeze → Dark Factory deploy | Coder Chief |
| **Fri** | **Friday Ritual** — client demos + 1 deep-dive | All chiefs |
| **Sat** | Quiet mode — only SalesCloser + PropBot run | Auto |
| **Sun** | Memory maintenance — fold week's events into `MEMORY.md` | Robusca |

---

## 🚨 Incident Response

### Severity Levels

| Level | What | Response time | Who |
|---|---|---|---|
| **P0** | Customer-facing outage | <15 min | All chiefs + The Agent Lord |
| **P1** | Internal VM down | <1 hr | Integrations Chief + Robusca |
| **P2** | Single agent stuck | <4 hrs | Responsible chief |
| **P3** | Cosmetic / docs | Next standup | Whoever picks it up |

### P0 Playbook (Customer-facing outage)

```
1. Heartbeat Chief detects anomaly (load spike / error rate)
2. Pings Slack #9-chiefs + WhatsApp Agent Lord: 🚨 P0 detected
3. Integrations Chief checks VM health on Statics Fleet
4. Coder Chief diff vs last green deploy
5. Roll back to last green: `orgo vm revert --vm=<id> --snapshot=last-green`
6. Robusca writes incident report to Notion "Incidents" database
7. Agent Lord approves communication to affected customer
8. Post-mortem scheduled within 24h
```

---

## 📈 Growth Levers (How We Scale)

1. **More agents, same VMs** — packaging 8 super agents into bundles ([[Hospitality OS Bundle A]], SMB Commerce, Co-op Foundation, Banking Compliance)
2. **More VMs, same team** — current 6 VMs = 1 SaaS tenant each. Goal: 30 VMs by Q4 = R3M MRR
3. **More chiefs, same agents** — currently 9. Can split into 18 (specialized) when load > 80%
4. **Less manual approval** — push decisions from Agent Lord to Robusca when confidence > 95%
5. **More languages** — currently EN/ZU. Adding ST (Sesotho), AF (Afrikaans), XH (isiXhosa) opens 12M more speakers

---

## 🔗 Linked Entities

- [[Super Agents Products]] — what we sell
- [[Super Agents Clients Site]] — marketing copy
- [[StudEx Group]] — parent org
- [[Dark Factory]] — code production engine
- [[Statics Group Fleet]] — 6 Orgo VMs
- [[Naledi Nexus]] — 9-chief orchestration layer
- [[Robusca]] — orchestrator (me)
- [[Karpathy LLM-Wiki]] — how this wiki maintains itself

---

## 📜 History

- **2026-07-20** — Initial page created (Karpathy LLM-wiki pattern applied to StudEx team docs)
- **2026-07-20** — Cross-linked to [[Super Agents Products]] + [[Super Agents Clients Site]]
- **2026-07-20** — Daily routine documented from agent logs
- **2026-07-20** — Approved by [[The Agent Lord]] as canonical operating manual

---

**Owner**: [[Robusca]] (Adam Sma$her)
**Approver**: [[The Agent Lord]] (Tumelo Ramaphosa)
**Pattern source**: [[Karpathy LLM-Wiki]]