# Coordination Protocols

Multi-agent systems fail when the agents step on each other. This document covers the handoff protocols that keep five specialized agents coordinated without duplicating work or stepping on partner relationships.

---

## The core principle

> Agents coordinate through structured handoffs, not by accessing each other's state.

Every cross-agent interaction follows the same pattern: the upstream agent produces a structured output, hands it to the downstream agent, and stops touching the work. The downstream agent picks it up, processes it, and owns it from that point forward.

This sounds bureaucratic. It is the only way a multi-agent system actually works in production. When agents read and write each other's data directly, you get race conditions, duplicate work, and conflicting outputs. When they coordinate through explicit handoffs, you get clear ownership and clear audit trails.

---

## The seven critical handoffs

In a five-agent VC architecture, there are seven handoffs that come up repeatedly. Document them explicitly. Build the workflows around them.

### Handoff 1: Deal Flow → Fund Operations (LP referral)

**Trigger:** An LP refers a deal through the inbound deal pipeline.

**Flow:**
1. Deal Flow Agent receives the referral via the deals@ inbox or a website form
2. Deal Flow Agent logs the deal with the LP source tagged
3. Deal Flow Agent runs first-look analysis and routes to the partner for review
4. Deal Flow Agent sends a structured handoff to Fund Operations Agent:
   - LP identifier
   - Deal reference
   - Engagement timestamp
   - Disposition status (in review, advancing, passed)
5. Fund Operations Agent updates the LP CRM with the referral engagement
6. Fund Operations Agent does not contact the LP about the deal; that stays with Deal Flow

**Why this matters:** Without this handoff, the LP either gets two acknowledgments (from both agents) or gets ghosted. Both kill referral flow.

---

### Handoff 2: Operations → Deal Flow (calendar context)

**Trigger:** A meeting is scheduled with a pipeline company.

**Flow:**
1. Operations Agent's daily calendar scan identifies the meeting
2. Operations Agent cross-references against the deal log
3. Operations Agent sends a structured handoff to Deal Flow Agent:
   - Meeting time
   - Company reference
   - Attendee list
   - Existing deal context
4. Deal Flow Agent prepares pre-meeting context (deal memo, latest analysis, open questions)
5. Deal Flow Agent surfaces the context in the partner's morning brief through Operations

**Why this matters:** The partner walks into the meeting prepared. Without this handoff, they're scrambling at the last minute or relying on memory.

---

### Handoff 3: Operations → Fund Operations (tagged email routing)

**Trigger:** An email arrives at the `ir@` tagged inbox.

**Flow:**
1. Operations Agent receives the email
2. Operations Agent classifies the email (LP question, capital call response, co-invest inquiry, general)
3. Operations Agent routes the email to Fund Operations Agent with structured metadata:
   - Sender identifier (cross-referenced against LP CRM)
   - Classification
   - Urgency flag
4. Fund Operations Agent drafts a response and routes to the partner for review

**Why this matters:** Without explicit routing, the email either gets answered twice or sits in a shared inbox waiting for someone to notice it.

---

### Handoff 4: Portfolio → Fund Operations (LP intro coordination)

**Trigger:** Portfolio Agent identifies a warm intro opportunity for a portfolio company's Series A through an LP relationship.

**Flow:**
1. Portfolio Agent identifies the target VC and potential LP connection
2. Portfolio Agent sends a structured query to Fund Operations Agent:
   - LP identifier
   - Target VC
   - Connection rationale
3. Fund Operations Agent checks the LP CRM for current engagement status
4. Fund Operations Agent returns: connection strength, recent touchpoints, suggested approach
5. Portfolio Agent drafts the intro request for partner approval
6. Once approved, the intro is sent by the partner (not the agent)

**Why this matters:** Without this coordination, the same LP could be asked for multiple intros in the same week, damaging the relationship. The agents must check with each other before tapping a relationship.

---

### Handoff 5: Operations → Portfolio (mention extraction)

**Trigger:** An opt-in meeting transcript references a portfolio company.

**Flow:**
1. Operations Agent processes the transcript (opt-in meetings only)
2. Operations Agent extracts company mentions with structured context: company, what was said, what was decided, next step
3. Operations Agent sends a structured handoff to Portfolio Agent
4. Portfolio Agent updates the company profile with the mention
5. Portfolio Agent surfaces the mention in the next weekly digest

**Why this matters:** Partner conversations contain enormous portfolio context that would otherwise be lost. The handoff captures it without requiring the partner to manually log it.

---

### Handoff 6: Portfolio → Fellowship (fellow-portfolio match)

