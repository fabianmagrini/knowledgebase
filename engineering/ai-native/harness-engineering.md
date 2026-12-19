---
type: note
title: Harness Engineering
description: "A harness is the orchestration system built around an LLM to manage its non-determinism and limitations."
tags: [ai-engineering, architecture, reading, agentic-workflows]
topic: engineering/ai-native
status: notes
level: intermediate
related:
  - engineering/ai-native/agentic-sdlc.md
  - engineering/ai-native/ai-native-engineering-stack.md
  - engineering/ai-native/eval-driven-ai-development.md
  - engineering/ai-native/ai-native-engineering-overview.md
  - engineering/practices/change-absorption-capacity.md
  - engineering/ai-native/quality-first-ai-coding.md
  - engineering/ai-native/agent-backpressure-loops.md
  - engineering/ai-native/loop-driven-development.md
  - engineering/ai-native/prompt-engineering-for-programmers.md
  - engineering/ai-native/cress-context-engineering.md
  - tools/claude-code-steering-mechanisms.md
  - engineering/ai-native/light-and-dark-factories.md
  - engineering/ai-native/harness-design-experiments.md
  - reading/agentic-ai-architecture-emag.md
  - reading/agentic-sdlc-survey.md
  - reading/building-effective-agents.md
  - reading/llm-maintained-wiki.md
  - case-studies/cloudflare-ai-code-review.md
  - case-studies/oracle-ai-agent-memory.md
  - engineering/ai-native/long-running-agents.md
  - engineering/ai-native/ai-factory.md
  - reading/new-sdlc-vibe-coding.md
  - case-studies/microsoft-ai-core-competency.md
  - engineering/ai-native/skill-engineering-disciplines.md
  - case-studies/openai-agent-first-harness.md
  - case-studies/stripe-kai-agent-platform.md
  - case-studies/ramp-inspect-agent-platform.md
  - reading/reactive-reducer-orchestration.md
  - standards/agent-interop-protocols.md
  - reading/the-capability-overhang.md
  - reading/ultimate-self-extending-harness.md
  - reading/courses.md
  - case-studies/x-web-rewrite.md
  - reading/external-sandboxes-for-coding-agents.md
  - reading/durable-execution-for-agents.md
  - engineering/architecture/agents-as-distributed-systems.md
  - case-studies/uber-mcp-gateway.md
  - case-studies/uber-agent-skills-platform.md
  - case-studies/perplexity-harness-architecture.md
source: "https://diego-pacheco.blogspot.com/2026/05/harness-engineering.html; https://generativeprogrammer.com/p/the-code-mode-pattern-explained"
updated: 2026-12-19
---

# Harness Engineering

A **harness** is the orchestration system built *around* an LLM to manage its non-determinism
and limitations. The model is effectively rented; the orchestration layer is owned and
engineered. The distinction the article draws is one of altitude: a short 2–10 line prompt is
not a harness — a harness requires rules, structure, design, and architecture. It adds
determinism through code and tool integration while accepting that the model itself stays
probabilistic.

This note describes the *engineering of the harness program itself* — the kind of system Claude
Code and Codex are. Other notes here use "harness" at a higher altitude (the
governance/validation platform that gates agent output); see
[Relationship to other notes](#relationship-to-other-notes) below.

## Anatomy of a harness

Five core components:

| Component | Role |
|---|---|
| **LLM integration** | Remote APIs or local models (Ollama/LocalAI). Always external, never embedded. |
| **Core loop** | The orchestration engine: read instructions → call the LLM → integrate tool calls → parse outputs → format the data exchange. |
| **Tools** | Bash execution, file operations, script execution. Needed because the model emits text, not compiled actions. |
| **Memory** | Short-term as plaintext/Markdown files; long-term via RAG and vector databases. |
| **State storage** | File-system JSON or a virtual abstraction over it. |

**Optional: sandbox.** An isolation layer for security when executing model-directed actions.

## Design patterns

The article catalogs a large set of patterns (it cites ~46); three representative ones:

- **Progressive disclosure** — don't front-load all context. Reference external files (e.g.
  `linter-js.md`) that load on demand, conserving the context window.
- **Advisor pattern** — separate decision from execution: delegate sub-tasks to smaller models,
  then aggregate their results through a larger coordinating model.
- **Escape hatch** — because models tend toward agreeable, people-pleasing output, provide a
  human override path. Example: a code-review agent offering "accept" or "route to manual
  review."

A related building block is the **skill**: a reusable, Markdown-defined harness component.

### Code Mode

