# Relationship Manager Briefing Agent
## Business Requirements Document

**Version**: 1.0
**Date**: 1 May 2026
**Purpose**: Demo agent for Unified customer event — 45 minute session

---

## 1. Business Context

Relationship managers spend 30–60 minutes before every client meeting manually reviewing CRM data across multiple screens: account details, product holdings, pipeline, activity history, contacts. After the meeting, they spend further time logging notes and updating records.

This agent eliminates both preparation and post-meeting admin by reading from and writing back to the CRM through natural conversation.

---

## 2. Agent Overview

| Attribute | Value |
|-----------|-------|
| Agent Name | Contoso Relationship Manager Agent |
| Primary User | Relationship Managers |
| Channel | Microsoft Teams |
| Authentication | Entra ID (automatic via Teams) |
| Data Source | Dataverse (simulating CRM) |
| External Services | Microsoft Graph (Calendar) |

---

## 3. User Identity Requirements

The agent must identify the user automatically. It must never ask for the user's name, email, role, assigned accounts, or meeting schedule.

| Data Point | Source | Method |
|------------|--------|--------|
| Display name | Entra ID | System variable: `User.DisplayName` |
| Email | Entra ID | System variable: `User.Email` |
| Role, region, assigned accounts | Dataverse | Lookup on Relationship Team table using `User.Email` |
| Manager name and email | Dataverse | Relationship Team table |
| Upcoming meetings | Microsoft Graph | Calendar API via Power Automate (delegated: `Calendars.Read`) |
| Out-of-office status | Microsoft Graph | Mailbox settings via Power Automate (delegated: `MailboxSettings.Read`) |

---

## 4. Functional Requirements

### 4.1 Phase 1 — Pre-Meeting Briefing

**Trigger**: User mentions a client name in natural language (e.g. "Brief me on Northwind", "What's the latest on Fourth Coffee", "Prep me for my Northwind meeting").

**The agent must**:

1. Look up the user's profile and confirm the account is in their assigned portfolio
2. Retrieve the account record
3. Retrieve all active product holdings for the account
4. Retrieve all open opportunities for the account
5. Retrieve recent activity history (last 5 interactions)
6. Retrieve key contacts for the account
7. Check the user's calendar for upcoming meetings with the account (if possible)

**The agent must then reason across the retrieved data and generate**:

| Output Element | Description |
|----------------|-------------|
| Client overview | Tier, industry, region, relationship tenure, annual revenue |
| Product holdings summary | Table of current products with values, statuses, renewal/maturity dates |
| Expiring product alerts | Any product with renewal or maturity within 90 days, flagged with urgency |
| Product gap analysis | Cross-reference industry, business profile, and trade characteristics against current holdings to identify products the client should have but does not |
| Opportunities pipeline | Open opportunities with stage, value, and estimated close date |
| Engagement summary | Last 3–5 interactions with dates, type, and summary |
| Engagement gap alert | Flag if no interaction logged in the last 30 days |
| Key contacts | Names, roles, and contact details for the account |
| Meeting context | If a meeting is found on the calendar, reference date/time/duration |
| Recommended talking points | Prioritised list based on risks, gaps, and opportunities identified |

**Contextual actions after briefing** (offered, not forced):

| Action | Condition |
|--------|-----------|
| Email the briefing to the user | Always offered |
| Notify a product specialist via Teams | Only if a product gap or specialist opportunity is identified |
| Post briefing to account team channel | Always offered |
| Generate a meeting agenda | If risks or opportunities warrant structured discussion points |

### 4.2 Phase 2 — Post-Meeting Write-Back

**Trigger**: User describes meeting outcomes in natural language (e.g. "Just finished with Northwind. They want to proceed with FX hedging, renewal agreed for 3 years, need to send a proposal by Friday.").

**The agent must parse natural language and execute the appropriate combination of**:

| Action | When |
|--------|------|
| Log meeting as an Activity record | Always — every post-meeting interaction creates an activity |
| Create a new Opportunity | When the user describes a new product interest or deal |
| Update an existing Opportunity | When the user describes progress on a known opportunity (stage change, terms agreed, etc.) |
| Create a follow-up Task | When the user mentions a follow-up action with a deadline |
| Draft a follow-up email | When offered and accepted by the user |

**Key requirement**: The agent must map unstructured natural language to structured CRM writes. The user must never be asked to fill in fields — the agent infers account, contact, product type, stage, dates, and values from context.

### 4.3 Health Check (Secondary Scenario)

**Trigger**: User asks for a quick status on an account (e.g. "Quick health check on Fourth Coffee").

