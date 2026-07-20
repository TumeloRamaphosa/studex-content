---
entity: Super Agents Products
type: product_catalog
status: active
last_updated: 2026-07-20
tags: [products, catalog, saas, agents, vm, studex, super-agents]
vault_role: PRODUCT_KNOWLEDGE_BASE
---

# 🛒 Super Agents — Products

> The complete product catalog for StudEx Group's **Super Agents platform** — what we sell, how it's packaged, and the technical specs behind each offering.

**Vault role**: Product knowledge base. Powers [[Super Agents Clients Site]] (client-facing) and [[Super Agents Team]] (internal operations).

---

## 📋 Catalog Summary

StudEx Group packages its existing capabilities into **10 sellable hosted products**, delivered on dedicated customer VMs.

| Tier | # Products | Price (ZAR/mo) | Target |
|---|---|---|---|
| **Foundational runtimes** | 3 | R2,500 → R35,000+ | Developers + infra buyers |
| **Vertical turnkey agents** | 6 | R9,500 → R55,000 | SMB + mid-market |
| **Cross-cutting lanes** | 1 | R15,000+ | Power users |

---

## 🔧 Foundational Runtimes

### Product 1 — **OpenClaw Hosted**

The StudEx agent runtime, packaged and hosted on your VM.

- **Price**: R2,500/mo Starter · R9,500/mo Pro · R35,000/mo Enterprise
- **VM spec**: 2 vCPU / 4GB → 8 vCPU / 32GB
- **Includes**: Agent runtime, scheduler, 5GB vector DB, webhook endpoints
- **Excludes**: Models (BYO), agents (BYO)
- **Status**: ✅ **LIVE** — running on Auto-Meat, Dark Factory, Super Agents VMs
- **Source**: `~/.openclaw/workspace/STUDEX_PRODUCTS_CATALOG.md §3.1`

### Product 2 — **Hermes Hosted**

Nous Research's Hermes Agent, pre-configured for SA languages + StudEx voice stack.

- **Price**: R9,500/mo Starter (50K tokens) · R35,000/mo Pro (500K tokens)
- **Includes**: Hermes model + Naledi voice pipeline + ZU/AF/XH/ST fine-tunes
- **Status**: ✅ **LIVE** — see [[Naledi Hermers MacMini]] folder in vault
- **Source**: `~/.openclaw/workspace/STUDEX_PRODUCTS_CATALOG.md §3.2`

### Product 3 — **Dark Factory Build Credits**

Agentic code generation — from spec to merged PR.

- **Price**: R50/credit, 1 credit = 1 file generated + tested + reviewed
- **Bundles**: 100 credits/mo R4,500 · 1,000 credits/mo R40,000
- **Throughput**: ~3 credits/hour sustained on 16B model
- **Status**: ✅ **LIVE** — running on `dark-factory-orgo` Tailscale node (100.74.71.60)
- **Source**: `~/.openclaw/workspace/STUDEX_PRODUCTS_CATALOG.md §3.3`

---

## 🏢 Vertical Turnkey Agents

### Product 4 — **Hospitality Concierge Agent**

Voice + chat concierge for hotels, lodges, guest houses. **Already running.**

- **Price**: R15,000/mo Standard · R25,000/mo Premium (with reservations integration)
- **VM spec**: 4 vCPU / 8GB dedicated
- **Includes**: Naledi voice (EN/ZU/AF/XH), booking engine integration, PMS sync, room service automation
- **Setup fee**: R8,500
- **Bundle**: [[Hospitality OS Bundle A]] (R22,500/mo)
- **Status**: ✅ **LIVE** — pitched to 13 SA hotels (9 with email)
- **Source**: `~/.openclaw/workspace/STUDEX_PRODUCTS_CATALOG.md §3.4`

### Product 5 — **Retail Commerce Agent**

Shopify + Stitch payments + inventory AI for retail. **Already running on Auto-Meat.**

- **Price**: R9,500/mo Standard · R18,500/mo Premium
- **Includes**: Product catalog sync, price tier automation, B2B outreach, inventory forecasting
- **Setup fee**: R5,500
- **Bundle**: [[SMB Commerce Stack Bundle B]] (R14,500/mo)
- **Status**: ✅ **LIVE** — `studexmeat.myshopify.com` running on this stack
- **Source**: `~/.openclaw/workspace/STUDEX_PRODUCTS_CATALOG.md §3.5`

### Product 6 — **Logistics Ops Agent**

