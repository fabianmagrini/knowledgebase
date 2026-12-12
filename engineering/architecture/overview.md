---
type: overview
title: Architecture — Overview
description: "A map of the architecture notes — how to describe, shape, decide, and constrain systems."
tags: [meta, architecture, system-design]
topic: engineering/architecture
status: complete
related:
  - engineering/architecture/c4-model.md
  - engineering/architecture/composable-architecture.md
  - engineering/architecture/micro-frontend-canvas.md
  - engineering/architecture/agile-design-decisions.md
  - engineering/architecture/adr.md
  - engineering/architecture/architectural-change-cases.md
  - engineering/architecture/design-systems-ai-control-plane.md
  - leadership/architecture-decision-forum.md
  - engineering/architecture/strangler-fig.md
  - case-studies/lovable-nextjs-migration.md
  - engineering/architecture/thinking-in-constraints.md
  - engineering/architecture/generative-ui.md
  - engineering/architecture/micro-frontend-principles.md
  - engineering/architecture/microfrontend-shell-platform.md
  - engineering/architecture/thin-shell-platform-runtime.md
  - engineering/architecture/thin-shell-startup-performance.md
  - engineering/architecture/bounded-context-canvas.md
  - engineering/architecture/ddd-strategic-design.md
  - engineering/architecture/event-storming.md
  - engineering/architecture/team-topologies.md
  - engineering/architecture/over-engineering.md
  - engineering/architecture/primitives-over-frameworks.md
  - engineering/architecture/reversibility-decays.md
  - engineering/architecture/comprehension-as-architecture.md
  - engineering/architecture/change-locality.md
  - engineering/architecture/enforced-architecture-rules.md
  - engineering/architecture/runtime-architecture-verification.md
  - engineering/architecture/data-readiness-for-agents.md
  - engineering/architecture/llm-platform-engineering.md
  - engineering/architecture/layered-architecture.md
  - engineering/architecture/skeleton-architecture.md
  - engineering/architecture/caching-reference-data-apis.md
  - engineering/architecture/adrs-in-an-agentic-world.md
  - engineering/architecture/design-docs.md
  - engineering/architecture/functional-core-imperative-shell.md
  - engineering/architecture/cell-based-architecture.md
  - engineering/architecture/inference-serving-infrastructure.md
  - standards/finos-calm.md
updated: 2026-12-13
---

# Architecture — Overview

A map of the architecture notes — how to *describe*, *shape*, *decide*, and *constrain*
systems.

## Describing systems

- [C4 Model](c4-model.md) — four-level diagramming (context → container → component → code).

## Shaping systems

- [Agents as Distributed Systems](agents-as-distributed-systems.md) — decision decomposition
  after functional decomposition, and quality as a reliability concern alongside latency,
  availability and throughput.
- [Functional Core, Imperative Shell](functional-core-imperative-shell.md) — the counterweight to
  the layering family: inverting a source-code dependency leaves the **functional** dependency
  intact, so move effects to the edge rather than behind an interface. Mocks become a symptom
  rather than a tool.
- [Composable Architecture](composable-architecture.md) — packaged business capabilities,
  API gateway/BFF, journey APIs, GraphQL federation.
- [The Micro-Frontend Canvas](micro-frontend-canvas.md) — a single-page tool for deciding and
  validating micro-frontend boundaries (capability, ownership, communication) before coding.
- [Domain-Driven Design: Strategic Design](ddd-strategic-design.md) — the problem-space theory:
  subdomains (core/supporting/generic), bounded contexts, ubiquitous language, and the eight
  context-mapping patterns.
- [Event Storming](event-storming.md) — the collaborative discovery workshop that feeds DDD:
  map domain events on a wall, and the clusters reveal candidate bounded contexts.
- [Team Topologies and Socio-Technical Architecture](team-topologies.md) — the organisational
  mirror of the architecture: Conway's Law, the four team types, interaction modes, and aligning
  team boundaries to bounded contexts (the inverse Conway manoeuvre).
- [Change Locality and Boundary Drift](change-locality.md) — boundaries as provisional
  hypotheses that go stale: the three-question locality test, drift patterns that move the
  decision path while leaving the structure, and cognitive load read as a symptom rather than a
  design input.
- [Bounded Context Canvas](bounded-context-canvas.md) — the DDD domain/service-layer sibling: a
  single-page canvas for designing one bounded context (purpose, language, communication, decisions).
- [Microfrontend Architecture Principles](micro-frontend-principles.md) — the principles a good
  boundary must satisfy at scale (bounded contexts, autonomy, contracts, independent deploy).
- [The Micro-Frontend Shell as Platform Runtime](microfrontend-shell-platform.md) — the host shell
  as a platform runtime: shell-owned services, the `ShellPlatform` contract, and what to keep out.
- [Thin Shell + Platform Runtime Remote](thin-shell-platform-runtime.md) — the packaging variant:
  shell as bootloader, platform services extracted into a separately deployed, versioned remote.
- [Thin-Shell Startup Performance](thin-shell-startup-performance.md) — engineering the extracted
  runtime's critical path: the startup waterfall, platform-core/deferred split, and prefetching.
- [Layered Architecture](layered-architecture.md) — the base pattern: five layers with
  dependencies flowing inward, and the scaling caveat that matters — slice vertically by domain
  first, then layer within each slice, or `services/` becomes the God-module the layering was
  meant to prevent.
- [Cell-Based Architecture](cell-based-architecture.md) — bounding the failure domain at
  runtime: cells owning their own services and data, one router as the only cross-cell path,
  restart rather than resume, and observability kept out of the critical path.
