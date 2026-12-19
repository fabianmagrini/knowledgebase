---
type: reading
title: Enterprise Agent Delivery
description: "Anthropic's forward-deployed engineers on taking business-workflow agents from idea to production in regulated enterprises: the build is rarely the long pole, two gates before building (agent-shaped? ready?), evals from production snapshots weighted by error cost, hill-climbing with a stop rule, and shadow mode graded on the same rubric as the human process."
tags: [ai-engineering, agentic-workflows, governance, testing, reading]
topic: reading
status: notes
level: intermediate
related:
  - reading/building-effective-agents.md
  - engineering/ai-native/agentic-ai-strategy-frameworks.md
  - engineering/ai-native/eval-driven-ai-development.md
  - engineering/architecture/data-readiness-for-agents.md
  - engineering/architecture/agents-as-distributed-systems.md
  - engineering/ai-native/agentic-autonomy-levels.md
  - case-studies/uber-agent-skills-platform.md
  - standards/agent-interop-protocols.md
source: "https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents"
updated: 2026-12-19
---

# Enterprise Agent Delivery

Abby Sticha with five of Anthropic's forward-deployed engineers (*Notes from the Field*, December
2026) set out how they take **business-workflow agents** — claims, compliance, operations, not
coding agents — from a backlog of ideas to production in large, often regulated, enterprises. The
claim the whole method is organised around:

> Today, an enterprise team can build a working agent prototype in days. In our experience, getting
> that prototype into production takes much longer… and most of that time goes to the work around
> the agent rather than the agent itself.

> In our experience, the build itself is rarely the long pole. Environment setup, system access,
> expert availability, scope definition, and sign-off are.

These notes are dense on coding agents and thin on this. [Building Effective
Agents](building-effective-agents.md) holds the patterns and when not to use agents;
[Agentic AI Strategy Frameworks](../engineering/ai-native/agentic-ai-strategy-frameworks.md) holds
selection matrices. Neither covers the delivery lifecycle.

> **Provenance.** Vendor-authored: it recommends Claude Managed Agents (public beta), Claude Code,
> the Agent SDK and the Claude Platform, and the page carries sales calls to action. Presented as
> *"our experience"* with **no customer cases, no outcomes and no sample sizes** — the only figures
> are illustrative. It assumes access to production data, which it concedes many teams lack early.
> The method itself is largely vendor-neutral, and is carried that way here. (These notes are
> written with an Anthropic model; the source was held to the same bar as Anthropic's
> [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook), which was cited without a note because everything in it was
> already held. This one was not.)

## Five phases

| Phase | Steps | What happens |
|---|---|---|
| **Prioritise** | 1 | Narrow tens to hundreds of proposed use cases through two checkpoints |
| **Discover and design** | 2–5 | Expert deep-dives and baseline metrics; an Agent Requirement Document from day one; redesign the *target* workflow, not the current one; shared platform (MCP servers, runtime); acceptance criteria agreed in writing |
| **Build, evaluate, prove** | 6–10 | Prototype from the SOP; evals from production snapshots; hill-climb; promote to production systems; shadow mode |
| **Go live** | 11 | A recorded go/no-go against the criteria agreed earlier |
| **Sustain** | 12–13 | Phased rollout, heavy review first; a named owner; regression evals on every change |

## Two gates before building

**"Agent-shaped?"** Rule out simpler tools first: an existing product, an ML model for prediction, an
optimisation solver, **plain code for fully deterministic workflows**, a single API call for one-pass
classification or summarisation. Judge the process step by step and write code wherever rules
suffice:

> A common failure is building an agent for work that turns out to be fully deterministic once
> someone writes the rules down.

That is the operational form of *when not to use agents* in
[Building Effective Agents](building-effective-agents.md), applied per step rather than per system.
The technical-fit questions (multi-step orchestration, judgement, steerability, verifiable output)
sit beside commercial ones — business value, volume and frequency *"once cost per case is
included"*, error tolerance, compensating controls.

**"Ready to build?"** Systems and environments, process knowledge, data access, people and the
security and compliance review must be **in place or dated**. A use case that is agent-shaped but not
ready routes to **Delay** with a short list of what must change — or to **Redirect** or **Backlog** —
rather than to a build that stalls on access. That is
[Data Readiness for Agents](../engineering/architecture/data-readiness-for-agents.md) widened from
data to everything the agent depends on, and it is where the long pole is shortened: check readiness
before kickoff, name experts *with time actually allocated*, agree criteria with approvers up front.

