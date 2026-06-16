# Prompt Anti-Patterns for Product Managers
## What Goes Wrong and How to Fix It

This is a diagnostic guide. When AI output is disappointing, the problem is almost always in the prompt — not the model. Here are the 15 most common PM prompting mistakes, what bad looks like, and how to fix it.

---

## ANTI-PATTERN 1: The Vague Ask
**"Help me with my PRD."**

### Why it fails
The AI has no idea what section, what stage, what product, what audience, or what "help" means. It will produce something generic that could apply to any product in the world.

### Fix it
Name the exact deliverable. Instead of "help me with my PRD," say:
> "Write the Problem Statement section of a PRD for a mobile expense tracking feature targeting SMB finance managers. Include the key pain point (manual receipt logging) and the business consequence of not solving it. Max 4 sentences."

**Rule:** If someone else read your prompt without any context and could produce 10 completely different things, your prompt is too vague.

---

## ANTI-PATTERN 2: No Role Assigned
**"Write a competitive analysis of Notion and Asana."**

### Why it fails
The AI doesn't know who's writing this, for what purpose, or at what level of sophistication. You'll get a Wikipedia-style overview — balanced, generic, surface-level.

### Fix it
Assign a specific role before the task:
> "Act as a senior competitive strategist at a B2B project management startup. Write a competitive analysis of Notion and Asana from the perspective of a sales rep preparing to handle objections in a deal where both came up."

**Rule:** Always tell the AI who to be before telling it what to do.

---

## ANTI-PATTERN 3: No Example Provided
**"Write 5 user stories for the notifications feature."**

### Why it fails
"User story" means different things to different teams. The AI will default to a median interpretation — often missing your team's format, level of detail, or acceptance criteria style.

### Fix it
Add one example of a good user story in your format:
> "Write 5 user stories using our format. Example of a good one: 'As a recruiter, I want to receive a Slack alert when a candidate moves to the next stage, so that I don't have to refresh the ATS to track progress.' Match this level of specificity and outcome-focus."

**Rule:** One example is worth 100 words of description. Always provide one.

---

## ANTI-PATTERN 4: No Format Specified
**"Summarise the user research from last week's interviews."**

### Why it fails
The AI will pick a format — probably a long bulleted list or flowing paragraphs. It might be 800 words when you needed 200. It might have 7 sections when you need 3.

### Fix it
Be prescriptive about format and length:
> "Summarise the user research in 300 words or less. Structure: 3 theme headers (H3) + 2-sentence summary per theme + one direct quote per theme + a 'So What' paragraph at the end with 2–3 roadmap implications."

**Rule:** If you care about the format of the output, describe it explicitly. The AI won't read your mind.

---

## ANTI-PATTERN 5: Asking for Everything at Once
**"Write a PRD including problem statement, goals, user stories, requirements, out of scope, success metrics, and launch plan."**

### Why it fails
Every section gets shallow treatment. The AI optimises for completion, not depth. You get a skeleton that looks complete but contains no actual thinking.

### Fix it
Break it into separate prompts, one section at a time. Treat each section as its own job:
> Prompt 1: Problem Statement only → review → Prompt 2: Goals & Success Metrics only → review → and so on.

**Rule:** One prompt = one deliverable. If you want 7 sections, write 7 prompts.

---

## ANTI-PATTERN 6: Using Negation-Only Constraints
**"Don't make it too long. Don't use jargon. Don't be generic."**

### Why it fails
Negation tells the AI what to avoid, not what to do. "Don't be generic" gives no guidance on what specific, concrete looks like in your context.

### Fix it
Replace every "don't" with a positive instruction:
- "Don't be too long" → "Max 150 words"
- "Don't use jargon" → "Write at a grade-6 reading level. No technical terms."
- "Don't be generic" → "Include specific examples from [product/industry]. Every claim should be grounded in a real scenario."

**Rule:** Tell the AI what TO do, not just what to avoid.

---

## ANTI-PATTERN 7: Wrong Audience Assumed
**"Write an update on the Q3 roadmap."**

### Why it fails
The AI will write something for a generic "stakeholder." But a roadmap update for your engineering team reads completely differently than one for your CEO, your customers, or your sales team.

### Fix it
Name the exact audience and what they care about:
> "Write a Q3 roadmap update for our VP of Sales. She cares about: which features sales can promise to prospects, what's shipping this quarter, and what's pushed. She doesn't care about sprint details or engineering complexity. Max 200 words."

**Rule:** Always specify audience + what they care about + what they don't care about.

---

## ANTI-PATTERN 8: Skipping the "Why"
**"Write success metrics for the new onboarding flow."**

### Why it fails
Without knowing why you're building it, the AI can't distinguish a meaningful metric from a vanity metric. You'll get "number of users completing onboarding" — which is obvious — instead of metrics tied to your actual business goal.

### Fix it
State the goal behind the feature:
> "Write success metrics for a redesigned onboarding flow. The goal is to reduce time-to-first-value and increase 30-day activation. We currently lose 60% of users before they complete step 3. Metrics should measure whether we've moved those needles, not just whether users clicked through."

**Rule:** Tell the AI the "why" behind the task. It fundamentally changes what it considers a good answer.