- [Inference Serving Infrastructure](inference-serving-infrastructure.md) — the serving layer for
  self-hosted models: routing by cache residency rather than by load, the KV cache as a memory
  hierarchy, and phase disaggregation. The same route-to-the-state principle as cells, one layer
  down.
- [Strangler Fig Pattern](strangler-fig.md) — modernise legacy incrementally behind a
  facade, without a big-bang rewrite.
- [Lovable's Migration Off Next.js](../../case-studies/lovable-nextjs-migration.md) — that
  pattern executed on a live 42M-visitor frontend, and the constraint it adds: session state means
  the migration unit is the user's navigation graph, not the code's module graph *(in case
  studies)*.
- [Design Systems as the AI Control Plane](design-systems-ai-control-plane.md) — the design
  system as constraint layer and platform for AI-generated UI.
- [Generative UI](generative-ui.md) — producing UI with AI at build time (generated code) and
  run time (LLM-assembled interfaces from a whitelisted component registry).
- [Skeleton Architecture](skeleton-architecture.md) — the general-code sibling of the design-system
  control plane: an immutable human-designed skeleton (base classes, contracts, security context)
  constraining AI-generated tissue, enforced by Template Method, schema-first contracts and
  ArchUnit topology checks.
- [Caching Reference Data APIs](caching-reference-data-apis.md) — cache patterns for slow-moving
  lookup data (long TTL + ETag, versioned datasets, cache-aside, event invalidation,
  stale-while-revalidate) and a recommended enterprise topology.

## Deciding & recording

- [Agile Design Decisions and Principles](agile-design-decisions.md) — continuous design;
  reversibility (one-way / two-way doors) and blast-radius frameworks; emergent
  architecture; technical debt as a tool.
- [ADRs in an Agentic World](adrs-in-an-agentic-world.md) — how agentic coding shifts the ADR from
  a pre-authorisation gate to a post-exploration record: the Pareto flip, spikes-as-options,
  evidence over rhetoric, and agents drafting the record.
- [Writing an Effective Design Doc](design-docs.md) — the larger up-front cousin of the ADR: when
  it earns the investment, and a selective component catalogue (goals/non-goals, scenarios, SLOs,
  alternatives, trust boundaries).
- [Architectural Decision Records (ADRs)](adr.md) — lightweight, version-controlled records
  of significant decisions.
- [Architectural Change Cases](architectural-change-cases.md) — extend ADRs forward in time:
  structured speculation about how decisions might have to change, with cost and reversibility.
- [Reversibility Decays](reversibility-decays.md) — the qualifier on the whole reversibility
  framework: a two-way door does not stay one, the strike price only rises, and optionality has
  to be maintained rather than assessed once.
- [Architecture Decision Forum](../../leadership/architecture-decision-forum.md) — the advisory
  body where cross-cutting decisions are made and logged as ADRs *(in practices)*.
- [Comprehension as an Architectural Characteristic](comprehension-as-architecture.md) — the
  precondition all of the above assume: you cannot evolve a system nobody understands. Naur's
  theory-building, why GenAI erodes comprehension that used to accrue for free, and fitness
  functions for measuring it.

## Constraining systems

- [Thinking in Constraints](thinking-in-constraints.md) — surface, classify, and
  challenge the boundary conditions (business, regulatory, technical, operational,
  organisational, NFRs) that bound the solution space before any design is chosen.
- [Over-Engineering Is Solving the Wrong Problem](over-engineering.md) — the same principle
  pushed to its limit: enough constraints leave a single solution, so over-engineering is a
  requirements failure rather than too much design. Includes the "why is it built this way"
  diagnostic and the three-people/five-microservices example.
- [Primitives Over Opinionated Frameworks](primitives-over-frameworks.md) — the same reasoning
  applied to dependencies: an opinionated library is someone else's constraint choices, so once
  implementation labour is cheap, keep the unopinionated primitives and own the thin layer —
  except where accessibility, commodity UI, or comprehension cost argue otherwise.
- [Enforced Architecture Rules for Agents and Humans](enforced-architecture-rules.md) — the
  constraints made executable: package, layer and role rules that fail the build, ordered
  cheapest-first, making violations unrepresentable rather than discouraged.
- [Platform Engineering for Production LLMs](llm-platform-engineering.md) — the serving layer:
  hallucination as a platform-controllable metric via schema flags the model must declare, a
  prompt registry with rollback without redeploy, and authorisation enforced at the resource
  rather than only at the gateway.
- [Data Readiness for Agents](data-readiness-for-agents.md) — constraints on the data side: the
  scepticism a human analyst supplied silently has to become contracts, freshness SLAs and
  quarantine, with business rules in code because "retrieved text informs, it never gates".
- [Runtime Architecture Verification](runtime-architecture-verification.md) — the boundary on
  that approach: a `fetch()` creates no module dependency, so coupling that exists only while the
  system runs needs call-graph diffing against traces. Structure is checkable statically;
  topology is not. Also the deterministic-scoring / interpretive-model split.
- [FINOS CALM (Architecture as Code)](../../standards/finos-calm.md) — the third level: declared
  system topology and compliance controls as validated JSON, with a review board's checklist
  written as a schema pattern and agents failing CI on a missing control. The declared half only —
  nothing native checks that the code matches the model *(in standards)*.

## The through-line

Describe with C4, shape with composable + design-system primitives, decide with the
reversibility/blast-radius frameworks within explicit constraints, and record in ADRs
ratified through the decision forum. The decision-making side connects to the
[engineering leadership overview](../../leadership/engineering-leadership-overview.md); the
AI-era constraints connect to the
[AI-native engineering overview](../ai-native/ai-native-engineering-overview.md).
