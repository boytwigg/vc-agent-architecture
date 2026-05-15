# Architecture Overview

This document describes the five-agent topology used as a reference architecture for venture capital operations. It covers the agents themselves, the data flow between them, and the core design principles that make the architecture work in production.

---

## The five-agent topology

```
                   ┌─────────────────────────────────────────┐
                   │                                         │
                   │       PARTNERS / CHIEF OF STAFF         │
                   │       (human judgment layer)            │
                   │                                         │
                   └─────────────────────────────────────────┘
                                       │
              ┌────────────────────────┼────────────────────────┐
              │                        │                        │
              ▼                        ▼                        ▼
       ┌───────────────┐       ┌───────────────┐       ┌───────────────┐
       │  Deal Flow    │       │ Fund Ops &    │       │  Portfolio    │
       │  Agent        │◄─────►│ LP Engagement │◄─────►│  Intelligence │
       │  (Priority 1) │       │  (Priority 2) │       │  (Priority 3) │
       └───────────────┘       └───────────────┘       └───────────────┘
              ▲                        ▲                        ▲
              │                        │                        │
              └────────────────────────┼────────────────────────┘
                                       │
                                       ▼
                            ┌───────────────────────┐
                            │  Internal Operations  │
                            │  Agent (Priority 4)   │
                            │  routes context to    │
                            │  the others           │
                            └───────────────────────┘
                                       ▲
                                       │
                            ┌───────────────────────┐
                            │  Fellowship Agent     │
                            │  (Priority 5)         │
                            │  coordinates with     │
                            │  Portfolio Agent      │
                            └───────────────────────┘
```

Each agent owns one functional area. The partners and chief of staff sit above the agents and make all decisions that require judgment. Internal Operations routes structured context to the other agents from calendar, email, and meeting data. Fellowship coordinates with Portfolio for fellow-to-portfolio-company connections.

---

## What each agent owns

### Deal Flow Agent (Priority 1)

Owns both sides of the funnel. Inbound deck triage, outbound sourcing, pipeline tracking, deal memo generation, scout program integration, LP referral processing.

Key responsibilities:
- Process inbound decks within 30 minutes (first-look analysis)
- Maintain living deal memos for every active pipeline company
- Generate partial one-pagers (objective sections only, see human-in-the-loop pattern)
- Daily sourcing scan against the firm's thesis
- Force-push logic for stalled deals (see force-push pattern)
- LP referral acknowledgment and disposition tracking

### Fund Ops & LP Engagement Agent (Priority 2)

Owns the LP CRM, fundraise preparation, capital calls, distributions, and legal review of term sheets.

Key responsibilities:
- LP CRM with engagement cadence (no LP unattended for 90+ days)
- Fundraise-readiness dashboard for the next fund
- Quarterly LP report generation
- Capital call notice drafting
- Term sheet review against industry standards and the firm's historical terms
- Closing checklist tracking

### Portfolio Intelligence Agent (Priority 3)

Owns portfolio monitoring, founder support, board prep, and warm intro facilitation. Operates on a two-track model (see two-track portfolio pattern).

Key responsibilities:
- Living profiles for every portfolio company, tracked by stage cohort
- Track 1 (pre-seed to seed): ICP development, product launch support, early traction
- Track 2 (seed to Series A): VC intelligence database, warm intro sourcing for the next round
- Real-time alerts for critical events (leadership departures, down round signals, runway risk)
- Board meeting prep packages 7 days in advance
- Founder support request triage and intro facilitation

### Internal Operations Agent (Priority 4)

Owns calendar intelligence, meeting capture (opt-in only), email routing on tagged addresses, and daily briefs per partner.

Key responsibilities:
- Daily morning brief per partner (separate, never combined)
- Meeting recap generation for opt-in meetings only
- Tagged email classification and routing to the right agent
- Cross-channel intelligence (companies surfacing in multiple meetings, stuck action items)
- Touchpoint logging for relationship tracking

