---
type: overview
title: Engineering Leadership — Overview
description: "A map of the notes on senior-engineer leadership, communication, and decision governance — how to set direction and make good decisions with other people."
tags: [meta, leadership, communication]
topic: leadership
status: complete
related:
  - leadership/start-with-why.md
  - leadership/plan-is-not-a-strategy.md
  - leadership/decision-facilitation.md
  - leadership/principal-engineer-influence.md
  - leadership/raising-problems-without-complaining.md
  - leadership/protecting-mavericks.md
  - leadership/managed-disruption.md
  - leadership/architecture-decision-forum.md
  - leadership/first-principles-thinking.md
  - leadership/designing-with-constraints.md
  - leadership/learning-organisation.md
  - engineering/architecture/agile-design-decisions.md
  - sre/incident-swarming.md
  - leadership/new-leader-credibility.md
  - leadership/all-hands-meetings.md
  - leadership/managing-sideways.md
  - leadership/revised-rules-engineering-leadership.md
  - engineering/architecture/team-topologies.md
  - leadership/scaling-engineering-org.md
  - case-studies/portkey-product-engineer-company.md
  - leadership/senior-ic-role.md
  - leadership/engineering-manager-role.md
  - leadership/staying-technical-as-a-manager.md
  - leadership/mission-to-metrics.md
  - leadership/magical-thinking.md
  - leadership/finding-problems-to-solve.md
  - leadership/landing-the-plane.md
  - leadership/coach-and-judge.md
  - leadership/principal-engineer-consensus.md
  - leadership/arguing-to-win.md
  - leadership/learning-culture-ai-agents.md
  - product/modelling-business-impact.md
  - reading/preceptorship-for-early-career-engineers.md
  - leadership/conflict-resolution-for-engineering-managers.md
updated: 2026-12-05
---

# Engineering Leadership — Overview

A map of the notes on senior-engineer leadership, communication, and decision governance —
how to set direction and make good decisions with other people.

## Purpose & influence — setting direction

- [Start with the Why](start-with-why.md) — lead with purpose before approach or output.
- [A Plan Is Not a Strategy](plan-is-not-a-strategy.md) — strategy is an integrative set of
  choices (where to play / how to win), not a controllable list of initiatives.
