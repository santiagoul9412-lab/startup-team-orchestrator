# Startup Team Orchestrator — Complete Step-by-Step Guide

This guide covers everything **you (the instructor)** need to manage and share the skill, everything **your students** need to set it up once and run any product through the 5-person AI team, and **3 complete industry examples** (Insurance Agent, Psychologist, Digital Analyst).

---

## Part A: What YOU Need (Instructor Checklist)

1. **GitHub Repository (already live):**
   - Repo: `https://github.com/santiagoul9412-lab/startup-team-orchestrator`
   - Structure:
     - `SKILL.md` — Core orchestration rules, folder architecture, routing rules, and guardrails.
     - `references/adn-de-marca-prompt.md` — Hidden Brand ADN interview protocol (Antigravity reads and executes this automatically; students never need to copy-paste it).
     - `references/5-member-ai-team.md` — Complete prompt templates, Deep Research checklist, honesty checks, and pro tips for all 5 roles.
     - `README.md` — Quickstart overview.
     - `STEP-BY-STEP-GUIDE.md` — This complete guide.
2. **What to send your students:**
   - The GitHub repo link (`https://github.com/santiagoul9412-lab/startup-team-orchestrator`).
   - Tell them to run the **One-Time Setup** below and never skip the **1 Role = 1 Fresh Chat** rule.
3. **Whenever you update the skill locally:**
   ```bash
   cd ~/.gemini/antigravity/skills/startup-team-orchestrator
   git add .
   git commit -m "Update skill instructions"
   git push origin main
   ```
   Students can pull updates anytime with:
   ```bash
   git -C ~/.gemini/antigravity/skills/startup-team-orchestrator pull
   ```

---

## Part B: What STUDENTS Need (Prerequisites)

- **Antigravity** installed and signed in.
- **Gemini (web)** access with **Deep Research** mode for live market/competitor research (Role 1A).
- **Git** installed in Terminal (macOS/Linux/WSL) to clone the skill once.

---

## Part C: One-Time Student Setup

### Step 1: Install the Skill
Open Terminal and run:
```bash
git clone https://github.com/santiagoul9412-lab/startup-team-orchestrator.git ~/.gemini/antigravity/skills/startup-team-orchestrator
```

### Step 2: Scaffold Workspace + Run Brand ADN Interview
Open a **brand-new chat in Antigravity** and paste this exact prompt:

> Use the `startup-team-orchestrator` skill.
>
> 1. Scaffold my workspace at `~/Documents/Negocios/startup-team/` with `_engine/agents/01-researcher.md` through `05-marketer.md` and `products/_template/`.
> 2. Run the Brand ADN interview protocol to build my `_engine/00-founder-profile.md`.

**What happens next:**
- Antigravity creates the entire `~/Documents/Negocios/startup-team/` folder structure.
- Antigravity automatically reads `references/adn-de-marca-prompt.md` and interviews you **one question at a time** (with concrete examples if you get stuck).
- At the end, it presents a summary for your approval and saves your two-part Brand ADN (**Part 1: ADN Operativo** + **Part 2: ADN Profundo**) into:
  `~/Documents/Negocios/startup-team/_engine/00-founder-profile.md`.

### Step 3: Verify Your Folder Structure
After setup, your workspace should look like this:

```text
~/Documents/Negocios/startup-team/
├── _engine/
│   ├── 00-founder-profile.md        # Your Brand ADN (permanent)
│   └── agents/
│       ├── 01-researcher.md
│       ├── 02-strategist.md
│       ├── 03-copywriter.md
│       ├── 04-builder.md
│       └── 05-marketer.md
└── products/
    └── _template/                   # Empty skeleton to duplicate per product
        ├── 00-offer.md
        ├── 01-research.md
        ├── 02-strategy.md
        ├── 03-copy-assets.md
        ├── 05-marketing-plan.md
        └── app/
```

---

## Part D: Launching a Product (1 Role = 1 Fresh Chat)

> **Golden Rule:** Never reuse the same chat for two different roles. Always open a **fresh chat** so the AI relies strictly on your local Markdown files instead of old chat clutter.

### Pre-Flight: Create Your Product Folder
1. Duplicate `products/_template/` and rename it to your product slug (e.g., `products/family-coverage-audit/`).
2. Open `products/<slug>/00-offer.md` and write:
   - What the offer is
   - Who it is for
   - Price / pricing tier
   - The core outcome it delivers

---

### Chat 1A — Researcher (Gemini Web with Deep Research ON)
Open **Gemini** in your browser, turn **Deep Research** ON, and paste:

> Act as my Startup Researcher. I am testing this offer/idea: [paste 2–3 sentences from 00-offer.md] for [target audience].
>
> Run a complete Deep Research report covering all 9 areas:
> 1. Context (goal, offer, target market)
> 2. Market Size & Growth (demand evidence: search trends, Reddit/Amazon/forums)
> 3. Competitive Landscape & Differentiation
> 4. Pricing, Margins & Monetization
> 5. Operational Feasibility & Scalability
> 6. Risks, Barriers & Regulatory
> 7. High-Level Customer Acquisition (where they hang out, CAC vs. LTV/AOV)
> 8. Red Flags ("Why would this fail?", misfit signs, 14-day validation experiments)
> 9. Synthesis & Statement of Intent ("I help [audience] solve [painful problem] so they can [outcome].")
>
> Tag every claim or quote as **Verified** (with source & date) or **Hypothesis**.

Save the output into `~/Documents/Negocios/startup-team/products/<slug>/01-research.md`.

---

### Chat 1B — Researcher Synthesis (Fresh Chat in Antigravity)
> Use `startup-team-orchestrator`.
> Read `_engine/00-founder-profile.md`, `_engine/agents/01-researcher.md`, `products/<slug>/00-offer.md`, and `products/<slug>/01-research.md`.
> Stress-test the pricing, highlight the top 3 red flags, and add a concrete 14-day validation experiment to `products/<slug>/01-research.md`.

---

### Chat 2 — Strategist (Fresh Chat in Antigravity)
> Use `startup-team-orchestrator`.
> Read `_engine/00-founder-profile.md`, `_engine/agents/02-strategist.md`, `products/<slug>/00-offer.md`, and `products/<slug>/01-research.md`.
> Follow `references/5-member-ai-team.md` (Section 2: The Strategist):
> 1. Propose 5 MUST-HAVE lead magnet ideas buildable with AI in a few hours.
> 2. Rank them by fastest to build, cheapest to launch, and most likely to get sign-ups.
> 3. Run the 3 honesty checks and verify straight-line alignment (`Content -> Lead Magnet -> Offer`).
> Save the final strategy to `products/<slug>/02-strategy.md`.

---

### Chat 3 — Copywriter (Fresh Chat in Antigravity)
> Use `startup-team-orchestrator`.
> Read `_engine/00-founder-profile.md`, `_engine/agents/03-copywriter.md`, `products/<slug>/00-offer.md`, `products/<slug>/01-research.md`, and `products/<slug>/02-strategy.md`.
> Work in sprints (one asset at a time — critique and refine before moving on):
> 1. Landing page copy
> 2. 3-email onboarding sequence
> 3. 5-post promo series for [platform]
> Save approved copy to `products/<slug>/03-copy-assets.md`.

---

### Chat 4 — App & Web Builder (Fresh Chat in Antigravity)
> Use `startup-team-orchestrator`.
> Read `_engine/agents/04-builder.md`, `products/<slug>/02-strategy.md`, and `products/<slug>/03-copy-assets.md`.
> Build the MVT landing page / web app inside `products/<slug>/app/` using the approved copy (email capture, deliverable download, sticky CTA, social proof above the fold, mobile-first).

---

### Chat 5 — Marketer (Fresh Chat in Antigravity)
> Use `startup-team-orchestrator`.
> Read `_engine/00-founder-profile.md`, `_engine/agents/05-marketer.md`, and all files in `products/<slug>/`.
> Create the organic-first marketing plan, sales flow, 30/60/90-day plan ($5k–$10k/mo target), and 3 casual DM outreach scripts.
> Save to `products/<slug>/05-marketing-plan.md`.

---

### Routing Rules for Product #2+
- **Brand-new market/audience:** Start at **Chat 1A** (reuse `_engine/` only).
- **New product, same audience:** Copy `01-research.md` into the new product folder and start at **Chat 2 (Strategist)**.
- **Same product, new hook/lead magnet:** Copy `01-research.md` and `02-strategy.md` and start at **Chat 3 (Copywriter)**.

---

## Part E: 3 Real-World Industry Examples

### Example 1: Insurance Agent (Independent Broker)
- **Brand ADN (`_engine/00-founder-profile.md`):**
  - **Territorio:** Financial protection & peace of mind for young families and small business owners.
  - **Voz:** Plain-spoken, zero jargon, transparent about policy exclusions (no pushy sales energy).
  - **Fuera de territorio:** Get-rich-quick crypto/trading schemes or misleading "guaranteed investment" pitches.
- **Offer (`products/family-protection-review/00-offer.md`):**
  - Free 20-minute **Family Coverage Gap Review** leading to tailored term-life + major medical policies.
- **How the 5 Roles Execute:**
  1. **Researcher (`01-research.md`):** Scrapes Reddit (`r/personalfinance`, local parenting groups) to find real fears: *"I don't know if my employer life insurance is enough if I switch jobs"* and *"Insurance agents just try to upsell whole life."*
  2. **Strategist (`02-strategy.md`):** Picks the #1 lead magnet: **"The 5-Minute Family Coverage Gap Checklist"** (PDF/interactive quiz) — aligns straight-line with the 20-minute Gap Review offer.
  3. **Copywriter (`03-copy-assets.md`):** Writes a skeptical-friendly landing page (*"See if your family is actually covered — in 5 minutes, with zero sales calls"*), a 3-email sequence explaining employer-policy traps, and 5 short-form posts.
  4. **Builder (`app/`):** Builds a clean one-page quiz/checklist app that calculates a simple "Coverage Readiness Score" and captures email to unlock the personalized PDF.
  5. **Marketer (`05-marketing-plan.md`):** Maps out local Facebook/LinkedIn + Instagram Reels cadence, referral partner outreach, and 3 non-pushy DM scripts (*"Saw your post about expecting baby #2 — congrats! Put together a 5-min checklist for new parents checking their work benefits, happy to send it if useful"*).