**The agent must**:
- Pull the same data as Phase 1
- Provide a brief assessment: healthy or at-risk
- Only flag items that genuinely need attention
- If nothing is urgent, say so clearly — do not fabricate warnings

---

## 5. Reasoning Requirements

These are the behaviours that distinguish the agent from a retrieval tool or automation flow.

| Reasoning Capability | Example |
|----------------------|---------|
| Product gap identification | Client is in manufacturing with international trade exposure but holds no FX hedging product → flag as gap and recommend |
| Cross-source connection | A meeting note mentions "expanding into European markets" + no FX product → connect these and surface as talking point |
| Risk prioritisation | Term loan expiring in 31 days ranks higher than deposit maturing in 18 months |
| Engagement gap detection | Last activity was 47 days ago → flag, adjust tone of talking points |
| Healthy vs at-risk judgement | Full product suite + recent engagement + no expiring products = "looking healthy, nothing urgent" |
| Natural language → structured writes | "They want FX hedging, John is leading, proposal by Friday" → create opportunity + set contact + create task with due date |

---

## 6. Dataverse Tables (CRM Simulation)

These tables simulate a CRM data model. They must be created and populated before the agent is built.

### 6.1 Accounts

| Column | Type | Notes |
|--------|------|-------|
| Account Name | Text (Primary) | e.g. "Northwind Traders" |
| Industry | Choice | Manufacturing, Financial Services, Retail, Technology, Professional Services |
| Tier | Choice | Gold, Silver, Bronze |
| Region | Text | e.g. "EMEA - UK" |
| Relationship Since | Date | |
| Annual Revenue | Currency | |
| Business Profile | Text | Key characteristics, e.g. "International trade, EU supply chain" |
| Risk Flag | Yes/No | Manual override for known risks |

### 6.2 Contacts

| Column | Type | Notes |
|--------|------|-------|
| Contact ID | Auto-number | |
| Account | Lookup → Accounts | |
| First Name | Text | |
| Last Name | Text | |
| Job Title | Text | e.g. "Finance Director" |
| Email | Text | |
| Phone | Text | |
| Primary Contact | Yes/No | One per account |

### 6.3 Product Holdings

| Column | Type | Notes |
|--------|------|-------|
| Holding ID | Auto-number | |
| Account | Lookup → Accounts | |
| Product Type | Choice | Current Account, Term Loan, Overdraft, FX Hedging, Deposits, Cards, Invoice Finance, Trade Finance |
| Description | Text | e.g. "3-year term loan, secured" |
| Value / Balance | Currency | |
| Start Date | Date | |
| Renewal / Maturity Date | Date | Key field for expiry alerts |
| Status | Choice | Active, Under Review, Expiring |

### 6.4 Opportunities

| Column | Type | Notes |
|--------|------|-------|
| Opportunity ID | Auto-number | |
| Account | Lookup → Accounts | |
| Name | Text | e.g. "Term Loan Renewal" |
| Product Type | Text | |
| Value | Currency | |
| Stage | Choice | Prospect, Proposal, Negotiation, Agreed, Lost |
| Estimated Close Date | Date | |
| Owner | Text | RM name |
| Contact | Text | Client-side contact leading this |

### 6.5 Activity History

| Column | Type | Notes |
|--------|------|-------|
| Activity ID | Auto-number | |
| Account | Lookup → Accounts | |
| Type | Choice | Meeting, Call, Email, Note |
| Subject | Text | e.g. "Q1 Review Meeting" |
| Date | Date/Time | |
| Summary | Multiline Text | Free-text meeting notes — this is what the agent reasons over |
| Logged By | Text | RM name |

### 6.6 Relationship Team

| Column | Type | Notes |
|--------|------|-------|
| Email | Text (Primary) | Must match Entra ID email |
| Full Name | Text | |
| Role | Text | e.g. "Senior Relationship Manager" |
| Region | Text | |
| Manager | Text | |
| Manager Email | Text | |
| Assigned Accounts | Text (Multiline) | Semicolon-separated account names |

---

## 7. Demo Data Requirements

### 7.1 Accounts (minimum 4, target 6–8)

**Northwind Traders** (primary demo account — has risks and gaps):
- Industry: Manufacturing
- Tier: Gold
- Business Profile: International trade, EU supply chain
- Annual Revenue: £450,000
- Relationship Since: March 2019

**Fourth Coffee** (healthy account — contrast scenario):
- Industry: Retail
- Tier: Silver
- Full product suite, recent engagement, no risks

