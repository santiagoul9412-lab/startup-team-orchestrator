---
name: startup-team-orchestrator
description: Orchestrates a 5-person AI startup team using a "Files as Memory" architecture to research, strategize, write copy, build MVTs, and market new products without losing brand voice or duplicating core agent instructions.
---

# Startup Team Orchestrator

Orchestrate a 5-person AI startup team (Researcher, Strategist, Copywriter, App & Web Builder, Marketer) using a **"Files as Memory"** architecture. Every role reads from and writes to structured local Markdown files so brand voice, verified customer evidence, and product context stay intact across fresh chats without duplicating core instructions.

---

## 1. CORE ARCHITECTURE ("Files as Memory")

Workspace root: `~/Documents/Negocios/startup-team/`

```text
~/Documents/Negocios/startup-team/
├── _engine/                          # PERMANENT — never duplicate
│   ├── 00-founder-profile.md         # De-locked Brand ADN, verified client evidence,
│   │                                 # pricing ladder, and modular product menu
│   └── agents/
│       ├── 01-researcher.md
│       ├── 02-strategist.md
│       ├── 03-copywriter.md
│       ├── 04-builder.md
│       └── 05-marketer.md
└── products/                         # ONE FOLDER PER OFFER/IDEA
    ├── _template/                    # Empty skeleton to duplicate for each new product
    │   ├── 00-offer.md
    │   ├── 01-research.md
    │   ├── 02-strategy.md
    │   ├── 03-copy-assets.md
    │   ├── 05-marketing-plan.md
    │   └── app/
    └── <slug>/                       # Active product folders
        ├── 00-offer.md
        ├── 01-research.md
        ├── 02-strategy.md
        ├── 03-copy-assets.md
        ├── 05-marketing-plan.md
        └── app/
```

### Folder Rules
- **`_engine/` (PERMANENT — never duplicate):**
  - `00-founder-profile.md`: Contains the de-locked Brand ADN, verified client evidence (with source and date), pricing ladder, and modular product menu.
  - `agents/01-researcher.md` through `05-marketer.md`: Core role instructions that remain constant across products.
- **`products/` (ONE FOLDER PER OFFER/IDEA):**
  - `_template/`: Empty skeleton to duplicate whenever launching a new product or offer (`00-offer.md`, `01-research.md`, `02-strategy.md`, `03-copy-assets.md`, `05-marketing-plan.md`, `app/`).
  - `<slug>/`: Active product workspace where all product-specific artifacts live.

---

## 2. ROUTING RULES (How far back to go for a new product)

Before starting a new product or campaign, determine how much existing research and strategy can be reused:

1. **Brand-new market / audience**
   - **Start at:** Step 1 (Researcher)
   - **Reuse:** `_engine/` only. Duplicate `products/_template/` into `products/<slug>/` and run full research from scratch.
2. **New product, same audience**
   - **Start at:** Step 2 (Strategist)
   - **Reuse:** `_engine/` + copy `01-research.md` from the validated audience folder into `products/<slug>/01-research.md`. Update `00-offer.md` for the new SKU.
3. **Same product, new hook / lead magnet**
   - **Start at:** Step 3 (Copywriter)
   - **Reuse:** `_engine/` + copy `01-research.md` and `02-strategy.md` into the new variant or update `02-strategy.md` with the new lead magnet angle.

---

## 3. TOOL & CHAT DISCIPLINE

- **1 Role = 1 Fresh Chat:** Always start a fresh chat for each role. This prevents context bleed and forces the agent to rely strictly on local Markdown files as the single source of truth.
- **Role 1 (Researcher):**
  - Run **live web Deep Research in Gemini** when scraping competitors, market data, and real customer language (Reddit, Amazon, LinkedIn, TikTok, forums), then save the raw/structured findings into `products/<slug>/01-research.md`.
  - Use **Antigravity** to synthesize pricing stress-tests, red flags, and 14-day validation experiments from `01-research.md` and `_engine/00-founder-profile.md`.
- **Roles 2, 3, 4, 5 (Strategist, Copywriter, Builder, Marketer):**
  - Run **directly in Antigravity**. Each role reads `_engine/00-founder-profile.md`, its corresponding `_engine/agents/0X-*.md`, `products/<slug>/00-offer.md`, and all prior product Markdown files, then writes the next Markdown file or `app/` code.

| Role | Input Files | Output Artifact | Primary Tool |
| :--- | :--- | :--- | :--- |
| **1. Researcher** | `_engine/00-founder-profile.md`, `_engine/agents/01-researcher.md`, `00-offer.md` | `products/<slug>/01-research.md` | Gemini Deep Research (web) + Antigravity (synthesis) |
| **2. Strategist** | `_engine/*`, `00-offer.md`, `01-research.md` | `products/<slug>/02-strategy.md` | Antigravity |
| **3. Copywriter** | `_engine/*`, `00-offer.md`, `01-research.md`, `02-strategy.md` | `products/<slug>/03-copy-assets.md` | Antigravity |
| **4. Builder** | `_engine/*`, `00-offer.md`, `02-strategy.md`, `03-copy-assets.md` | `products/<slug>/app/` | Antigravity |
| **5. Marketer** | `_engine/*`, `00-offer.md`, `01-research.md`, `02-strategy.md`, `03-copy-assets.md` | `products/<slug>/05-marketing-plan.md` | Antigravity |

---

## 4. GUARDRAILS & OPERATING RULES

1. **Keep Brand ADN de-locked from specific SKUs:**
   - Core identity, voice, values, and founder story live in `_engine/00-founder-profile.md`.
   - Individual offers, deliverables, and pricing live in `products/<slug>/00-offer.md` and the modular product menu — never hardcode a specific SKU into brand identity.
2. **Separate confirmed client language from hypotheses:**
   - Every piece of customer proof, quote, or pain point in `00-founder-profile.md` and `01-research.md` must be tagged as **Verified** (with source & date) or **Hypothesis** (to be tested). Never present assumptions as validated facts.
3. **Enforce straight-line marketing:**
   - `Content -> Lead Magnet -> Offer` must solve the **same pain**, in the **same way**, for the **same person**. If a lead magnet or content hook attracts a different audience or solves an unrelated problem, reject it and realign.
4. **Build in sprints — never treat AI like a vending machine:**
   - Work iteratively: one hook, one section, critique, refine.
   - Define the win (outcome, audience, desired feel) before generating, then give specific feedback on clarity, emotion, and length.
5. **Reference backup:**
   - Whenever full prompt templates, Deep Research checklists, honesty checks, or pro tips are needed for any of the 5 roles, **read `references/5-member-ai-team.md` before executing**.
6. **Brand ADN onboarding (`_engine/00-founder-profile.md`):**
   - Whenever a user initializes their workspace or asks to create/update their Brand ADN (`_engine/00-founder-profile.md`), **read `references/adn-de-marca-prompt.md` and execute that interview protocol directly** (do not dump the raw prompt to the user). Save the resulting two-part document (Part 1 — ADN Operativo + Part 2 — ADN Profundo) into `_engine/00-founder-profile.md`, keeping specific SKUs/offers in `products/<slug>/00-offer.md`.
