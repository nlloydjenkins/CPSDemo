# Copilot Studio Demo & Handover Guide
## For Unified Customer Event

---

## PART 1: THE 30-MINUTE DEMO

### Recommended Demo: "Relationship Manager Briefing Agent"

**Why this use case?**
- It's REAL — this pattern is already in production at major enterprises
  (relationship managers preparing for client meetings across CRM data).
- Fresh — nobody demos this. It's not helpdesk, onboarding, or expenses.
- **The "only GenAI can do this" moment is unmistakable**: Power Automate can pull
  data from Dataverse. Only GenAI can REASON across client products, opportunities,
  activity history, and contacts to generate a narrative briefing with talking points.
- **Zero form-filling**: The user says "brief me on Northwind" and the agent does
  everything else — it already knows who you are, what accounts you manage, and
  when your meeting is.
- Universal: every B2B organisation has customer-facing relationship managers.
- Produces a tangible, high-value output: a briefing you'd walk into a meeting with.

**Demo narrative framing:**
> "This is a pattern we see in production at scale. Relationship managers across
> banking, professional services, technology — anyone managing client portfolios —
> spend 30-60 minutes before every meeting clicking through CRM screens, pulling
> up product holdings, checking activity history, reviewing opportunities. The
> agent does this in seconds and goes further — it synthesises and reasons."

---

### Simulating CRM Data in Dataverse

You don't need a full Dynamics 365 instance. Standalone Dataverse tables
model the same data. In the demo narrative, frame it honestly:

> "For this demo, I'm using Dataverse tables that represent what a CRM system
> holds — accounts, contacts, products, opportunities, activity history.
> Dataverse IS the database underneath Dynamics 365, so if you're on Dynamics,
> the agent connects directly to your existing data. If you use Salesforce,
> HubSpot, or another CRM — the same pattern works through custom connectors
> or the 1,400+ Power Platform connectors."

The key insight: the data source is plumbing. The VALUE is what the agent
DOES with the data. Keep the audience focused on reasoning and actions,
not connectors.

---

### The "Only GenAI Can Do This" Test

Ask yourself: "Could a Power Automate flow do this?"

| Step | Could automation do it? | Needs GenAI? |
|------|------------------------|--------------|
| Know the user's identity | ✅ Yes (Entra ID) | No |
| Look up their assigned accounts | ✅ Yes (Dataverse) | No |
| Check their calendar for the meeting | ✅ Yes (Graph API) | No |
| Pull account data from Dataverse | ✅ Yes | No |
| Pull product holdings | ✅ Yes | No |
| Pull opportunities | ✅ Yes | No |
| Pull activity history | ✅ Yes | No |
| Pull contacts | ✅ Yes | No |
| **Understand "Northwind" from 4 words of input** | ❌ No | **YES** |
| **Spot product gap: manufacturing + intl trade + no FX = opportunity** | ❌ No | **YES** |
| **Connect March meeting note about "European expansion" to FX gap** | ❌ No | **YES** |
| **Generate talking points tailored to this specific client's data** | ❌ No | **YES** |
| **Parse "they want to go ahead with FX hedging" → create opportunity** | ❌ No | **YES** |
| **Parse "renewal agreed for 3 years" → update existing opportunity** | ❌ No | **YES** |
| **Parse "proposal by Friday" → create task with due date** | ❌ No | **YES** |
| **Synthesise 6 data sources into a personalised narrative briefing** | ❌ No | **YES** |

The data retrieval is plumbing. The REASONING and GENERATION is why this needs an agent.

---

### How the Agent "Knows" the User — Zero Questions Asked

The agent should NEVER ask "What's your email?", "Who are you?", or
"When are you free?". It already knows. Here's how — three layers:

#### Layer 1: Built-in Identity (Free — Automatic)
When the agent runs in Teams (or any Entra ID-authenticated channel),
Copilot Studio gives you these **system variables** for free:

- `User.DisplayName` → "Sarah Chen"
- `User.Email` → "sarah.chen@contoso.com"
- `User.Id` → Entra Object ID

No setup needed. No authentication prompt. The agent just knows.

**Use in instructions:**
> "The current user is {User.DisplayName} ({User.Email}).
> Always use their identity — never ask for their name or email."

#### Layer 2: Dataverse Profile Enrichment (One Action)
Use `User.Email` to look up the user's profile in your Relationship Team / Employees
table in Dataverse. This gives the agent rich context:

- Their **assigned accounts** (so the agent knows Northwind is Sarah's account)
- Their **role** (Relationship Manager, Sales Director, etc.)
- Their **department** and **manager**
- Their **region**

**New Dataverse table: Relationship Team**
| Column            | Type      | Example Data               |
|-------------------|-----------|----------------------------|
| Email             | Text (PK) | sarah.chen@contoso.com     |
| Full Name         | Text      | Sarah Chen                 |
| Role              | Text      | Senior Relationship Manager|
| Region            | Text      | EMEA - UK                  |
| Manager           | Text      | James Rodriguez            |
| Manager Email     | Text      | james.r@contoso.com        |
| Assigned Accounts | Text (multi) | Northwind Traders; Fourth Coffee; Alpine Ski House |

**New Action: Get My Profile**
- Input: `User.Email` (passed automatically — user never sees this)
- Dataverse: look up Relationship Team row
- Returns: role, region, assigned accounts, manager

This means when Sarah says "brief me on Northwind", the agent can also
confirm: "Northwind is one of your assigned accounts" — or warn: "Northwind
isn't in your assigned accounts — do you still want me to pull the briefing?"

#### Layer 3: Microsoft Graph — Calendar & Availability (Power Automate)
Use a Power Automate flow with delegated permissions to call Microsoft Graph:

- **GET /me/calendar/events** → What's on my calendar tomorrow?
- **GET /me/mailboxSettings/automaticRepliesSetting** → Am I on leave?

**Required Entra ID delegated permissions:**
- `User.Read` (profile)
- `Calendars.Read` (calendar events)
- `MailboxSettings.Read` (out-of-office status)

**New Action: Check My Calendar**
- Input: date range (auto-set to "tomorrow" based on conversation context)
- Power Automate flow calls Graph API as the signed-in user
- Returns: meeting times, free slots, OOO status

**This enables killer moments in the demo:**
> **User**: "Brief me on Northwind"
> **Agent**: "I can see you have a 90-minute meeting with Northwind Traders
> tomorrow at 2pm. Here's your briefing..."

The agent didn't ask WHEN the meeting is. It already knew.

---

### What the Agent Does (The Full Agentic Loop — Both Directions)

**PHASE 1 — BEFORE THE MEETING**

User says: **"Brief me on Northwind"**

1. **Identifies the user** — `User.DisplayName` + `User.Email` (built-in)
2. **Enriches the profile** — Dataverse: Relationship Team table (role, assigned accounts)
3. **Confirms context** — checks Northwind is in user's assigned accounts
4. **Checks the calendar** — Graph API: finds the Northwind meeting tomorrow at 2pm
5. **Looks up** the account (Dataverse: Accounts table)
6. **Pulls** product holdings (Dataverse: Product Holdings table)
7. **Pulls** opportunities pipeline (Dataverse: Opportunities table)
8. **Pulls** activity history (Dataverse: Activity History table)
9. **Pulls** key contacts (Dataverse: Contacts table)
10. **REASONS** across all data sources:
    - Spots expiring products (term loan, 31 days)
    - Identifies product gaps (manufacturing + intl trade + no FX = opportunity)
    - Connects previous meeting notes to current gaps
    - Flags engagement gaps (47 days since last contact)
11. **GENERATES** personalised briefing with talking points
12. **ACTS** — messages FX specialist, emails briefing

**PHASE 2 — AFTER THE MEETING**

User says: **"Just finished the Northwind meeting. They want to proceed
with FX hedging, renewal agreed for 3 years, need to send proposal by Friday."**

13. **PARSES** natural language into structured CRM operations
14. **WRITES** meeting activity record (Dataverse)
15. **CREATES** new FX hedging opportunity (Dataverse)
16. **UPDATES** existing term loan renewal opportunity (Dataverse)
17. **CREATES** follow-up task with due date (Planner)
18. **DRAFTS** follow-up email if requested (Outlook)

Steps 1-9 are tool use (reads). Step 10-11 are GenAI reasoning + generation.
Step 12 is agentic action. Steps 13-18 are GenAI understanding + CRM write-back.

The full loop: **READ → REASON → GENERATE → ACT → UNDERSTAND → WRITE BACK**

---

### CRM Data: Dataverse as Your CRM Simulation

Dataverse IS the database underneath Dynamics 365 Sales. The tables we create
are structurally what a D365 customer already has. Frame it in the demo:

> "These tables sit in Dataverse — the same data layer that powers Dynamics 365.
> If you're on Dynamics, the agent connects to your existing CRM. If you use
> Salesforce, HubSpot, or another CRM — same pattern via custom connectors."

---

### What the Agent DOES — Two Phases of Action

This is what separates an agent from a report. The agent doesn't just brief
you and say "good luck." It acts in TWO phases:

#### Phase 1: BEFORE the Meeting (Prep Actions)

These fire automatically or with a single confirmation after the briefing:

| Action | Connector | When/Why |
|--------|-----------|----------|
| 📧 **Email the briefing** | Outlook (Graph) | Always offered. "Want this on your phone?" One tap. |
| 📌 **Post to account team channel** | Teams | Always offered. Shared prep visibility for the account team. |
| 💬 **Ping a product specialist** | Teams | **Contextual**: only if the agent spots an opportunity or product gap. "I've messaged your FX specialist — Northwind is doing £2M+ trade volume with no hedging product." |
| 📝 **Generate a meeting agenda** | GenAI generation | **Contextual**: based on what the data reveals — the agent drafts agenda items. "1. Address overdue loan review, 2. Discuss FX hedging, 3. Explore deposit growth." |
| 📋 **Create a prep task** | Planner / To Do | **Contextual**: only when there's something to chase before the meeting. "Get latest credit assessment from risk team before 2pm." |

#### Phase 2: AFTER the Meeting (Close-Out Actions)

This is the part nobody expects. After the meeting, the RM comes back:

> **User**: "Just finished the Northwind meeting"
>
> **Agent**: "How did it go? What should I capture?"
>
> **User**: "Went well. They want to go ahead with the FX hedging product.
> John Smith is the contact for that. Renewal on the term loan is agreed
> for another 3 years. Need to follow up with a formal proposal by Friday."

The agent then:

| Action | Connector | What it does |
|--------|-----------|--------------|
| 📝 **Log meeting notes** | Dataverse (write) | Creates an Activity record on the account with structured meeting minutes — extracted from the RM's natural language summary |
| 📊 **Create/update opportunity** | Dataverse (write) | Creates: "FX Hedging — Northwind Traders" opportunity, assigns contact John Smith, sets stage to "Proposal" |
| ✅ **Update existing opportunity** | Dataverse (write) | Updates the term loan renewal opportunity: status → "Agreed", term → 3 years |
| 📋 **Create follow-up task** | Planner / To Do | "Send formal FX hedging proposal to Northwind" — due Friday, assigned to the RM |
| 📧 **Draft follow-up email** | Outlook (Graph) | Drafts (not sends) a thank-you email to the client contact referencing what was discussed — RM reviews before sending |

#### Why Phase 2 is the Real "Only GenAI Can Do This" Moment

Point this out in the demo:

> "Phase 1 — the briefing — is impressive. But Phase 2 is where the agent
> becomes indispensable.
>
> The RM said three sentences of natural language. The agent understood that
> 'they want to go ahead with FX hedging' means CREATE AN OPPORTUNITY.
> That 'renewal is agreed for 3 years' means UPDATE THE EXISTING OPPORTUNITY.
> That 'formal proposal by Friday' means CREATE A TASK WITH A DUE DATE.
>
> No automation flow can parse that. No form can capture that as naturally.
> The RM just talks, and the CRM gets updated. THAT is the GenAI moment."

#### The Agentic Pattern

```
BEFORE THE MEETING:
  "Brief me on Northwind" →
    READ CRM → REASON → GENERATE briefing → TAKE ACTIONS (notify, task, email)

AFTER THE MEETING:
  "Just finished with Northwind, here's what happened..." →
    UNDERSTAND natural language → WRITE BACK to CRM → CREATE tasks → DRAFT comms
```

The agent works in BOTH directions. It reads the CRM to prepare you.
Then it writes back to the CRM based on what you tell it. The RM never
opens the CRM directly.

---

### Dataverse Setup (Pre-Build)

You need 6 tables — modelling a simplified CRM for relationship management.
More tables than before, but each one is simple.

**Table 1: Accounts**
| Column            | Type      | Example Data                |
|-------------------|-----------|-----------------------------|
| Account Name      | Text (PK) | Northwind Traders           |
| Industry          | Choice    | Manufacturing               |
| Tier              | Choice    | Gold / Silver / Bronze      |
| Region            | Text      | EMEA - UK                   |
| Relationship Since| Date      | 2019-03-15                  |
| Annual Revenue    | Currency  | £450,000                    |
| Risk Flag         | Yes/No    | No                          |

*Populate 6-8 accounts so you can show it works for any client.*

**Table 2: Contacts**
| Column          | Type      | Example Data                  |
|-----------------|-----------|-------------------------------|
| Contact ID      | Auto-num  | CON-001                       |
| Account         | Lookup    | Northwind Traders             |
| First Name      | Text      | John                          |
| Last Name       | Text      | Smith                         |
| Job Title       | Text      | Finance Director              |
| Email           | Text      | j.smith@northwind.com         |
| Phone           | Text      | +44 7700 900123               |
| Primary Contact | Yes/No    | Yes                           |

*2-3 contacts per account. Gives the agent someone to reference and email.*

**Table 3: Product Holdings**
| Column          | Type      | Example Data                  |
|-----------------|-----------|-------------------------------|
| Holding ID      | Auto-num  | PH-001                        |
| Account         | Lookup    | Northwind Traders             |
| Product Type    | Choice    | Current Account / Term Loan / Overdraft / FX / Deposits / Cards |
| Description     | Text      | 3-year term loan, secured     |
| Value/Balance   | Currency  | £250,000                      |
| Start Date      | Date      | 2023-06-01                    |
| Renewal/Maturity| Date      | 2026-06-01                    |
| Status          | Choice    | Active / Under Review / Expiring |

*This is the key table. Give Northwind a mix of products with one
approaching renewal. Give a "healthy" client a clean portfolio.
Deliberately leave a GAP — e.g., Northwind does international trade
(Manufacturing) but has no FX hedging product. The agent should spot this.*

**Table 4: Opportunities**
| Column          | Type      | Example Data                  |
|-----------------|-----------|-------------------------------|
| Opportunity ID  | Auto-num  | OPP-001                       |
| Account         | Lookup    | Northwind Traders             |
| Name            | Text      | Term Loan Renewal             |
| Product Type    | Text      | Term Loan                     |
| Value           | Currency  | £250,000                      |
| Stage           | Choice    | Prospect / Proposal / Agreed / Lost |
| Est. Close Date | Date      | 2026-06-01                    |
| Owner           | Text      | Sarah Chen                    |

**Table 5: Activity History**
| Column          | Type      | Example Data                  |
|-----------------|-----------|-------------------------------|
| Activity ID     | Auto-num  | ACT-001                       |
| Account         | Lookup    | Northwind Traders             |
| Type            | Choice    | Meeting / Call / Email / Note  |
| Subject         | Text      | Q1 Review Meeting             |
| Date            | DateTime  | 2026-03-15                    |
| Summary         | Text (ML) | Discussed term loan renewal... |
| Logged By       | Text      | Sarah Chen                    |

*3-5 activities per account. The agent uses these to show recent engagement
history and avoid asking "when did you last speak to them?"*

**Table 6: Relationship Team** (replaces old Sales Team table)
| Column            | Type      | Example Data               |
|-------------------|-----------|----------------------------|
| Email             | Text (PK) | sarah.chen@contoso.com     |
| Full Name         | Text      | Sarah Chen                 |
| Role              | Text      | Senior Relationship Manager|
| Region            | Text      | EMEA - UK                  |
| Manager           | Text      | James Rodriguez            |
| Manager Email     | Text      | james.r@contoso.com        |
| Assigned Accounts | Text (multi) | Northwind Traders; Fourth Coffee; Alpine Ski House |

---

### Demo Flow (30 minutes)

#### Act 1: The Problem (3 mins)
> "Quick show of hands — who here manages client or customer relationships?
>
> You know the prep ritual. Meeting tomorrow. Open the CRM — check the
> account. Check their products. Check the opportunities pipeline.
> Check when you last spoke to them. Check who the key contacts are.
> That's five screens, 30 minutes, before you've even thought about
> what to actually SAY in the meeting.
>
> And here's the thing — Power Automate could pull all that data.
> But can it look at a client's product portfolio and notice they're
> a manufacturing company doing international trade with no FX hedging
> product? Can it look at a term loan expiring in 6 weeks and suggest
> you open the renewal conversation? Can it generate talking points?
>
> That's not retrieval. That's reasoning. That's why you need an agent."

#### Act 2: Build the Agent (20 mins)

**Step 1 — Create the Agent & Set Instructions (4 mins)**
- Create agent: "Contoso Relationship Manager Agent"
- Instructions (this is where the magic is):
  > "You are a relationship manager assistant for Contoso.
  > The current user is {User.DisplayName} ({User.Email}).
  > Never ask for their name or email — you already know.
  >
  > BEFORE A MEETING — when a user mentions a client or asks for a briefing:
  > 1. Look up the user's profile to find their assigned accounts
  > 2. Look up the client account
  > 3. Pull their product holdings
  > 4. Pull the opportunities pipeline
  > 5. Pull recent activity history
  > 6. Pull key contacts
  > 7. Check the user's calendar for the meeting
  >
  > Then GENERATE a briefing that includes:
  > - Client overview (tier, industry, region, relationship length)
  > - Product holdings summary with upcoming renewals/maturities
  > - Product GAP analysis: based on the client's industry and profile,
  >   identify products they SHOULD have but DON'T
  > - Opportunities pipeline status
  > - Recent engagement summary (last 3 activities)
  > - Key contacts for the meeting
  > - Risk flags: expiring products, overdue renewals, engagement gaps
  > - Recommended talking points based on everything above
  >
  > AFTER A MEETING — when a user describes meeting outcomes:
  > - Extract structured actions from their natural language
  > - Log meeting notes as an Activity record
  > - Create/update Opportunities based on what was discussed
  > - Create follow-up tasks with due dates
  > - Draft follow-up emails if requested
  >
  > Be direct and actionable. If you spot product gaps or risks,
  > lead with them."

- **Talk through**: "Two things to notice here. First, I'm telling the agent
  HOW TO REASON — what counts as a risk, how to spot product gaps.
  Second, this agent works in BOTH directions. It reads the CRM to
  prepare you, then writes back to the CRM after your meeting."

**Step 2 — Connect the Data Actions (10 mins)**
Build ONE action live, show the others pre-built:

- **Action 1 (BUILD LIVE): Get Account Details**
  - Description: "Retrieves account information for a given client name"
  - Input: account name (text)
  - Connector: Dataverse → List rows on Accounts table, filter by name
  - Returns: all account fields
  - **Walk through**: creating the action, mapping the input, testing it

  > "That's the pattern. One action, one Dataverse table, takes about 2 minutes.
  > I've pre-built the remaining actions — same approach."

- **Action 2 (PRE-BUILT): Get Product Holdings**
  - Filters product holdings for the account, active status only

- **Action 3 (PRE-BUILT): Get Opportunities**
  - Retrieves open opportunities for the account

- **Action 4 (PRE-BUILT): Get Activity History**
  - Last 5 activities for the account, ordered by date desc

- **Action 5 (PRE-BUILT): Get Contacts**
  - All contacts linked to the account

- **Action 6 (PRE-BUILT): Log Meeting Activity** (Dataverse WRITE)
  - Creates an activity record on the account — used in Phase 2

- **Action 7 (PRE-BUILT): Create Opportunity** (Dataverse WRITE)
  - Creates a new opportunity record — used in Phase 2

**Step 3 — The Live Conversation: Phase 1 — Before the Meeting (6 mins)**

This is the payoff. Switch to the completed agent.

> **User**: "Brief me on Northwind"
>
> *Four words. The agent calls 7 actions — you can see them firing
> in the test pane.*
>
> **Agent**:
>
> ## Northwind Traders — Briefing for Sarah Chen
> **Meeting**: Tomorrow, 2:00 PM (90 mins) — from your calendar
> **Your role**: Senior Relationship Manager | **Client since**: 2019 (7 years)
>
> ### 📊 Product Holdings
> | Product | Value/Balance | Status | Renewal/Maturity |
> |---------|---------------|--------|-----------------|
> | Current Account | £85,400 | Active | — |
> | Term Loan | £250,000 | Active | **1 June 2026 (31 days)** ⚠️ |
> | Overdraft | £50,000 | Active | Sept 2026 |
> | Fixed Deposit | £120,000 | Active | Dec 2027 |
>
> ### ⚠️ Risk Flags
> - **Term loan renewal in 31 days** — no renewal discussion logged
> - **No engagement in 47 days** — last activity was 15 March (Q1 Review)
>
> ### 💡 Product Gap Analysis
> Northwind is a **manufacturing company** with **£450K annual revenue**
> and **international trade exposure** — but they have **no FX hedging
> product**. Given their profile, this is a significant gap. Consider
> introducing your FX specialist.
>
> ### 📈 Opportunities Pipeline
> | Opportunity | Value | Stage | Est. Close |
> |-------------|-------|-------|------------|
> | Term Loan Renewal | £250,000 | Prospect | 01/06/2026 |
>
> ### 📅 Recent Engagement
> - **15 Mar 2026** — Q1 Review Meeting: Discussed performance, client
>   mentioned expanding into European markets
> - **28 Feb 2026** — Call: Routine check-in, no issues raised
> - **10 Jan 2026** — Email: Sent year-end account summary
>
> ### 👥 Key Contacts
> | Name | Role | Email |
> |------|------|-------|
> | John Smith | Finance Director (Primary) | j.smith@northwind.com |
> | Emma Wilson | CFO | e.wilson@northwind.com |
>
> ### 🎯 Recommended Talking Points
> 1. **Term loan renewal** — expires in 31 days. Open the renewal
>    conversation. Come prepared with terms.
> 2. **FX hedging** — they mentioned expanding into European markets
>    in March. This is your opening to introduce FX products.
> 3. **Engagement gap** — 47 days since last contact. Acknowledge this
>    and reaffirm the relationship.
> 4. **Deposit growth** — £120K in fixed deposits is healthy. Explore
>    whether they have additional cash to place.
>
> ---
> I've pinged your FX specialist (Tom Harris) in the #northwind channel
> to let him know about the European expansion conversation.
>
> 📧 Want me to email this briefing to you?

**Pause. Let this land.**

> "Notice three things:
>
> First — **product gap analysis**. The agent looked at Northwind's
> industry (manufacturing), their business profile (international trade),
> their existing products (no FX), and reasoned: 'this is a gap.'
> No automation can do that. That's GenAI.
>
> Second — **connecting the dots**. The agent linked a comment from
> the March meeting ('expanding into European markets') to the FX
> product gap. That's reasoning across data sources.
>
> Third — **it already took action**. It messaged the FX specialist
> without being asked, because the data warranted it. That's agentic."

**Step 4 — The Live Conversation: Phase 2 — After the Meeting (4 mins)**

> "Now let's say the meeting happened. Sarah comes back."
>
> **User**: "Just finished the Northwind meeting. Went well — they
> want to proceed with FX hedging, John Smith is leading on their side.
> Term loan renewal agreed for another 3 years at current terms. Need
> to send them a formal FX proposal by Friday."
>
> **Agent**:
> Got it. Here's what I've done:
>
> ✅ **Meeting logged** — Activity record created on Northwind Traders
> with your meeting summary
>
> ✅ **New opportunity created**: "FX Hedging — Northwind Traders"
> - Value: TBD (update when you have the proposal)
> - Contact: John Smith
> - Stage: Proposal
>
> ✅ **Opportunity updated**: "Term Loan Renewal"
> - Stage: Prospect → **Agreed**
> - Term: 3 years
>
> ✅ **Follow-up task created**: "Send FX hedging proposal to Northwind"
> - Due: Friday 5 June
> - Assigned to: Sarah Chen
>
> 📧 Want me to draft a follow-up email to John Smith?

**This is the mic-drop moment:**

> "Sarah said four sentences of natural language. The agent understood:
> - 'Want to proceed with FX hedging' → CREATE a new opportunity
> - 'John Smith is leading' → SET the contact on that opportunity
> - 'Term loan renewal agreed, 3 years' → UPDATE the existing opportunity
> - 'Formal proposal by Friday' → CREATE a task with a due date
>
> The RM didn't open the CRM. She didn't fill in a form. She just
> talked, and the CRM got updated. THAT is why this needs GenAI.
> No form, no workflow, no automation flow can parse natural language
> into four different CRM write operations across two tables."

#### Act 3: The Landing (3 mins)
> "Let's recap the full loop:
>
> **Before the meeting**: 'Brief me on Northwind' — four words. The agent
> pulled product holdings, spotted a product gap, connected it to a
> comment from a previous meeting, generated talking points, and messaged
> a specialist. That's reasoning.
>
> **After the meeting**: Four sentences of natural language. The agent
> logged the meeting, created an opportunity, updated another, and
> created a follow-up task. That's action.
>
> The CRM reads itself to prepare you. Then it writes itself based on
> what you tell it. The relationship manager never opens the CRM.
>
> And the person who builds this agent? Still doesn't have to be a developer."

#### Act 3 (Continued): Three Takeaways
> "Three things I want you to take away:
>
> 1. **This agent uses tools** — seven Dataverse actions, just like a human would
>    look up different CRM screens. That's tool use.
>
> 2. **This agent reasons** — it connected 'expiring product + no FX hedging
>    + European expansion plans = opportunity' and acted on it. That's the GenAI
>    moment. No automation flow can do that.
>
> 3. **The user experience** — I didn't fill in a single form. I said 'brief me
>    on Northwind' and got a ready-to-use output. That's the bar for AI agents.
>    If your users are filling in forms in a chat window, you've built a worse
>    form, not a better agent."

---

### Optional "Second Wow" (if time allows)

After the Phase 2 demo, say:

> "One more thing. Let's check a healthy client."

> **User**: "Quick health check on Fourth Coffee"
>
> **Agent**: "Fourth Coffee — looking healthy. Full product suite: current
> account, term loan (renews in 14 months), overdraft, and FX hedging.
> No engagement gaps — you spoke to them 2 weeks ago. No expiring products.
> No risks to flag. One open opportunity for deposit growth at Proposal stage.
> Nothing urgent before your next touchpoint."

This shows the agent doesn't just pattern-match to "warn about everything."
It genuinely reasons about what needs attention and what doesn't.

---

### Demo Strategy: Live Build vs. Finished Agent

| What | Approach | Why |
|------|----------|-----|
| Agent creation + instructions | Build live | Shows the "reasoning instructions" — most important part |
| Dataverse tables | Pre-built | Too slow to create live |
| Action 1 (Get Account) | Build live | Shows the action pattern |
| Actions 2-7 | Pre-built, briefly show | Same pattern, audience gets it |
| Phase 1 conversation (briefing) | Run on FINISHED agent | Payoff must be flawless |
| Phase 2 conversation (write-back) | Run on FINISHED agent | Mic-drop must work |
| "Health check" second client | Live (on finished agent) | Proves it generalises |

### Pre-Demo Preparation Checklist
- [ ] 6 Dataverse tables created with realistic multi-account data
- [ ] 6-8 accounts populated (Northwind = risks + gaps, Fourth Coffee = healthy)
- [ ] Product holdings: Northwind has gap (no FX), Fourth Coffee has full suite
- [ ] Opportunities: Northwind has open term loan renewal
- [ ] Activity history: Northwind has 47-day engagement gap, include March "European expansion" mention
- [ ] Contacts: 2-3 per account with realistic roles
- [ ] Relationship Team table: maps demo user to assigned accounts
- [ ] All 7 actions tested individually and end-to-end
- [ ] Phase 1 (briefing) tested with 3+ different clients
- [ ] Phase 2 (write-back) tested — verify records actually appear in Dataverse
- [ ] Completed agent tested on finished data
- [ ] Blank agent ready for live-build portion
- [ ] FX specialist Teams message tested (or simulated)
- [ ] Test on event network
- [ ] Exact demo prompts written down (both phases + health check)
- [ ] Fallback: second browser tab with finished agent open

---

## THE BRIDGE: When CPS Meets Its Ceiling

*This section is optional bridge material. Use it during the handover if the audience is technical, or skip straight to Part 2 if they're business-focused.*

### Framing

> "What I showed you is genuinely impressive. And for most use cases, Copilot Studio is exactly right. But let me tell you what happens when you scale this to production at a large enterprise..."

### The Growth Story

Tell this as a natural maturity journey — not a criticism, but a graduation path.

**Stage 1: Proof of Value (Copilot Studio)**
- Build the agent fast, prove the concept, get user feedback
- Copilot Studio is PERFECT here — speed to value, low-code, iterate quickly
- "The RM agent we just built? That's Stage 1."

**Stage 2: Production Scale (CPS Stretched)**
- Real CRM has complex data models — you need 19+ parallel queries, not 5
- Output fidelity matters — financial data can't be summarised or truncated
- Performance matters — users won't wait 60 seconds (target: <10s for queries, <30s end-to-end)
- You start hitting platform constraints:
  - Context window limits when passing large JSON through connected agents
  - Platform summarisation layers truncating structured output
  - Tool call limits and deterministic data assembly needs (exact fields, exact order)
  - External API integration (e.g. Companies House) requiring Key Vault secrets
- CPS STILL WORKS — but you're fighting the platform rather than flowing with it
- You introduce aggregator flows, prompt tools, deterministic pipelines to work around limits

**Stage 3: Code-First (AI Foundry)**
- When the workarounds outnumber the features, it's time
- Move the data pipeline to deterministic code (async parallel queries, exact output assembly)
- Keep the LLM for what it's good at: intent classification, disambiguation, formatting
- Full observability, automated evaluation, CI/CD
- "This isn't a failure of Copilot Studio. It's graduation."

### The Key Insight

> "Start in Copilot Studio. Always. It gets you to value in days, not months.
> When a SPECIFIC scenario needs more — and you'll know because you'll feel the limits —
> that scenario graduates to Foundry. You don't migrate everything. You evolve the pieces that need it."

---

## PART 2: THE 5-MINUTE HANDOVER

### Framing: "Right Tool, Right Job"

**Critical rule**: Never position one as "better." The framing is:
> "These are two platforms that serve different needs, different builders,
> and different levels of complexity. And increasingly, they work together."

---

### The Handover Script (suggested)

**You (Copilot Studio presenter) — 2.5 mins:**

> "So you've just seen what Copilot Studio can do. Let me be honest about where
> it's the right choice and where my colleague's platform is the right choice.
>
> **Choose Copilot Studio when:**
>
> 1. **Your builders are business users, not developers.**
>    The people closest to the problem — HR, IT service desk, operations — can
>    build and maintain the agent themselves. That's not a limitation, that's a
>    superpower. The domain expert IS the builder.
>
> 2. **Your agent lives in the Microsoft 365 ecosystem.**
>    If your users are in Teams, if your data is in SharePoint and Dataverse,
>    if your workflows run on Power Automate — Copilot Studio is native to all of that.
>    No plumbing required.
>
> 3. **You need governed, managed deployment at enterprise scale.**
>    DLP policies, environment management, analytics, role-based access —
>    it's all built into the Power Platform admin experience your IT team already knows.
>
> 4. **Your scenario is conversational AI with business process automation.**
>    You just saw that in the RM Briefing Agent — product gap analysis across Dataverse,
>    two-phase read/write against the CRM, natural language converted into structured
>    CRM operations. Knowledge + topics + actions + connectors, working together.
>
> But here's the thing — some scenarios need more.
> When you need multi-model orchestration, custom model fine-tuning,
> complex autonomous agent chains, or deep integration with non-Microsoft systems —
> that's when you graduate to what [colleague's name] is about to show you."

