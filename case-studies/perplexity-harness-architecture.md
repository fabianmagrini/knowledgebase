---
type: case-study
title: Perplexity's Harness Architecture
description: "The most measured account here of harness efficiency engineering: Code Mode A/B-tested (21–29% fewer input tokens), a tool set cut from 42 to about a dozen, prefix stability treated as an API contract with polling sized to the cache lifetime, asynchronous compaction (39 s → 2.2 s blocking), and a cross-vendor actor–critic — with the leaderboard claims set aside."
tags: [ai-engineering, agentic-workflows, architecture, performance, reading]
topic: case-studies
status: notes
level: advanced
related:
  - engineering/ai-native/harness-engineering.md
  - engineering/ai-native/harness-design-experiments.md
  - case-studies/uber-agent-skills-platform.md
  - case-studies/stripe-kai-agent-platform.md
  - case-studies/github-copilot-rust-migration.md
  - engineering/ai-native/model-routing-and-ai-gateways.md
  - sre/ai-sre-and-the-incident-path.md
  - engineering/architecture/primitives-over-frameworks.md
  - standards/agent-interop-protocols.md
source: "https://www.perplexity.ai/hub/blog/intelligence-architecture"
updated: 2026-12-19
---

# Perplexity's Harness Architecture

Perplexity Frontier Research (ten authors, including Denis Yarats and Johnny Ho), *"The emerging
computer architecture of intelligence"*, December 2026. The framing borrows from classic computer
architecture — RISC versus CISC, the memory hierarchy, caching — and the claim is that **the
architecture of an agent system shapes what it can solve, not only how efficiently**:

> The architecture of an intelligent system is itself a determinant of its intelligence.

One harness orchestrates models and infrastructure across Perplexity's products (Computer, Teammates,
the CLI, local inference). The post's value is not that thesis — it is the **internal measurements**,
which are the most specific of their kind in these notes.

> **Provenance — separate the measurements from the claims.** Vendor-authored, promoting its own
> products. The **leaderboard results are not evidence**: the headline coding-agent index win is
> **0.1 points** (Perplexity CLI 60.2, GitHub Copilot 60.1), and the Terminal-Bench gaps over Claude
> Code are 1–3 points with no variance or repeat runs. The "+37% efficiency" from cache gains is
> **modelled** with an assumed 20× saving per hit, not measured. The central architectural claim is
> hedged by the authors (*"we suspect"*). What *is* worth carrying are the internal A/B and
> operational figures below — tool and skill counts, cache hit rates, compaction timings, token and
> cost deltas — which are specific, internally consistent and falsifiable in principle.

## Code Mode, measured

