---
type: reading
title: Rebuilding an Enterprise SDLC Around Coding Agents (Broker WorkBench)
description: "Marsh's industrial experience report: Agile ceremony as a proxy for low-bandwidth communication that loses its justification once prototyping is cheaper than estimating — ceremonies retired rather than automated, executable discovery from disposable prototypes, unrepresentable states and falsifying review agents — with ~12 months and ~60% cost saved, and the threats to validity stated."
tags: [ai-engineering, agentic-workflows, culture, testing, reading]
topic: reading
status: notes
level: intermediate
related:
  - engineering/ai-native/agile-in-the-age-of-ai.md
  - engineering/ai-native/ai-dlc-methodology.md
  - engineering/ai-native/agentic-sdlc.md
  - engineering/architecture/enforced-architecture-rules.md
  - engineering/ai-native/agentic-verification.md
  - concepts/theory-of-constraints.md
  - engineering/ai-native/activity-metrics-obsolete.md
  - case-studies/ramp-inspect-agent-platform.md
source: "https://arxiv.org/abs/2612.15607"
updated: 2026-12-13
---

# Rebuilding an Enterprise SDLC Around Coding Agents (Broker WorkBench)

Remo H. Jansen, Sarah Kellerman, Barry Owens, Anthony Siggers and Kiara McFadden (all Marsh), arXiv
2612.15607 (cs.SE), December 2026. An industrial experience report on **Broker WorkBench**, a
specialty insurance and reinsurance placement platform for the London market — matching risks to
market capacity, negotiating terms, binding cover, with **a human broker approving every
placement**. The team moved from estimation-driven Scrum to a continuous, agent-assisted lifecycle
inside MOSAIC, Marsh's sanctioned engineering-transformation programme.

The thesis:

> Our central argument is that much Agile ceremony is a proxy for low-bandwidth human
> communication… when producing and testing a prototype becomes cheaper than estimating it, the
> proxy loses its justification.

**Why it is weighted differently from the other accounts here.** Ramp, Imprint, the two-person
factory and Uber are blog posts with self-reported figures. This is written as research: a
single-case report following Runeson and Höst's case-study guidelines, with a full threats-to-validity
section and a competing-interests disclosure, from a regulated domain — and it reports **cost and
schedule**, not PR counts. It is still one case, by participants, with confidential artefacts; but it
says so itself.

> **Read via** arXiv's HTML rendering of the paper.

## Four practices

### 1. Encode the ceremony, then ask who consumes it

Roles were first encoded as agents: requirements refinement (business analyst plus product owner), a
story-sizing agent producing point estimates with written justification, and reporting agents.
Encoding exposed the question that mattered:

> Encoding sizing as an agent clarified that the estimate had no downstream consumer once the team
> had stopped committing to sprints and had adopted continuous pull.

So sizing was **removed, not automated**; the reporting agents stayed, because observing flow
remained useful. Estimation, sprint planning, refinement and grooming went. A monthly retrospective
was kept — consistent, the authors argue, with the Agile principle of regular reflection rather than
contrary to it.

**This is in direct tension with [Agile in the Age of AI](../engineering/ai-native/agile-in-the-age-of-ai.md)**,
whose position is that the ceremonies *evolve* — standups track agent state, sprint reviews tighten
definition of done. This paper's position is that a ceremony whose output nobody consumes should not
be evolved at all. The two can be reconciled — that note keeps ceremonies whose consumers remain
(review, retrospective) — but the method here is sharper: **automate a ceremony as a test of whether
it still has a consumer.**

### 2. Why estimation failed — specifically

Two observations, more useful than a general preference for #NoEstimates:

- **Throughput was highly non-linear.** *"Nominally trivial tasks sometimes required many correction
  iterations, while nominally large tasks occasionally completed in one."* Size no longer predicts
  effort, so point estimation *"added cost without predictive value"* — the authors call it *"not
  merely low-value but actively misleading."*
- **Agent-generated sizes track the wrong history.** For the one surviving estimation need — upper
  management's budget conversations — an agent still attaches T-shirt sizes, but *"the agent-generated
  sizes track closer to pre-agentic (Scrum-era) velocity than to the observed agentic throughput."*
  An estimator calibrated on how humans used to work mispredicts how agents now work. The team uses
  them only with that caveat, never for internal planning.

The team tracks cost and outcomes rather than velocity: *"Because there is no sprint commitment to
defend, the incentive to game a proxy metric is removed."* That is the Goodhart argument in
[Activity Metrics Under AI](../engineering/ai-native/activity-metrics-obsolete.md), acted on.

### 3. Executable discovery

Domain experts and product staff build **disposable, prompt-driven prototypes** in a separate,
governed repository. The environment is deliberately **"on rails"** — an engineer-defined sandbox with
golden-path workflows and guardrails, carrying context about what production already does and which
third parties it integrates, so prototypes probe realistic problems rather than greenfield ones. A
spec-capture agent interviews the expert as they build.

When a prototype demonstrates the desired behaviour, an agent pipeline reads the merged changes, the
discussion and Playwright screenshots (via MCP), **extracts the demonstrated behaviour**, and files
deduplicated, behaviour-focused backlog items traced back to the prototype. A human reviews each item
and the business product owner confirms it. Then:

