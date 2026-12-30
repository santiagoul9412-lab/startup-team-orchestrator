# 5-Member AI Startup Team — Complete Reference Framework

> **Usage:** Reference backup for `startup-team-orchestrator`. Read the relevant role section before executing any step in the pipeline.

---

## 1. THE RESEARCHER — Get the lay of the land

### Step 1: Find a Real Problem in < 30 Minutes

Use these four discovery prompts to uncover urgent, validated problems before committing to an idea:

- **Prompt 1 (Target Customer Pain):**
  > "Identify the top 5 urgent and painful problems faced by [target customer]. Provide supporting evidence from Reddit, Amazon reviews, Facebook groups, or other real-world sources showing how people describe these problems in their own words."

- **Prompt 2 (High-Growth Industry Inefficiencies):**
  > "Identify urgent problems and operational inefficiencies in industries currently experiencing massive growth. Highlight where demand is outpacing existing tools or services."

- **Prompt 3 (Hacked-Together Workarounds):**
  > "What solutions are people currently hacking together inefficiently (using spreadsheets, duct-taped tools, or manual workarounds) that a thoughtfully designed product or service could cleanly resolve?"

- **Prompt 4 (Expertise-to-Subscription):**
  > "Given my experience in [expertise], outline a subscription service that fills an obvious, recurring need. Include evidence of consumer demand from LinkedIn, Reddit, or TikTok comments."

---

### Step 2: Deep Research — Magic Prompt Checklist

> **Rule:** Always run this using **Deep Research / Agentic Web Search** (never default/offline chat mode). Save outputs into `products/<slug>/01-research.md`.

Include all 9 sections in your Deep Research prompt:

1. **Context**
   - State the goal, business idea or service, and detailed target market / audience profile.
2. **Market Size & Growth**
   - Current market size, growth potential, increasing or declining demand trends, and concrete evidence of demand (search volumes, surveys, industry data, online conversations).
3. **Competitive Landscape & Differentiation**
   - Primary competitors (strengths, weaknesses, market positions), clear differentiation opportunities, and long-term sustainability of any competitive advantage.
4. **Pricing, Margins & Monetization**
   - Pricing strategies, industry benchmarks, expected margins, customer willingness to pay, and recurring or expanded revenue streams (subscriptions, upsells, retainers).
5. **Operational Feasibility & Scalability**
   - Key resources required to launch, operational challenges, and scaling opportunities or limitations without sacrificing quality.
6. **Risks, Barriers & Regulatory**
   - Market, operational, regulatory, and technology risks; barriers to entry; and concrete mitigation strategies.
7. **High-Level Customer Acquisition**
   - Brand story, elevator pitch, content engine, where the target market hangs out online, estimated CAC vs. LTV/AOV, longevity vs. short-term trends, and whether free trials or samples make sense.
8. **Validate & Identify Red Flags**
   - Potential sticking points, *"Why would this fail?"*, early warning signs of product-market misfit, and actionable 14-day validation experiments.
9. **Synthesize & Next Steps**
   - Overall viability conclusion, a clear **Statement of Intent**:
     > *"I help [audience] solve [painful problem] so they can [outcome]."*
   - Concrete next steps or recommended pivots.

---

## 2. THE STRATEGIST — Formulate an actual plan

- **Job:** Turn raw validated pain from `01-research.md` into a desirable **lead magnet** people want right now.
- **Core Prompt:**
  > "Based on this research and target audience, give me 5 MUST-HAVE lead magnet ideas related to the product. Each must be highly relevant to the target market and buildable with AI in just a few hours."
- **Follow-up Ranking Prompt:**
  > "Rank these 5 lead magnet ideas by: (1) fastest to build, (2) cheapest to launch, and (3) most likely to get sign-ups."
- **Honesty Checks (Run before locking strategy):**
  1. *"Why would this fail?"*
  2. *"What assumptions am I making that could be wrong?"*
  3. *"What's the smallest version of this test that still proves demand?"*
- **Non-Negotiable Rule — Straight-Line Marketing:**
  - `Content -> Lead Magnet -> Offer` must solve the **same pain**, in the **same way**, for the **same person**.

---

## 3. THE COPYWRITER — Create all MVT assets

- **Job:** Write all Minimum Viable Test (MVT) assets: landing page, email sequence, lead magnet content, and promotional social posts.

### Prompts

- **Landing Page Prompt:**
  > "Write a high-converting landing page for [MVT / Lead Magnet] including a headline, subhead, benefit bullets, and a clear CTA. Speak directly to someone who is overwhelmed and skeptical."

- **Email Sequence Prompt (3-Email Onboarding):**
  > "Write a 3-email onboarding sequence for new subscribers who download [Lead Magnet]. Each email must have a clear core reason to exist: meeting expectations immediately, building affinity and trust, and driving the desired next action toward [Offer]."

- **Content Series Prompt (5-Post Promo Series):**
  > "Write a 5-post promotional content series for [platform]. Each post must include:
  > - A scroll-stopping first line
  > - A brief personal story or sharp insight
  > - Tension (a cliffhanger or contradiction)
  > - Real, actionable value (zero fluff)
  > - A soft CTA to the lead magnet
  > Use a bold, opinionated, and genuinely useful voice."

### Refinement & Diagnosis Prompts

- **Refinement Prompt:**
  > "Rewrite this with more emotion, more specificity, and less fluff. Show me 3 different versions."
- **Diagnosis Prompt:**
  > "This is terrible. I don't know why. Can you help me diagnose why it doesn't work?"

---

## 4. THE APP & WEB BUILDER — Build MVT in a single afternoon

- **Job:** Build the MVT website or web app in a single afternoon using vibe coding. No analysis paralysis — ship the smallest working asset that captures demand.

### Prompts

- **Prompt #1 (Clean One-Page Site):**
  > "Build a clean, modern one-page website for [MVT] with a sticky CTA, 3 testimonial blocks, and full mobile optimization."

- **Prompt #2 (Lead-Capture Web App):**
  > "Build a web app for [MVT] that captures user emails, delivers a downloadable resource immediately upon submission, and displays social proof above the fold."

---

## 5. THE MARKETER (Sales Ops Manager) — Traffic, funnel & outreach

- **Marketing Plan Prompt:**
  > "Create a marketing plan to reach my ideal customers online across free and paid channels, with a heavy emphasis on free social media. Assume a lead magnet strategy rather than direct cold sales."

- **Sales Flow & 30/60/90-Day Growth Plan Prompt:**
  > "Map out the complete sales flow from attention -> lead magnet download -> email/social migration -> paying customer. Then build a 30/60/90-day growth plan to scale to $5k–$10k/month, including weekly priorities, posting cadence, key metrics to track, and focus areas."

- **Direct Outreach Prompt:**
  > "Write 3 initial outreach DM scripts that sound like a friend (not a pitch). Each script must lead with a shared experience or specific observation, offer a free audit, tool, or insight, and use plain, casual, no-pressure language."

---

## PRO TIPS FOR WORKING WITH AI

1. **Don't treat AI like a vending machine:** Follow the loop: *Prompt -> Critique -> Refine -> Repeat*.
2. **Use documents to set context:** One master context block (like `00-founder-profile.md` + `01-research.md`) beats answering questions live in chat every time.
3. **Define the win:** Always specify the desired outcome, target audience, and desired feel before asking for output.
4. **Stack prompts in sequence:** Build in sprints — one hook, one paragraph, one section at a time.
5. **Always give specific feedback:** Critique on clarity, emotion, and length rather than saying "make it better."
