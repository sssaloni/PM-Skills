# PM Prompt Library — 20 Ready-to-Use Prompts for Product Managers

Copy, paste, and fill in the `[brackets]`. Each prompt is framework-tagged and ready to drop into ChatGPT, Claude, or Gemini.

---

## PRD & DOCUMENTATION

### 1. Problem Statement
*Framework: PREP*
```
Purpose: Write the Problem Statement section of a PRD for [feature/product area].

Requirements:
- Audience: internal engineering and design team
- Include this data point: [key metric or user pain evidence]
- Frame the business consequence of not solving this
- No solution language — problem framing only
- Tone: clear, direct, data-grounded

Example: "Today, [X]% of users [pain point], costing us [consequence]. The root cause is..."

Parameters:
- 3–5 sentences
- No bullet points or headers
- End with the cost of inaction
```

---

### 2. Full PRD Section Generator
*Framework: CRISPE*
```
C - Context: I'm a PM at [company type, e.g., Series B B2B SaaS]. I'm writing a PRD for [feature name]. The primary users are [user type]. The business goal is [goal, e.g., improve activation rate].

R - Role: Act as a senior product manager with 10 years of experience writing PRDs at top-tier tech companies.

I - Instruction: Write the following PRD section: [Goals & Success Metrics / User Stories / Requirements / Out of Scope — choose one]. The output will be reviewed by my engineering lead and CPO.

S - Specification:
- Format: use H3 headers + bullet points
- Length: ~300 words
- Include 3 success metrics in "Increase X from Y to Z" format
- Audience: technical and non-technical stakeholders

P - Performance: Every requirement must be testable. No vague language like "improve" or "enhance" without a measurable target. No features disguised as goals.

E - Example metric: "Increase % of users completing onboarding step 3 from 41% to 65% within 90 days of launch."
```

---

### 3. Out of Scope Section
*Framework: PREP*
```
Purpose: Write the "Out of Scope" section of a PRD for [feature name].

Requirements:
- Be explicit about what we are NOT building in v1
- Cover edge cases, integrations, and user types we're excluding
- Each item should explain WHY it's out of scope (resourcing, complexity, or future phase)

Example: "Third-party calendar sync (e.g., Google Calendar) — deferred to Phase 2 due to auth complexity and low signal in user research."

Parameters:
- 5–7 bullet points
- One sentence per item
- Format: "[Feature/capability] — [brief reason for exclusion]"
```

---

## USER STORIES & REQUIREMENTS

### 4. User Story Set
*Framework: PREP*
```
Purpose: Write [N] user stories for [feature name] in [product type].

Requirements:
- Follow "As a [user type], I want [action], so that [benefit]" format
- Cover these user roles: [list roles]
- Focus on outcomes, not implementation
- Each story should be independently deliverable

Example: "As a recruiter, I want to save a Boolean search filter, so that I can re-run it weekly without rebuilding it from scratch."

Parameters:
- [N] stories total
- Plain language — no technical jargon
- Each story on its own line
- Include one edge case story (error state, empty state, or permission boundary)
```

---

### 5. Acceptance Criteria
*Framework: PREP*
```
Purpose: Write acceptance criteria for this user story: "[paste user story here]"

Requirements:
- Use Given/When/Then (Gherkin) format
- Cover the happy path, one error state, and one edge case
- Must be testable — no subjective language
- Audience: QA engineer and developer

Example:
"Given a user is on the dashboard
When they click 'Save Search'
Then a modal appears with a text field to name the search
And the search is saved and visible in 'Saved Searches' within 2 seconds"

Parameters:
- 4–6 criteria total
- One scenario per criterion
- No bullet points within a criterion — keep each atomic
```

---

## USER RESEARCH