Route optimization + delivery tracking for fleets.

- **Price**: R12,500/mo Standard · R22,000/mo Premium
- **Includes**: Real-time fleet tracking, route AI, driver chat (ZU/AF), fuel cost optimizer
- **Status**: 🟡 **PLANNED** — Q3 2026 launch
- **Source**: `~/.openclaw/workspace/STUDEX_PRODUCTS_CATALOG.md §3.6`

### Product 7 — **Agri-Coop Agent**

Multilingual assistant for farming cooperatives (ZU, XH, ST, TS, VE).

- **Price**: R4,500/mo Starter · R8,500/mo Standard
- **Includes**: Voice concierge, weather alerts, market price feeds, cooperative bookkeeping
- **Bundle**: [[Co-operative Foundation Bundle C]] (R6,500/mo)
- **Status**: 🟡 **PLANNED** — pilot with 2 KZN co-ops (Q4 2026)
- **Source**: `~/.openclaw/workspace/STUDEX_PRODUCTS_CATALOG.md §3.7`

### Product 8 — **Banking Assist Agent (KAI-style)**

POPIA + FSCA-compliant agent for banks, insurers, loan providers.

- **Price**: R35,000/mo Standard · R85,000/mo Premium
- **VM spec**: 8 vCPU / 16GB · isolated network · dedicated DB
- **Includes**: KYC workflows, account inquiries, fraud-flagged escalations, audit trail
- **Bundle**: [[Banking-Grade Compliance Bundle D]] (R55,000/mo)
- **Status**: 🟡 **PLANNED** — post-pilot with Nedbank / Capitec partnership
- **Source**: `~/.openclaw/workspace/STUDEX_PRODUCTS_CATALOG.md §3.8`

### Product 9 — **Property Manager Agent**

Rental management + tenant chat + maintenance dispatch.

- **Price**: R7,500/mo (up to 50 units) · R15,000/mo (200 units)
- **Includes**: Tenant chat (ZU/AF/EN), maintenance dispatch, payment reminders, lease renewals
- **Status**: 🟡 **PLANNED**
- **Source**: `~/.openclaw/workspace/STUDEX_PRODUCTS_CATALOG.md §3.9`

---

## 🌐 Cross-cutting

### Product 10 — **War Room Dashboard**

Real-time ops dashboard for fleets of Super Agents. See what every agent is doing.

- **Price**: R15,000/mo (single tenant) · R45,000/mo (multi-tenant)
- **Includes**: Live agent grid, KPI tiles, alert feed, incident response console
- **Status**: 🟡 **PLANNED** — see `~/nest/war-room/` for prototype
- **Source**: `~/.openclaw/workspace/STUDEX_PRODUCTS_CATALOG.md §3.10`

---

## 📦 Bundled Offers

### Bundle A — **Hospitality OS** (R22,500/mo)

- [[OpenClaw Hosted]] Pro (R9,500)
- [[Hospitality Concierge Agent]] Standard (R15,000)
- Naledi voice pipeline (R3,500)
- War Room Dashboard lite (R2,500)
- **Discount**: R8,000 off list
- **Source**: `STUDEX_PRODUCTS_CATALOG.md §5`

### Bundle B — **SMB Commerce Stack** (R14,500/mo)

- [[OpenClaw Hosted]] Pro (R9,500)
- [[Retail Commerce Agent]] Standard (R9,500)
- Stitch payments integration (R2,000)
- **Discount**: R6,500 off list

### Bundle C — **Co-operative Foundation** (R6,500/mo)

- [[OpenClaw Hosted]] Starter (R2,500)
- [[Agri-Coop Agent]] Standard (R8,500)
- **Discount**: R4,500 off list

### Bundle D — **Banking-Grade Compliance** (R55,000/mo)

- [[OpenClaw Hosted]] Enterprise (R35,000)
- [[Banking Assist Agent]] Standard (R35,000)
- War Room Dashboard multi-tenant (R45,000)
- POPIA + FSCA compliance audit (R8,500)
- **Discount**: R68,500 off list

---

## 💰 Pricing Tiers (Three-Level)

1. **Cost** — what we pay suppliers (e.g. R949.99/kg Wagyu Rib-eye incl. VAT)
2. **Wholesale** — tiered by marble score (R450/kg MS 4/5 → R750/kg MS 10+)
3. **Retail** — Shopify customer-facing (typically 20–40% above MS 4/5 wholesale)

Source: `~/.openclaw/workspace/MEMORY.md §STUDEX PRICING — THREE TIERS`