> Prototype implementation is explicitly discarded; the requirement artifact that crosses into the
> backlog is the captured functional specification and expected user behaviour—validated by a running
> demonstration—rather than a textual ticket subject to lossy interpretation.

Keep the behaviour, discard the artefact: the same stance as Ramp's throwaway adversarial tests in
[Ramp's Inspect Agent Platform](../case-studies/ramp-inspect-agent-platform.md), applied to
requirements. And it is [spec-driven development](../engineering/ai-native/spec-driven-development.md)
with the spec *demonstrated* before it is written.

Discovery and delivery stay as two tracks with separate backlogs, coupled by pull — with engineers
increasingly doing their own discovery and acting partly as product owners. The authors call it *"an
early, still-unnamed way of working rather than a defined framework."*

### 4. Verification, not authoring, is the bottleneck

> In agentic development, verification, not authoring, is the bottleneck.

A layered model, calibrated to risk rather than applied uniformly:

1. **Architecture and constraints that make incorrect states unrepresentable.** The strongest example:
   the business workflow modelled as a **finite state machine in the database schema**, one table per
   stage linked by foreign keys, so an illegal transition is not detected at runtime but cannot be
   written. That is [Enforced Architecture Rules](../engineering/architecture/enforced-architecture-rules.md)'
   unrepresentable-not-discouraged move, carried into the data model.
2. **Automated verification** every change passes regardless of author or confidence: strict static
   typing without escape hatches, a declarative rules engine, linting, tests, CI gates.
3. **The owning engineer**, who reviews and accepts responsibility.
4. **Adversarial review agents** for higher-risk changes, whose role *"is not to approve but to
   attempt to falsify confidence in the change"* — security probing for injection and authorisation
   bypass, performance for N+1 access and contention, architecture for fit. *"These agents are
   themselves flawed peers and prove nothing"*; each is a cheap, independent attempt at one class of
   problem.

The governing question: *"what is the cheapest reliable way to gain confidence in this change?"* And
the condition on the whole model: *"Trust-based ownership is safe only atop a strengthened, always-on
automated gate."*

Falsifying rather than approving is the same posture as the
[verifying-the-verifier](../engineering/ai-native/agentic-verification.md#verifying-the-verifier)
sources — review agents as attempts to break confidence, not to grant it.

## The figures, with the paper's own hedging

| | Reported |
|---|---|
| Schedule | Go-live mid-2026 against a Scrum plan of *no earlier than mid-2027* — ~12 months earlier |
| Run cost | ~60% lower, fully loaded, like-for-like over the same window |
| Team | Roughly halved — "two-pizza" to "one-pizza" |
| Effective capacity | ~3–4× per calendar month — *an internal retrospective estimate* |
| Cycle time | Sharply reduced; some items reported and deployed the same day (not quantified) |

The paper says two things about the twelve months, and both belong here. In the results: scope grew
by roughly a month of agentic execution, so *"twelve months is therefore a lower bound on the
effective saving rather than a point estimate."* In the threats section: the baseline is *"a t-shirt
sized backlog multiplied by measured team velocity"* — an estimate, not a control — so they *"place
limited weight on the plan-versus-actual schedule delta"* and more on the retrospective observation
that a fixed set of items shipped about a year sooner. Note the irony the authors leave implicit: the
baseline was produced by exactly the estimation method the paper argues is misleading.

## Threats to validity, as stated

- **Construct** — the baseline is an estimate; scope change is acknowledged only qualitatively; cost
  and schedule aggregate heterogeneous inputs; velocity was deliberately dropped, so throughput
  figures are descriptive.
- **Internal** — tooling, team composition, requirements approach and sponsorship all changed at once,
  so no single practice can be credited; selection and enthusiasm effects are plausible.
- **External** — one case, in a regulated domain, with executive sponsorship; the trust-based review
  model may not transfer to other audit regimes; prototype-as-requirement depends on a rare profile of
  domain expert.
- **Reliability** — the authors were participants; internal review partly mitigates this; confidential
  artefacts prevent replication. All authors are Marsh employees.

No specific model or coding agent is named.

## Relationship to other notes

- [Agile in the Age of AI](../engineering/ai-native/agile-in-the-age-of-ai.md) — ceremonies evolve
  there; here they are retired unless something consumes their output.
- [AI-DLC and the Reimagined SDLC](../engineering/ai-native/ai-dlc-methodology.md) and
  [The Agentic SDLC](../engineering/ai-native/agentic-sdlc.md) — the methodology-level arguments; this
  is one organisation's evidence.
- [Theory of Constraints](../concepts/theory-of-constraints.md) — verification as the constraint, a
  fourth arrival alongside the three dated sequences.
- [Enforced Architecture Rules](../engineering/architecture/enforced-architecture-rules.md) and
  [Agentic Verification](../engineering/ai-native/agentic-verification.md) — unrepresentable states
  and falsifying review.
- [Activity Metrics Under AI](../engineering/ai-native/activity-metrics-obsolete.md) — velocity
  dropped, and why agent-sized estimates mislead.
- [Ramp's Inspect Agent Platform](../case-studies/ramp-inspect-agent-platform.md) — throwaway
  artefacts, there tests, here prototypes.
