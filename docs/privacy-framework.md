# Privacy Framework

Privacy is the make-or-break dimension of multi-agent systems for venture firms. Get this wrong and partners will refuse to engage with the architecture, no matter how impressive the rest of it is. This document covers the privacy-by-design principles that make production deployments actually work.

---

## The starting point

Partners at venture firms handle sensitive information constantly: deal terms, founder personal situations, LP relationships, portfolio company crises, internal disagreements, and their own personal lives. Any system that touches their calendar, email, or meeting recordings is touching all of that simultaneously.

The instinct of most teams building agent systems is to optimize for capability: "let's capture as much context as possible so the agents are smart." That instinct is wrong for venture firms. The right instinct is the opposite: **capture as little as possible while still being useful.**

The principles below are how you build a system partners will actually use.

---

## Principle 1: Opt-in capture, never automatic

Meeting recording, transcript processing, and any form of conversation capture must be opt-in for every single meeting. Default state is *not* capturing.

This is not negotiable. The cost of accidentally capturing one personal or sensitive meeting (a therapist appointment, a board meeting for another company, a private partner conversation) is permanent loss of trust. The cost of asking the partner to actively click "record" before each meeting is a few seconds.

Implementation:
- Meeting capture tools must require explicit per-meeting consent
- No default-on settings for any capture functionality
- When in doubt, do not capture

A useful framing for partners: "the agent only knows what you actively choose to tell it."

---

## Principle 2: Tagged email addresses only

Email integration must be strictly limited to dedicated tagged addresses, not the partner's primary inbox. Standard patterns:

| Address | Purpose | Routes to |
|---------|---------|-----------|
| `deals@firm.com` | Inbound deal flow, deck submissions | Deal Flow Agent |
| `ir@firm.com` | LP communications, investor relations | Fund Ops Agent |
| `ea@firm.com` | Executive assistant tasks, scheduling | Operations Agent |
| `admin@firm.com` | Calendar and logistics | Operations Agent |
| `portco@firm.com` | Portfolio company updates | Portfolio Agent |
| `fellowship@firm.com` | Fellow communications | Fellowship Agent |

The agents have access to these tagged inboxes only. They do not have access to the partners' primary email accounts.

This pattern serves two purposes. First, it creates a clean privacy boundary: anything sensitive stays in the primary inbox and never touches the agent system. Second, it creates clean routing: each tagged address has a designated agent, so there's no ambiguity about who handles what.

When external parties need to engage with the agent system, the firm publishes the appropriate tagged address. When personal or sensitive communication is needed, the partner uses their primary email.

---

## Principle 3: Private calendar items remain private

Calendar integration must respect privacy markers. If a partner marks an event as "private" or "confidential," the agent ignores it. The agent does not ingest the title, the attendees, the location, or any associated content.

Implementation:
- The Operations Agent's daily calendar scan filters out private events at the API level
- Private events do not appear in daily briefs, ever
- If a private event creates a scheduling conflict, the agent flags the conflict generically ("scheduling conflict at 2pm") without exposing details

Partners learn quickly which events to mark private. The system rewards them for using the markers correctly.

---

## Principle 4: Separate briefs per partner

Daily briefs, summaries, and reports must be generated separately for each partner. Never combine partners into a shared daily plan.

Why: each partner has their own meetings, their own relationships, their own priorities. Combining them into a shared brief creates two problems:

1. **Information bleed.** Partner A sees details about Partner B's meetings that Partner B may not have wanted to share.

2. **Cognitive overhead.** Partners have to filter through irrelevant context to find their own.

Separate briefs respect the boundary between partners' individual operating contexts. They also produce shorter, more useful briefs for each individual.

---

## Principle 5: Individual settings reviews before deployment

Before any privacy-sensitive agent (especially the Operations Agent) goes into production, run a 1:1 settings review with each partner. Not a group meeting. A separate conversation with each partner.

The review covers:

- Which meeting types they want captured (always, never, opt-in-each-time)
- Which calendars or calendar segments are visible to the agent
- Which tagged email addresses they want enabled
- How they want to receive daily briefs (format, timing, channel)
- What they want included in or excluded from their brief
- What categories of action items they want surfaced to them

