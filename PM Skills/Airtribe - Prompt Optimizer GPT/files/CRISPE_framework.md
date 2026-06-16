# CRISPE Framework — Prompt Engineering for Product Managers

## What is CRISPE?

CRISPE is a comprehensive prompt architecture for complex, high-stakes tasks where quality matters more than speed. It gives the AI everything it needs to produce expert-level output: scene-setting, a clear identity, precise instructions, delivery specs, quality standards, and a reference example.

**Context → Role → Instruction → Specification → Performance → Example**

---

## The Six Components

### C — Context
*Set the scene. Tell the AI what you do, what the situation is, your goals, and who the audience is.*

This is your briefing document. Don't assume the AI knows your company, product, team, or constraints. Spell it out. A well-written context block can double output quality on its own.

### R — Role
*Assign the AI a clear identity.*

Telling the AI WHO to be — not just what to do — fundamentally changes how it reasons. "Act as a senior product strategist" gets different output than "help me write something." Be specific: include the seniority, specialisation, and context (e.g., "for Series B SaaS companies").

### I — Instruction
*Explain the task and why it matters.*

Cover: what you want done, why you're doing it, and what success looks like. The "why" is the part most PMs skip — and it's what separates generic output from genuinely useful output.

### S — Specification
*Explain exactly how you want the result delivered.*

Format, length, tone, voice, structure, must-have elements. Be prescriptive. If you want bullet points, say so. If you want it written for a non-technical audience, say so. Ambiguity here is the number one cause of disappointing output.

### P — Performance
*Set clear quality standards.*

What does "great" look like? What should the AI avoid? What are the success criteria? This is where you define the bar — not just what to produce, but how good it needs to be.

### E — Example
*Show what good looks like.*

Include sample content, a previous output you liked, competitor examples, or specific structural elements to replicate. This is your calibration step — it shows the AI your taste, not just your instructions.

---

## Worked Example 1 — LinkedIn Post for a PM (from Airtribe slides)

```
C - Context:
I'm a career coach and PM mentor who creates simple, high-engagement LinkedIn posts for aspiring Product Managers.

R - Role:
Act as a senior LinkedIn content strategist who writes scroll-stopping short posts.

I - Instruction:
Write one LinkedIn post based on <my idea>. Make it clear, relatable, and built for high retention.

S - Specification:
- Hook under 8 words
- Second line starts with "I" + a number
- Short sentences, grade-4 English
- No emojis, no jargon
- Clean spacing + fast reading
- Power close under 8 words + a broad question

P - Performance:
Success = simple, scannable, engaging.
Avoid long paragraphs, fluff, and corporate tone.

E - Example:
"Success hides in boring habits
I wasted 6 months learning this
…
Small wins move mountains.
What's one habit that changed you?"
```

---

## Worked Example 2 — Product Strategy Document

```
C - Context:
I'm a Senior PM at a mid-market HR tech company (Series B, 200 employees, primary market is US SMBs). We're evaluating whether to build a native AI-powered interview scheduling feature or partner with an existing tool. Leadership needs a recommendation in 2 weeks.

R - Role:
Act as a Principal Product Strategist with experience in B2B SaaS build-vs-buy decisions at growth-stage companies.

I - Instruction:
Write a structured build vs. buy analysis for an AI scheduling feature. The goal is to give our CPO and CTO a clear, evidence-based recommendation. Success means they can make a decision from this document without needing a follow-up.

S - Specification:
- Structure: Executive Summary → Criteria → Build Analysis → Buy/Partner Analysis → Recommendation → Risks
- Length: ~600 words
- Tone: direct, analytical, no hedging
- Use a simple scoring table (criteria × options) in the middle section
- Audience: C-suite, technically literate but time-poor

P - Performance:
- Every claim should be supported by logic or data
- Avoid consultant-speak ("leverage synergies", "holistic approach")
- The recommendation must be unambiguous — no "it depends" conclusions
- Flag the top 2 risks of the recommended path

E - Example recommendation tone:
"Our recommendation is to partner with [X] in the short term, with a 12-month trigger to reassess building natively if [condition]. The primary risk is vendor lock-in, which we can mitigate by..."
```

---

## Worked Example 3 — OKR Writing

```
C - Context:
I'm a PM leading the Activation squad at a B2C fintech app. We've just had a planning cycle and need to set Q3 OKRs. Our north star is weekly active users. Last quarter we missed our activation target by 15% — new users were completing signup but not making their first transaction.

R - Role:
Act as an experienced PM coach who specialises in writing outcome-focused, measurable OKRs for product teams.

I - Instruction:
Write a full OKR set (1 Objective + 3 Key Results) for our Activation squad for Q3. The focus is reducing time-to-first-transaction for new users. I want the KRs to be outcome-based, not output-based — no "launch feature X" as a KR.

S - Specification:
- 1 Objective (qualitative, inspiring, directional)
- 3 Key Results (each quantified with a target metric, baseline, and deadline)
- Format each KR as: "Increase/Reduce [metric] from [baseline] to [target] by [date]"
- Add one sentence of rationale per KR explaining why it was chosen

P - Performance:
- KRs must be measurable without ambiguity
- No vanity metrics (e.g., page views, feature usage without outcome link)
- Objective must motivate the team, not just describe work
- Should be achievable but stretch — assume 70% completion = success

E - Example KR format:
"Increase % of new users completing first transaction within 48 hours of signup from 22% to 38% by September 30."
```

---

## Worked Example 4 — Competitive Analysis Brief

```
C - Context:
I'm the PM for a B2B project management tool targeting agency teams (10–50 people). We're losing deals to Notion and Linear. I need to understand exactly where we're losing and how to position against them in our next sales cycle.

R - Role:
Act as a senior competitive intelligence analyst with experience in B2B SaaS tools and agency workflows.

I - Instruction:
Write a competitive positioning brief comparing our tool against Notion and Linear. The goal is to give our sales and marketing team clear, honest talking points — including where we genuinely lose and what objections to expect.

S - Specification:
- Structure: Overview → Feature Comparison Table → Where We Win → Where We Lose → Sales Objection Handlers → Positioning Statement
- Length: ~500 words + table
- Tone: honest, direct — don't spin weaknesses
- Table columns: Feature Category | Us | Notion | Linear | Verdict

P - Performance:
- Don't sugarcoat our weaknesses — sales reps need to know the real story
- Each "Where We Win" point must be specific and defensible, not generic
- Objection handlers should be concise: one objection + one sharp response each
- Positioning statement must be one sentence, differentiating on a single axis

E - Example objection handler:
"Objection: 'Notion does everything you do and more.'
Response: 'Notion is a canvas — great for docs and wikis, not built for agency delivery. We track client work, not just notes.'"
```

---

## Quick Reference Card

| Component | The Question It Answers | Common PM Mistake |
|---|---|---|
| Context | Who are you and what's the situation? | Too vague ("I'm a PM") |
| Role | Who should the AI be? | Skipped entirely |
| Instruction | What exactly should be done and why? | Missing the "why" |
| Specification | How should the output look? | No format or length given |
| Performance | What does great look like? | No quality bar set |
| Example | What's a sample of the output? | Skipped — biggest missed opportunity |
