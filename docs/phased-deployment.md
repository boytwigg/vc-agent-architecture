# Phased Deployment

The single most important sequencing decision when deploying multi-agent systems for venture firms is this: **build one agent end-to-end before starting the next.** This document covers why that principle holds and how to sequence the rollout.

---

## The core principle

> Finish one workflow end-to-end before building the next.

Most teams want to deploy all five agents in parallel because it feels faster. It is not. Parallel agent builds fail in predictable ways:

- Each agent ships at 60% complete because attention is split
- Partners get overwhelmed by five new systems at once and disengage
- Integration issues cascade across agents and nobody knows which one to fix first
- Trust erodes because nothing works completely, even though everything kind of works

The disciplined approach is harder in the short term and dramatically better in the long term. Pick the highest-priority agent. Build it to production quality. Get partner sign-off. Then move to the next.

---

## Why sequential beats parallel

### Attention is the scarce resource

Building an AI agent for a venture firm is not primarily an engineering problem. It is a calibration problem. The agent needs to learn the firm's voice, the partners' preferences, the thesis nuances, the do-not-cross lines. That calibration only happens when humans are actively reviewing outputs and giving feedback.

Five agents in parallel means feedback gets thin across all of them. One agent at a time means the team can give it the attention it needs to reach production quality.

### Trust compounds, distrust compounds faster

When the first agent works well, partners trust the architecture and engage more deeply with the next agent. When the first agent struggles, partners pull back and treat every subsequent agent with skepticism. The first agent sets the trust trajectory for the entire system.

This is why the priority sequence matters so much. Lead with the agent most likely to succeed and most likely to demonstrate clear value.

### Integration debt accumulates silently

In parallel builds, integration shortcuts get made and forgotten. Six months in, the team realizes the agents don't actually coordinate cleanly because nobody owned the handoff protocols. Sequential builds force the integration conversations to happen at the right time, agent by agent.

---

## The default priority sequence

Based on production deployments, the recommended sequence is:

### Priority 1: Deal Flow Agent

**Why first:** Deal flow is the firm's primary revenue input. Demonstrating clear value here unlocks adoption everywhere else. Inbound deck processing is also a relatively well-bounded problem with clear success criteria (deck arrives, analysis returns within 30 minutes, CRM populates correctly).

**Time to production:** 4 weeks for end-to-end deployment, assuming standard tooling.

**Success criteria:** Processes a real inbound deck end-to-end, including CRM population, first-look analysis email back to sender, and partner notification routing. Partner has signed off on accuracy and tone.

### Priority 2: Fund Operations & LP Engagement

**Why second:** LPs are the firm's long-term relationships. The CRM gap is usually the biggest operational debt the firm carries. Building the LP CRM first within the Fund Ops agent creates immediate operational value and sets up future fundraises.

**Important nuance:** Most firms have an existing cadence for finance and legal work (accountants, fund admin, external counsel). Don't try to replace that. Build the LP engagement piece first, then expand into finance and legal review where the existing cadence has gaps.

**Time to production:** 4 weeks for LP CRM portion; finance/legal modules activate after.

**Success criteria:** Every current LP has a complete profile, active touchpoint cadence, and overdue alerts working. Partners see the value of the touchpoint discipline.

### Priority 3: Portfolio Intelligence

**Why third:** Portfolio support is high-leverage but lower-urgency than deal flow and LP engagement. By the time you build this agent, the team has trust in the architecture from the first two builds, which means partners engage more deeply with the calibration.

**Important nuance:** The two-track model (pre-seed-to-seed vs seed-to-Series-A) is built in parallel within this agent because the two cohorts need different support workflows. This is the one case where parallel build is correct, but it is parallel *within* one agent, not across agents.

**Time to production:** 4 weeks for both tracks.

**Success criteria:** Every portfolio company categorized by track with appropriate support workflows active. Alerts firing correctly. Warm intro pipeline producing real intros.

### Priority 4: Internal Operations

