# The Agent Roster Pattern

How you name agents matters more than most teams realize. This document covers the naming convention pattern used in production deployments of the reference architecture and why it drives adoption.

---

## The pattern

Each agent's name starts with the same letter as the functional area it owns. Examples:

| Letter | Functional Area | Example Names |
|--------|----------------|---------------|
| D | Deal Flow | Dakar, Delta, Drake, Daria |
| F | Fund Operations | Fairfax, Foster, Felix, Faye |
| P | Portfolio | Parker, Piper, Patel, Polaris |
| O | Operations | Orion, Olive, Oscar, Odessa |
| E | Education / Fellowship | Echo, Ellis, Esme, Evans |

The specific names matter less than the consistency of the letter-to-function mapping. Once the team learns the convention, they instantly know which agent owns a piece of work just from the name.

---

## Why this works

### Reduces cognitive load at adoption

When a partner sees a Slack message or email from `dakar@firm.com`, they immediately know it is about deal flow. They don't need to remember which agent does what. The first letter is the routing signal.

This sounds trivial. It is not. The fastest way to kill agent adoption is to require partners to remember a mapping table. Every cognitive step they have to take before engaging with the system is a step they will avoid.

### Creates a consistent visual language

In dashboards, logs, and reports, agents appear sorted alphabetically and naturally cluster by function. You see Dakar items together. You see Foster items together. The interface organizes itself.

### Makes the architecture self-documenting

A new team member looking at the agent roster can infer the operational model of the firm from the names alone. The architecture explains itself.

### Builds the brand of the system

Naming the agent team something (we'll call it "the Circle" in this doc) creates an internal identity for the system that the team can refer to in conversation. "The Circle handled it" is a shorthand for "the agents took care of it" that becomes part of the firm's vernacular.

---

## The cohesion principle

Beyond the letter-matching rule, the agent names should share thematic cohesion. Production deployments have used:

- Names drawn from a specific cultural heritage relevant to the firm's identity
- Names from a specific historical period or geography
- Names that share linguistic roots
- Names from a specific naming tradition (Greek, Roman, West African, etc.)

The cohesion creates a sense of team. The agents are not five disconnected tools; they are a coordinated group. That framing changes how partners relate to the system.

---

## What to avoid

A few naming patterns that cause problems in production:

### Generic functional names

`DealFlowBot`, `FundOpsBot`, `PortfolioBot`. Technically descriptive but flat. They feel like tools, not teammates. Adoption rates are lower than with named agents because the team relates to them as software rather than collaborators.

### Names that overlap with team members

Avoid naming an agent the same as a team member's first name. This causes confusion in meetings and creates awkwardness when someone says "Sarah needs to handle this" and people aren't sure whether they mean Sarah-the-partner or Sarah-the-agent.

### Names with negative connotations

This sounds obvious but warrants stating. Avoid names with negative historical, political, or cultural associations. The naming choice should make every team member comfortable referencing the agent in conversation.

### Names that don't scan

Avoid names that are hard to spell, hard to pronounce, or that look strange in writing. The name will appear in email addresses, Slack handles, and reports. It needs to work in all those contexts.

---

## The naming exercise

When deploying this architecture for a new client, the naming conversation is typically a 30-minute working session with the partners. The flow:

1. **Confirm the letter mapping** (D-Deal Flow, F-Fund Ops, etc.). Once in a while a firm wants to vary this. Push back unless they have a strong reason.

2. **Choose a thematic cohesion principle.** What ties the names together? Cultural heritage relevant to the firm? Geographic? Historical?

3. **Generate candidate names per letter.** Aim for 3-5 candidates per agent. Stress-test against the "avoid" list above.

4. **Partners pick the final roster.** This is intentional. Partners need to feel ownership of the names from day one.

5. **Document the rationale.** Capture why each name was chosen. This becomes part of the onboarding material for new team members.

The whole exercise takes under an hour and produces an agent roster the partners will use for years.

---

## Beyond venture firms

The letter-matching pattern works for any multi-agent deployment where functional clarity matters. The same approach has been applied to:

- Executive operating teams (Operations, Communications, Strategy, etc.)
- Service business operations (Sales, Delivery, Finance, etc.)
- Personal AI teams for solo operators

The principle is the same: when the agent name maps to its function, adoption accelerates.

---

## Related reading

- [Architecture Overview](architecture-overview.md) — The five-agent topology
- [Coordination Protocols](coordination-protocols.md) — How named agents hand off work

---

*Part of the [VC Agent Architecture](../README.md) reference, maintained by [BoyTwigg Consulting](https://github.com/boytwigg/BoyTwigg-Consulting).*