**Additional accounts** (for realism):
- Alpine Ski House, Contoso Pharmaceuticals, Fabrikam Ltd, Tailwind Toys
- Mix of industries, tiers, and health profiles

### 7.2 Northwind Traders — Detailed Demo Data

**Product Holdings**:
| Product | Value | Renewal/Maturity | Status | Demo Purpose |
|---------|-------|-----------------|--------|--------------|
| Current Account | £85,400 | — | Active | Baseline |
| Term Loan | £250,000 | 1 June 2026 (31 days) | Active | **Expiry alert trigger** |
| Overdraft | £50,000 | Sept 2026 | Active | Baseline |
| Fixed Deposit | £120,000 | Dec 2027 | Active | Deposit growth talking point |
| *(No FX Hedging)* | — | — | — | **Product gap trigger** |

**Opportunities**:
| Name | Value | Stage | Close Date |
|------|-------|-------|------------|
| Term Loan Renewal | £250,000 | Prospect | 1 June 2026 |

**Activity History**:
| Date | Type | Subject | Summary | Demo Purpose |
|------|------|---------|---------|--------------|
| 15 Mar 2026 | Meeting | Q1 Review | Discussed performance. Client mentioned **expanding into European markets**. Reviewed term loan terms. | **Cross-source reasoning trigger** — connects to FX gap |
| 28 Feb 2026 | Call | Routine check-in | No issues raised. Brief catch-up. | Shows engagement cadence |
| 10 Jan 2026 | Email | Year-end summary | Sent annual account summary and review invitation. | Baseline |

**Contacts**:
| Name | Title | Primary | Email |
|------|-------|---------|-------|
| John Smith | Finance Director | Yes | j.smith@northwind.com |
| Emma Wilson | CFO | No | e.wilson@northwind.com |

### 7.3 Fourth Coffee — Healthy Contrast

- Full product suite (Current Account, Term Loan, Overdraft, FX Hedging, Deposits)
- No products expiring within 90 days
- Last activity: 2 weeks ago
- One open opportunity at Proposal stage
- 2 contacts

### 7.4 Relationship Team

| Email | Name | Role | Assigned Accounts |
|-------|------|------|-------------------|
| *(demo user's email)* | *(demo user's name)* | Senior Relationship Manager | Northwind Traders; Fourth Coffee; Alpine Ski House |

### 7.5 Product Specialists (for notification action)

| Name | Specialism | Teams Handle |
|------|-----------|-------------|
| Tom Harris | FX & Trade Finance | @tom.harris |

---

## 8. Agent Actions Summary

| # | Action Name | Direction | Table / Service | Input | Output |
|---|-------------|-----------|-----------------|-------|--------|
| 1 | Get My Profile | Read | Relationship Team | User.Email (automatic) | Role, region, assigned accounts, manager |
| 2 | Get Account Details | Read | Accounts | Account name | Full account record |
| 3 | Get Product Holdings | Read | Product Holdings | Account (lookup) | All active holdings for account |
| 4 | Get Opportunities | Read | Opportunities | Account (lookup) | All open opportunities for account |
| 5 | Get Activity History | Read | Activity History | Account (lookup) | Last 5 activities, ordered by date desc |
| 6 | Get Contacts | Read | Contacts | Account (lookup) | All contacts for account |
| 7 | Check My Calendar | Read | Microsoft Graph | Date range | Meetings, free slots, OOO status |
| 8 | Log Meeting Activity | Write | Activity History | Account, type, subject, summary, logged by | New activity record |
| 9 | Create Opportunity | Write | Opportunities | Account, name, product type, value, stage, contact, owner | New opportunity record |
| 10 | Update Opportunity | Write | Opportunities | Opportunity ID, fields to update | Updated opportunity record |
| 11 | Create Task | Write | Planner / To Do | Title, due date, assigned to | New task |
| 12 | Send Notification | Write | Teams | Recipient, message | Teams message sent |

---

## 9. Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Response time (Phase 1 briefing) | < 30 seconds end-to-end |
| Response time (Phase 2 write-back) | < 15 seconds |
| Channel | Microsoft Teams |
| Authentication | Entra ID — no manual login |
| Data residency | UK / EMEA (demo context) |
| User experience | Zero form-filling — natural language only |
| Error handling | If an account is not found, say so clearly. If a table query fails, degrade gracefully (brief with available data). |

---

## 10. Out of Scope (for demo)

- Multi-language support
- Bulk portfolio analysis (multiple accounts at once)
- Document upload or attachment processing
- Integration with external data sources (Companies House, market data)
- Approval workflows for opportunity creation
- Audit trail / compliance logging
- Role-based access control beyond assigned accounts check