Document each partner's settings explicitly. Treat the document as a privacy contract. Do not deviate from it without explicit re-authorization.

This step is often skipped because it feels slow. It is not slow; it is the cheapest possible insurance against a trust failure that would set the deployment back by months.

---

## Principle 6: Privacy failure mode

Build an explicit failure mode for privacy violations. The mode is:

1. **Stop.** If the agent detects it has captured content from a source that was not explicitly opted-in, stop processing immediately.

2. **Alert.** Notify the chief of staff and the affected partner.

3. **Do not generate output.** No analysis, no recap, no logged mention. The content is treated as if it was never captured.

4. **Document the incident.** Capture what happened, how it happened, and how the system was updated to prevent recurrence.

This is the fire alarm of the architecture. Treat it that way.

---

## Principle 7: Confidentiality between LPs

LP-facing communications must never reference other LPs' commitments, co-investment activity, or side letter terms. Each LP relationship is private from every other LP relationship.

Implementation:
- LP CRM access is scoped to the chief of staff and partners
- LP report templates explicitly exclude cross-LP comparisons
- When drafting LP responses, the agent never references "other LPs" or aggregate LP behavior

This is not just polite; it is a legal requirement in many fund structures.

---

## Principle 8: Human-in-the-loop for sensitive outputs

Any output that touches privacy-sensitive content must route through human review before external delivery. The agent drafts, the human reviews.

Examples:
- LP communications: agent drafts, partner reviews, partner sends
- Portfolio founder updates: agent drafts, partner reviews, partner sends
- Board communications: agent drafts, partner reviews, partner sends

The agent is never the final voice on external communications involving privacy-sensitive content. See the human-in-the-loop boundaries pattern for related principles.

---

## What this looks like in practice

A few concrete patterns from production deployments:

**Daily brief example:**

```
Jackson Daily Brief - Wednesday, May 14, 2026

Your meetings today:

10:00am | Alex Chen (Founder, AcmeCo)
  Context: Pipeline company. First meeting per Dakar's outreach last week.
  History: AcmeCo scored 7/10 on thesis fit. Dakar's first-look memo is in
  Drive. Last touchpoint: deck arrived Mar 28.
  Prep note: Alex previously raised from First Round; check for any conflict.

2:00pm | LP check-in with Susan Marquez
  Context: Quarterly call. Last touchpoint: April 12 (warm intro disposition).
  History: Susan referred two deals in Q1, both passed. Foster has draft
  talking points in Drive.

[private event 3:00-4:00pm]

Flags:
- Three pipeline companies in your purview have no scheduled follow-up
  (see Dakar's force-push queue)
- One portfolio company (Track 1) is 92 days since last check-in
```

Notice what is included and what is not:
- External meetings appear with prep context
- Private events appear only as time blocks, no details
- Other partners' activities are absent
- All flagged items relate specifically to this partner's portfolio

**What the partner sees vs what the agent has access to:**

The agent has access to: the firm's CRM, the tagged email addresses, the partner's calendar (excluding private events), and the partner's explicitly opted-in meetings.

The agent does not have access to: the partner's primary email, the partner's text messages, the partner's personal calendar, other partners' calendars or briefs, or any non-opted-in conversation content.

---

## The trust dividend

When privacy is handled this carefully, something useful happens: partners start to trust the system enough to opt into more of it over time. The Operations Agent starts with limited access. Six months in, the partner has opted into meeting capture for more meeting types because the privacy discipline has held.

The reverse is also true. If privacy is treated as an afterthought, partners pull back over time. The system never reaches its full value because the trust never accumulates.

Build for the long game. The discipline pays off.

---

## Related reading

- [Architecture Overview](architecture-overview.md) — Why Internal Operations is Priority 4, not Priority 1
- [Phased Deployment](phased-deployment.md) — The settings review pre-requisites
- [Human-in-the-Loop Boundaries](../patterns/human-in-the-loop-boundaries.md) — Where review is required

---

*Part of the [VC Agent Architecture](../README.md) reference, maintained by [BoyTwigg Consulting](https://github.com/boytwigg/BoyTwigg-Consulting).*