[Harness Engineering](../engineering/ai-native/harness-engineering.md#code-mode) holds the pattern —
the model writes a program that calls tools and returns only selected output — with borrowed
figures. Perplexity's is the first measured production instance here. The model writes JavaScript
that runs in an isolated runtime (SPACE), composing tool calls with loops, conditionals and
concurrency, with intermediate results kept in runtime memory.

| Measurement | Result |
|---|---|
| Average input tokens (A/B) | **−21% to −29%** |
| Session cost (A/B) | **−8% to −12%** |
| Executions from steps dispatching **ten or more** tool calls | **67%** |
| Worked example: find where a test first fails across 4,096 builds | **2 handoffs** (one program, 36 calls) against **24** for one-call-per-result |

The 67% figure quantifies the hidden fan-out the Code Mode section warns about: two-thirds of
executions are single model steps that fan out to ten or more calls. Budgets and tracing that count
model calls see a fraction of the work.

## Fewer, simpler tools

The core tool set was cut from **42 tools to about a dozen** — *"less than one-fourth the size of
Claude Code's current tool set (54 tools)."* The argument is RISC against CISC: simple primitives
composed by a capable model beat a catalogue of specialised tools.

> Build flexible runtimes, provide straightforward interfaces to the world, and trust the model to
> handle the rest.

Skills got the same treatment: grouped hierarchically and loaded on demand, cutting the median
session's built-in skill catalogue **from 41 to 15** and removing over 10,000 tokens of always-loaded
context — including one group costing 1,000+ tokens that was invoked in under 1% of sessions. That
sits well inside the ~150-skill degradation threshold in
[Stripe's Kai](stripe-kai-agent-platform.md), and it is the harness-level version of
[Primitives Over Frameworks](../engineering/architecture/primitives-over-frameworks.md): own the thin
composable layer, not the opinionated catalogue.

Interfaces are also tuned per model: GPT models emit JavaScript directly, and a post-trained GLM
checkpoint's `exec_wait` failure rate fell from 78% to 7.1%. The tool set is small; its *shape* per
model is not uniform.

## Prefix stability as an API contract

> With the new Perplexity Harness, we treated prefix stability as tantamount to an API contract.

Anything that changes the start of the context — tool definitions, system prompt, skill catalogue,
ordering — invalidates the prompt cache, so it is treated with the discipline of a published
interface. Measured result: prefix cache hit rates rose **90.9% → 94.8% for Claude** and
**89.3% → 93.8% for GPT**.

The sharpest detail: **`poll_command` defaults to 240 seconds**, so a polling agent dispatches its
next inference request just under the **5-minute cache lifetime** and stays warm. Compare
[Uber's Agent Skills Platform](uber-agent-skills-platform.md), where polling turns were about a third
of top-session spend and the fix was to move polling to a cheaper background agent. Two answers to the
same cost: Uber removed the waiting from the expensive session; Perplexity sized the waiting to the
cache.

[The Copilot Rust migration](github-copilot-rust-migration.md)'s 96.22% cache hit rate is held as an
*outcome* that made the economics work. This is the *discipline* that produces such an outcome.

## Context as a mutable view of state

> We're beginning to treat model context as a mutable view of the agent's state.

Tool outputs are kept in full inside the runtime and truncated only when the model reads them.
Compaction runs **asynchronously**: at 70% of the compaction threshold a background summariser
snapshots the trajectory and reuses the cached prefix, and the agent switches to the summary on its
next call.

| | Before | After |
|---|---|---|
| Execution-blocking time per compaction | 39 s | **2.2 s** |
| Average cost of one Opus compaction | 42¢ | **8¢** |

**A tension worth holding.**
[Harness Design for Long-Running App Development](../engineering/ai-native/harness-design-experiments.md)
reports that *context resets beat compaction*. Perplexity invests heavily in making compaction cheap
and non-blocking instead. The two may be measuring different things — reset quality on long app
builds against compaction cost on interactive sessions — but the disagreement is real. Perplexity
concedes its own context-management choices may prove *"too prescriptive for future models."*

## Spending intelligence where it is needed

- **Decider models.** Smaller models handle fuzzy conditions, invoked from Code Mode programs or from
  event handlers the agent writes for itself, so frontier calls happen only when a decision needs one.
  The same routing logic as [Model Routing and AI Gateways](../engineering/ai-native/model-routing-and-ai-gateways.md),
  applied inside a single agent run rather than across requests.
- **Cross-vendor actor–critic.** For coding, Gemini 4 Carbon acts and Claude Opus 5.5 critiques. That
  is structural independence through **model diversity** — a partial answer to the point in
  [AI SRE and the Incident Path](../sre/ai-sre-and-the-incident-path.md) that N instances of one model
  are more investigators with one prior. A critic from a different vendor brings a different prior.

> We suspect that deciding when, where, and how to expend intelligence will itself be among the most
> intellectually demanding tasks we delegate to models.

## Relationship to other notes

- [Harness Engineering](../engineering/ai-native/harness-engineering.md) — the Code Mode pattern;
  this is its measured instance.
- [Harness Design for Long-Running App Development](../engineering/ai-native/harness-design-experiments.md)
  — resets over compaction, against compaction made cheap.
- [Uber's Agent Skills Platform](uber-agent-skills-platform.md) — polling cost, the gateway variant of
  Code Mode, and cost per invocation.
- [Stripe's Kai Agent Platform](stripe-kai-agent-platform.md) — the skill-count threshold this stays
  under.
- [Migrating the Copilot Runtime to Rust](github-copilot-rust-migration.md) — cache hit rate as the
  economic enabler.
- [Primitives Over Frameworks](../engineering/architecture/primitives-over-frameworks.md) — RISC tools
  as the same argument at the harness level.
