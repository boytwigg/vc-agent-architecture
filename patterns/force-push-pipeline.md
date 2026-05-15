# Pattern: Force-Push Pipeline

A common failure in venture deal flow is not bad evaluation but slow evaluation. Deals sit in the pipeline because nobody decides whether to advance them or pass. This pattern documents the force-push logic that prevents pipeline stagnation.

---

## The problem

Inbound deal flow at most venture firms follows a predictable pattern:

1. Deal arrives. Initial analysis happens. Deal is scored.
2. Promising deals get scheduled for partner review.
3. Some deals get clear decisions (yes, advance to next round; no, pass with feedback).
4. Other deals enter a gray zone: not bad enough to pass on, not exciting enough to prioritize.

The gray-zone deals are the problem. They sit. They age. Eventually, one of three things happens:

- The founder gives up on the firm and stops responding
- The company progresses, gets noticed by other investors, and is no longer accessible
- A partner remembers the deal six months later and digs it up, but the moment has passed

None of these outcomes are good. The pattern below resolves them.

---

## The pattern

For every deal with a thesis alignment score above a defined threshold (typically 3 out of 10), implement automatic escalation if the deal has not received a partner decision within a defined window (typically 7 days).

The escalation pushes the deal to the relevant partner with a clear flag: "this deal requires a pass/advance decision within 48 hours." No partial responses. No "let me think about it." Pass or advance.

---

## The mechanics

The implementation has four components:

### 1. Score threshold

The threshold determines which deals qualify for force-push. Common thresholds:

- **Score above 3**: catches everything not obviously a pass. Default for most firms.
- **Score above 5**: more selective. Use this if the firm gets very high inbound volume and the partner can't handle a heavier review load.
- **Score above 7**: very selective. Use this if the firm only wants to force-push high-conviction deals.

The right threshold depends on inbound volume and partner capacity. Calibrate.

### 2. Time window

The time window determines how long a deal can sit before force-push triggers. Common windows:

- **7 days**: standard for most firms. Long enough for organic partner attention, short enough to preserve founder relationships.
- **5 days**: aggressive. Use this if the firm prides itself on speed.
- **14 days**: relaxed. Use this if the firm operates on weekly review cycles.

7 days is the default for a reason. Most pipeline stagnation problems disappear at that cadence.

### 3. Escalation payload

The force-push notification needs to make it easy for the partner to decide. Include:

- Company name and link to the deal memo
- Score and rationale
- Days since inbound (highlighting that the SLA window has passed)
- Time-sensitive context if applicable (round closing soon, other investors moving)
- Specific decision required: pass, advance to next stage, schedule call
- Decision deadline (48 hours from escalation)

Don't bury the lede. The partner should be able to make a decision in under 90 seconds for most deals.

### 4. Decision capture

Whatever the partner decides, the system captures it explicitly. Pass with reason. Advance with next step. Schedule with proposed time. The decision is logged with timestamp and partner identity.

The decision capture matters for two reasons. First, it closes the loop on the deal so it's not still ambiguous. Second, it creates a learning dataset over time: which deals did the partner pass on, why, and how did they turn out?

---

## What this looks like in the partner inbox

A force-push notification might look like:

```
Subject: FORCE-PUSH | AcmeCo deal requires decision in 48hrs

AcmeCo (Pre-Seed, Enterprise AI)
Score: 6/10 (thesis alignment: medium-strong)
Days in pipeline without decision: 8

Quick context:
- Inbound through cold deck (deals@) on May 6
- Founder is a repeat founder, previous company acquired by Stripe
- Sector is core to thesis. Product is differentiated.
- No clear red flags. No clear urgency to act fast.

The deal scored above threshold but hasn't been moved in 8 days. Per pipeline
policy, requesting decision within 48 hours.

Options (click to capture decision):
- PASS (will send polite decline with reason)
- ADVANCE TO CALL (will schedule with founder)
- DEEPER REVIEW (will assign for diligence work)

Deal memo: [link]
Founder background: [link]
```

The partner can scan this in a minute and pick one. The deal moves either way. No deal stays in limbo.

---

## Why this works

### Forces decisions instead of allowing drift

The default behavior of pipelines is drift. Deals don't move because nobody actively decides. The force-push pattern reverses the default: the deal moves unless the partner actively decides to keep it in review.

### Preserves founder relationships

Founders who get a clear "no" with feedback within two weeks remain advocates of the firm, even when they don't get funded. Founders who get ghosted for two months become detractors.

### Creates accountability without creating overhead

The force-push notification is automated. It doesn't require the chief of staff to chase the partner. It doesn't require a weekly pipeline review meeting that may or may not surface the right deals.

### Generates better data over time

Every force-push decision becomes a data point. Over time, you can see which kinds of deals the partner passes on, which they advance, and (eventually) how those decisions correlate with outcomes. This is a slow-burn benefit that compounds.

---

## What this is not

A few important boundaries:

### Not a substitute for partner attention

If a partner is force-pushing 30+ deals per week, the system is broken. Force-push exists as a safety net, not as the primary review mechanism. If it's firing constantly, the partner needs to either spend more time on deal review or raise the threshold.

### Not a way to push high-stakes deals fast

For high-stakes deals (warm intros from trusted sources, repeat founders, time-sensitive rounds), the system should escalate immediately, not wait for the 7-day window. The force-push pattern handles the gray-zone deals; the urgent escalation pattern (also in the architecture) handles the time-sensitive ones.

### Not a replacement for diligence

Force-push triggers a *decision*, not a fully informed conclusion. "Advance to call" is a valid decision even if the partner hasn't done deep diligence. The next stage of the process handles the deeper review.

---

## Tuning the pattern

After deploying this pattern, calibrate it over the first 60 days:

- **If the partner is overwhelmed**: raise the threshold (require higher score for force-push)
- **If deals are still drifting**: shorten the window (force-push faster)
- **If the partner is making rushed decisions**: lengthen the window (give more time)
- **If founder responses suggest the firm feels slow**: shorten the window

The default 7-day, score-above-3 window is a starting point. Adjust based on what the data shows.

---

## Related reading

- [Architecture Overview](../docs/architecture-overview.md) — Deal Flow Agent scope
- [Coordination Protocols](../docs/coordination-protocols.md) — How force-push notifications flow to partners
- [Human-in-the-Loop Boundaries](human-in-the-loop-boundaries.md) — What the partner decides vs what the agent decides

---

*Part of the [VC Agent Architecture](../README.md) reference, maintained by [BoyTwigg Consulting](https://github.com/boytwigg/BoyTwigg-Consulting).*