- [Modelling Software's Business Impact](../product/modelling-business-impact.md) — the value
  side of the measurement question: NPV models, Pirate Metrics as proxies for an attribution
  problem that cannot be solved directly, and the reframe that a model earns its place by forcing
  hidden assumptions into the open rather than by being accurate *(in product)*.
- [From Mission to Metrics](mission-to-metrics.md) — the continuation of that: the written
  mission → strategy → goals → metrics cascade that lets a growing organisation distribute
  decisions, the target/guardrail/diagnostic split, and the Goodhart failure modes.
- [The Senior IC Role](senior-ic-role.md) — what Staff/Principal/Architect ICs actually do
  (cross-team improvements, technical direction, leading initiatives, growing leaders) and why
  it is leadership through influence, not authority.
- [Finding Problems to Solve as a Staff Engineer](finding-problems-to-solve.md) — the step
  before that: absorb organisational noise passively, let problems accumulate until they
  resurface, find the common shape beneath separate requests — and the counter-example where
  an elegant unification turned out to be the wrong problem.
- [Principal Engineer Influence](principal-engineer-influence.md) — your words signal
  strategy; give feedback early and privately so forums validate rather than surprise.
- [Raising Problems Without Complaining](raising-problems-without-complaining.md) — managing up:
  raise blockers so they signal ownership, not a collaboration gap; "what's my move here?"
- [The New Leader's Credibility Problem](new-leader-credibility.md) — a new leader's diagnosis
  won't be believed; earn credibility by listening ("find the mystery") and a communication cascade.
- [Running an Effective All-Hands](all-hands-meetings.md) — the all-hands as the venue that
  counters information decay past ~50 people: a consistent three-act format, quarterly cadence,
  no live Q&A, and delegating the stage to direct reports.

## Running the decision — facilitation

- [Facilitating Technical Decisions](decision-facilitation.md) — high signal / low noise;
  the decision frame; facilitate rather than lecture.
- [Consensus Among Principal Engineers](principal-engineer-consensus.md) — consensus as neither
  unanimity nor a vote: what a group of Principals owes a decision it did not individually pick.
- [Why Arguing to Win Fails](arguing-to-win.md) — Cong Wang on abandoning the habit of arguing to
  prove himself correct, framed as a technical mindset misapplied to people.
- [Architecture Decision Forum](architecture-decision-forum.md) — the advisory body that
  governs high-blast-radius decisions without becoming a gatekeeper.
- [Agile Design Decisions and Principles](../engineering/architecture/agile-design-decisions.md) — the
  decision frameworks (reversibility, blast radius, delegation) the forum and facilitation
  put into practice.
- [First-Principles Thinking](first-principles-thinking.md) — framing the problem before deciding:
  strip inherited assumptions, separate hard from soft limits, reason forward from what holds.
- [Designing with Constraints](designing-with-constraints.md) — the complement: impose deliberate
  constraints (one-pager, separable core tech, one defining constraint) to collapse decision space.

## People & change

- [The Engineering Manager Role](engineering-manager-role.md) — the management-track role
  definition: four pillars (people, technical, product, delivery leadership) and the manager's
  core job of removing obstacles; the sibling to [The Senior IC Role](senior-ic-role.md).
- [Staying Technical as a Manager](staying-technical-as-a-manager.md) — the dimension the four
  pillars leave out: a small, calendared share of the week spent coding, the criteria for a task
  that suits an unreliable contributor, and why AI makes an unfamiliar stack no longer a barrier
  (bridges to the AI-native cluster).
- [Protecting Mavericks](protecting-mavericks.md) — letting unconventional talent flourish
  without letting disruption damage the team.
- [Coach and Judge](coach-and-judge.md) — the other side of that: coaching has a range, and five
  observable signals that a manager has stayed inside it too long — including their own hedging
  language. Distinguishes the maverick (difficult and moving) from the stalled case.
- [Conflict Resolution for Engineering Managers](conflict-resolution-for-engineering-managers.md)
  — disputes between other people: five categories whose value is that each needs a different
  response (structural conflict needs incentives changed, conduct needs HR, not mediation), the
  manager-as-arbiter bottleneck answered by ownership zones, and a recurring argument as the sign
  it was miscategorised.
- [Managed Disruption](managed-disruption.md) — introducing change into delivery safely and
  deliberately.
- [Landing the Plane](landing-the-plane.md) — the counterweight to managed disruption: the phase
  where change is deliberately refused. Why work stalls at 90%, "noble obstacles" as the name for
  late scope that arrives disguised as diligence, and closure as a practice.
- [Managing Sideways](managing-sideways.md) — driving change across peer teams you don't control:
  why authority fails, the adoption-without-a-mandate play (recruit the first mover, let results
  recruit the next), and treating resistance as fear rather than flawed logic.
- [Team Topologies and Socio-Technical Architecture](../engineering/architecture/team-topologies.md) —
  shaping teams as a design material: Conway's Law, the four team types, and cognitive load as the
  binding constraint *(in architecture)*.
- [Scaling an Engineering Organisation (20/50/200)](scaling-engineering-org.md) — how structure
  changes as headcount grows: the coordination tax, ownership close to the work, when a platform
  team is worth it, on-call as the maturity diagnostic, and why AI magnifies ownership.
- [The Learning Organisation and AI Adoption](learning-organisation.md) — the cultural
  prerequisites (psychological safety, slack, intelligent failure) that let teams absorb new
  technology faster than it changes.
- [A Learning Culture for AI-Augmented Teams](learning-culture-ai-agents.md) — the team-level
  companion: integrating coding agents changes how software gets built, not just what tools are
  installed.
- [Preceptorship for Early-Career Engineers](../reading/preceptorship-for-early-career-engineers.md)
  — the organisation-design version: agents boost seniors and drag juniors, so "hire seniors,
  automate juniors" narrows the pyramid; Russinovich and Hanselman's answer is trained senior
  preceptors with 3–5 learners each, chat-log review, and a Socratic mode in the tools
  *(in reading; a proposal, untested)*.
- [Magical Thinking in Engineering Leadership](magical-thinking.md) — the failure mode on the
  other side: substituting a "one weird trick" (an inspiring speech, growth-mindset rhetoric,
  adopting AI) for the operational work, and why blaming insufficient effort keeps the pattern
  alive.
- [Revised Rules of Engineering Leadership](revised-rules-engineering-leadership.md) — how
  leadership shifts when AI makes execution cheap: durable teams and fast, good decisions become
  the scarce goods, and the roadmap should list the decisions to be made rather than dates
  (bridges to the AI-native cluster).
- [The Product Engineer Company (Portkey)](../case-studies/portkey-product-engineer-company.md) —
  a case study of the no-PM, end-to-end-ownership operating model: barbell teams, disciplined
  scope, and AI in reliability-critical work *(in case studies)*.

## The through-line

Leadership here is **advisory, not authoritarian**: set direction through purpose and clear
signals, facilitate decisions the group owns, govern only the choices whose blast radius
demands it, and protect the people who drive change. Much of the
[AI-native engineering](../engineering/ai-native/ai-native-engineering-overview.md) operating model rests on these
practices — Intent Specs are *start with the why*; the governance forum is a *constraint
authority*; Principals become *orchestrators*.