A fourth pattern, used in these notes before it was defined. [Bilgin
Ibryam](https://generativeprogrammer.com/p/the-code-mode-pattern-explained) (December 2026): instead of
calling tools one at a time and passing every intermediate result back through the context, **the
model writes a program that calls the tools and processes their results, the host runs it, and only
selected output returns to the model.** *"The model still decides what to investigate and interprets
the returned evidence"*; the program does the mechanical part — passing IDs, looping, sorting,
joining. Runtimes usually present tools as generated typed signatures (often TypeScript), paired
with a tool-search step so the model need not load the whole catalogue.

Three variants, by where the code runs:

| Where | Example | Suits |
|---|---|---|
| **Client** — the harness hosts the runtime | Claude Code's experimental Code Mode | Control over integration, permissions and limits; needs a client that can run generated code |
| **Server** — a provider hosts it beside its APIs | Cloudflare's and Datadog's MCP servers | Providers with many operations or large data; limited to that provider's tools |
| **Gateway** — between clients and upstream MCP servers | agentgateway | Shared services, and clients without Code Mode support |

[Uber's MCP Gateway](../../case-studies/uber-mcp-gateway.md) and
[Uber's Agent Skills Platform](../../case-studies/uber-agent-skills-platform.md) both describe the
**gateway** variant: scripts call tools through the gateway and write results to files.

The costs, each already held elsewhere in another form:

- **Partial writes.** *"A timeout does not undo earlier calls"*, so retrying a whole script repeats
  side effects it already completed — the idempotency requirement in
  [Long-Horizon Agents and Durable Execution](../../reading/durable-execution-for-agents.md),
  arriving with a script instead of a workflow step.
- **Hidden fan-out.** One script can make many upstream calls while appearing to the model as one,
  so budgets and tracing have to count inside the script — the amplification-hidden-behind-one-call
  shape in [Agents as Distributed Systems](../architecture/agents-as-distributed-systems.md).
- **Isolation varies.** Cloudflare's isolate has no filesystem, no environment variables and outbound
  fetch off by default; Claude Code's shell sandbox does not isolate the JavaScript itself. Which is
  [External Sandboxes](../../reading/external-sandboxes-for-coding-agents.md)' point: the protection
  is only as good as its coverage.

When to use which: **direct calls** for small single-tool answers; **Code Mode** when the sequence of
calls varies with the question and most of the work is mechanical; **a maintained function** for a
fixed, repeated workflow, because it is easier to test and operate. That last option is Uber's rule
too — *"code is cheaper, easier to test, and has better outcomes for deterministic work."*

The first measured production instance is [Perplexity's Harness
Architecture](../../case-studies/perplexity-harness-architecture.md): in A/B tests, 21–29% fewer
input tokens and 8–12% lower session cost, with 67% of executions coming from steps that fan out to
ten or more calls.

> **Provenance.** The first post in Ibryam's *Agentic Design Patterns* series, with an Oracle-sponsored
> block. Its figures — Pydantic's 5,276-run benchmark, agentgateway's 20-call and 4 MiB limits per
> execution, Claude Code's 2-hour background limit — are cited from vendors and tool authors, not
> measured; the worked example is pseudocode. Also the eleventh Ibryam source in these notes, which
> [Latency Patterns](../../concepts/latency-patterns.md) already flags as over-representation — hence a
> section here rather than a note of its own.

## Trade-offs

| Factor | Tension |
|---|---|
| **Complexity** | More sophisticated harnesses reduce low-quality output but raise maintenance burden. |
| **Cost** | Higher inference volume improves reliability but increases token consumption. |
| **Control** | Closed-source harnesses vs. open, inspectable implementations. |
| **Generalization** | Specialized harnesses excel at specific tasks but transfer poorly to others. |

## Failure modes to watch

- Harnesses growing into large, opaque monoliths that are hard to debug.
- Token consumption drifting upward through wasteful usage patterns.
- Treating prompt engineering as a substitute for architecture.
- Expecting deterministic output from an inherently probabilistic core, or expecting the system
  to run without human oversight.
- **Slop** — low-quality or incorrect generated output that accumulates without safeguards.

## Practical positioning

The article frames realistic gains at roughly **10–30%** when harnesses are built with
engineering discipline rather than treated as a turnkey productivity solution. Getting there is
presented as ordinary engineering rigor applied to a probabilistic component: testing and CI/CD,
strong observability, and human code review rather than blind acceptance of generated output.

> Reference implementations: Claude Code and Codex are described as production harnesses —
> "operational systems for agents." TypeScript + Ink is the common implementation stack today;
> the author favours Rust/Java/Scala for serious harness work.

### Seen in practice

The Claude Code environment this note was written in is itself a harness exhibiting these
patterns: **skills** as Markdown-defined components, **progressive disclosure** via on-demand
file/skill loading, tool integration for file and shell operations, and **escape-hatch**-style
permission prompts before consequential actions.

## Relationship to other notes

This note is deliberately concrete and component-level. It complements the higher-altitude uses
of "harness" elsewhere:

- [The Agentic SDLC](agentic-sdlc.md) — "the harness is the product" there means the
  evaluation/repair/policy *platform* that makes agent output safe. This note zooms in on how
  the harness program is actually built.
- [The AI-Native Engineering Stack](ai-native-engineering-stack.md) — the harness sits in the
  orchestration/skills layers of that stack.
- [Eval-Driven Development](eval-driven-ai-development.md) — the evaluation loops that keep a
  harness honest.
- [Change Absorption Capacity (CATS)](../practices/change-absorption-capacity.md) — escape hatches, tools,
  and human review are mechanisms that keep probabilistic output within a system's safe
  absorption capacity.

It also serves as a grounded, expectations-setting counterpart to the more bullish
strategy and maturity notes: harnesses deliver value, but as engineered systems with real
complexity, cost, and oversight requirements.