Privacy controls are non-negotiable for this agent. See the privacy framework doc for full detail.

### Fellowship Agent (Priority 5)

Owns fellowship program operations: calendar management, session prep, fellow engagement tracking, alumni relations, and fellow-to-portfolio-company connections.

Key responsibilities:
- Session calendar and prep package delivery (5 days before each session)
- Fellow onboarding and progress tracking
- Engagement flagging (2+ consecutive missed sessions)
- Monthly program health reports
- Alumni database management and quarterly updates
- Coordination with Portfolio Agent on fellow-portfolio matches

---

## Core design principles

### Specialization over generalization

Each agent has a narrow functional scope. This is deliberate. Specialized agents are easier to prompt, easier to debug, and easier to improve over time. A single agent trying to handle deal flow, LP engagement, and portfolio support simultaneously will drift on all three.

### Shared context through structured handoffs

Agents do not access each other's data directly. They hand off through structured outputs that the chief of staff or the receiving agent can act on. When the Deal Flow agent receives an LP referral, it logs the deal and notifies the Fund Ops agent through a structured handoff, not by writing into the Fund Ops agent's CRM directly.

This matters for two reasons. First, it preserves clear ownership and audit trails. Second, it prevents the kind of cascading failures that happen when one agent mutates state another agent is reading from.

### Partner judgment is sacred

Every agent is designed to surface signal and prepare drafts, not to make decisions. The line is explicit: agents do the research, the formatting, the routing, and the first-pass analysis. Partners make conviction calls. See the human-in-the-loop boundaries pattern for the specifics.

### Privacy as architectural primitive

Privacy is not a feature bolted on at the end. It is built into the topology itself: tagged email addresses only, opt-in meeting capture only, private calendar items excluded by default, separate briefs per partner. See the privacy framework doc for the full pattern.

### Sequential rollout, not parallel

The phased deployment doc covers this in detail, but the principle is: finish one agent end-to-end before starting the next. Parallel builds fail because the team gets overwhelmed and no single agent reaches production quality.

---

## What sits above the agents

The architecture explicitly preserves a human layer above the agents: partners and a chief of staff or equivalent operator. The chief of staff role is the bridge between the agents and the partners. They review agent outputs before high-stakes decisions, calibrate prompts when the agents drift, and own the trust relationship with the partners.

In firms without a dedicated chief of staff, this role can be played by the most operationally inclined partner, but someone has to own it. Without an owner, the architecture decays.

---

## What sits below the agents

The architecture is platform-agnostic on tooling. In production deployments, the layers below the agents typically include:

- **A CRM** that all agents read from and write to (deal flow, portfolio, LP)
- **An adaptive agent platform** for the agents themselves
- **A workflow engine** for deterministic operations and integrations
- **A document store** for decks, memos, and reports
- **A meeting capture tool** with opt-in controls

The choice of specific tools matters for implementation but not for the architecture. The patterns in this repo work with whatever stack a firm prefers.

---

## What this architecture is not

A few important boundaries:

- **Not an autonomous fund.** Partners make every investment decision. The agents prepare the analysis.
- **Not a replacement for an analyst.** The agents handle volume and consistency. Analysts handle nuanced research, judgment calls, and the relationships that the agents cannot.
- **Not a one-time deployment.** Production agent systems require ongoing prompt calibration, integration maintenance, and trust rebuilding when something goes wrong. Plan for the maintenance, not just the build.

---

## Related reading

- [Agent Roster Pattern](agent-roster-pattern.md) — Why the naming convention matters
- [Phased Deployment](phased-deployment.md) — How to sequence the rollout
- [Privacy Framework](privacy-framework.md) — The trust foundation
- [Coordination Protocols](coordination-protocols.md) — How agents hand off work

---

*Part of the [VC Agent Architecture](../README.md) reference, maintained by [BoyTwigg Consulting](https://github.com/boytwigg/BoyTwigg-Consulting).*
