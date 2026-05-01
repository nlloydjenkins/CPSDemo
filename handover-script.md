# Handover Script: Nick (Copilot Studio) ↔ Divye (AI Foundry)

## Timing: ~5 minutes — conversational back-and-forth

*Deliver this immediately after Nick's Act 3 landing ("And the person who builds this? Still not a developer."). Divye joins Nick at the front. This should feel like two colleagues having a natural conversation, not two monologues.*

---

### The Conversation

**NICK:**
> "So — that agent reads the CRM, reasons about product gaps, writes back four updates from four sentences. Divye, you've been watching. What did you see?"

**DIVYE:**
> "What stood out is how naturally it moved between reading data, reasoning about it, and acting on it. The product gap analysis — cross-referencing industry, trade profile, and existing products — that's genuine reasoning. And the natural-language debrief turning into structured CRM updates? That's a proper agent."

**NICK:**
> "Thanks. And I know your approach is very different from mine. I didn't write a single line of code to build that. You — you write code."

**DIVYE:**
> "I do. And that's the key difference. What Nick just built, he built in Copilot Studio's visual designer. In AI Foundry, I'm writing C#, Python, or JavaScript. I'm using SDKs. And that gives me something specific — I get to choose my orchestration framework."

**NICK:**
> "What do you mean by that?"

**DIVYE:**
> "So Nick's agent had — what — six or seven tools? Product holdings, opportunities, activity history, contacts, and the write-back actions. That works brilliantly. But think about a real enterprise scenario where you've got dozens of data sources and actions — market data feeds, internal risk engines, regulatory APIs, all alongside the CRM. When I'm writing code, I can define exactly when each tool gets called and in what order — I'm building the orchestration graph myself."

**NICK:**
> "And that's a different way of working. My orchestration is AI-driven — the platform reads descriptions and decides what to call, which is great because I didn't have to write any routing logic at all. When you want that level of explicit control over a large number of tools, writing it in code is the natural approach."

**DIVYE:**
> "Same with context management. Nick's agent had a really clean conversation — brief me, then debrief me. Two clear phases. But imagine an agent working through a long, complex process — a regulatory review with dozens of steps, or a research workflow that builds on itself over many interactions. In code, I have direct control over exactly what context the model sees at each step. I can shape the conversation window precisely."

**NICK:**
> "And there's the output assembly piece. My agent produces great briefings — the model formats them naturally. But Divye, if someone needs deterministic structured output — every field in a specific order, exact labels, nothing paraphrased — that's where code shines, right?"

**DIVYE:**
> "Right. In Foundry, when data moves between agents in a pipeline, I control exactly what happens to it. I can preserve every field, every label, every number — and assemble the final output deterministically. Code gives you that precision when you need it."

**NICK:**
> "And where does that agent end up? Mine lives in Teams, on a website, in the channels our users already work in."

**DIVYE:**
> "Mine can too — Foundry agents publish to Teams and Microsoft 365 Copilot. But code-first also means I can embed the agent directly into a custom application. A bespoke internal platform, a mobile app, a proprietary tool — wherever the development team wants to put it."

**NICK:**
> "So it's about the builder, the complexity of the orchestration, and where the agent lives."

**DIVYE:**
> "Right. And the important thing — Nick and I both feel strongly about this — is that these aren't competing choices."

**NICK:**
> "Not at all. The RM agent I showed you could call a Foundry-hosted agent as one of its actions. The RM still talks to Copilot Studio. Same experience, same Teams interface. Foundry powers a specific capability behind the scenes."

**DIVYE:**
> "The user never knows. They just get a better answer. Different capabilities, working together. Complementary, not competing."

**NICK:**
> "So — want to show them what the code side looks like?"

**DIVYE:**
> "Let's do it."

*Nick steps aside. Divye transitions to his demo.*

---

## Q&A BACKUP — Joint Answers

*For questions during/after Q&A. Nick and Divye can tag-team these.*

| Question | Who answers | Answer |
|----------|-------------|--------|
| "Can Copilot Studio do everything Foundry does?" | Nick | "Both platforms are incredibly capable. The difference is how you build. I build visually, Divye builds in code. When your scenario needs custom orchestration logic, a specific framework, or embedding into a bespoke application — that's where code-first makes sense." |
| "Should we start with one and migrate?" | Nick | "They're not stages — they're different approaches for different needs. Some scenarios are perfect for Copilot Studio. Some need code. Often the best solution uses both together." |
| "Can they work together?" | Divye | "Absolutely. A Copilot Studio agent can call a Foundry-hosted agent as an action. Your users get the conversational experience; Foundry powers specialised capabilities behind the scenes. One solution, two platforms." |
| "What about cost?" | Both | Nick: "CPS is message-based pricing." Divye: "Foundry is consumption-based." Nick: "The right comparison is total cost of ownership — builder time, maintenance, and time-to-value." |
| "When should we use Foundry instead?" | Divye | "When your team are developers who want to work in C#, Python, or JavaScript. When you need a specific orchestration framework. When the agent needs to live inside a custom application rather than a standard channel. It's about the builder and the deployment target." |
| "Can a business user really build what you showed?" | Nick | "The full two-phase RM agent needs someone comfortable with Dataverse and connector configuration — a power user, not a software engineer. The key is that the person who understands relationship management builds the logic. IT provides the guardrails." |

---

## STAGE DIRECTIONS

| Moment | Nick | Divye |
|--------|------|-------|
| During Nick's demo | Presenting | Off to the side, visible but not distracting |
| Nick's handover speech | Standing, delivering | Steps closer, ready |
| "Divye — over to you" | Steps aside, stays visible | Takes centre, no awkward pause |
| Divye's section | Nods at references to RM agent | Presenting |
| "Let me show you..." | Sits or moves to side | Transitions to his demo setup |
| Q&A | Both standing, tag-team | Both standing, tag-team |

---

## KEY PRINCIPLES

1. **Never compete.** The framing is "different approaches for different needs" — never "mine is better."
2. **Reference the demo.** Every Foundry point should connect back to the RM agent the audience just saw. Keep it concrete.
3. **The bridge is the message.** The most powerful takeaway is that they work together. Hit this hard.
4. **Neither platform has limits.** Don't frame either as having a ceiling. They're complementary tools.
5. **Seamless transition.** Practice the handover moment so there's no dead air. Nick finishes, Divye starts — one flow.
