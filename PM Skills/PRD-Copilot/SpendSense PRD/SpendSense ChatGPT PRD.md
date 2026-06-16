# SpendSense PRD (MVP)

## Version

v1.0

## Status

Draft

## Author

Saloni

## Last Updated

June 2026

---

# 1. Overview

## Product Name

SpendSense

## Problem Statement

Most people have little visibility into where their money actually goes. While banks provide transaction histories, they rarely offer meaningful insights across multiple statements.

Users often download statements, manually review transactions, or use spreadsheets to understand spending patterns. This process is time-consuming and error-prone.

SpendSense simplifies this process by allowing users to upload bank statements and automatically generating a spending dashboard.

---

# 2. Vision

Help users answer one simple question:

> "Where did my money go?"

within seconds of uploading their bank statements.

---

# 3. Goals

### Primary Goal

Enable users to upload their bank statements and instantly understand their spending patterns.

### Secondary Goals

* Eliminate manual categorization.
* Provide intuitive visualizations.
* Surface the biggest spending categories.
* Make financial awareness effortless.

---

# 4. Success Metrics

## User Success

Users can:

* Upload statements without assistance.
* View categorized transactions.
* Understand their top spending categories.
* Identify spending trends over the last three months.

## Product Metrics

* Successful upload rate > 95%
* Processing completion rate > 90%
* Dashboard load time < 3 seconds
* Categorization coverage > 90% of transactions

---

# 5. Target User

## Primary User

Individuals who:

* Want visibility into their personal finances.
* Download bank statements periodically.
* Prefer simple insights over detailed financial planning tools.

## Initial Scope

Personal use only.

No multi-user support.

---

# 6. User Stories

### Statement Upload

As a user,

I want to upload my bank statements,

so that I can analyze my spending.

---

### Transaction Categorization

As a user,

I want transactions to be automatically categorized,

so that I do not have to manually classify them.

---

### Spending Dashboard

As a user,

I want to see where my money was spent,

so that I can make informed financial decisions.

---

### Transaction Search

As a user,

I want to search transactions,

so that I can quickly locate specific expenses.

---

# 7. Scope

## In Scope

### Upload

* Upload one or more PDF bank statements.
* Support statements covering the previous three months.
* Drag-and-drop upload experience.

### Processing

* Extract transaction information from uploaded statements.
* Categorize transactions using Groq.

### Storage

* Store statements metadata.
* Store extracted transactions.

### Dashboard

* Spending summary cards.
* Category-wise spend visualization.
* Monthly spending trend.
* Searchable transaction table.

---

## Out of Scope

* Authentication
* User accounts
* Budget planning
* Investment tracking
* Subscription detection
* AI-generated recommendations
* Export functionality
* UPI integrations
* Email integrations
* Mobile applications
* Multi-bank aggregation APIs

---

# 8. Functional Requirements

## FR-1: Statement Upload

Users shall be able to:

* Upload one or more PDF files.
* Remove uploaded files before processing.
* View upload progress.

Acceptance Criteria:

* PDFs upload successfully.
* Invalid uploads display an error.
* Upload state is visible.

---

## FR-2: Transaction Extraction

The system shall:

* Parse uploaded statements.
* Identify transaction records.

Extracted fields:

* Transaction Date
* Description
* Amount

Acceptance Criteria:

* Transactions are extracted from supported statements.
* Failures are communicated clearly.

---

## FR-3: Transaction Categorization

The system shall use Groq to classify transactions.

Categories:

* Grocery
* Food Delivery
* Shopping
* Entertainment
* Travel
* Utilities
* Subscriptions
* Health
* Bills
* Income
* Miscellaneous

Acceptance Criteria:

* Each transaction receives a category.
* Uncategorized transactions default to Miscellaneous.

---

## FR-4: Data Storage

The system shall persist processed data in Supabase.

Acceptance Criteria:

* Uploaded statements are recorded.
* Transactions are retrievable.

---

## FR-5: Dashboard Summary

The dashboard shall display:

### KPI Cards

* Total Spent
* Total Income
* Number of Transactions

Acceptance Criteria:

* Values update after processing.

---

## FR-6: Category Visualization

The dashboard shall show a donut chart displaying spend by category.

Acceptance Criteria:

* Chart updates dynamically.
* Percentages are accurate.

---

## FR-7: Spending Trend

The dashboard shall display spending over time using a line chart.

Acceptance Criteria:

* Trend reflects stored transactions.

---

## FR-8: Transaction Explorer

Users shall be able to view transactions.

Display:

* Date
* Description
* Amount
* Category

Users shall be able to:

* Search by description.

Acceptance Criteria:

* Search filters results correctly.

---

# 9. Data Model

## Statements

| Field       | Type      |
| ----------- | --------- |
| id          | UUID      |
| file_name   | Text      |
| upload_date | Timestamp |

---

## Transactions

| Field            | Type    |
| ---------------- | ------- |
| id               | UUID    |
| statement_id     | UUID    |
| transaction_date | Date    |
| description      | Text    |
| amount           | Decimal |
| category         | Text    |

---

# 10. User Flow

Landing Dashboard

↓

Upload PDF Statements

↓

Statement Processing

↓

Transaction Extraction

↓

Groq Categorization

↓

Save to Supabase

↓

Dashboard Generation

↓

Transaction Exploration

---

# 11. Non-Functional Requirements

## Performance

* Dashboard loads within 3 seconds.
* Support at least 5,000 transactions.

## Reliability

* Prevent application crashes from malformed PDFs.
* Display user-friendly error messages.

## Security

* Store only necessary transaction data.
* Do not expose API keys to the client.

## Responsiveness

* Support desktop and tablet devices.
* Mobile-friendly layouts where feasible.

---

# 12. Technical Stack

Frontend

* React
* TypeScript
* Tailwind CSS
* shadcn/ui
* Recharts

Backend

* Supabase

AI

* Groq API

Storage

* Supabase Storage

Deployment

* Lovable

---

# 13. Future Enhancements

Potential future releases may include:

* Authentication
* Subscription tracking
* AI-generated financial insights
* CSV exports
* UPI integrations
* Investment tracking
* Budget recommendations
* Email statement imports
* Mobile applications

These enhancements are intentionally excluded from the MVP.

---

# 14. Release Criteria

The MVP will be considered complete when users can:

1. Upload bank statement PDFs.
2. Process transactions successfully.
3. Categorize transactions automatically.
4. View spending insights through the dashboard.
5. Search their transactions.
6. Complete the entire journey without manual intervention.