---

## ANTI-PATTERN 9: Treating the First Output as Final
**[Gets a mediocre response, copies it directly into the doc]**

### Why it fails
The first output is a first draft. AI models respond to iteration — the second and third passes are almost always significantly better when you give specific, targeted feedback.

### Fix it
Always respond to the first output with a specific refinement request:
> "Good start. Now: shorten the third paragraph by 50%, replace 'streamline workflows' with a concrete example, and make the opening line a hook — currently it reads like a report header."

**Rule:** Never ship prompt output without at least one iteration. Treat it like a first draft from a junior PM — good bones, needs editing.

---

## ANTI-PATTERN 10: Pasting a Wall of Unstructured Context
**[Pastes 800 words of raw meeting notes with no guidance]**

### Why it fails
The AI will try to use everything equally. It doesn't know what's important, what's background, what to ignore. Output is disorganised and incomplete.

### Fix it
Structure your context before pasting it, or label what matters:
> "Below are raw notes from a product review meeting. I need a 3-bullet action summary. Focus only on decisions made and next steps assigned. Ignore the discussion and debate sections.
>
> [notes]"

**Rule:** The AI reads everything you give it. Tell it what to prioritise.

---

## ANTI-PATTERN 11: Using Filler Role Descriptions
**"Act as an expert."**

### Why it fails
"Expert" is meaningless. Expert in what? At what seniority? In what context? The role assignment is the most powerful single lever in prompting — but only if it's specific.

### Fix it
Make the role specific: seniority + domain + context:
- ❌ "Act as an expert"
- ✅ "Act as a Principal PM at a Series C B2B SaaS company who has run 3 successful enterprise feature launches"
- ✅ "Act as a senior UX researcher who specialises in Jobs-to-be-Done interviews with enterprise buyers"

**Rule:** The more specific the role, the more specific (and useful) the reasoning.

---

## ANTI-PATTERN 12: Asking for Opinions Instead of Outputs
**"What do you think about our pricing page copy?"**

### Why it fails
The AI gives hedged, wishy-washy "here are some considerations" feedback that doesn't help you ship anything.

### Fix it
Ask for a specific deliverable, not a critique:
> "Rewrite this pricing page headline and subheadline to be more direct and outcome-focused. Current: [paste]. Write 3 alternatives. For each, explain what change you made and why."

**Rule:** Ask for a deliverable, not an opinion. "Rewrite this" > "What do you think of this?"

---

## ANTI-PATTERN 13: No Quality Bar Set
**"Write a feature positioning statement."**

### Why it fails
The AI doesn't know what "good" looks like to you. It will produce something technically correct but not calibrated to your standard, your brand voice, or your competitive context.

### Fix it
Set an explicit quality bar:
> "Write a positioning statement. It must: (1) name a specific user segment, (2) identify a pain point we actually solve, (3) include a differentiator that's specific enough to be falsified — not 'easy to use' or 'powerful'. If you can't meet all three, say so and explain what's missing."

**Rule:** Tell the AI what "great" looks like and what you'll reject. It will aim for the bar you set.

---

## ANTI-PATTERN 14: Not Specifying the AI Tool
**[Writes the same prompt for ChatGPT and Claude without adapting it]**

### Why it fails
Different models respond differently to structure. Claude performs better with XML tags and explicit instructions. GPT-5 handles longer, consolidated instructions natively. Gemini benefits from clear headers. One-size prompts produce one-size results.

### Fix it
- **For Claude:** Use XML tags. `<context>`, `<task>`, `<output_format>`, `<constraints>`. Claude follows structured instructions extremely well.
- **For GPT-5:** Consolidate context and instructions. GPT-5 can handle multi-step prompts in one go without losing coherence.
- **For Gemini:** Use clear headers and numbered steps. It responds well to explicit structure.

**Rule:** The prompt is part of the model interface. Adapt it to the model you're using.

---

## ANTI-PATTERN 15: Asking the AI to Guess Missing Information
**"Write a go-to-market brief for our new feature."**

### Why it fails
The AI doesn't know your product, your market, your ICPs, your pricing, or your differentiators. It will hallucinate plausible-sounding details that are wrong.

### Fix it
Provide the critical context upfront — even if rough:
> "Write a GTM brief for our new AI-powered reporting feature. Here's what you need to know: [product = B2B analytics SaaS, ICP = ops leads at 50-200 person companies, primary pain = manual spreadsheet reporting, differentiator = no-code setup vs. competitors, target launch = Q3, goal = 200 new signups in 60 days]."

**Rule:** Never ask the AI to fill in what only you know. Brief it like you'd brief an agency on day one.

---

## Quick Diagnostic Checklist

Before submitting any prompt, run through this:

- [ ] Have I named the exact deliverable?
- [ ] Have I assigned a specific role?
- [ ] Have I included at least one example?
- [ ] Have I specified format and length?
- [ ] Have I stated the "why" behind the task?
- [ ] Have I named the audience and what they care about?
- [ ] Have I set a quality bar (what "great" looks like)?
- [ ] Have I provided all necessary context the AI can't guess?

If you checked all 8 boxes, your prompt is ready. If you missed 3+, rewrite before submitting.
