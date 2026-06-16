# PREP Framework — Prompt Engineering for Product Managers

## What is PREP?

PREP is a lightweight, repeatable structure for writing focused AI prompts. It gives the AI the same quality of briefing you'd give a new hire or agency — without the back-and-forth. Use it when you need a specific output fast and the task is well-scoped.

**Purpose → Requirements → Examples → Parameters**

---

## The Four Components

### P — Purpose
*What do you want the AI to create? Be specific about the deliverable.*

Don't say "help me with my feature." Say "write a one-paragraph problem statement for a PRD." The more specific the deliverable, the more precise the output.

### R — Requirements
*What must the output include? Define tone, audience, key themes, or constraints.*

This is where you tell the AI what matters. Who is the reader? What must be covered? What tone is appropriate? What should NOT be included?

### E — Examples
*Show the AI what "good" looks like with 1–2 sample phrases or formats.*

This is the single highest-leverage step most PMs skip. Even one example sentence transforms output quality. You're not restricting the AI — you're calibrating it.

### P — Parameters
*Set boundaries: length, format, style, or any other specifications.*

Tell it how long, what structure, what format. "3 bullet points" is a parameter. "Under 100 words" is a parameter. "No jargon" is a parameter.

---

## Worked Example 1 — Feature Announcement (Slack Message)

**Task:** Announce a new in-app notifications feature to the internal team.

```
Purpose: Write a Slack message announcing the launch of our new in-app notification centre to our internal product and engineering team.

Requirements:
- Celebrate the team's work
- Mention 2 key user benefits: fewer missed updates, one central feed
- Include a call to action to try it in staging
- Tone: warm, energetic, collegial — not corporate

Example: "Big day — Notification Centre just shipped. No more digging through emails to find what changed. Go check it out in staging and break it before users do 🙌"

Parameters:
- Max 5 sentences
- No bullet points
- End with a clear CTA
```

---

## Worked Example 2 — Problem Statement for a PRD

**Task:** Write the problem statement section of a PRD for a B2B SaaS onboarding flow redesign.

```
Purpose: Write the "Problem Statement" section of a PRD for a redesigned onboarding flow in our B2B SaaS product.

Requirements:
- Audience: internal engineering and design team
- Reference that 60% of new users don't complete setup within 7 days
- Frame the cost in terms of activation rate and revenue impact
- Do not include solution language — this is a problem-only section
- Tone: clear, data-grounded, direct

Example: "Currently, 6 in 10 new accounts never reach their first activated state, costing us an estimated $X in churned ARR per quarter. The root cause is..."

Parameters:
- 3–5 sentences
- No headers or bullet points
- End with the consequence of not solving this
```

---

## Worked Example 3 — User Story

**Task:** Generate user stories for a saved search feature in a recruitment platform.

```
Purpose: Write 4 user stories for a "Saved Search" feature in a B2B recruitment SaaS platform.

Requirements:
- Follow standard "As a [user], I want [action], so that [benefit]" format
- Cover these user types: recruiter, hiring manager, admin
- Focus on time-saving and workflow efficiency benefits
- Each story should be independently actionable

Example: "As a recruiter, I want to save a boolean search with filters, so that I can re-run it weekly without rebuilding it from scratch."

Parameters:
- 4 stories total
- One story per user type (recruiter x2, hiring manager x1, admin x1)
- Plain language, no technical implementation detail
- Each story on its own line
```

---

## Worked Example 4 — Executive Summary of User Research

**Task:** Synthesize findings from 8 user interviews into an executive summary.

```
Purpose: Write an executive summary of user research findings from 8 discovery interviews with mid-market HR managers about their hiring workflow pain points.

Requirements:
- Audience: CPO and VP of Sales — not technical, short on time
- Highlight top 3 themes with supporting evidence
- Include one direct quote per theme (I will paste the transcripts below)
- Flag any surprising or counter-intuitive finding
- Do NOT include methodology or interview logistics

Example: "Theme 1: Manual handoffs between ATS and email are the #1 source of dropped candidates. As one participant put it: 'We lose candidates in the gap between tools, not because they withdrew.'"

Parameters:
- Max 400 words
- Use H3 headers for each theme
- End with a "So What" paragraph of 2–3 sentences on implications for the roadmap
```

---

## When to Use PREP vs CRISPE

| Use PREP when… | Use CRISPE when… |
|---|---|
| The task is well-scoped | The task is complex or multi-layered |
| You need a fast output | You need a highly calibrated output |
| The deliverable is a single artifact | The deliverable requires deep role context |
| You're iterating quickly | You're sending it once and need it right |
| Short-form content (emails, Slack, copy) | Long-form content (strategy docs, PRDs, research) |
