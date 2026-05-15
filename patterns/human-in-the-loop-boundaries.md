# Pattern: Human-in-the-Loop Boundaries

The fastest way to destroy partner trust in an agent system is to let the agent make a decision that should have been the partner's. This pattern documents where automation ends and partner judgment must begin.

---

## The core insight

> The agent does the work. The partner makes the call.

This sounds simple. In practice, the boundary is fuzzy and gets violated constantly. Teams build systems that "summarize this deal" but the summary is so opinionated it's effectively a recommendation. Teams build systems that "draft this LP email" but the draft is so polished it gets sent as-is without partner review.

The boundary needs to be explicit and architectural, not a matter of trust or hope.

---

## The one-pager problem

The clearest example of why this boundary matters is the deal one-pager.

A deal one-pager typically contains:

- Company overview (what they do, stage, last raise)
- Founder background
- Market analysis (TAM, growth, timing)
- Competitive landscape
- Business model assessment
- Investment recommendation
- Specific risks and concerns
- Why we should invest (conviction rationale)

The first five sections are objective. Research-heavy, judgment-light. An agent can handle them well.

The last three sections require conviction. They require the partner to take a position. They cannot be automated without destroying their purpose.

Here's the failure mode: if you build a system that automates the entire one-pager, including the recommendation and conviction sections, two things happen.

1. The partner stops building conviction themselves. They read the agent's recommendation and either agree or disagree, but they're reacting to the agent's framing rather than developing their own.

2. The investment committee discussion becomes about the agent's recommendation, not about the deal. The conversation shifts from "what do we think about this company" to "do we agree with the agent's take."

Both are bad. The agent has displaced the partner judgment that the investment committee exists to surface.

---

## The pattern

For every output that involves judgment, explicitly split the work between two zones:

### Zone 1: Automated (agent-only)

Objective, research-heavy work that benefits from consistency and speed:

- Company background research
- Founder background research
- Market sizing (with methodology)
- Competitive landscape mapping
- Business model summary
- Standard term comparisons
- Historical context (what has this deal looked like vs comparable deals?)

### Zone 2: Partner-required (human-only)

Subjective, judgment-heavy work that requires conviction and accountability:

- Investment recommendation
- Conviction rationale
- Specific risks the partner sees
- Strategic fit assessment
- Why this deal vs others in the pipeline
- Decision (advance, pass, deeper review)

The one-pager template explicitly marks Zone 2 sections as **"Partner POV Required"** with placeholder language. The agent fills Zone 1 completely. The partner fills Zone 2 entirely.

---

## What partner-required sections look like in practice

A one-pager with explicit zone boundaries:

```
[ZONE 1: AGENT-COMPLETED]

Company Overview
[completed by agent]

Founder Background
[completed by agent]

Market Analysis
[completed by agent with methodology]

Competitive Landscape
[completed by agent]

Business Model
[completed by agent]

[ZONE 2: PARTNER POV REQUIRED]

Investment Recommendation
[ PARTNER: pass | advance | deeper review ]

Conviction Rationale
[ PARTNER: 2-3 sentences on why this deal is or isn't interesting
beyond what the data shows ]

Specific Risks
[ PARTNER: top 3 concerns the agent's research may have missed ]

Strategic Fit
[ PARTNER: how this fits the current portfolio composition and
why this is the right deal to do now ]
```

The visual separation matters. Partners learn quickly that they're expected to fill Zone 2. They don't pass an empty Zone 2 forward; they own it.

---

## Other examples of the boundary

The one-pager is the clearest case, but the same pattern applies elsewhere:

### LP communications

**Zone 1 (agent):** Pull fund performance data, format the standard sections of the quarterly report, draft initial response to LP inquiries.

**Zone 2 (partner):** Approve the narrative framing, add the partner letter, decide what to disclose vs what to handle in a call, sign off before sending.

The agent never sends external LP communications without partner review. The agent prepares the draft; the partner sends it.

---

### Founder outreach

**Zone 1 (agent):** Research the company, draft the cold email with specific observations, identify relevant team members to cc.

