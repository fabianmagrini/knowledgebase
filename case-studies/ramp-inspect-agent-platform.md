---
type: case-study
title: Ramp's Inspect Agent Platform
description: "An internal coding agent on remote cloud sandboxes, built because local harnesses cap parallel sessions — and, nine months on, a company-wide factory: 99% adoption, quality gates built before agents, adversarial throwaway tests, AI merge approval, and the outcome figure the authorship counts lacked — 6× the code with product releases flat. Both source pieces are partly paywalled."
tags: [ai-engineering, agentic-workflows, architecture, reading]
topic: case-studies
status: notes
level: intermediate
related:
  - case-studies/stripe-kai-agent-platform.md
  - case-studies/openai-agent-first-harness.md
  - case-studies/rootly-pr-size-risk-labels.md
  - case-studies/anthropic-ai-native-teams.md
  - engineering/ai-native/harness-engineering.md
  - engineering/ai-native/team-topologies-agentic-platform.md
  - engineering/ai-native/long-running-agents.md
  - case-studies/cursor-agent-swarm-economics.md
  - engineering/ai-native/brownfield-agentic-engineering.md
  - engineering/ai-native/activity-metrics-obsolete.md
  - reading/state-of-tech-2026.md
  - case-studies/uber-mcp-gateway.md
  - case-studies/meta-forum-ai-native-build.md
  - case-studies/tano-eleven-x-pr-throughput.md
  - case-studies/intercom-ai-pr-approval.md
  - case-studies/rewind-ai-pr-approval.md
  - reading/durable-execution-for-agents.md
  - engineering/practices/change-absorption-capacity.md
  - engineering/ai-native/accountability-for-unread-code.md
  - concepts/theory-of-constraints.md
  - case-studies/two-person-software-factory.md
  - case-studies/imprint-bottleneck-sequence.md
  - reading/broker-workbench-agentic-sdlc.md
source: "https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect; https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation"
updated: 2026-12-13
---

# Ramp's Inspect Agent Platform

**Inspect** is Ramp's internal coding agent. It runs on remote cloud sandboxes rather than on
engineers' laptops, and Ramp reports it authored **75% of all merged PRs** at the company, past
**one million sessions** as of July 2026. It began as a Chrome extension letting designers make
UI tweaks and grew into a remote development environment with an agent attached.

> **Two limits on this note, both important.**
>
> **1. Paywalled.** Sections 1–3 (what Inspect is, why build one, how Ramp uses it) are
> readable; the paywall lands at the top of section 4, *Architecture and tech stack*. This note
> therefore carries the **what and the why but not the how** — the engineering is the part that
> was not available. Treat the stack list below as a name-drop from the introduction, not as an
> account of how any of it works.
>
> **2. Company-supplied.** Two of the three bylines are Ramp's own engineers. Every figure here
> is self-reported, with no external verification and no counterfactual.

## Why build rather than buy

The argument, which is the transferable part and is readable in full:

| Reason | The claim |
|---|---|
| **Parallelism ceiling** | Third-party harnesses run locally, so one machine caps how many agent sessions an engineer can have going at once. Cloud sandboxes remove the ceiling and centralise configuration |
| **Internal integration** | An in-house agent can reach telemetry, feature flags, production databases, Snowflake, Sentry and Datadog — access Ramp argues an external product structurally cannot have |
| **Closing the loop** | Inspect tests its code and visually confirms UI changes before the work is handed back, rather than stopping at "it compiles" |
| **Designers, not just engineers** | The origin story: the first users wanted to make frontend tweaks without a local dev environment |

The first is the sharpest and the most checkable: **it is an argument about where execution
lives, not about model or harness quality.** Ramp is not claiming a better agent than the
frontier labs ship — it is claiming that running agents somewhere with no machine limit and full
internal network access beats running a better agent on a laptop. That reframes buy-vs-build as
an infrastructure question, which is a more durable framing than "our prompts are better".

Reported sandbox contents: VS Code Server, Chromium, Postgres, Redis, RabbitMQ and Temporal,
spinning up in "five seconds or less". Named stack: React/Vite, Cloudflare Durable Objects,
SQLite, the Cloudflare Agents SDK, Modal sandboxes, and the **OpenCode** harness — notable in
itself, since Ramp built the environment and integrations rather than the agent loop.

## The platform effect

The part with no equivalent elsewhere in these notes. Inspect stopped being an agent and became
a substrate other teams build on. Ramp reports a **5.5-person team producing 200+ custom
agents** on it, including:

| Agent | Domain |
|---|---|
| ReviewBuddy | Code review |
| Oncall Assistant | Incident response |
| Testo | QA testing |
| Ramp Research | Data analysis |
| Voice of the Customer | Feedback aggregation |

This is the case that an internal agent platform's return is not the first agent but the tenth —
once sandboxing, integrations and configuration are solved centrally, the marginal agent is
cheap. It is the concrete instance of the platform-team argument in
[Team Topologies for the Agentic Platform](../engineering/ai-native/team-topologies-agentic-platform.md),
which reasons about the shape without an example this size.

## The numbers, and how much weight they hold

| Reported | Reading |
|---|---|
| **75%** of all merged PRs authored by Inspect | Counts authorship, not value or difficulty — see below |
| **1M+** total sessions (July 2026) | Volume, not outcome; a session is not a merged change |
| **150+** engineers contributed to the codebase | Adoption breadth, the more meaningful adoption figure |
| **~90%** of the Inspect repo's own PRs from Inspect sessions | Self-hosting |
| **80%+** of Inspect itself built with Inspect | The most flattering and least generalisable figure here |

**On the headline.** "75% of merged PRs" measures which entity opened the PR. It says nothing
about size, risk, or whether the work would otherwise have been done — and these notes already
hold two figures with exactly the same ambiguity:
[Rootly's 80%+](rootly-pr-size-risk-labels.md) and
[OpenAI's zero manually-written code](openai-agent-first-harness.md). All three are real and all
three are authorship counts. Read as a set, they establish that agent-authored majorities are
now unremarkable at some companies; none of them establishes what that majority is worth.

The self-hosting pair is worth separating out. A coding agent whose heaviest use is building
itself is working on the codebase its builders understand best, with the tightest feedback loop
and the most forgiving reviewer. It is genuine evidence of usability and weak evidence of
generality.

## The transformation, nine months on (December 2026)

A [follow-up](https://newsletter.pragmaticengineer.com/p/inside-ramps-ai-transformation) by Gergely
Orosz, Jessica Salmon and Ivan Klaric (1 December 2026), built from a visit to Ramp's New York
office and interviews with leadership and platform engineers. Ramp is ~2,000 people with ~300
engineers, and the piece frames its two years to "AI-native" as seven decisions.

> **Limits.** **Paywalled partway into Decision #4 of seven**, so Decisions 5–7 and "things that
> did not work" are known only from the introduction's one-line summaries; everything below that is
> not marked as such comes from the readable sections. Interview-based and self-reported. Ramp
> had an 18-month head start through its 2023 acqui-hire of Cohere.io, and Orosz explicitly warns
> against copying it blindly.

### The number that matters: 6× the code, flat releases

Listed under *things that did not work*: **the number of product releases stayed flat while Ramp
spent more on AI, even as engineers commit 6× as much code.** The readable portion does not
explain it.

This is the figure the rest of this note has been missing. The headline numbers above — 75% of
merged PRs, a million sessions — count authorship and volume, and the caveat was that none of them
says what the output is worth. Here is the first outcome measure from the same company, and it
shows **no change**. It is the case [Activity Metrics Under
AI](../engineering/ai-native/activity-metrics-obsolete.md) warns about, measured; it is what
[Change Absorption Capacity](../engineering/practices/change-absorption-capacity.md) predicts when
upstream output outruns what the downstream can take in; and it is the worked sequence in
[Theory of Constraints](../concepts/theory-of-constraints.md#a-worked-sequence) at company scale —
more produced upstream, same throughput where it counts. Hold it as a single unexplained data point,
not a verdict: "product releases" may undercount what the code went into (internal tools, bug
fixes, tech debt, the non-engineer builders below).

### Quality gates before agents

Decision #2: every agent in Ramp's "software factory" runs on a validation stack built before AI,
layered on the **Swiss cheese model**:

| Layer | Kind |
|---|---|
| Static analysis, linting | Deterministic |
| Unit tests | Deterministic |
| **~3,500 end-to-end tests in ~5 minutes at ~0.1% flakiness** | Deterministic — real requests recorded once, then replayed (after Ruby's VCR library) |
| **Testo**, an adversarial test agent | Non-deterministic |

Testo reads the diff and PR description, builds its own test plan, runs it against staging with a
system prompt that *"does not take the developer's word about what should work"*, and reports with
screenshots and video. Then **its tests are thrown away** — keeping them would overlap the suite or
overfit to the scenario, producing false positives and change-detector tests. That is a clear
position worth carrying: **AI-generated tests are useful for exploring and bad to keep.** It sits
beside the oracle argument in
[Accountability for Unread Code](../engineering/ai-native/accountability-for-unread-code.md): the
durable oracle stays deterministic and human-owned, and the generated one is used once.

Feature flags guard every production change, fixes included, so staged rollout and kill switches
are the default rather than a choice.

### The agent review loop, and Stamp Buddy

Inspect authors the PR. **Review Buddy** waits for the deterministic checks, then runs a custom-tuned
Codex instance with the PR context and history; Inspect responds to its comments, which can trigger
more — a *"dance"* between two agents. Then **Stamp Buddy** decides whether the PR needs a human at
all, and if it does, picks the reviewer by domain knowledge, history and availability.

That makes three production instances of AI merge approval in these notes, after
[Intercom](intercom-ai-pr-approval.md) and [Rewind](rewind-ai-pr-approval.md). Ramp's accountability
answer: **a human still clicks deploy**, and a postmortem after an incident asks which guardrail was
missing. After deploy, agents watch telemetry and alert in Slack, and others read support tickets,
reproduce reported bugs, and propose fixes with before-and-after video.

### Multiplayer, and the harness underneath

- **Multiplayer by default.** Every Inspect session is public; any colleague can join or take it
  over. Collaboration moves from code review — the one place two engineers used to meet a change —
  into the session itself.
- **Laminar**, a managed agent harness built in May 2026 by **three engineers**, now runs Inspect:
  durable execution (sessions survive node failures), sandboxing, subagents, hooks, observability.
  Built rather than bought to avoid vendor waits, provider lock-in and lost trace visibility. A
  production instance of [Long-Horizon Agents and Durable
  Execution](../reading/durable-execution-for-agents.md).
- The **Ramp Router**, which began as a waterfall fallback during provider outages, became cost
  control and spend visibility, and cut the AI bill by **~30%**.

### What changed, and what did not

From interviews with three long-tenured platform engineers:

- **Engineers own systems whose code they have not read**, so ownership shifts from a mental map of
  the codebase to caring about outputs and how they are validated.
- **Little work is now not worth doing** — modest tech debt, small bugs affecting almost nobody.
  *"These tools have definitely made me more ambitious."* Plausibly part of where the 6× went.
- **Rewrites are "underpriced" — and dangerous.** *"Rewrites being so cheap gives you a dangerous
  sense of confidence… it's easy to forget the accumulated edge cases."*
- **Planning starts in the agent and Slack**; design docs are still written, but thinner.

Unchanged: cross-team alignment, customer focus, polish. Veeral Patel, Head of Applied AI: *"When
people are capable of building so many more things, it's even more important to communicate and
coordinate."*

### Updated numbers, and things that did not work

Inspect is now used by **99%** of engineers (from 75% in August), and sessions are up **6× since
June — mostly driven by automations triggering Inspect**, so session counts now measure the factory
as much as human adoption. From the summary only: CI fixes, production-error PRs and on-call code
fixes are automated (Decision #5); non-engineers are onboarded onto an internal apps platform and
expected to build (Decision #7); and the things that did not work were **local agents** — consistent
with this note's original thesis — **every team building its own harness**, and **tying AI spend to
business outcomes**.

## Relationship to other notes

- [Stripe's Kai Agent Platform](stripe-kai-agent-platform.md) — the closest sibling and a useful
  contrast in *what* is being platformed. Kai is a conversational agent for all employees and
  the interesting problem is skills at scale; Inspect is a coding agent and the interesting
  problem is where execution runs. Both end up as substrates other teams build on.
- [OpenAI's Agent-First Harness](openai-agent-first-harness.md) — one team, one product, zero
  hand-written code, with the value in agent legibility and mechanically-enforced architecture.
  Inspect is the company-wide, many-teams version, and reports far less about how the codebase
  was shaped to suit agents.
- [Rootly Dropped Its Small-PR Rule](rootly-pr-size-risk-labels.md) — what changes downstream
  once agents author most PRs. Ramp reports reaching that state; Rootly describes adapting review
  policy to it.
- [Anthropic's AI-Native Team Structure](anthropic-ai-native-teams.md) — the other
  self-described account of AI-native working, and the one that locates leverage in project
  parallelism rather than authorship share. A useful corrective to reading 75% as a productivity
  figure.
- [Harness Engineering](../engineering/ai-native/harness-engineering.md) — the discipline this
  is an instance of. Ramp adopted an existing harness (OpenCode) and built the environment around
  it, which is a different division of labour from building the loop itself.
- [Long-Running Agents](../engineering/ai-native/long-running-agents.md) — remote sandboxes are
  the infrastructure premise that makes sessions outlive a laptop.