**Foundry colleague — 2.5 mins:**

> **Choose AI Foundry when:**
>
> 1. **Your builders are developers and data scientists.**
>    They want code-level control over orchestration, prompt engineering,
>    and model selection. They think in SDKs, not canvases.
>
> 2. **You need multi-model or multi-agent orchestration.**
>    Imagine the RM agent also needed to analyse uploaded financial statements
>    with a vision model, or process call recordings with speech-to-text before
>    summarising them into the briefing. When you're chaining GPT-4o with custom
>    fine-tuned models, computer vision, and audio pipelines — that's Foundry.
>
> 3. **Your agent needs deep autonomy and stateful reasoning.**
>    Think about when you need the agent to autonomously monitor portfolio risk
>    across 10,000 accounts and proactively alert RMs — not just respond to a request,
>    but continuously plan, execute, observe, and adapt on its own.
>
> 4. **Your solution spans beyond Microsoft 365.**
>    When the RM agent needs to pull live market data from Bloomberg or Reuters,
>    ingest credit ratings from Moody's APIs, or call internal risk engines hosted
>    outside Azure — you need full control over that integration layer.
>
> **And the bridge between us:**
> These aren't competing platforms — they're complementary. The RM agent you just saw
> could call a Foundry-hosted risk scoring model as one of its actions. Copilot Studio
> handles the conversational experience and CRM orchestration; Foundry powers the
> heavy analytical back-end. The best enterprise solutions often use BOTH."