**Zone 2 (partner):** Approve the email, add any personal touches, decide whether to send (the partner may know context the agent doesn't).

Some firms allow agents to send outbound emails directly to founders if the email meets specific criteria (under 150 words, cc's the right partner, follows the firm's voice). This works in practice. The key is that *any* email above a complexity threshold requires partner approval.

---

### Term sheet review

**Zone 1 (agent):** Benchmark terms against NVCA standards and the firm's historical terms, flag deviations with severity ratings, calculate dilution and reserve implications.

**Zone 2 (partner):** Decide which deviations to push back on, which to accept, which to escalate to external counsel.

The agent never negotiates terms. The agent surfaces what's standard vs non-standard. The partner (or external counsel) handles negotiation.

---

### Portfolio company crisis response

**Zone 1 (agent):** Surface the crisis signal (down round indicator, leadership departure, major customer loss), pull historical context, identify relevant network resources.

**Zone 2 (partner):** Decide how to respond, what to offer, when to engage, whether to bring in board observers or other partners.

Crisis response is high-stakes and high-judgment. The agent's job is to make sure the partner sees the signal early, not to recommend what to do about it.

---

## Why this pattern works

### Preserves the value of partner judgment

The partners are the firm's primary asset. Their judgment is what LPs are buying. An architecture that erodes that judgment, even slowly, erodes the fund's value proposition.

### Creates clear accountability

When the partner makes the call, the partner owns the outcome. When the agent makes the call, accountability gets muddy. "The system recommended it" is not a useful explanation for a bad investment decision.

### Builds trust over time

Partners who see the agent doing high-quality Zone 1 work, while respecting the Zone 2 boundary, trust the system more. They opt into more capability over time because the boundary holds.

### Avoids the "rubber stamp" failure mode

A common failure: the agent's recommendation is so well-reasoned that the partner just agrees without doing the work themselves. The partner becomes a rubber stamp. Six months later, the firm has lost the conviction-building muscle that produced its best investments.

Explicit Zone 2 sections force the partner to do the conviction work, every time.

---

## What this is not

A few important boundaries on the pattern itself:

### Not a reason to make the agent less useful

The pattern is not "make the agent do less so the partner does more." Zone 1 should be done thoroughly and well. The split is about *what kind* of work the agent does, not about limiting capability.

### Not a way to slow things down

Force-push decisions, urgent escalations, and time-sensitive workflows can still move fast. The pattern is about which decisions require partner judgment, not about adding bureaucratic checkpoints to every action.

### Not negotiable

The temptation to "just have the agent recommend an action" comes up constantly. Resist it. The moment the agent becomes a recommender on judgment-heavy decisions, the boundary erodes.

---

## How partners learn the pattern

When deploying this architecture, partners need to learn what Zone 2 expects of them. A few practical patterns from production deployments:

**Walk through the first few one-pagers together.** The chief of staff sits with the partner and they fill out the Zone 2 sections in real-time. The partner sees what's expected. After 3-5 deals, the pattern is internalized.

**Show what happens when Zone 2 is skipped.** Bring an empty Zone 2 one-pager to investment committee. The discussion will be flat because the partner hasn't built conviction. This is a useful, deliberate failure mode that teaches the importance of the boundary.

**Celebrate good Zone 2 work.** When a partner writes a strong conviction rationale that surfaces something the agent's research couldn't, recognize it. This reinforces that Zone 2 is where the partner's value shows up.

---

## When the boundary is wrong

If the pattern is causing friction in practice, two diagnostics:

### Zone 1 is too narrow

If partners are doing work that's actually Zone 1 (objective research, formatting, standard benchmarking), expand Zone 1 to include it. The boundary should be at judgment, not at convenience.

### Zone 2 is too narrow

If the agent is making recommendations that should be partner calls, pull those back into Zone 2. The agent's job is to inform, not to decide.

The right boundary is firm-specific and evolves over time. Calibrate as the partners' trust grows.

---

## Related reading

- [Architecture Overview](../docs/architecture-overview.md) — Why partners sit above the agents
- [Privacy Framework](../docs/privacy-framework.md) — Human review for privacy-sensitive outputs
- [Force-Push Pipeline](force-push-pipeline.md) — Force-push decisions are explicitly Zone 2

---

*Part of the [VC Agent Architecture](../README.md) reference, maintained by [BoyTwigg Consulting](https://github.com/boytwigg/BoyTwigg-Consulting).*