### 6. Interview Discussion Guide
*Framework: CRISPE*
```
C - Context: I'm running discovery interviews with [user type, e.g., mid-market operations managers] to understand their [problem area, e.g., reporting workflow pain points]. I have 45 minutes per session. We're exploring whether to build [potential feature].

R - Role: Act as a UX researcher with experience running Jobs-to-be-Done discovery interviews in B2B SaaS.

I - Instruction: Write a structured interview discussion guide. Goal: uncover the real workflow, pain points, workarounds, and decision criteria — without leading the participant.

S - Specification:
- Structure: Intro (2 min) → Warm-up (5 min) → Core questions (30 min) → Wrap-up (5 min)
- 6–8 open-ended core questions
- Include at least 2 follow-up probes per core question
- No leading questions (avoid "Do you find X frustrating?")

P - Performance: Questions must be open-ended and non-leading. Avoid product feature mentions until the last 5 minutes. Prioritise story-eliciting questions over opinion questions.

E - Example question + probe:
"Walk me through the last time you had to [task]."
→ "What triggered that?"
→ "What did you do when that didn't work?"
```

---

### 7. Research Synthesis
*Framework: PREP*
```
Purpose: Synthesize findings from [N] user interviews into a structured research readout for a product team.

Requirements:
- Audience: PM, designers, and engineering lead — not researchers
- Identify top 3–5 themes by frequency and severity
- Include one direct quote per theme
- Flag any surprising or counter-intuitive finding
- Connect findings to potential product implications

Example theme write-up: "Theme 2: Users don't trust automated suggestions. 5 of 8 participants mentioned overriding AI recommendations because they 'couldn't see why it chose that.' Quote: 'I just don't know what it's basing it on.' Implication: explainability is a trust requirement, not a nice-to-have."

Parameters:
- Max 500 words
- H3 headers per theme
- End with a "So What" section of 3–4 implications for the roadmap

[Paste interview notes or transcripts below:]
```

---

## ROADMAP & PRIORITISATION

### 8. Prioritisation Framework Application
*Framework: PREP*
```
Purpose: Help me prioritise this list of features using the RICE framework (Reach, Impact, Confidence, Effort).

Requirements:
- Score each feature across all four RICE dimensions
- Reach: estimated users affected per quarter
- Impact: 0.25 / 0.5 / 1 / 2 / 3 scale
- Confidence: % (100% = hard data, 50% = gut feel)
- Effort: person-weeks
- Calculate RICE score = (Reach × Impact × Confidence) / Effort
- Flag your top 3 recommendations and explain why

Parameters:
- Output as a markdown table
- Add a 1-sentence rationale below the table for each top-3 pick
- Assume a 3-person engineering team and 1 designer

[Paste feature list here:]
```

---

### 9. Now / Next / Later Roadmap
*Framework: PREP*
```
Purpose: Organise these initiatives into a Now / Next / Later roadmap format.

Requirements:
- Now = committed, in-sprint or this quarter
- Next = validated and sequenced for next 1–2 quarters
- Later = on the radar but not yet scoped
- Add a one-line rationale for why each item is in its bucket
- Flag dependencies between items

Example: "Now: Redesign onboarding step 2 (blocks activation metric; already scoped)"

Parameters:
- Output as three clearly labelled sections
- Max 2 sentences per item
- Use plain language — avoid internal codes or jargon

[Paste initiative list here:]
```

---

### 10. Roadmap Communication (Stakeholder Email)
*Framework: CRISPE*
```
C - Context: I'm a PM at [company]. I need to send a quarterly roadmap update to [audience, e.g., senior leadership team, sales team, or customer success]. Key update: [1–2 sentence summary of what changed and why].

R - Role: Act as a senior PM known for clear, concise executive communication.

I - Instruction: Write a roadmap update email that explains what we're building this quarter, what shifted from last quarter's plan, and what stakeholders need to know or do.

S - Specification:
- Structure: Opening (1 sentence) → What we're focused on → What changed + why → What we need from you → Close
- Length: under 200 words
- Tone: confident, transparent, no fluff
- No PM jargon (no "epics", "sprints", "backlog" for non-technical audiences)

P - Performance: Should be scannable in 30 seconds. No buried lead. Any change in plan must be explained, not just stated.

E - Example opening: "Here's where the product team is focused in Q3 and what's changed since our last update."
```

---

## OKRs & METRICS