**Why fourth:** This agent has the highest privacy stakes (calendar, email, meeting capture). Building it later means the partners trust the architecture by the time they're being asked to grant access to sensitive data. The trust earned from the first three agents creates the conditions for partners to opt into the privacy-sensitive work this agent does.

**Critical pre-requisite:** Run a 1:1 privacy settings review with each partner *before* any deployment. See the privacy framework doc.

**Time to production:** 4 weeks, including settings reviews.

**Success criteria:** Zero privacy incidents. Both partners have signed off on their individual settings. Daily briefs delivering value.

### Priority 5: Fellowship / Education

**Why last:** Fellowship is high-value but not on the critical path for fund performance. Deploy only when the operational fundamentals are stable. There is no urgency to rush this.

**Time to production:** 3 weeks when prioritized.

**Success criteria:** Session logistics running smoothly. Fellow engagement tracked. Alumni network maintained.

---

## When the default sequence should shift

The Priority 1 → Priority 5 sequence is the default, but firm-specific circumstances may justify a different order:

### When LP engagement should come first

If the firm is actively in fundraising mode (under 6 months from a target fund close), LP engagement may need to lead. The cost of getting deal flow wrong during a fundraise is lower than the cost of losing LP relationships.

### When portfolio support should come first

If the firm has a concentrated portfolio with several companies approaching Series A, the warm-intro work in the Portfolio agent may have higher near-term ROI than the inbound deal flow processing.

### When operations should come first

If the firm has acute calendar or email chaos that is actively damaging partner productivity, building Operations first may be justified. But this is rare. The privacy and trust work usually argues for putting Operations later.

In every case, the principle holds: **one at a time, fully built, before the next starts.**

---

## The four-week per agent template

A typical 4-week sprint per agent looks like:

**Week 1: Infrastructure**
- Agent platform setup (Tasklet or equivalent)
- CRM integration
- Dedicated email address provisioning
- Tool access configuration

**Week 2: Core workflows**
- Primary automation flows
- Initial prompt deployment
- First test runs with synthetic data

**Week 3: Production integration**
- Real workflow integration
- Partner-specific calibration
- Cross-agent handoff protocols (if applicable)

**Week 4: Calibration and sign-off**
- Live test with partner oversight
- Prompt refinement based on observed outputs
- Partner sign-off on production deployment

After Week 4, the agent moves to ongoing operation with weekly calibration check-ins for the first month, then monthly.

---

## What "end-to-end" actually means

When we say "finish one agent end-to-end," we mean:

- The agent processes its core workflow without manual intervention
- The CRM/database integrations work correctly in both directions
- Partner-facing communications match the firm's voice
- Error handling covers the common failure modes
- Logging captures enough detail to debug issues after the fact
- A partner has used it in production for at least one real workflow and signed off

If any of those are missing, the agent is not end-to-end. Don't move on.

---

## Open questions to resolve before deployment

Most production deployments have a handful of open questions that need partner decisions before the build. Document these explicitly in a "open questions" section of the implementation plan:

- **Tool subscription decisions:** Which integrations are renewing, which are being paused, which need API-only access?
- **CRM ownership:** Who owns the broader CRM strategy if there are multiple CRMs in play (LP CRM, deal CRM, event CRM)?
- **Marketing automation:** Is there a parallel marketing automation effort that needs coordination?
- **Scout/referral program:** What are the operational details for any external sourcing programs the agents need to integrate with?
- **Cost evaluation:** What is the agent-by-agent monthly cost target, and what tools fit within that?
- **Privacy settings reviews:** When are the individual 1:1 partner sessions scheduled?

Resolving these before the build starts prevents mid-deployment surprises.

---

## Related reading

- [Architecture Overview](architecture-overview.md) — The five-agent topology
- [Privacy Framework](privacy-framework.md) — The pre-deployment settings reviews
- [Coordination Protocols](coordination-protocols.md) — How sequential agents hand off work

---

*Part of the [VC Agent Architecture](../README.md) reference, maintained by [BoyTwigg Consulting](https://github.com/boytwigg/BoyTwigg-Consulting).*
