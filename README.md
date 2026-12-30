# Startup Team Orchestrator

An Antigravity skill that orchestrates a 5-person AI startup team (**Researcher, Strategist, Copywriter, App & Web Builder, Marketer**) using a **"Files as Memory"** architecture.

> **Full Guide + 3 Industry Examples (Insurance Agent, Psychologist, Digital Analyst):** See [STEP-BY-STEP-GUIDE.md](./STEP-BY-STEP-GUIDE.md).

---

## 1. Install the Skill (One-Time)

```bash
git clone https://github.com/santiagoul9412-lab/startup-team-orchestrator.git ~/.gemini/antigravity/skills/startup-team-orchestrator
```

---

## 2. One-Time Setup: Workspace + Brand ADN Interview

Open a **new chat in Antigravity** and paste:

> Use the `startup-team-orchestrator` skill.
>
> 1. Scaffold my workspace at `~/Documents/Negocios/startup-team/` with `_engine/agents/01-researcher.md` through `05-marketer.md` and `products/_template/`.
> 2. Run the Brand ADN interview protocol to build my `_engine/00-founder-profile.md`.

Antigravity will automatically run the internal Brand ADN interview one question at a time and save your finished **ADN Operativo + ADN Profundo** into `_engine/00-founder-profile.md`.

---

## 3. Launching a Product: 1 Role = 1 Fresh Chat

First, duplicate `products/_template/` to `products/<my-product-slug>/` and fill in `00-offer.md`. Then open a **fresh chat** for each role:

### Chat 1A — Researcher (Gemini Web with Deep Research ON)
Run **Deep Research** in Gemini for your offer/audience covering market size, competitors, pricing, feasibility, risks, customer acquisition, red flags, and a Statement of Intent. Tag claims as **Verified** (with source & date) or **Hypothesis**, then save to `products/<slug>/01-research.md`.

### Chat 1B — Researcher Synthesis (Fresh Chat in Antigravity)
> Use `startup-team-orchestrator`. Read `_engine/00-founder-profile.md`, `_engine/agents/01-researcher.md`, `products/<slug>/00-offer.md`, and `products/<slug>/01-research.md`. Stress-test pricing, highlight the top 3 red flags, and add a 14-day validation experiment to `products/<slug>/01-research.md`.

### Chat 2 — Strategist (Fresh Chat in Antigravity)
> Use `startup-team-orchestrator`. Read `_engine/00-founder-profile.md`, `_engine/agents/02-strategist.md`, `products/<slug>/00-offer.md`, and `products/<slug>/01-research.md`. Propose and rank 5 AI-buildable lead magnets, run the 3 honesty checks, verify straight-line alignment (`Content -> Lead Magnet -> Offer`), and save to `products/<slug>/02-strategy.md`.

### Chat 3 — Copywriter (Fresh Chat in Antigravity)
> Use `startup-team-orchestrator`. Read `_engine/00-founder-profile.md`, `_engine/agents/03-copywriter.md`, `products/<slug>/00-offer.md`, `products/<slug>/01-research.md`, and `products/<slug>/02-strategy.md`. Write the landing page, 3-email sequence, and 5-post promo series in sprints, saving approved copy to `products/<slug>/03-copy-assets.md`.

### Chat 4 — App & Web Builder (Fresh Chat in Antigravity)
> Use `startup-team-orchestrator`. Read `_engine/agents/04-builder.md`, `products/<slug>/02-strategy.md`, and `products/<slug>/03-copy-assets.md`. Build the MVT landing page / web app in `products/<slug>/app/`.

### Chat 5 — Marketer (Fresh Chat in Antigravity)
> Use `startup-team-orchestrator`. Read `_engine/00-founder-profile.md`, `_engine/agents/05-marketer.md`, and all files in `products/<slug>/`. Create the marketing plan, sales flow, 30/60/90-day plan, and 3 DM outreach scripts in `products/<slug>/05-marketing-plan.md`.
