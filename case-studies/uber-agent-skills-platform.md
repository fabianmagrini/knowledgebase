---
type: case-study
title: Uber's Agent Skills Platform
description: "Skill engineering run in production at 5,000+ skills and 1M+ invocations a month: ablation as the test of whether a skill earns its tokens, a 5/80/15 eval mix graded on trajectory, clean-room evals exposing laptop dependencies, agents filing their own papercuts, skills compiled from a spec per model, and cost per invocation as the efficiency metric."
tags: [ai-engineering, agentic-workflows, testing, observability, reading]
topic: case-studies
status: notes
level: advanced
related:
  - engineering/ai-native/skill-engineering-disciplines.md
  - case-studies/stripe-kai-agent-platform.md
  - case-studies/uber-mcp-gateway.md
  - engineering/ai-native/eval-driven-ai-development.md
  - engineering/security/agent-skill-security.md
  - engineering/ai-native/linters-over-ai-review.md
  - engineering/ai-native/activity-metrics-obsolete.md
  - reading/external-sandboxes-for-coding-agents.md
  - engineering/ai-native/agentic-verification.md
  - reading/enterprise-agent-delivery.md
  - engineering/ai-native/harness-engineering.md
  - case-studies/perplexity-harness-architecture.md
  - standards/agent-interop-protocols.md
  - engineering/ai-native/agent-backpressure-loops.md
source: "https://www.uber.com/gb/en/blog/optimizing-ubers-agent-skills/"
updated: 2026-12-27
---

# Uber's Agent Skills Platform

Andrew Mager, Jason Varbedian and Uday Kiran Medisetty (Uber blog, 23 November 2026), *"How Uber
Evals 1 Million Agent Skill Invocations a Month"*. A skill is *"a Markdown file that teaches an AI
agent to do one job well"* — a directory with a `SKILL.md` (name, description, instructions) and
optional scripts and references, following the open Agent Skills specification. Uber's shared
marketplace went from **one skill in October 2025 to 5,000+ a year later**, invoked over **a
million times in one month**. The authors' claim is that at that scale the hard problems are
management, quality, efficiency and distribution — not authoring.