## Acceptance criteria, locked

Accuracy targets, critical errors, human checkpoints, entitlements and business metrics are agreed
**in writing, with the teams who will sign off, before the build starts**. Targets start as a
guess, are adjusted after real experiments, and are then **locked before production testing**,
*"because a bar that keeps moving is a common reason a go-live is delayed."*

> The agreed bar is a gate for go-live, not a ceiling: the team can continue improving the agent
> after it is live.

## Evals from production

- **Production snapshots, served through mock MCP servers** — inputs frozen exactly as the agent
  sees them, in production proportions, with a held-out set. *"The closer the eval data is to
  production, the better."*
- **Not synthetic data** beyond first prototypes — it is hard to reach good eval quality with it.
  Sanitised, masked historical data keeps the structure and messiness the agent will face.
- **Graders weighted by what an error costs.** *"In most regulated workflows, a missed error matters
  far more than a false alarm."* An unweighted accuracy number treats them as equal.

This is the same stance as Uber's 80% real-prompt eval mix in
[Uber's Agent Skills Platform](../case-studies/uber-agent-skills-platform.md), from the other side of
the market, and the error-cost weighting is a refinement
[Eval-Driven Development](../engineering/ai-native/eval-driven-ai-development.md) does not hold.

## Hill-climbing, bounded

Run the evals, read the traces, **cluster the failures** (they use Claude Code over large numbers of
trajectories and expert feedback), and patch the system prompt, tools or skills — fixing **the most
common failure mode first, not the most recent case**.

> Clustering before patching is what keeps the agent tuned to the end-to-end workflow rather than to
> individual cases.

And set **a budget and a stop rule** before starting, since each round reruns every case and its
graders; use small subsets for quick checks and save full runs for candidates. That is a bound on the
retry amplification [Agents as Distributed Systems](../engineering/architecture/agents-as-distributed-systems.md)
records — the loop that improves the output is the loop that multiplies the cost — which that note
observed nothing bounding.

## Shadow mode, like for like

With the production stack in place, the agent runs on live cases alongside the current process
without acting on its outputs, and **experts grade the agent and the current process on the same
rubric**.

The detail is the point. Judged against perfection, an agent never ships; judged against nothing, it
ships on enthusiasm. Grading the human process on the same rubric gives the go/no-go a **baseline**,
and makes "better than what we do now" a measurement rather than an impression.

## Go-live and sustain failure modes

Two that stall go-live:

- **No single decision owner** — several stakeholders each hold part of the decision, so nobody can
  make the call.
- **Operations not ready** — no named owner, no rollback trigger, no trained team, and in regulated
  settings governance documents that still describe the old process.

The rollback trigger should be *"specific enough for whoever is on call to act on without a
meeting."* Plan the cutover, including cases already in flight.

Sustaining: roll out by case type, start with heavy human review and reduce it as trust builds (the
[calibrated autonomy](../engineering/ai-native/agentic-autonomy-levels.md) progression), run sampled
QA on live output, alert on drift and on **cost per case**, and run regression evals on every change
**including model upgrades** — so that a model upgrade becomes *"a routine change rather than a
project."* Every case a reviewer finds wrong joins the golden dataset. Keep the agent and the SOP
aligned as either changes.

## Relationship to other notes

- [Building Effective Agents](building-effective-agents.md) — the pattern catalogue and *when not to
  use agents*; the agent-shaped gate operationalises the latter.
- [Agentic AI Strategy Frameworks](../engineering/ai-native/agentic-ai-strategy-frameworks.md) —
  selection by judgement and volume; this adds readiness as a second gate.
- [Eval-Driven Development](../engineering/ai-native/eval-driven-ai-development.md) — the eval loop;
  this adds production snapshots, error-cost weighting and a stop rule.
- [Data Readiness for Agents](../engineering/architecture/data-readiness-for-agents.md) — readiness
  for data; the build gate extends it to access, people and sign-off.
- [Agents as Distributed Systems](../engineering/architecture/agents-as-distributed-systems.md) —
  retry amplification, which the hill-climbing budget bounds.
- [Agentic Autonomy Levels](../engineering/ai-native/agentic-autonomy-levels.md) — review reduced as
  trust builds.
