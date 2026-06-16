# SpendSense — Product Requirements Document

**Product:** SpendSense
**Type:** Free, standalone web tool
**Version:** v1
**Status:** Working Draft — Open Points and [PM INPUT NEEDED] markers remain unresolved

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Goals & Non-Goals](#2-goals--non-goals)
3. [Pain Points](#3-pain-points)
4. [User Stories](#4-user-stories)
5. [Mental Model](#5-mental-model)
6. [Design Requirements](#6-design-requirements)
7. [Functional Requirements](#7-functional-requirements)
8. [Solution User Flow](#8-solution-user-flow)
9. [Non-Functional Requirements](#9-non-functional-requirements)
10. [Instrumentation & Analytics](#10-instrumentation--analytics)
11. [Success Metrics](#11-success-metrics)
12. [Risks & Mitigations](#12-risks--mitigations)
13. [Rollout Plan](#13-rollout-plan)
14. [Open Points](#14-open-points)

---

## 1. Problem Statement

Salaried professionals consistently reach the end of a month — or a quarter — with a vague sense that they overspent, but no clear picture of *where*. Their bank statement is a raw list of transactions: merchant names, amounts, and dates, with no grouping, no pattern, and no signal. Without categorical visibility — food, apparel, entertainment, subscriptions, travel — users cannot connect their spending behaviour to their financial outcomes. They know money left their account; they don't know why.

The consequence is passive financial drain. Unused subscriptions continue billing unnoticed. Discretionary categories like dining and entertainment silently exceed what the user would consciously choose to spend. Without a periodic review mechanism, these patterns compound across months. Users who could course-correct with basic visibility instead discover the damage at the end of a quarter, when it is too late to act.

For SpendSense, this is the core opportunity: a lightweight, upload-based spend analyser that turns a raw PDF bank statement into categorical spend intelligence, without requiring bank credential access or live integrations. The cost of not solving this is continued financial opacity for salaried professionals — and a missed wedge into a market that existing tools (Mint, YNAB, Money View) serve poorly for users who want privacy-first, no-login, periodic analysis.

---

## 2. Goals & Non-Goals

### Goals

1. Enable salaried professionals to understand their categorical spend (food, apparel, entertainment, subscriptions, travel, etc.) from an uploaded PDF bank statement in under 5 minutes.
2. Surface recurring charges that may represent forgotten or unused subscriptions, with an AI-generated recommendation to review or cancel them.
3. Give users a clear signal on where they can reduce spend — by category, trend, and anomaly — so they leave each session with at least one actionable insight.
4. Establish a lightweight monthly review habit: a user should be able to complete a meaningful spend review in a single session, once a month.

### Non-Goals

1. SpendSense will **not** connect to bank accounts via API or credentials in v1. Upload-only.
2. SpendSense will **not** support multi-bank consolidated views in v1. One statement per session.
3. SpendSense will **not** provide budgeting or goal-setting features in v1 (e.g., "set a ₹5,000/month food budget").
4. SpendSense will **not** store user statements or transaction data after the session ends. No account creation, no data persistence.
5. SpendSense will **not** detect actual product usage (e.g., whether the user logged into Netflix) — only recurring charges from statement data.

---

## 3. Pain Points

1. **No categorical visibility** — Salaried professionals receive a flat list of transactions from their bank with no grouping. There is no native way to answer "how much did I spend on food this month?" without manually tagging hundreds of rows. *[ASSUMPTION - NEEDS VALIDATION: estimated 80%+ of Indian salaried users do not export and manually categorise their statements.]*

2. **Quarter-end regret** — Users only recognise overspending after the damage is done — typically at month or quarter end when the account balance is lower than expected. There is no mid-cycle signal. *[ASSUMPTION - NEEDS VALIDATION: based on stated problem; no survey data yet.]*

3. **Forgotten subscriptions** — Recurring charges for OTT platforms, SaaS tools, gym memberships, and app subscriptions accumulate silently. Users often cannot recall all active subscriptions without reviewing a full statement. *[ASSUMPTION - NEEDS VALIDATION: needs user interview or subscription audit data to quantify.]*

4. **Existing tools require too much trust or effort** — Apps like Money View and YNAB require bank credential access or manual transaction entry. Users who are privacy-conscious or time-constrained abandon these tools after initial setup. *[ASSUMPTION - NEEDS VALIDATION: competitor review data or user interviews needed.]*

5. **No spend reduction signal** — Even users who review their statements cannot easily identify *which* categories are discretionary and *where* reduction is realistic. The raw data exists but the insight does not.

---

## 4. User Stories

| Persona | High-Level Story | Sub-Stories |
|---|---|---|
| Salaried Professional | I want to understand where my money went last quarter so I can make smarter spending decisions. | As a salaried professional, I want to upload my bank statement PDF so that I don't have to manually enter transactions. |
| | | As a salaried professional, I want to see my spending broken down by category so that I can understand where most of my money goes. |
| | | As a salaried professional, I want to see my spend trend across months so that I can identify if a category is growing over time. |
| Salaried Professional | I want to identify and eliminate wasteful recurring charges so that I stop paying for things I don't use. | As a salaried professional, I want to see all recurring charges detected in my statement so that I can review them in one place. |
| | | As a salaried professional, I want AI-generated recommendations on subscriptions I should consider cancelling so that I don't have to manually identify them. |
| Salaried Professional | I want to know where I can realistically spend less so that I can improve my savings without guessing. | As a salaried professional, I want to see which categories are highest relative to my total spend so that I can prioritise where to cut. |
| | | As a salaried professional, I want AI-generated spend reduction suggestions so that I have a starting point for action. |

---

## 5. Mental Model

> *This section is based on reasonable inference. Every claim is flagged where unvalidated.*

Salaried professionals think about their finances in **monthly salary cycles**, not calendar months. Their mental anchor is: *"I got paid on the 1st — where did it all go by the 30th?"* They do not think in transaction-level detail; they think in buckets — *"I spent a lot on food"*, *"I think I have a few subscriptions"*, *"I probably overspent on shopping."*

When they want to review spending today, their workflow is: log into net banking → download statement PDF → open in a PDF viewer or Excel → squint at merchant names → give up, or spend 30–45 minutes manually tagging rows in a spreadsheet. Most abandon before completing. *[ASSUMPTION - NEEDS VALIDATION]*

The language they use is categorical and approximate: *"eating out," "OTT," "online shopping," "random UPI payments."* They do not use accounting language. They compare their spending against a felt sense of "normal" — not a formal budget. *[ASSUMPTION - NEEDS VALIDATION]*

They are familiar with uploading files to web tools (tax portals, HR systems, form submissions) — the upload interaction is not foreign. What they expect after upload is: *something useful, fast, without having to configure anything.* *[ASSUMPTION - NEEDS VALIDATION]*

The closest mental comparison is their bank's own passbook view — but better: grouped, visual, and with someone pointing out what looks off. *[ASSUMPTION - NEEDS VALIDATION]*

---

## 6. Design Requirements

---

### DR-01: PDF Upload

**User Story**
As a salaried professional, I want to upload my bank statement PDF so that I can see my spend analysis without manual data entry.

**Acceptance Criteria**
A user is considered to have successfully used this feature when they can:

- **Upload a PDF:** Drag and drop or browse-select a PDF bank statement from their device on the upload screen.
- **See upload progress:** A visible progress indicator shows the file is being processed after upload.
- **Receive a clear error:** If the file is not a valid bank statement PDF or cannot be parsed, the user sees a plain-language error message explaining what went wrong and what to try instead.
- **Arrive at the dashboard automatically:** Once processing is complete, the user is taken directly to their spend dashboard without any additional steps.
- **Re-upload without friction:** The user can return to the upload screen and upload a new statement to replace the current session's analysis.

---

### DR-02: Total Spend Summary

**User Story**
As a salaried professional, I want to see a summary of my total spend so that I have an immediate top-level view before diving into detail.

**Acceptance Criteria**
A user is considered to have successfully used this feature when they can:

- **See total spend:** The total amount spent across the uploaded statement period is displayed prominently at the top of the dashboard.
- **See the time period:** The date range of the statement is clearly shown alongside the total so the user knows what period is being analysed.
- **See transaction count:** The total number of transactions detected is visible so the user can sanity-check the parse quality.

---

### DR-03: Category Breakdown

**User Story**
As a salaried professional, I want to see my spending broken down by category so that I can understand where most of my money goes.

**Acceptance Criteria**
A user is considered to have successfully used this feature when they can:

- **See a category breakdown:** A donut or bar chart displays all spending categories with their amounts and percentage of total spend.
- **Identify the top category instantly:** The highest-spend category is visually distinct — either highlighted or ordered first.
- **Drill into a category:** Clicking a category shows the individual transactions that make up that category's total.
- **See uncategorised transactions:** Any transactions SpendSense could not categorise are surfaced separately so the user is aware of gaps in the analysis.

---

### DR-04: Month-over-Month Trend

**User Story**
As a salaried professional, I want to see how my spending in each category has changed month over month so that I can spot trends and growing problem areas.

**Acceptance Criteria**
A user is considered to have successfully used this feature when they can:

- **See a trend chart:** A chart displays spend per category broken down by month across the statement period.
- **Compare months visually:** Each month is visually distinct so the user can immediately see increases or decreases.
- **Filter by category:** The user can select one or more categories to isolate their trend view.
- **See an empty state gracefully:** If the statement covers only one month, the trend view shows a clear message that month-over-month comparison requires at least two months of data.

---

### DR-05: Recurring Charges List

**User Story**
As a salaried professional, I want to see all recurring charges detected in my statement so that I can identify subscriptions I may have forgotten about.

**Acceptance Criteria**
A user is considered to have successfully used this feature when they can:

- **See a recurring charges list:** All detected recurring charges are listed with merchant name, amount, and frequency.
- **See the total recurring spend:** A summary shows the total monthly recurring commitment so the user understands the aggregate cost.
- **Distinguish confirmed from suspected recurrences:** Charges detected across 2+ months are visually distinguished from single-occurrence charges that may be recurring.

---

### DR-06: AI Recommendations Panel

**User Story**
As a salaried professional, I want AI-generated recommendations on my subscriptions and spend so that I have clear, actionable next steps without having to interpret the data myself.

**Acceptance Criteria**
A user is considered to have successfully used this feature when they can:

- **See AI recommendations:** A dedicated panel displays AI-generated insights based on the uploaded statement.
- **See subscription review prompts:** For each detected recurring charge, the AI surfaces a recommendation — e.g., *"You've been charged ₹649/month by Netflix for 3 months — worth reviewing if still in use."*
- **See spend reduction suggestions:** The AI identifies the highest discretionary categories and suggests where reduction may be realistic.
- **Distinguish recommendation types:** Subscription recommendations and spend reduction recommendations are visually separated so the user can act on each independently.
- **Dismiss a recommendation:** The user can dismiss individual recommendations they've already acted on or don't find relevant, within the current session.

---

## 7. Functional Requirements

---

### FR-01: PDF Upload and Parse

**User Story**
As a user, I want to upload a PDF bank statement so that the system can parse and analyse my transactions.

**Functional Requirement**
The system must accept a PDF file upload, validate it as a parseable bank statement, extract transactions, and route the user to the dashboard on success.

**Priority:** Must

**Acceptance Criteria**

GIVEN a user is on the upload screen.
WHEN the user selects or drags a valid PDF bank statement and initiates upload.
THEN the system must display a processing indicator and begin parsing the document.
AND THEN upon successful parsing, the system must extract all transactions with date, merchant name, and amount.
AND THEN the system must automatically navigate the user to the spend dashboard.

GIVEN a user uploads a PDF that cannot be parsed as a bank statement.
WHEN the system fails to extract recognisable transaction data.
THEN the system must display an error message in plain language — e.g., *"We couldn't read this statement. Make sure it's a text-based PDF, not a scanned image."*
AND THEN the user must remain on the upload screen with the option to try again.

GIVEN a user uploads a non-PDF file.
WHEN the file type is not `.pdf`.
THEN the system must reject the file before upload begins and display: *"Only PDF files are supported."*

**Comments:** Edge case — scanned/image-based PDFs will fail text extraction. OCR support is out of scope for v1. [PM INPUT NEEDED: should the error message recommend a specific workaround, e.g., downloading a fresh statement from net banking?]

---

### FR-02: Transaction Categorisation

**User Story**
As a user, I want my transactions automatically categorised so that I don't have to tag them manually.

**Functional Requirement**
The system must automatically assign each extracted transaction to a spend category based on merchant name pattern matching and/or AI classification.

**Priority:** Must

**Acceptance Criteria**

GIVEN the system has successfully extracted transactions from an uploaded statement.
WHEN categorisation runs on the transaction set.
THEN each transaction must be assigned to exactly one category from a predefined set (Food & Dining, Shopping & Apparel, Entertainment, Travel, Subscriptions, Health, Utilities, Others).
AND THEN transactions that cannot be confidently categorised must be assigned to "Others" rather than left unassigned.

GIVEN a transaction is assigned to "Others."
WHEN the user views the category breakdown.
THEN the "Others" category must be clearly labelled and its transactions must be accessible for the user to review.

**Comments:** Category taxonomy is fixed for v1 — no user-defined categories. [PM INPUT NEEDED: confirm the final category list before engineering begins.] Manual re-categorisation by the user is a Should for v1 — see FR-03.

---

### FR-03: Manual Re-categorisation

**User Story**
As a user, I want to manually re-categorise a transaction that was incorrectly tagged so that my analysis reflects reality.

**Functional Requirement**
The system must allow the user to change the category assigned to any individual transaction within the current session.

**Priority:** Should

**Acceptance Criteria**

GIVEN a user is viewing the transaction list within a category.
WHEN the user selects a transaction and chooses a different category from the available list.
THEN the transaction must move to the selected category immediately.
AND THEN the category totals, chart, and all dashboard widgets must update to reflect the change without a page reload.

GIVEN a user re-categorises a transaction.
WHEN the user navigates away from the transaction list and returns.
THEN the re-categorisation must persist for the duration of the current session.

**Comments:** Re-categorisation is session-only — it does not persist across uploads or sessions, consistent with the no-data-storage principle in Non-Goals.

---

### FR-04: Total Spend Summary Widget

**User Story**
As a user, I want to see my total spend summary so that I have an immediate top-level view of the analysis.

**Functional Requirement**
The system must display a summary panel showing total spend, statement date range, and total transaction count derived from the uploaded statement.

**Priority:** Must

**Acceptance Criteria**

GIVEN a user has arrived at the dashboard after a successful upload.
WHEN the dashboard renders.
THEN the summary panel must display: total spend amount (in ₹), statement start date, statement end date, and total number of transactions parsed.
AND THEN all four values must be visible without scrolling on a standard desktop viewport (1280px wide).

**Comments:** No edge cases identified beyond parse failure, which is handled in FR-01.

---

### FR-05: Category Breakdown Chart

**User Story**
As a user, I want to see my spend broken down by category in a chart so that I can identify where most of my money went.

**Functional Requirement**
The system must render a category breakdown chart (donut or bar) showing spend amount and percentage per category.

**Priority:** Must

**Acceptance Criteria**

GIVEN a user is on the dashboard with a successfully parsed statement.
WHEN the category breakdown widget renders.
THEN it must display each category with its total spend in ₹ and its percentage of total spend.
AND THEN the chart must order categories from highest to lowest spend by default.

GIVEN a user clicks on a category in the chart.
WHEN the selection is registered.
THEN the system must display the list of individual transactions belonging to that category, with merchant name, date, and amount for each.

**Comments:** No edge cases beyond single-category edge case — if 100% of spend falls in one category, chart must still render correctly.

---

### FR-06: Month-over-Month Trend Chart

**User Story**
As a user, I want to see a month-over-month spend trend per category so that I can identify categories that are growing.

**Functional Requirement**
The system must render a trend chart showing spend per category broken down by calendar month across the statement period.

**Priority:** Must

**Acceptance Criteria**

GIVEN a user is on the dashboard and the statement covers 2 or more calendar months.
WHEN the trend chart renders.
THEN it must display each category's spend for each month as a grouped or stacked bar chart.
AND THEN the user must be able to select or deselect individual categories to isolate trends.

GIVEN the statement covers only one calendar month.
WHEN the trend chart attempts to render.
THEN the system must display a message: *"Month-over-month trends require at least 2 months of data. Upload a longer statement to see trends."*
AND THEN the chart area must not render an empty or broken chart state.

**Comments:** Month boundary is calendar month, not 30-day rolling window. [PM INPUT NEEDED: confirm.]

---

### FR-07: Recurring Charges Detection

**User Story**
As a user, I want to see all recurring charges detected in my statement so that I can review my active subscriptions.

**Functional Requirement**
The system must detect recurring charges by identifying transactions with the same or similar merchant name appearing in 2 or more months within the statement period, and display them in a dedicated list.

**Priority:** Must

**Acceptance Criteria**

GIVEN a user is on the dashboard.
WHEN the recurring charges widget renders.
THEN it must list all detected recurring charges with: merchant name, per-occurrence amount, number of occurrences detected, and total charged across the statement period.
AND THEN a summary total of all recurring charges per month must be displayed at the top of the widget.

GIVEN a merchant appears only once in the statement.
WHEN the recurring charges widget renders.
THEN that merchant must not appear in the recurring charges list, even if its name suggests a subscription service.

GIVEN no recurring charges are detected in the statement.
WHEN the widget renders.
THEN the widget must display: *"No recurring charges detected in this statement."*

**Comments:** Merchant name matching should account for minor formatting variations (e.g., "NETFLIX" vs "Netflix.com"). Fuzzy matching logic is engineering-owned. [PM INPUT NEEDED: should one-time charges to known subscription services (e.g., a single Netflix charge) be surfaced separately as "possible subscriptions"?]

---

### FR-08: AI Recommendations

**User Story**
As a user, I want AI-generated recommendations based on my spend data so that I know what actions to take.

**Functional Requirement**
The system must generate and display AI recommendations for: (a) recurring charges worth reviewing, and (b) high discretionary categories where spend reduction may be possible.

**Priority:** Must

**Acceptance Criteria**

GIVEN a user is on the dashboard with parsed transaction and recurring charge data.
WHEN the AI recommendations panel renders.
THEN it must display at least one recommendation if recurring charges are detected, in the format: *"You've been charged ₹[amount]/month by [merchant] for [n] months — consider reviewing if still in use."*
AND THEN it must display at least one spend reduction recommendation for the highest discretionary category, in the format: *"[Category] is your top spend area at ₹[amount] — [contextual suggestion]."*

GIVEN a user dismisses a recommendation.
WHEN the dismiss action is triggered.
THEN the recommendation must be removed from the panel immediately.
AND THEN dismissed recommendations must not reappear during the current session.

GIVEN the AI recommendation engine returns no recommendations.
WHEN the panel renders.
THEN the panel must display: *"No recommendations at this time. Your spend looks well-distributed."*

**Comments:** AI recommendation copy must avoid prescriptive financial advice language (e.g., avoid "you should cancel"). Frame as prompts to review, not instructions. [PM INPUT NEEDED: will recommendations be generated by an LLM call at dashboard load, or via a rules-based engine? This affects latency and NFRs.]

---

## 8. Solution User Flow

```
[Upload Screen]
  │
  ├── User drags/selects PDF
  │     │
  │     ├── Invalid file type (non-PDF)
  │     │     └── Error: "Only PDF files supported" → stays on Upload Screen
  │     │
  │     └── Valid PDF selected → Processing Indicator shown
  │           │
  │           ├── Parse fails (scanned PDF / unrecognised format)
  │           │     └── Error: "Couldn't read statement" → stays on Upload Screen
  │           │
  │           └── Parse succeeds → Auto-navigate to Dashboard
  │
[Dashboard]
  │
  ├── [Total Spend Summary] — always visible at top
  │     └── Shows: total ₹, date range, transaction count
  │
  ├── [Category Breakdown Chart]
  │     └── User clicks category
  │           └── [Transaction Drill-Down]
  │                 └── User clicks transaction → Re-categorise
  │                       └── Category totals update in place → back to Dashboard
  │
  ├── [Month-over-Month Trend Chart]
  │     ├── Statement < 2 months → Empty state message shown
  │     └── User toggles category filter → Chart updates in place
  │
  ├── [Recurring Charges List]
  │     ├── No recurrences detected → Empty state message shown
  │     └── User reviews list → Informs action outside SpendSense (e.g., cancel subscription)
  │
  ├── [AI Recommendations Panel]
  │     ├── Recommendations load on dashboard render
  │     ├── User dismisses recommendation → Removed from panel, session-only
  │     └── No recommendations → Empty state message shown
  │
  └── [Re-upload]
        └── User returns to Upload Screen → New statement replaces current session
```

---

## 9. Non-Functional Requirements

| Category | Requirement | Threshold |
|---|---|---|
| Performance | Dashboard must render fully after successful parse | [PM INPUT NEEDED] |
| PDF Parsing Latency | Time from upload to dashboard navigation | [PM INPUT NEEDED] |
| Scalability | Concurrent users supported in v1 | [PM INPUT NEEDED — solo build, likely low] |
| Error Handling | All parse and upload failures must surface user-facing plain-language messages | No silent failures permitted |
| Accessibility | Dashboard must meet minimum accessibility standard | [PM INPUT NEEDED: WCAG 2.1 AA recommended] |
| Privacy | Statement data must not be persisted to any database after session ends | Must be enforced at infrastructure level |
| Privacy | No user account or PII required to use the product | Enforced — no auth in v1 |
| Browser Support | Supported browsers | [PM INPUT NEEDED: Chrome + Firefox recommended minimum] |
| File Size Limit | Maximum PDF file size accepted | [PM INPUT NEEDED] |
| Security | PDF must be processed server-side in an isolated context | No raw statement data exposed to client-side JS |

---

## 10. Instrumentation & Analytics

| Event | Properties | Maps to Metric |
|---|---|---|
| `statement_uploaded` | file_size, page_count, timestamp | Upload success rate |
| `statement_parse_success` | transaction_count, months_detected, timestamp | Parse success rate |
| `statement_parse_failure` | failure_reason (invalid_format / scanned_pdf / unknown), timestamp | Parse failure rate |
| `dashboard_loaded` | transaction_count, category_count, recurring_charge_count, timestamp | Core activation |
| `category_drilldown_clicked` | category_name, timestamp | Feature engagement |
| `transaction_recategorised` | from_category, to_category, timestamp | Recategorisation usage |
| `trend_chart_filter_used` | categories_selected, timestamp | Trend feature engagement |
| `recurring_charge_viewed` | charge_count_shown, timestamp | Subscription feature engagement |
| `ai_recommendation_shown` | recommendation_type (subscription / spend_reduction), recommendation_count, timestamp | AI panel engagement |
| `ai_recommendation_dismissed` | recommendation_type, timestamp | Recommendation relevance signal |
| `reupload_initiated` | timestamp | Session re-engagement |

---

## 11. Success Metrics

| Metric | Type | Baseline | Target | Time Window |
|---|---|---|---|---|
| PDF parse success rate | Primary | Unknown — needs baseline | ≥ 85% of uploads successfully parsed | First 60 days |
| Dashboard completion rate (upload → dashboard loaded) | Primary | Unknown — needs baseline | ≥ 80% of uploads reach dashboard | First 60 days |
| AI recommendation engagement rate (shown → not dismissed) | Primary | Unknown — needs baseline | ≥ 50% of recommendations not dismissed | First 60 days |
| Monthly active sessions (unique sessions per month) | Guardrail | Unknown — needs baseline | Must not decline MoM after month 2 | Ongoing |
| Parse failure rate | Guardrail | Unknown — needs baseline | Must stay below 15% | Ongoing |

---

## 12. Risks & Mitigations

| Risk | Type | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| PDF format variability across banks makes reliable parsing impossible | Technical | High | High | Scope v1 to 2–3 specific bank formats with known statement structures. Validate parser against real statements before launch. Surface clear error messaging for unsupported formats. |
| Scanned / image-based PDFs (common for older statements) fail text extraction silently | Technical | High | Medium | Detect image-based PDFs explicitly and surface a specific error message. Add OCR support as a v2 consideration. |
| AI recommendations are generic, unhelpful, or feel irrelevant — users ignore them | Product | Medium | High | Start with a rules-based recommendation engine before adding LLM. Test recommendation copy with 3–5 users before launch. |
| Users distrust the product with sensitive bank data despite no-storage policy | Adoption | Medium | High | Add an explicit "How we handle your data" explainer on the upload screen. Reinforce: no account needed, no data stored, processed and discarded. |
| Transaction categorisation accuracy is poor — users see misclassified spend and lose trust | Product | Medium | High | Build a merchant-to-category lookup table for top 50–100 common Indian merchants before launch. Allow manual re-categorisation as a fallback (FR-03). |
| Solo build velocity — PDF parsing + AI + dashboard is a large v1 surface | Execution | High | Medium | Cut re-categorisation (FR-03) and trend filtering to Should/Could if timeline slips. Core must: upload → parse → categorise → dashboard → AI recommendations. |

---

## 13. Rollout Plan

**Launch Strategy**

v1 is a free web tool with no authentication. Rollout is effectively GA from day one — no feature flags or phased percentage rollout required for a solo, no-auth product.

[PM INPUT NEEDED: do you want a private beta period — e.g., share with 5–10 friends before public launch — to validate parse quality and recommendation relevance?]

**Rollback Criteria**

- If parse failure rate exceeds 30% in the first week, take the upload feature offline and display a maintenance message while the parser is fixed.
- If AI recommendations generate user complaints about financial advice tone, disable the AI panel and revert to a static recurring charges list only.

**Enablement**

- Upload screen must include a plain-language explainer: what SpendSense does, what data it reads, and how it handles the file.
- No sales training or support docs required for v1 — self-serve only.

[PM INPUT NEEDED: will you add a feedback mechanism (e.g., a "Was this useful?" prompt) to collect early signal?]

---

## 14. Open Points

| # | Question | Owner | Priority |
|---|---|---|---|
| OP-01 | What is the business model long-term, if any? Affects future PRD decisions. | PM | Low |
| OP-02 | Which specific bank statement formats will be supported at v1 launch? Parser must be validated against real samples. | PM + Engineering | High |
| OP-03 | Should scanned PDF error message recommend a specific workaround (e.g., download fresh statement from net banking)? | PM | Medium |
| OP-04 | Final category taxonomy — confirm list before engineering begins. | PM | High |
| OP-05 | Should single-occurrence charges to known subscription services be surfaced separately as "possible subscriptions"? | PM | Medium |
| OP-06 | Will AI recommendations be LLM-generated or rules-based? Affects latency NFRs and infrastructure cost. | PM + Engineering | High |
| OP-07 | NFR thresholds: parse latency target, dashboard render time, max file size, browser support matrix. | PM + Engineering | High |
| OP-08 | Private beta before public launch — yes or no? | PM | Medium |
| OP-09 | Will a user feedback mechanism be included in v1? | PM | Low |
| OP-10 | Compliance/privacy policy: even without data storage, a privacy notice may be legally required depending on hosting jurisdiction. | PM | Medium |

---

*Document status: Working Draft. Resolve all [PM INPUT NEEDED] markers and High-priority Open Points (OP-02, OP-04, OP-06, OP-07) before handing to engineering.*
