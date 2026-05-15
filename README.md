# VC Agent Architecture

**Reference architecture for multi-agent AI systems supporting venture capital operations.**

This repo documents a battle-tested pattern for deploying coordinated AI agents inside a venture capital firm. It covers the five functional areas that every venture firm runs (deal flow, fund operations, portfolio support, internal operations, and education), how to structure agents around them, how to sequence the rollout, and how to handle the privacy and human-in-the-loop concerns that determine whether a system like this actually gets adopted by partners.

The patterns here come from production work with venture clients. The repo deliberately keeps the patterns generic so they translate across firms of different sizes, stages, and structures.

> This is a reference architecture, not a turnkey product. Specific implementations require calibration to each firm's partners, workflows, and risk tolerance. For engagement inquiries: **me@boytwigg.com**

---

## Why this exists

Most venture firms attempting AI integration fall into one of two failure modes:

1. **Single-agent overload.** They deploy one "do everything" agent that handles deal flow, portfolio updates, LP communications, and operations all at once. It drifts. It forgets. It becomes a liability.

2. **Tool sprawl without architecture.** They subscribe to ten AI tools, none of which talk to each other. Deal flow data lives in one place, portfolio data in another, LP data in a third. The partners spend more time switching contexts than the AI saves them.

The reference architecture in this repo addresses both failure modes. It uses **specialized agents** with clear functional boundaries, **explicit coordination protocols** between agents, and a **phased rollout sequence** that prevents the team from drowning in too many new systems at once.

---

## The five functional areas

Every venture firm, regardless of size or stage, runs five core operational areas:

| Area | What it covers |
|------|----------------|
| **Deal Flow** | Inbound and outbound deal sourcing, evaluation, pipeline management, scout/referral integration |
| **Fund Operations** | LP engagement, capital calls, distributions, legal review, fund reporting, fundraise preparation |
| **Portfolio Support** | Company monitoring, founder support, board prep, warm intro facilitation, Series A preparation |
| **Internal Operations** | Calendar intelligence, meeting capture (opt-in), email routing, daily briefs, cross-agent coordination |
| **Education / Fellowship** | Fellowship program logistics, content delivery, alumni relations |

The reference architecture assigns one specialized agent to each area. The agents share context through structured handoffs, not by accessing each other's data directly.

---

## What this repo contains

### Architecture

- **[`docs/architecture-overview.md`](docs/architecture-overview.md)** — The five-agent topology, data flow between agents, and core design principles
- **[`docs/agent-roster-pattern.md`](docs/agent-roster-pattern.md)** — The naming convention pattern (functional letter matches agent identifier) and why it matters for adoption
- **[`docs/phased-deployment.md`](docs/phased-deployment.md)** — Why you build agents sequentially, not in parallel, and how to sequence the rollout
- **[`docs/privacy-framework.md`](docs/privacy-framework.md)** — Privacy-by-design for operations agents: opt-in capture, tagged-email-only access, separate briefs per partner
- **[`docs/coordination-protocols.md`](docs/coordination-protocols.md)** — How agents hand off work to each other without duplicating effort or stepping on partner relationships

### Patterns

- **[`patterns/two-track-portfolio-support.md`](patterns/two-track-portfolio-support.md)** — Why pre-seed-to-seed support and seed-to-Series-A support require different agent workflows
- **[`patterns/force-push-pipeline.md`](patterns/force-push-pipeline.md)** — Preventing deal flow stagnation through automatic escalation logic
- **[`patterns/human-in-the-loop-boundaries.md`](patterns/human-in-the-loop-boundaries.md)** — Where automation ends and partner judgment must begin (the one-pager problem)

---

## How to read this

If you are evaluating this pattern for your own firm, the recommended reading order is:

1. **Architecture overview** to understand the topology
2. **Phased deployment** to understand the sequencing philosophy
3. **Privacy framework** to understand the trust foundation (this is usually the blocker for partner adoption)
4. **Coordination protocols** to understand how the agents work together
5. **Patterns** in any order, as they apply to your specific situation

If you are evaluating this pattern as a hiring manager or potential consulting client, the architecture overview and privacy framework will give you the clearest signal of design rigor.

---

## What is NOT in this repo

To protect client confidentiality and proprietary methodology, the following are not published:

- Specific client firm names, partner names, or LP information
- Production system prompts deployed for specific clients
- Specific scoring rubrics, investment thesis content, or proprietary decision criteria
- Integration credentials, tool configurations, or workflow IDs
- Portfolio company data of any kind

If you are interested in adapting this architecture for your firm, the work involves calibrating it to your specific partners, thesis, workflows, and risk tolerance. Reach out: **me@boytwigg.com**

---

## About

This reference architecture is developed and maintained by [BoyTwigg Consulting](https://github.com/boytwigg/BoyTwigg-Consulting), an operations design and AI agent architecture practice working with VC firms, executives, and small businesses.

**Author:** Alex Malebranche · [boytwigg.com](https://boytwigg.com)

Related repositories:
- [BoyTwigg-Consulting](https://github.com/boytwigg/BoyTwigg-Consulting) — The consulting practice overview and engagement portfolio

---

*Last updated: May 2026*