---

## 🥩 Wagyu Meat Catalog (B2B Wholesale)

StudEx Meat product line — 20 cuts × 4 marble scores:

```
Wagyu Fillet         MS 4/5: R950    MS 6/7: R1,150  MS 8/9: R1,550  MS 10+: R1,650
Wagyu Rib-eye        MS 4/5: R1,500  MS 6/7: R1,750  MS 8/9: R1,950  MS 10+: R2,250
Wagyu Rump           MS 4/5: R750    MS 6/7: R950    MS 8/9: R1,250  MS 10+: R1,450
Wagyu Picanha        MS 4/5: R750    MS 6/7: R850    MS 8/9: R1,250  MS 10+: R1,550
Wagyu T-BONE         MS 4/5: -       MS 6/7: -       MS 8/9: R1,850  MS 10+: R2,100
Wagyu Sirloin        MS 4/5: R950    MS 6/7: R1,350  MS 8/9: R1,550  MS 10+: R1,750
Wagyu Silverside     MS 4/5: R550    MS 6/7: R650    MS 8/9: R850    MS 10+: R950
Wagyu Biltong cuts   MS 4/5: R450    MS 6/7: R550    MS 8/9: R650    MS 10+: R750
Wagyu Chuck eye      MS 4/5: R550    MS 6/7: R750    MS 8/9: R950    MS 10+: R1,250
Wagyu Brisket        MS 4/5: R450    MS 6/7: R750    MS 8/9: R850    MS 10+: R950
Wagyu Denver         MS 4/5: R750    MS 6/7: R950    MS 8/9: R1,250  MS 10+: R1,450
Wagyu Bavette        MS 4/5: R650    MS 6/7: R950    MS 8/9: R1,350  MS 10+: R1,550
Wagyu Tri-Tip        MS 4/5: R650    MS 6/7: R1,100  MS 8/9: R1,350  MS 10+: R1,550
Wagyu flank          MS 4/5: R550    MS 6/7: R650    MS 8/9: R750    MS 10+: R950
Wagyu flat iron      MS 4/5: R550    MS 6/7: R650    MS 8/9: R850    MS 10+: R1,150
Wagyu patties        MS 4/5: R350    MS 6/7: R350    MS 8/9: R350    MS 10+: R450
Wagyu boerewors      MS 4/5: R350    MS 6/7: R350    MS 8/9: R350    MS 10+: R350
Wagyu Biltong        MS 4/5: R550    MS 6/7: R550    MS 8/9: R650    MS 10+: R750
Wagyu droewors       MS 4/5: R550    MS 6/7: R550    MS 8/9: R650    MS 10+: R750
Wagyu Tmx            MS 4/5: R250    MS 6/7: R250    MS 8/9: R250    MS 10+: R250
```

Source: `~/.openclaw/workspace/studex_wholesale_pricing.json`

---

## 🎯 Customer Targets (B2B)

From `STUDEX_PRODUCTS_CATALOG.md §6`:

1. **Hospitality** — 13 SA hotels scraped (Sandton Sun, Table Bay, Mount Nelson, etc.)
2. **Military / Police / Hotel supply** — 41 Africa contacts across 6 countries
3. **SMB Retail** — Shopify stores
4. **Co-operatives** — KZN farming co-ops (pilot Q4)
5. **Banks** — Nedbank, Capitec, TymeBank (post-pilot)

---

## 🔗 Linked Entities

- [[Super Agents Team]] — who builds it
- [[Super Agents Clients Site]] — how we market it
- [[StudEx Group]] — parent
- [[Dark Factory]] — code production
- [[Statics Group Fleet]] — VM infrastructure
- [[DenchClaw]] — CRM
- [[CashClaw]] — payments
- [[Karpathy LLM-Wiki]] — how this catalog maintains itself

---

## 📜 History

- **2026-07-20** — Initial page compiled from `STUDEX_PRODUCTS_CATALOG.md` + `studex_wholesale_pricing.json`
- **2026-07-20** — Cross-linked to [[Super Agents Team]] + [[Super Agents Clients Site]]
- **2026-07-20** — Wagyu catalog extracted from `studex_wholesale_pricing.json`
- **2026-07-20** — Approved by [[The Agent Lord]] as canonical product catalog

---

**Owner**: [[Robusca]]
**Source of truth**: `STUDEX_PRODUCTS_CATALOG.md` (626 lines), `studex_wholesale_pricing.json`, `MEMORY.md`