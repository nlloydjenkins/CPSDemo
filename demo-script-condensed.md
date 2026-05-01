# RM Briefing Agent — Condensed Demo Script
## 30-Minute Demo Cue Card

---

## ACT 1: THE PROBLEM (3 mins)

> "Hands up — who manages client relationships?
>
> You know the ritual. Meeting tomorrow. Five CRM screens. 30 minutes
> of clicking before you've even thought about what to SAY.
>
> Power Automate could pull that data. But can it spot that a
> manufacturing client doing international trade has no FX hedging?
> Can it generate talking points? That's reasoning. That's an agent."

---

## ACT 2: BUILD (20 mins)

### Step 1 — Agent + Instructions (4 mins)
- Create: **"Contoso Relationship Manager Agent"**
- Paste instructions (have them ready)
- **Talk through**: "I'm telling it HOW TO REASON — what's a risk,
  how to spot product gaps. And it works BOTH directions — reads
  the CRM to prepare you, writes back after."

### Step 2 — Connect Actions (10 mins)
- **BUILD LIVE**: Action 1 — Get Account Details (Dataverse → Accounts)
- **SHOW PRE-BUILT**: Actions 2-7 (Product Holdings, Opportunities,
  Activity History, Contacts, Log Meeting, Create Opportunity)
- > "Same pattern. One action, one table, two minutes each."

### Step 3 — PHASE 1: Before the Meeting (6 mins)

**Switch to finished agent.**

**You type**: `Brief me on Northwind`

**Agent responds with** (audience sees this appear):
- 📊 Product holdings table (Current Account, Term Loan ⚠️, Overdraft, Deposit)
- ⚠️ Risk: Term loan renewal in 31 days, 47-day engagement gap
- 💡 Product gap: Manufacturing + intl trade + NO FX hedging
- 📈 Pipeline: Term Loan Renewal at Prospect stage
- 📅 Recent activity (Q1 review — "expanding into European markets")
- 👥 Key contacts (John Smith, Emma Wilson)
- 🎯 Talking points (renewal, FX hedging, engagement gap, deposits)
- ✅ Already messaged FX specialist Tom Harris

**PAUSE. Then say:**
> "Three things. First — product gap analysis. It cross-referenced
> industry, trade profile, and existing products. No automation does that.
>
> Second — it connected a March meeting note about 'European markets'
> to the FX gap. Reasoning across data sources.
>
> Third — it already messaged the FX specialist. Without being asked."

---

### Step 4 — PHASE 2: After the Meeting (4 mins)

> "Meeting's done. Sarah comes back."

**You type**: `Just finished the Northwind meeting. Went well — they want
to proceed with FX hedging, John Smith is leading. Term loan renewal
agreed for 3 years. Need to send them a formal FX proposal by Friday.`

**Agent responds:**
- ✅ Meeting logged (Activity record created)
- ✅ New opportunity: "FX Hedging — Northwind Traders" (Stage: Proposal)
- ✅ Opportunity updated: Term Loan Renewal → Agreed, 3 years
- ✅ Task created: "Send FX proposal" — due Friday
- 📧 Offers to draft follow-up email

**MIC-DROP LINE:**
> "Four sentences of natural language. The agent created an opportunity,
> updated another, logged the meeting, created a task. She never
> opened the CRM. No form can do that. THAT is why this needs GenAI."

---

## ACT 3: THE LANDING (3 mins)

> "Full loop:
>
> BEFORE: 'Brief me on Northwind' — four words. Product holdings,
> gap analysis, talking points, specialist notified.
>
> AFTER: Four sentences. Meeting logged, opportunities updated,
> task created.
>
> The CRM reads itself to prepare you. Then writes itself from
> what you tell it. The RM never opens the CRM.
>
> And the person who builds this? Still not a developer."

---

## BONUS: Quick Health Check (if time)

**You type**: `Quick health check on Fourth Coffee`

**Agent**: "Looking healthy. Full product suite, no expiring products,
spoke to them 2 weeks ago. No risks. One open opportunity at
Proposal stage. Nothing urgent."

> "It doesn't just warn about everything. It reasons about what
> actually needs attention."

---

## KEY PHRASES TO HIT

| Moment | Say this |
|--------|----------|
| After gap analysis | "No automation can cross-reference industry profile against product portfolio. That's GenAI." |
| After Phase 2 | "She just talked, and the CRM got updated." |
| Landing | "The CRM reads itself to prepare you. Then writes itself." |
| If asked about forms | "If users are filling forms in a chat window, you've built a worse form, not a better agent." |

---

## WHAT THE AGENT NEVER ASKED

Highlight these — they prove the agent "knows":
- ❌ Never asked the user's name (Entra ID)
- ❌ Never asked which accounts they manage (Dataverse lookup)
- ❌ Never asked when the meeting is (Graph Calendar)
- ❌ Never asked to fill in any form fields
- ✅ User typed 4 words. Agent made 7 tool calls.
