<div align="center">

# VC Agent Architecture

**Five specialized AI agents covering a venture firm's operations, with partners making every call.**

A reference architecture drawn from production work with venture clients, kept generic so it fits firms of any size or stage.

**[See it in 60 seconds](#see-it-in-60-seconds)** · **[How it works](#how-it-works)** · **[Key decisions](#key-decisions)** · **[Patterns](#what-i-built)**

</div>

<p align="center"><img src="assets/cover.png" alt="VC Agent Architecture: five AI agents covering a venture firm's operations" width="100%"></p>

> A reference architecture, not a turnkey product. Each deployment is calibrated to the firm's partners, workflows and risk tolerance. Client names, prompts and proprietary criteria are left out on purpose.

## See it in 60 seconds

| If you want to see... | Open |
|---|---|
| The five-agent topology and how data flows between agents | [docs/architecture-overview.md](docs/architecture-overview.md) |
| The privacy model, usually the blocker for partner adoption | [docs/privacy-framework.md](docs/privacy-framework.md) |
| Where automation ends and partner judgment begins | [patterns/human-in-the-loop-boundaries.md](patterns/human-in-the-loop-boundaries.md) |
| Why the agents roll out one at a time | [docs/phased-deployment.md](docs/phased-deployment.md) |

## At a glance

| | |
|---|---|
| **Built for** | Pre-seed and seed venture firms |
| **What it does** | Assigns one specialized agent to each of a venture firm's five operating areas |
| **Scope** | 5 agents, 5 architecture docs, 3 reusable patterns |
| **Stack** | Platform-agnostic. Production builds paired an adaptive agent platform with a workflow engine and the firm's CRM. |
| **My role** | Designed the architecture, the agent roster, the privacy model and the rollout plan |

## The problem

Most venture firms trying AI fall into one of two traps.

**Single-agent overload.** One "do everything" agent handles deal flow, portfolio updates, LP communications and operations. It drifts. It forgets. It becomes a liability.

**Tool sprawl without architecture.** Ten AI tools, none of which talk to each other. Deal data lives in one place, portfolio data in another, LP data in a third. Partners spend more time switching contexts than the AI saves them.

## What I built

One agent per operating area, plus the rules that keep them working together.

| Area | What its agent covers |
|---|---|
| **Deal Flow** | Inbound and outbound sourcing, evaluation, pipeline management, scout and referral intake |
| **Fund Operations** | LP engagement, capital calls, distributions, legal review, fund reporting, fundraise prep |
| **Portfolio Support** | Company monitoring, founder support, board prep, warm intros, Series A prep |
| **Internal Operations** | Calendar intelligence, opt-in meeting capture, email routing, daily briefs |
| **Education and Fellowship** | Program logistics, content delivery, alumni relations |

**Reusable patterns**
- **[Two-track portfolio support.](patterns/two-track-portfolio-support.md)** Pre-seed-to-seed and seed-to-Series-A companies need different workflows.
- **[Force-push pipeline.](patterns/force-push-pipeline.md)** Automatic escalation keeps deals from going stale.
- **[Human-in-the-loop boundaries.](patterns/human-in-the-loop-boundaries.md)** The agent drafts the one-pager. The partner owns the conviction.

## How it works

```mermaid
flowchart TB
    P[Partners<br/>human judgment layer]
    P --> D[Deal Flow]
    P --> F[Fund Operations]
    P --> PO[Portfolio Support]
    P --> O[Internal Operations]
    P --> E[Education and Fellowship]
    O -. structured handoffs .-> D
    O -. structured handoffs .-> F
    O -. structured handoffs .-> PO
    E -. fellow matches .-> PO
```

Each agent owns one area. Internal Operations routes context from calendars, email and opt-in meetings to the agent that needs it. Agents share context through structured handoffs, never by reading each other's data directly.

Full detail: [architecture overview](docs/architecture-overview.md) and [coordination protocols](docs/coordination-protocols.md).

## Key decisions

**1. Specialization over one big agent.** Narrow agents are easier to prompt, debug and improve. A generalist drifts on everything at once.

**2. Handoffs, not shared state.** Agents pass structured outputs to each other. That keeps ownership clear and stops one agent from breaking another's data.

**3. Privacy as part of the design.** Tagged email addresses only, opt-in meeting capture only, private calendar items excluded and a separate brief for each partner. See the [privacy framework](docs/privacy-framework.md).

**4. Roll out one agent at a time.** Each agent reaches production quality before the next one starts. Parallel builds stall because nobody gets the attention they need. See [phased deployment](docs/phased-deployment.md).

**5. Names partners will remember.** Each agent's name starts with the letter of its function. Adoption depends on partners knowing who does what. See the [agent roster pattern](docs/agent-roster-pattern.md).

## What it can and cannot do

**It can**
- Triage inbound deals and keep the pipeline moving
- Keep LP relationships on a steady touchpoint cadence
- Prepare board packages, briefs and first drafts
- Route context from meetings and email to the right agent

**It cannot, by design**
- Make an investment decision. Partners make every call.
- Capture a meeting or read an inbox without explicit opt-in
- Replace an analyst's judgment or relationships. It handles volume and consistency.

## Repository contents

```
vc-agent-architecture/
├── README.md
├── assets/                          Cover image
├── docs/
│   ├── architecture-overview.md     Topology, data flow, design principles
│   ├── agent-roster-pattern.md      The naming pattern and why it drives adoption
│   ├── phased-deployment.md         Sequencing the rollout
│   ├── privacy-framework.md         Opt-in capture, tagged email, separate briefs
│   └── coordination-protocols.md    How agents hand off work
└── patterns/
    ├── two-track-portfolio-support.md
    ├── force-push-pipeline.md
    └── human-in-the-loop-boundaries.md
```

## What's not in this repo

- Client firm names, partner names or LP information
- Production system prompts
- Scoring rubrics, investment thesis content or proprietary criteria
- Credentials, tool configurations or workflow IDs
- Portfolio company data of any kind

---

<div align="center">

**Built by [Alex Malebranche](https://github.com/boytwigg) at [BoyTwigg AI](https://github.com/boytwigg/BoyTwigg-AI)**

Want something like this for your firm? **[Book a call](https://boytwigg.youcanbook.me/)** · [me@boytwigg.ai](mailto:me@boytwigg.ai) · [boytwigg.ai](https://www.boytwigg.ai)

[![Docs check](https://github.com/boytwigg/vc-agent-architecture/actions/workflows/docs-check.yml/badge.svg)](https://github.com/boytwigg/vc-agent-architecture/actions/workflows/docs-check.yml)

<sub>© 2026 BoyTwigg AI LLC. Shared for portfolio purposes. Client-identifying information has been removed.</sub>

</div>