### 11. OKR Writing
*Framework: CRISPE*
```
C - Context: I'm a PM leading the [squad name] team at [company type]. We're setting OKRs for [Q and year]. Our north star metric is [metric]. Last quarter's result was [outcome].

R - Role: Act as an experienced PM coach who specialises in writing outcome-focused, measurable OKRs.

I - Instruction: Write one complete OKR (1 Objective + 3 Key Results) for our team. The focus area is [focus, e.g., retention, activation, monetisation].

S - Specification:
- Objective: qualitative, inspiring, max 12 words
- Each KR: "Increase/Reduce [metric] from [baseline] to [target] by [date]"
- Add a one-sentence rationale per KR
- KRs must be outcome-based — no "launch X" or "ship Y"

P - Performance: No vanity metrics. KRs must be independently measurable. Stretch but achievable (70% hit rate = success).

E - Example KR: "Reduce median time-to-first-value from 8 days to 3 days by September 30."
```

---

### 12. Success Metrics for a Feature
*Framework: PREP*
```
Purpose: Define success metrics for [feature name] launching in [timeframe].

Requirements:
- Include one primary metric (the number that tells us if it worked)
- Include 2–3 secondary metrics (leading indicators or guardrail metrics)
- Include one counter-metric (to make sure we're not breaking something else)
- Each metric must have a baseline, a target, and a measurement method

Example:
"Primary: % of active users who use the feature at least once in 30 days post-launch → target: 25% (baseline: N/A — new feature)
Counter-metric: Core workflow completion rate → must stay above 78% (current baseline)"

Parameters:
- Output as a structured list, not a table
- Label each metric as Primary / Secondary / Counter
- Keep measurement method to one sentence each
```

---

## COMPETITIVE INTELLIGENCE

### 13. Competitor Feature Teardown
*Framework: CRISPE*
```
C - Context: I'm a PM at [company] building [product type]. We compete with [Competitor A] and [Competitor B] in the [market] space. I need to understand how they've implemented [specific feature or capability].

R - Role: Act as a senior competitive analyst with deep experience in [industry, e.g., B2B SaaS, fintech, HR tech].

I - Instruction: Write a teardown of how [Competitor A] and [Competitor B] have approached [feature]. Identify what they do well, where they fall short, and what it signals about their product strategy.

S - Specification:
- Structure: Overview → Competitor A Analysis → Competitor B Analysis → Comparison Table → Strategic Implications
- Length: ~400 words + table
- Table columns: Dimension | Competitor A | Competitor B | Us (leave blank — I'll fill in)
- Tone: analytical and direct

P - Performance: No vague observations. Every point should be specific and actionable. Distinguish between "they have this feature" and "they've clearly prioritised this." Flag any pattern that suggests a strategic pivot.

E - Example implication: "Competitor A's removal of the manual override suggests they're betting on AI trust being established — a risk worth watching."
```

---

### 14. Win/Loss Analysis Summary
*Framework: PREP*
```
Purpose: Summarise key themes from [N] recent win/loss calls into a structured brief for the product team.

Requirements:
- Identify top 3 reasons we won (with frequency count)
- Identify top 3 reasons we lost (with frequency count)
- Flag any patterns that suggest product gaps vs. positioning gaps
- Note any competitor mentioned 3+ times

Example theme: "Lost: 'Missing [X] integration' — mentioned in 4 of 7 losses. Three prospects explicitly said [Competitor] had native support. This is a product gap, not a messaging issue."

Parameters:
- Max 400 words
- Use H3 headers: Why We Won / Why We Lost / Product Implications / Messaging Implications
- End with 2–3 recommended actions for the product team

[Paste call notes or CRM summaries below:]
```

---

## SPRINT & TEAM OPERATIONS

### 15. Sprint Retrospective Summary
*Framework: PREP*
```
Purpose: Summarise a sprint retrospective into a structured, shareable brief for the team and stakeholders.

Requirements:
- Capture what went well, what didn't, and what we're changing
- Surface any patterns across multiple retros (if noted)
- Frame action items as owned, time-bound commitments
- Tone: honest, forward-looking, team-positive

Example action item: "Reduce mid-sprint scope additions — Engineering lead to enforce a 48-hour freeze before sprint start, effective next sprint."

Parameters:
- Format: three sections — Went Well / Needs Work / Actions
- Max 300 words total
- Each action item: [what] — [who owns it] — [by when]
- Do not include names of individuals in the "Needs Work" section

[Paste raw retro notes below:]
```

---