**Trigger:** Fellowship Agent identifies a fellow whose skills match a portfolio company's need.

**Flow:**
1. Fellowship Agent reviews fellow skill profiles against portfolio company support requests
2. Fellowship Agent identifies a potential match
3. Fellowship Agent sends a structured handoff to Portfolio Agent:
   - Fellow identifier
   - Match rationale
   - Suggested engagement type (one-time consult, project-based, ongoing)
4. Portfolio Agent verifies the match makes sense given current company context
5. If verified, Portfolio Agent facilitates the intro through the partner

**Why this matters:** Both agents have partial information. The fellow agent knows fellow capacity and skills. The portfolio agent knows current company needs. The handoff combines both.

---

### Handoff 7: All agents → Chief of Staff / Partner (escalation)

**Trigger:** Any agent detects a situation requiring human judgment.

**Flow:**
1. Agent identifies the trigger (urgent inbound, privacy concern, ambiguous routing, etc.)
2. Agent sends an escalation notification with structured context:
   - What happened
   - Why it requires escalation
   - Suggested next steps
   - Time sensitivity
3. Chief of Staff (or relevant partner) reviews and decides
4. Decision is logged and the agent proceeds

**Why this matters:** Agents should escalate liberally. False positives are cheap. False negatives (failing to escalate something important) are expensive. The structured escalation format makes it easy for the human to make a fast decision.

---

## What handoffs are NOT

A few patterns that look like handoffs but aren't:

### Not: Direct database access

Agent A does not read Agent B's database tables directly. Even when the underlying CRM is shared, each agent reads and writes through its own functional scope. Cross-agent context comes through explicit handoffs, not shared mutations.

### Not: Notifications without action

A notification like "FYI this happened" without a clear next step is not a handoff. It is noise. Every handoff has a defined action the receiving agent will take.

### Not: Async fire-and-forget

Handoffs include enough context for the receiving agent to act without needing follow-up from the originating agent. If the receiving agent has to ask questions back to clarify the handoff, the handoff was incomplete.

---

## Building handoffs in practice

When deploying this architecture, build handoffs in this order:

1. **Document the handoff inventory.** What handoffs does the firm need? Use the seven above as a starting point but expect 2-3 firm-specific ones.

2. **Define the structured format for each.** What fields does the handoff payload contain? Use JSON schemas if possible, structured prose if not.

3. **Implement one at a time.** Build the upstream agent's emission, then the downstream agent's reception. Test end-to-end. Then move on.

4. **Add observability.** Every handoff should be logged: when it happened, what was sent, what was done with it. This is how you debug coordination failures.

5. **Set up cross-agent SLAs.** How fast must the downstream agent act on a handoff? Hours? Minutes? The SLA depends on the urgency of the work.

---

## The "single sync" principle

One pattern that comes up repeatedly in production: **when multiple agents could touch the same relationship, route through a single sync conversation.**

Example: an LP could be relevant to Deal Flow (referred a deal), Fund Ops (their fund commitment), and Portfolio (an intro request for a portfolio company). Without coordination, three agents might surface three different things about this LP in the same week.

The pattern: each agent surfaces its own concerns, and the chief of staff (or partner) runs a single sync conversation that addresses all three. The handoffs feed the sync; they don't bypass it.

This keeps the LP experience coherent ("BAG reached out about three different things in a coordinated way") rather than fragmented ("BAG sent me three emails this week about different things").

---

## When handoffs fail

A few common failure modes and how to fix them:

### Duplicate work

Two agents process the same input. Usually caused by overlapping trigger conditions. Fix: make trigger conditions mutually exclusive at the routing layer, not within each agent.

### Lost handoffs

Agent A emits a handoff, Agent B never picks it up. Usually caused by missing observability. Fix: log every handoff at both emission and reception. Set up alerts for emissions without matching receptions.

### Stale context

Agent A sends a handoff with context that becomes stale before Agent B acts. Usually caused by SLAs that are too loose. Fix: tighten the SLA, or include freshness metadata so Agent B can re-pull context if needed.

### Ownership confusion

Both agents think they own the next step. Usually caused by ambiguous handoff schemas. Fix: every handoff explicitly names the receiving agent and the action they will take.

---

## Related reading

- [Architecture Overview](architecture-overview.md) — The five-agent topology
- [Privacy Framework](privacy-framework.md) — Handoffs and privacy boundaries
- [Phased Deployment](phased-deployment.md) — When to build handoffs during rollout

---

*Part of the [VC Agent Architecture](../README.md) reference, maintained by [BoyTwigg Consulting](https://github.com/boytwigg/BoyTwigg-Consulting).*
