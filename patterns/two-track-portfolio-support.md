# Pattern: Two-Track Portfolio Support

A common mistake in venture portfolio support is treating all portfolio companies the same. They are not. A pre-seed company three months from product launch needs different support than a Series A-ready company sourcing institutional leads. This pattern documents the two-track model that resolves this.

---

## The problem

Most portfolio support workflows assume a single mode of engagement: check in periodically, surface alerts, offer help when asked. This works for nobody.

For early-stage companies, periodic check-ins are too sparse. They need ongoing tactical support: ICP development, product launch readiness, early traction strategies. The agent should be actively offering frameworks and resources, not waiting for the founder to ask.

For later-stage companies, periodic check-ins are misaligned. They need strategic support: VC relationship intelligence, warm intro sourcing, Series A preparation. The agent should be operating like an analyst on the next round, not like a customer success manager.

When you build one workflow that tries to do both, you get a system that fails both cohorts.

---

## The pattern

Split portfolio support into two distinct tracks based on stage cohort:

### Track 1: Pre-Seed to Seed

**Goal:** Help companies reach the milestones that unlock the next round.

**Focus areas:**
- ICP (Ideal Customer Profile) development
- Product launch readiness and sequencing
- Initial traction strategies and metrics
- Founder-led sales frameworks
- First key hires (typically GTM, engineering)
- Early operational discipline (basic financial hygiene, simple OKR frameworks)

**Engagement model:** Proactive. The agent should be surfacing relevant frameworks and resources based on where each company is in its early journey. Weekly digest items focused on tactical progress.

**Resource library content:**
- ICP development frameworks
- Product launch checklists
- Early traction playbooks
- Hiring first employees guides
- Founder-led sales frameworks
- Basic financial models

**Key metrics tracked per company:**
- Product milestone progress
- Customer discovery activity
- Early revenue signals
- Team additions relevant to GTM
- Blockers or support requests

---

### Track 2: Seed to Series A

**Goal:** Help companies position for and successfully close the next institutional round.

**Focus areas:**
- VC relationship intelligence (sector preferences, recent investments, partner-level intelligence)
- Warm introduction sourcing
- Series A pitch preparation
- Data room readiness
- Financial model refinement
- Market positioning for institutional capital

**Engagement model:** Strategic. The agent operates like a banker would: building target lists, mapping connection paths, prepping the company to win competitive rounds.

**Resource library content:**
- Series A pitch deck templates
- Data room checklists
- VC outreach frameworks
- Board prep for Series A meetings
- Financial model templates
- Term sheet education

**Key VC intelligence maintained per Track 2 company:**
- Top 20-30 relevant VCs by sector/stage fit
- Recent investment activity per VC
- Partner-level intelligence (who leads deals in this sector)
- Check size ranges
- Portfolio conflicts to avoid
- Warm introduction paths (via LPs, advisors, founders in the network)

---

## Cross-track resources

Some resources apply to both tracks:

- Legal basics (incorporation, employment agreements, IP assignment)
- Compensation benchmarks
- OKR frameworks
- Board governance basics
- Crisis response frameworks (significant customer loss, leadership departure, etc.)

The cross-track library prevents duplication while preserving the focused content for each cohort.

---

## How companies move between tracks

A company in Track 1 moves to Track 2 when it meets specific criteria:

- Product is in market with real customers
- Revenue or strong traction signal (varies by sector)
- Beginning conversations about the next round, typically 9-12 months out
- Team has expanded beyond founders only

The transition is explicit, not automatic. The portfolio agent flags companies approaching the transition. The chief of staff or relevant partner confirms the move. Track 2 workflows activate.

This explicit transition matters because the engagement model changes meaningfully. A company that's still in Track 1 doesn't need VC intelligence work; a company that's moved to Track 2 doesn't need ICP frameworks. Mixing them creates noise for the founder.

---

## What this looks like in the weekly digest

The two-track structure shapes how portfolio updates get surfaced:

```
Portfolio Weekly Digest - May 14, 2026

TRACK 1 (Pre-seed to Seed) - Attention Required:
• AcmeCo: Product launch in 2 weeks. ICP framework requested.
• BetaCorp: Founder-led sales pilot underway, requested template.
• ChiTech: Stuck on customer discovery; coordinating with operator
  network for advisor intro.

TRACK 1 - Routine Updates:
• DeltaSoft: Hired first GTM lead. Onboarding materials shared.
• EpsilonAI: Closed five paying pilots in April. Tracking well.

TRACK 2 (Seed to Series A) - Series A Preparation Status:
• Foxtrot: Series A timing Q3 2026. Top 22 VCs identified.
  Warm intro paths active to 12. First partner meetings booked.
• GammaCorp: Data room build in progress. Financial model
  refined with new burn projection.

TRACK 2 - VC Intelligence Updates:
• Greylock added two new partners in AI infrastructure. Updated
  partner-level intelligence for relevant Track 2 companies.
• First Round announced new growth fund. Implications for Track 2
  positioning being assessed.

WARM INTRO PIPELINE:
• 4 LP-sourced intros pending partner approval (coordinated
  with Fund Ops Agent)
• 2 advisor-sourced intros completed last week, both progressing
```

Note the structural separation. A partner can scan the digest and immediately see which Track 1 companies need tactical help and which Track 2 companies are progressing toward their raise.

---

## When this pattern doesn't apply

Some firm structures don't benefit from the two-track split:

- **Single-stage funds** (pure pre-seed or pure Series A) don't need two tracks because all companies are in the same cohort
- **Very small portfolios** (under 10 companies) can be handled with a single track because the cognitive overhead of splitting is higher than the benefit
- **Highly specialized thesis** firms where the support pattern is identical across stages may not need the split

For most multi-stage seed funds with 15+ portfolio companies, the two-track pattern materially improves portfolio support quality.

---

## Implementation notes

A few practical considerations:

**Tagging the cohort in the CRM is the first step.** Before any workflow logic, ensure every portfolio company has a clear Track 1 / Track 2 tag with a transition date. Reports flow from this tag.

**The resource library structure should mirror the tracks.** Folders organized by track, with the cross-track materials in a third folder. This makes it easy for both agents and humans to find the right resource for the right company.

**Track 2 work coordinates with Fund Operations on LP intros.** See the coordination protocols doc for the specific handoff pattern. The risk of duplicate LP outreach is real and damaging.

**Series A preparation begins 9-12 months before the target raise.** That's the right horizon for VC intelligence work and warm intro cultivation. Starting too early creates noise. Starting too late means competing for relationships under time pressure.

---

## Related reading

- [Architecture Overview](../docs/architecture-overview.md) — Portfolio Intelligence Agent scope
- [Coordination Protocols](../docs/coordination-protocols.md) — Cross-agent handoffs for LP intros
- [Human-in-the-Loop Boundaries](human-in-the-loop-boundaries.md) — Where partner judgment is required

---

*Part of the [VC Agent Architecture](../README.md) reference, maintained by [BoyTwigg Consulting](https://github.com/boytwigg/BoyTwigg-Consulting).*