### 16. Stakeholder Update (One-Pager)
*Framework: CRISPE*
```
C - Context: I'm a PM and need to send a weekly status update on [project/initiative] to [audience, e.g., leadership, cross-functional stakeholders]. This week: [1–2 sentence summary of status].

R - Role: Act as a PM known for writing crisp, no-spin status updates that build stakeholder trust.

I - Instruction: Write a one-page status update covering progress, blockers, and next steps.

S - Specification:
- Structure: Status (RAG — Red/Amber/Green + one sentence) → This Week → Blockers → Next Week → Decisions Needed
- Length: max 250 words
- Tone: direct, honest — flag risks, don't bury them
- Format: short paragraphs or bullets under each section

P - Performance: No ambiguity on status. If it's Amber, say why. If there's a blocker, name the owner. Avoid vague language like "progressing well."

E - Example blocker: "Blocker: API spec from Platform team not delivered. Risk to Q3 launch date if not resolved by [date]. Owner: [name]."
```

---

## GTM & POSITIONING

### 17. Feature Launch Brief
*Framework: CRISPE*
```
C - Context: I'm a PM preparing for the launch of [feature name] at [company]. Primary users: [user type]. Business goal of this launch: [goal]. Launch timeline: [date].

R - Role: Act as a senior PM with experience coordinating cross-functional product launches at growth-stage SaaS companies.

I - Instruction: Write a feature launch brief that aligns product, marketing, sales, and CS around what we're launching and how to talk about it.

S - Specification:
- Structure: What We're Launching → Who It's For → Problem It Solves → Key Benefits (3 max) → How to Talk About It → What Success Looks Like → Launch Checklist
- Length: ~400 words
- Tone: energising, clear, no internal jargon
- "How to Talk About It" section: one elevator pitch (2 sentences) + one customer-facing headline

P - Performance: The brief should be usable by a sales rep who hasn't been following the project. No assumptions about internal context.

E - Example headline: "Never lose a candidate in the handoff again — [Feature] keeps your whole hiring team on the same page, automatically."
```

---

### 18. Positioning Statement
*Framework: PREP*
```
Purpose: Write a positioning statement for [product/feature] targeting [audience].

Requirements:
- Follow the classic positioning format: "For [target customer] who [need], [product] is a [category] that [key benefit]. Unlike [primary alternative], [product] [key differentiator]."
- The differentiator must be specific and defensible — no generic claims like "easy to use"
- Avoid feature-level language — focus on outcome

Example: "For ops teams at fast-growing SaaS companies who struggle to track cross-functional work, [Product] is a project hub that makes every stakeholder accountable without adding another meeting. Unlike spreadsheets, [Product] connects tasks to outcomes in real time."

Parameters:
- 2–3 sentences max
- Write 3 variations: one for sales, one for marketing copy, one for internal alignment
- Label each variation
```

---

### 19. Product Changelog Entry
*Framework: PREP*
```
Purpose: Write a user-facing changelog entry for [feature name] shipped in [time period].

Requirements:
- Audience: existing customers reading a product changelog or email
- Lead with the user benefit, not the technical implementation
- Include what changed, why it matters, and how to access it
- Tone: warm, clear, mildly enthusiastic — not corporate

Example: "Saved Searches — Stop rebuilding the same filters from scratch. You can now save any search with one click and re-run it from your sidebar. Go to [location] to get started."

Parameters:
- Max 80 words
- One short paragraph or 2–3 short sentences
- End with a CTA or "how to access" instruction
- No internal terminology (no "epic", "v1", "MVP")
```

---

### 20. Cold Outreach for User Research Recruitment
*Framework: PREP*
```
Purpose: Write a cold outreach message to recruit [user type] for a 30-minute user research interview about [topic].

Requirements:
- Audience: busy professionals — must earn their time in the first sentence
- Be clear about the time commitment, format, and any incentive
- Do not mention the product until they agree to talk — this is discovery research
- Tone: direct, respectful, human — not salesy

Example opening: "I'm a PM working on [problem area] and I'd love 30 minutes with someone who [does their job] — specifically around [pain point]. No pitch, just questions."

Parameters:
- Max 100 words
- 3–4 short paragraphs
- End with a single, low-friction CTA ("Reply to this with a time that works" or "Here's a calendar link")
- Write versions for: LinkedIn DM, email cold outreach
```