- **Routing for Product #2:** Launching **Key-Person Business Insurance** for the *same* small-business-owner audience? Copy `01-research.md` and start at **Chat 2 (Strategist)**.

---

### Example 2: Psychologist (Burnout & High-Performance Specialist)
- **Brand ADN (`_engine/00-founder-profile.md`):**
  - **Territorio:** Mental clarity, sustainable performance, and burnout recovery for overwhelmed professionals.
  - **Voz:** Warm, grounded, evidence-based, practical (never preachy or toxic-positivity).
  - **Fuera de territorio:** Emergency crisis intervention, diagnosing via social media, or promising "cure anxiety in 7 days."
- **Offer (`products/burnout-reset-cohort/00-offer.md`):**
  - **4-Week Burnout Reset Group Program** (\$297) or 1:1 initial consultation.
- **How the 5 Roles Execute:**
  1. **Researcher (`01-research.md`):** Gathers real language from LinkedIn/Reddit: *"I took a week off and came back just as exhausted"* and *"I feel guilty every time I'm not working."* Flags regulatory/ethical boundaries (clear distinction between educational coaching vs. clinical therapy).
  2. **Strategist (`02-strategy.md`):** Ranks lead magnets and selects **"Burnout vs. High-Functioning Exhaustion: 3-Minute Self-Audit"** + 7-day micro-reset audio/guide.
  3. **Copywriter (`03-copy-assets.md`):** Writes calm, resonant landing page copy speaking to high-achievers who feel broken, 3 onboarding emails normalizing the guilt of resting, and 5 LinkedIn/IG posts challenging *"hustle culture"* myths.
  4. **Builder (`app/`):** Builds a calm, mobile-first self-audit web app where visitors answer 8 questions, see their burnout pattern, and enter their email for the tailored recovery protocol.
  5. **Marketer (`05-marketing-plan.md`):** Focuses on LinkedIn + newsletter + podcast guesting, with a 30/60/90-day cadence and 3 empathetic DM scripts for people commenting on burnout posts.
- **Routing for Product #2:** Same burnout program, but testing a **new hook for working parents**? Copy `01-research.md` and `02-strategy.md` and start at **Chat 3 (Copywriter)**.

---

### Example 3: Digital Analyst (GA4, Attribution & Conversion Analytics)
- **Brand ADN (`_engine/00-founder-profile.md`):**
  - **Territorio:** Turning messy marketing/website data into clear revenue decisions for e-commerce & SaaS founders.
  - **Voz:** Sharp, pragmatic, anti-vanity-metrics, shows concrete numbers and broken-tracking war stories.
  - **Fuera de territorio:** Generic "how to install a pixel" beginner tutorials or enterprise data-warehouse engineering.
- **Offer (`products/ga4-revenue-audit/00-offer.md`):**
  - **48-Hour GA4 & Funnel Tracking Audit** (\$750 flat fee) -> upsell to \$1,500/mo analytics retainer.
- **How the 5 Roles Execute:**
  1. **Researcher (`01-research.md`):** Documents hacked-together spreadsheet workarounds founders use because their GA4 doesn't match Stripe/Shopify revenue. Identifies willingness to pay (\$500–\$1,500 for fast diagnostic certainty).
  2. **Strategist (`02-strategy.md`):** Picks **"The 10-Point Broken Attribution Checklist (Find Where Your Ad Spend Is Lying to You in 15 Minutes)"** — directly proves the need for the 48-hour audit.
  3. **Copywriter (`03-copy-assets.md`):** Writes a punchy, skepticism-crushing landing page (*"If GA4 and Stripe disagree by 30%, your ad budget is flying blind"*), 3 diagnostic emails, and 5 teardown posts showing real tracking mistakes.
  4. **Builder (`app/`):** Builds an interactive **"Attribution Health Check"** web app that scores their tracking setup and delivers the checklist + Loom walkthrough template on email submit.
  5. **Marketer (`05-marketing-plan.md`):** Targets X/LinkedIn founder communities and Shopify/SaaS newsletters, with 3 casual DM scripts (*"Noticed your checkout redirects to a third-party domain — that usually breaks GA4 source attribution. Want me to send our 10-point check so you can verify?"*).
- **Routing for Product #2:** Launching a **Looker Studio Executive Dashboard Template** for the *same* e-commerce founder audience? Copy `01-research.md` and start at **Chat 2 (Strategist)**.