> **Provenance.** Uber on its own platform; Medisetty is the insider whose Pragmatic Engineer
> interview is folded into [Uber's MCP Gateway](uber-mcp-gateway.md). All figures are
> self-reported. Several are softer than they look: the overall ablation result is *"a majority of
> cases"* with no number; **cost per invocation includes other calls in the same time window**, so
> it is an approximation; the Code Mode token comparison (~1.4M vs ~900 for a 50-row query) is
> labelled an estimate; and **the post does not say whether the blind ablation judge is a model or
> a person**. Everything under "What's next" (A/B testing, per-model compilation, a task router) is
> planned, not reported.

## Where this sits

[Skill Engineering Disciplines](../engineering/ai-native/skill-engineering-disciplines.md) holds
Bilgin Ibryam's argument that skills decay and need five code-like disciplines: linting, evals,
scanning, dependencies, observability. That note is the abstract case. **This is four of the five
in production, with numbers** — scanning is the one Uber does not describe.

[Stripe's Kai](stripe-kai-agent-platform.md) found quality degrading past roughly **150 skills**
in context. Uber is at 5,000+ in the marketplace with **about 100 always-on** — consistent with
Stripe's threshold rather than a refutation of it. The marketplace can grow without limit; the
always-on set cannot.

## Architecture

| Element | What it is |
|---|---|
| **Three-stage loading** | Name and description (~100 tokens) always loaded; body (kept under 500 lines) on invocation; scripts and references on demand |
| **Distribution** | A Git repository — version control gives every skill an owner, review and history |
| **Tiers** | **Domain** (*"any team can start its own area"*; one peer approval plus CI) → **Core** (widely used, platform-reviewed) → **Always-on** (~100 skills on for everyone, *"so a new employee has skills on the first run"*) |
| **aifx** | One CLI that installs and configures skills across Claude Code, Codex and OpenCode, merging six config layers where later layers add plugins but never remove them |
| **Skill Workshop** | Authoring tool: a `spec.md` records what a skill must produce, required/forbidden tool actions, and the target agents and models; Workshop compiles `SKILL.md` and its test prompts from it |
| **Discovery** | A `find-skills` skill, ranking by evals and run counts, a quality score, and the internal context graph |
| **Telemetry** | OpenTelemetry events from agent hooks — **no prompt text or file contents** — giving twelve measures per skill (usage, retention, reach, co-use, cost, context, latency, errors, tools, versions, agent, installs) |

The tier ladder is Stripe's **federated ownership** with a promotion path added: teams own their
skills, and widespread use is what earns platform review and, eventually, a place in the
always-on set everyone pays context for.

## What the case adds

### Ablation: does the skill earn its tokens?

The central evaluation method. Real prompts are run **with and without** a skill — or with parts of
it removed — and a blind judge picks the better answer. The worked example, a warehouse-query
skill:

| Without the skill | |
|---|---|
| Tool calls | +13% |
| Tool errors | **6×** |
| Session time | +31% |
| Blind comparisons won by the skill version | **87%** |

Two things make this sharper than an ordinary eval. First, it tests the **counterfactual** — not
"does the agent succeed with the skill" but "does the skill make a difference", which is the
question that justifies the context cost. Second, they also ablate **words**: as models improve,
instructions that once helped can start to hurt, so removal is tested as a change in its own right.
*"Less is sometimes more."* That is a concrete mechanism for Ibryam's decay claim — the skill does
not rot by becoming wrong, it rots by becoming **unnecessary weight** as the model catches up.

### The eval mix, and the suspicious 100%

The suggested mix:

| Share | Kind | Graded on |
|---|---|---|
| ~5% | **Golden cases** — fixed input, expected output, tool mocks | The output |
| ~80% | **Real prompts** | **Trajectory** — right skills and tools, in the right order |
| ~15% | **Author-judged** | The skill author's judgement |

Weighted heavily toward real prompts and trajectory rather than fixed outputs, which is the
practical consequence of non-determinism. And the line most worth carrying into
[Eval-Driven Development](../engineering/ai-native/eval-driven-ai-development.md):

> Evals that pass 70%–90% of runs can be more useful than those that pass 100%. A 100% pass rate
> may mean an eval is missing meaningful changes in the answer.

A saturated eval has stopped measuring. That inverts the instinct to drive the number to green,
and it applies to any eval over a non-deterministic system, not only skills. The authors concede
the method is *"part art and part science"*, that LLM judges need human-annotated sets the skill
authors must build and maintain, and that **rarely run, high-stakes, hard-to-judge workflows** are
*"the open problem"*.

### Clean-room evals

Evals run in three environments — Minion (background agents), AES (a managed sandbox) and devpods
(remote machines). The remote run is the point:

> The clean room catches dependencies on the author's laptop. Just like every developer who says
> "it works on my machine," forcing a remote setup found many issues.

File paths, cached documents, OS tooling. Ibryam's *dependencies* discipline proposes manifests and
lockfiles to make a skill's dependencies explicit; Uber found them the empirical way, by **running
the skill somewhere its author's environment is not**. The two are complementary — a manifest
records what the author knows about; a clean room finds what they don't.

### Papercuts: agents file their own bugs

An always-on `log-papercut` skill lets agents file structured reports when a skill causes friction.
Thousands were filed in three months; hundreds fixed. The examples are the kind no eval would have
been written for:

- a pull-request skill writing the commit message to a **shared temporary file** across sessions;
- a deployment skill passing **epoch seconds where the API expects milliseconds**;
- a configuration-lookup skill returning **a different property, with no error**, when the
  requested key did not exist;
- a CI-wait loop on a repository with no CI.

This is a feedback channel the repo did not hold. Ibryam's *observability* discipline clusters
traces to *infer* misbehaving skills; papercuts have the agent **report** the friction it hit, in
the moment, with context. The agent is the first user to notice and the cheapest to ask. The inferred
form is in [Backpressure Loops](../engineering/ai-native/agent-backpressure-loops.md#two-limits-on-the-rule-from-knox):
a recurring pass over traces for friction behind PRs that passed. In the
Fawkes maintenance factory the same loop runs on human signals: PR comments, iterations and
rejections feed skill improvements, and **blocked PRs become eval cases**.

### Compile skills from a spec, per model

Skill Workshop recompiles `SKILL.md` and its test prompts **when a model or agent changes**,
because different model families respond better to different phrasing and length. The `spec.md`
is the durable artefact; the skill is a build output.

This is the strongest answer in these notes to the decay problem: instead of maintaining prose
that drifts, **regenerate it from a specification** against the current target. It is also the
same move as [spec-driven development](../engineering/ai-native/spec-driven-development.md) applied
to the agent's instructions rather than to the code. The authors call model-specific tuning
experimental, and per-model compilation is listed under what's next — so the mechanism exists but
its payoff is not yet reported.

### Cost per invocation, and four levers

Cost per invocation is computed from cumulative session-cost snapshots. The levers:

1. **Code Mode** ([the pattern](../engineering/ai-native/harness-engineering.md#code-mode)) — deterministic steps become scripts that call tools through Uber's gateway,
   writing results to files so the model reads only what it needs. *"Code is cheaper, easier to
   test, and has better outcomes for deterministic work than LLMs."*
2. **Subagent on a cheaper model** for delegable work.
3. **Run scripts at load time** to remove a model turn.
4. **Move polling out of the main session.** In the 20 highest-spend sessions, **notification turns
   were about a third of the spend**; in September the pull-request monitoring skill's polling moved
   to a background agent on a cheaper model.

Results: a tracing skill **−46%** per invocation; a search skill from four turns to three, mean cost
**−32%**; a deployment skill **no drop** in its first week. The null result is the useful one — it
is why they measure every change rather than assume the levers work.

The polling figure deserves attention beyond skills. A third of the most expensive sessions spent
on **waiting** is the agent-session form of a busy-wait loop, and it is invisible unless spend is
attributed per turn type.

### `.mcp.json` blocked in skills

Uber blocks `.mcp.json` files — which install tool servers — inside skills and plugins. **The post
gives no reason**; it sits beside the Code Mode discussion of tool definitions consuming 50,000–70,000
tokens before the user types anything, which suggests context cost. Whatever the motive, it also
functions as a supply-chain control: a shared skill cannot silently install a tool server, which is
one of the risks [Securing AI Agent Skills](../engineering/security/agent-skill-security.md) is
about.

## What the piece does not cover

- **Scanning** — the fifth of Ibryam's disciplines is absent; the security post is linked
  separately.
- **Triggering accuracy** — whether the right skill fires from its ~100-token description, at
  5,000 skills, is not measured or discussed, though it is the obvious failure of a large catalogue.
- **The judge.** Ablation rests on a blind judge whose nature is unstated.
- **Outcome metrics.** Usage, retention and cost are measured; whether skills changed delivery
  outcomes is not.

## Relationship to other notes

- [Skill Engineering Disciplines](../engineering/ai-native/skill-engineering-disciplines.md) — the
  abstract framework; this is its production instance, adding ablation, clean rooms, papercuts and
  spec compilation.
- [Stripe's Kai Agent Platform](stripe-kai-agent-platform.md) — the ~150-skill degradation
  threshold that Uber's ~100 always-on set sits under; federated ownership without the tier ladder.
- [Uber's MCP Gateway](uber-mcp-gateway.md) — the same platform one layer down: the tools these
  skills call, aifx and Code Mode as introduced there.
- [Eval-Driven Development](../engineering/ai-native/eval-driven-ai-development.md) — where the
  70–90% pass-rate argument and ablation belong as general practice.
- [Linters Over AI Review](../engineering/ai-native/linters-over-ai-review.md) — Uber's skill linter
  (numbered single-objective steps, concrete commands with result checks, an error-recovery table) is
  the same preference for deterministic pass/fail checks, applied to instructions.
- [Activity Metrics Under AI](../engineering/ai-native/activity-metrics-obsolete.md) — cost per
  invocation as a denominator for agent work, with its attribution caveat.