---

### Key Talking Points for Q&A

| Question | Answer Framework |
|----------|-----------------|
| "Can Copilot Studio do everything Foundry does?" | "It's not about capability ceiling — it's about the right builder experience. You just saw the RM agent do product gap analysis, natural-language CRM writes, and multi-phase orchestration — all in Copilot Studio. Foundry optimises for depth-of-control when you need code-level orchestration, custom models, or multi-model pipelines." |
| "Should we start with one and migrate?" | "Start with Copilot Studio for 80% of use cases — the RM Briefing Agent is a great example of what's achievable. When a specific scenario genuinely needs code-level orchestration or custom models, that scenario moves to Foundry. You don't migrate wholesale — you expand." |
| "What about cost?" | "Copilot Studio is message-based pricing, Foundry is consumption-based. The right comparison isn't per-unit cost, it's total cost of ownership including builder time, maintenance, and time-to-value. The RM agent was built by someone who understands banking, not someone who understands infrastructure." |
| "Can they work together?" | "Absolutely. The RM agent could call a Foundry-hosted risk scoring model or credit analysis pipeline as one of its actions. Your business users get the conversational front-end in Copilot Studio, while Foundry powers the complex analytical back-end." |
| "What happens when we hit platform limits?" | "That's a natural evolution, not a problem. If you find the RM agent needs larger context windows for processing lengthy financial documents, parallel queries across thousands of accounts, or precise output formatting for regulatory filings — those are signals to move that specific capability to Foundry. The agent itself stays in Copilot Studio; it just calls Foundry for the heavy lifting." |
| "Can a business user really build what you just showed?" | "Honestly — the full two-phase RM agent needs someone comfortable with Dataverse, connector configuration, and prompt design. But that's a power user or citizen developer with platform training, not a software engineer. The key is that the person who understands relationship management is building the logic, with IT providing guardrails through DLP policies and environment controls." |

---

### Sources
- [Copilot Studio Guidance Docs](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/)
- [Plan your Copilot Studio projects](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/plan-overview)
- [What is Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio)
- [Build 2025: Copilot Studio Announcements](https://www.microsoft.com/en-us/microsoft-copilot/blog/copilot-studio/multi-agent-orchestration-maker-controls-and-more-microsoft-copilot-studio-announcements-at-microsoft-build-2025/)
- [Microsoft Adoption: Copilot Studio](https://enablement.microsoft.com/en-us/ai-agents/copilot-studio/)
- [Azure AI Foundry Documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/)
