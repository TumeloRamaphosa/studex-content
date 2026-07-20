---
name: karpathy-llm-wiki
description: Karpathy LLM-wiki pattern — incrementally build and maintain a persistent, interlinked markdown wiki between raw sources and the user. Persistent artifact, not RAG re-derivation. Triggers on "build wiki", "llm-wiki", "compile wiki", "synthesize vault", "update obsidian wiki", "cross-reference docs".
---

# Karpathy LLM-Wiki Skill

> "Instead of just retrieving from raw documents at query time, the LLM incrementally builds and maintains a persistent wiki — a structured, interlinked collection of markdown files that sits between you and the raw sources."
> — Andrej Karpathy

## Core Idea

RAG re-derives knowledge on every query. **Wiki compounds.**

```
RAW SOURCES → [LLM-WIKI AGENT] → INTERLINKED MARKDOWN VAULT
              (read once,       (cross-referenced,
               extract,          contradictions flagged,
               integrate)        synthesis kept current)
```

## When to Use This Skill

✅ **Use when:**
- User asks to "build a wiki", "compile everything", "synthesize docs"
- Obsidian vault maintenance
- Building a knowledge base from many sources (code + docs + logs + product catalog)
- Creating a persistent org brain
- After every meaningful session, to fold learnings into the vault

❌ **Don't use when:**
- One-shot question answering (just answer)
- RAG-style retrieval is enough (e.g., "find me file X")
- The sources are < 5 files (just read them)

## The 4-Step Loop

### Step 1: Ingest raw sources
Scan a source directory and extract:
- Code files (`*.ts`, `*.py`, `*.json`, `*.md`)
- Config files (`package.json`, `*.toml`, `*.yaml`)
- Log files (heartbeat, daily memory)
- Pricing/spec sheets
- Existing vault content

### Step 2: Build/Update entity pages
For each major **entity** (project, product, agent, person, concept), create or update a wiki page with:
- Summary (1 paragraph)
- Key facts (3-7 bullets)
- Cross-references (`[[wiki link]]` to other entities)
- Source citations (`Source: ~/.openclaw/workspace/path/file.md`)
- Last-updated stamp

### Step 3: Build/Update topic pages
For each major **topic** (process, workflow, decision), create or update:
- What it is
- Why it matters
- Who owns it
- How it links to entities

### Step 4: Flag contradictions + synthesis
Compare new vs existing wiki state:
- New data contradicts old claim? → Flag with `!!! CONTRADICTION`
- New data strengthens old claim? → Add `✓ STRENGTHENED`
- New entity found? → Create page with `[[wiki link]]` to neighbors

## Obsidian-Specific Output

```markdown
---
entity: <name>
type: <product|agent|project|person|topic>
status: <active|deprecated|planned>
last_updated: YYYY-MM-DD
tags: [tag1, tag2]
---

# <Name>

> TL;DR (1 sentence)

## Summary
<2-3 paragraphs>

## Key Facts
- Fact 1
- Fact 2

## Links
- [[Other Entity]]
- [[Parent Project]]
- [[Related Tool]]

## Source Documents
- Source: `path/to/file.md`
- Source: `path/to/specs.json`

## History
- YYYY-MM-DD: Initial page created
- YYYY-MM-DD: Added [[cross-ref]]
```

## Workflow for StudEx Vaults

The 3 target vaults in `~/Documents/StudEx Cognitive System/StudEx Cognitive System/`:

1. **`Super Agents - Team.md`** (PRIVATE consolidation) — internal team docs
2. **`Super Agents - Products.md`** — product catalog
3. **`Super Agents - Clients Site.md`** — client-facing website content

To rebuild these from sources:

```bash
# 1. Find sources
sources = [
  "~/.openclaw/workspace/STUDEX_PRODUCTS_CATALOG.md",
  "~/.openclaw/workspace/MEMORY.md",
  "~/.openclaw/workspace/SOUL.md",
  "~/.openclaw/workspace/memory/2026-07-*.md",
  "~/.openclaw/workspace/studex_wholesale_pricing.json",
  "~/.openclaw/workspace/.fleet/statics-fleet.json",
  "~/projects/agents-studex/app/components/*",
  # ... etc
]

# 2. Run wiki compile
karpathy_llm_wiki compile --sources=<list> --targets=<3 vault files>
```

## Anti-Patterns (Don't Do)

❌ **Don't re-derive on every query** — that's RAG, not wiki
❌ **Don't make pages too granular** — collapse < 100 word topics into parent
❌ **Don't duplicate content** — link instead (`[[like this]]`)
❌ **Don't lose history** — keep `last_updated` and `History` section
❌ **Don't break cross-references** — when renaming, update all `[[link]]` instances
❌ **Don't write in third person** — wiki is conversational, like talking to a colleague

## Referenced By

- `~/.openclaw/skills/sub-agent-obsidian-vault/SKILL.md`
- `~/.openclaw/workspace/memory/2026-07-20.md`
- Karpathy gist: `https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f`

---

**Version**: 1.0 (2026-07-20)
**Author**: Robusca (Adam Sma$her)
**Approved by**: The Agent Lord (Tumelo Ramaphosa)