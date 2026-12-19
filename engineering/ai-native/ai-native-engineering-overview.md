---
type: overview
title: AI-Native Engineering — Overview
description: "A map of the notes on building software with AI agents."
tags: [meta, ai-engineering, agentic-workflows]
topic: engineering/ai-native
status: complete
related:
  - engineering/ai-native/ai-native-engineering-stack.md
  - engineering/ai-native/agentic-sdlc.md
  - engineering/ai-native/agentic-sdlc-maturity-model.md
  - engineering/ai-native/ai-sdlc-terminology.md
  - engineering/ai-native/agentic-ai-strategy-frameworks.md
  - engineering/ai-native/ci-cd-ai-engineering.md
  - engineering/ai-native/eval-driven-ai-development.md
  - engineering/ai-native/ai-augmented-engineering-team.md
  - engineering/practices/change-absorption-capacity.md
  - engineering/ai-native/ai-dlc-methodology.md
  - engineering/ai-native/harness-engineering.md
  - engineering/ai-native/light-and-dark-factories.md
  - engineering/ai-native/harness-design-experiments.md
  - engineering/ai-native/quality-first-ai-coding.md
  - engineering/ai-native/agent-backpressure-loops.md
  - engineering/ai-native/agile-in-the-age-of-ai.md
  - engineering/ai-native/modern-engineering-values.md
  - engineering/ai-native/loop-driven-development.md
  - engineering/ai-native/prompt-engineering-for-programmers.md
  - standards/open-knowledge-format.md
  - leadership/learning-organisation.md
  - engineering/architecture/design-systems-ai-control-plane.md
  - engineering/architecture/skeleton-architecture.md
  - engineering/architecture/adrs-in-an-agentic-world.md
  - engineering/ai-native/spec-driven-development.md
  - engineering/ai-native/agentic-code-review.md
  - engineering/ai-native/long-running-agents.md
  - leadership/revised-rules-engineering-leadership.md
  - leadership/staying-technical-as-a-manager.md
  - engineering/ai-native/ai-engineering-discipline.md
  - engineering/ai-native/apex-framework.md
  - engineering/ai-native/trust-factory.md
  - reading/agentic-sdlc-survey.md
  - reading/building-effective-agents.md
  - reading/multi-agent-coding-coordination.md
  - reading/how-i-use-llms-2026.md
  - reading/llm-maintained-wiki.md
  - reading/factory-engineers.md
  - case-studies/cloudflare-ai-code-review.md
  - case-studies/slack-agentic-e2e-testing.md
  - engineering/ai-native/skill-engineering-disciplines.md
  - reading/what-is-software-engineering-ai.md
  - engineering/ai-native/ai-gateway-control-plane.md
  - engineering/ai-native/dark-factories-examined.md
  - engineering/ai-native/tdd-in-the-agent-loop.md
  - engineering/ai-native/linters-over-ai-review.md
  - engineering/ai-native/review-replacement.md
  - concepts/control-and-complexity.md
  - case-studies/ramp-inspect-agent-platform.md
  - concepts/latency-patterns.md
  - engineering/architecture/data-readiness-for-agents.md
  - engineering/ai-native/scaling-ai-adoption.md
  - engineering/ai-native/ai-factory.md
  - engineering/ai-native/agentic-autonomy-levels.md
  - engineering/ai-native/cress-context-engineering.md
  - engineering/ai-native/model-routing-and-ai-gateways.md
  - engineering/ai-native/team-topologies-agentic-platform.md
  - case-studies/cursor-agent-swarm-economics.md
  - engineering/ai-native/substitution-myth-in-code-review.md
  - engineering/ai-native/brownfield-agentic-engineering.md
  - reading/reactive-reducer-orchestration.md
  - case-studies/linear-ci-rework.md
  - standards/agent-interop-protocols.md
  - reading/the-capability-overhang.md
  - engineering/ai-native/accountability-for-unread-code.md
  - case-studies/anthropic-claude-ai-performance-sprint.md
  - engineering/ai-native/activity-metrics-obsolete.md
  - reading/state-of-tech-2026.md
  - case-studies/uber-mcp-gateway.md
  - engineering/architecture/llm-platform-engineering.md
  - engineering/ai-native/agentic-verification.md
  - case-studies/doordash-flag-cleanup-agents.md
  - case-studies/github-copilot-rust-migration.md
  - engineering/ai-native/dora-ai-capabilities.md
  - reading/durable-execution-for-agents.md
  - case-studies/uber-agent-skills-platform.md
  - reading/external-sandboxes-for-coding-agents.md
  - reading/enterprise-agent-delivery.md
  - reading/broker-workbench-agentic-sdlc.md
  - case-studies/perplexity-harness-architecture.md
updated: 2026-12-19
---

# AI-Native Engineering — Overview

A map of the notes on building software with AI agents. They answer different questions —
*strategy, process, platform, team, control, quality* — and reinforce each other.

## Strategy & maturity — where are we going?

- [Agentic AI Strategy Frameworks](agentic-ai-strategy-frameworks.md) — how to think about
  adopting agentic AI at the organisation level.
- [Agentic SDLC Maturity Model](agentic-sdlc-maturity-model.md) — staged progression from
  assisted coding to controlled autonomy.
- [AI in the SDLC — Terminology](ai-sdlc-terminology.md) — disambiguating the competing
  umbrella terms (AI-Augmented, AI SDLC, Agentic, AI-Native).
- [Scaling AI Adoption in the SDLC](scaling-ai-adoption.md) — moving from a few developers with an
  assistant to an integrated agentic SDLC is an organisational programme, not a licensing
  exercise.
- [The Capability Overhang](../../reading/the-capability-overhang.md) — Mollick's name for the
  premise that note and three others rest on: capability already exceeds utilisation, so the
  binding constraint is absorption. Also the **jagged frontier** — capability is ragged and not
  where intuition puts it, which is why zones and quality gates beat uniform policy
  *(in reading; argued from demonstrations, not measured)*.
- [The AI Factory](ai-factory.md) — the factory framing narrowed to software engineering: a
  production system for coding agents rather than a metaphor.

## Process — how does work flow?

- [The Agentic SDLC](agentic-sdlc.md) — the AI-assisted software delivery lifecycle.
- [CI/CD as the Control Plane for AI-Assisted Engineering](ci-cd-ai-engineering.md) — the
  pipeline as the guardrail that makes agent-speed delivery safe.
- [CI Speed When Agents Write the Code](ci-speed-with-ai-agents.md) — why fast CI's
  context-switching rationale weakens once agents, not humans, wait on the pipeline.
- [Linear's CI Rework Under Agent Volume](../../case-studies/linear-ci-rework.md) — the first
  evidence bearing on that argument: ~2,000 tests a week and a near-quadrupled suite answered by
  attacking fixed overhead and runner spend rather than latency for its own sake. Setup cost caps
  sharding, and one cache was dropped because rebuilding was faster *(in case studies)*.
- [AI-DLC and the Reimagined SDLC](ai-dlc-methodology.md) — a concrete, ceremony-level
  methodology (AI-DLC, V-Bounce, Bolts/Units/Intents) instantiating the agentic loop.
- [Spec-Driven Development](spec-driven-development.md) — the spec, not the code, as the
  primary living artifact; why "up" (raised abstraction) is not "up-front" (waterfall).
- [Agile in the Age of AI](agile-in-the-age-of-ai.md) — the counterpoint: Agile principles
  persist; sustainable pace and human cognitive load bind how many agents you can direct.
- [What Is Software Engineering? (Adapting to AI)](../../reading/what-is-software-engineering-ai.md)
  — Breck's fundamentals-endure case via Farley: AI changes tempo not principles; build speed is
  the existential investment and the cost of integration is the killer *(in reading)*.

## Platform & team — who and what enables it?

- [The AI-Native Engineering Stack](ai-native-engineering-stack.md) — the tooling/platform
  layer (the internal developer platform, golden paths).
- [Team Topologies for the Agentic Platform](team-topologies-agentic-platform.md) — Skelton &
  Pais applied to an organisation built around an agentic platform: who owns the factory, and
  which team types survive it.
- [Uber's MCP Gateway](../../case-studies/uber-mcp-gateway.md) — the tools layer of that
  platform at 800+ servers and 5,000+ tools: a registry/proxy control-plane split, auto-generated
  MCP from IDLs, and **"discovery doesn't imply exposure"** as the governance rule that makes bulk
  generation safe *(in case studies)*.
- [Ramp's Inspect Agent Platform](../../case-studies/ramp-inspect-agent-platform.md) — that
  platform layer built in one company: agents moved off laptops onto cloud sandboxes to remove
  the parallel-session ceiling, an existing harness wrapped in internal integrations, and the
  platform effect where the return is the tenth agent rather than the first *(in case studies;
  paywalled past the architecture section)*.
- [The AI-Augmented Engineering Team](ai-augmented-engineering-team.md) — the operating
  model: team composition, Intent Specs, the delivery loop, transition roadmap. The capstone
  that ties the rest together.
- [Factory Engineers, Not Product Engineers](../../reading/factory-engineers.md) — the radical
  end of the operating-model spectrum: engineers build the *factory* that ships products, every
  manual change is process debt, and success is factory efficiency *(in reading)*.
- [Revised Rules of Engineering Leadership](../../leadership/revised-rules-engineering-leadership.md) —
  the leadership-altitude rules behind it: durable teams + fast, good decisions when execution
  is cheap *(in leadership)*.
- [Staying Technical as a Manager](../../leadership/staying-technical-as-a-manager.md) — the
  individual leader's habit: a bounded, calendared coding practice, made viable because a model
  can translate an unfamiliar stack into a familiar one *(in leadership)*.
- [Modern Engineering Values](modern-engineering-values.md) — a solo/small-team practitioner's
  values: ownership, taste, guardrails, context-in-the-repo, own your stack, option value.
- [The Trust Factory](trust-factory.md) — Kent Beck reframes XP as a system for *manufacturing
  trust*: code and trust are asymmetrical (trust builds slowly, evaporates instantly), AI
  accumulates code faster than trust, and "genie" development erodes the loops that build it.
- [Open Knowledge Format (OKF)](../../standards/open-knowledge-format.md) — a portable
  markdown+YAML format for the knowledge/context agents consume *(in standards)*.
- [Agent Interoperability Protocols](../../standards/agent-interop-protocols.md) — where to look
  up the vocabulary this cluster uses throughout: one contract per boundary (MCP for tools, A2A
  between agents, AGENTS.md and Skills in the repo, OTel GenAI for tracing, ACP for IDEs), and
  why adopting one commits you to none of the others *(in standards)*.
- [The LLM-Maintained Wiki](../../reading/llm-maintained-wiki.md) — Karpathy's pattern of an LLM
  compiling and maintaining a persistent wiki (raw → wiki → schema; ingest/query/lint) instead of
  RAG over raw docs; the maintenance discipline behind context-in-the-repo *(in reading)*.

## Control & quality — how do we keep it correct?

- [Agentic Code Review](agentic-code-review.md) — review as the new bottleneck:
  tiered risk-based review, the human-on-the-loop shift, the AI-reviewer tool landscape, and the
  failure modes (borrowed confidence, test manipulation, AI slop).
- [Cloudflare's AI Code Review System](../../case-studies/cloudflare-ai-code-review.md) — the
  production instance of those principles: seven specialised reviewers plus a judge, "What NOT to
  Flag" negative prompting, risk/model tiering, and the cost/resilience engineering *(in case studies)*.
- [Linters Over AI Review](linters-over-ai-review.md) — the counterweight: at 2,900 PRs the
  reported cost is ~$1,000/week against 27 seconds for custom linters, and AI review fires at PR
  time while a linter fires in the editor. Anything deterministic enough to lint is in the wrong
  loop if it waits for a PR.
- [Replacing Code Review With Upstream Verification](review-replacement.md) — the far end of the
  spectrum: review declared obsolete, replaced by five upstream layers. Cites the same Faros data
  as dark-factories-examined and draws the opposite conclusion from it.
- [The Substitution Myth in Code Review](substitution-myth-in-code-review.md) — the principled
  counter-endpoint to that spectrum: decompose review into measurable functions, show machines
  replicate each, declare the human redundant — while the contribution that mattered was the
  integration across them. Seven non-detection functions enumerated, from confusion-as-signal to
  skin in the game.
- [Accountability for Unread Code](accountability-for-unread-code.md) — what you owe once the code
  is unread regardless: Elish's **moral crumple zone** (a name on the approval without the capacity
  to catch the problem), the two costs — checking unread work versus undoing failures the checks
  miss, with "neither" as the unsustainable third option — and the constraint that decides whether
  checking works at all: **the oracle must be independent of the generator**. Supplies the 14%
  Microsoft figure that evidences the substitution argument *(sponsored)*.
- [Control and Complexity](../../concepts/control-and-complexity.md) — the theory under this
  section's disagreements: control-shaped and complexity-shaped design are different philosophies,
  and a static barrier can satisfy a practice's stated purpose while deleting the emergent ones it
  had acquired. Names both review-replacement and black-box specs as instances *(in concepts)*.
- [AI Demands More Engineering Discipline](ai-engineering-discipline.md) — discipline shifts from
  reviewing code to validating behaviour: observability, production-as-dev-stage, regenerability,
  and encoding knowledge outside disposable code.
- [Design Systems as the AI Control Plane](../architecture/design-systems-ai-control-plane.md)
  — codified constraints as the control plane for AI-generated UI.
- [The AI Gateway as a Governance Control Plane](ai-gateway-control-plane.md) — the runtime
  control plane: an evolutionary seam holding model routing, identity, per-action authorisation,
  guardrails and semantic audit, and why ordinary API gateways don't fit non-deterministic,
  semantically-failing agent traffic.
- [Skeleton Architecture](../architecture/skeleton-architecture.md) — the general-code control
  plane: an immutable human-designed skeleton constrains AI-generated tissue via the Template
  Method pattern, schema-first contracts, and compile-time topology checks *(in architecture)*.
- [ADRs in an Agentic World](../architecture/adrs-in-an-agentic-world.md) — when
  implementation is cheap, write the ADR *after* spiking the options; decisions
  anchored in built evidence rather than rhetoric *(in architecture)*.
- [Eval-Driven Development for AI Capabilities](eval-driven-ai-development.md) — testing the
  prompts/skills/agents themselves, not just the code they emit.
- [Agentic Verification](agentic-verification.md) — three techniques for checking agent-written
  code: **E2E as ground truth** because a mock encodes the agent's own misunderstanding of the
  dependency, **property-based tests** for invariants an agent never thinks to try, and
  **differential tests** treating the legacy system as the oracle — which is what migration
  blindness looks like when it is missing.
- [TDD Inside the Agent Loop](tdd-in-the-agent-loop.md) — Böckeler's experiment finding
  agent-authored test-first runs produced *worse* solutions at 3–8× the tokens, because the
  forcing function and the psychology both depend on a human. Measure the outcome (mutation
  testing) rather than mandating the process.
- [Brownfield Agentic Engineering](brownfield-agentic-engineering.md) — the legacy-codebase case
  this cluster otherwise skips: zones as a standing risk map of the codebase (humans draw the
  maps; zones are *earned*), characterisation tests pinned by a person before the agent works,
  and the migration evidence — **28 of 520** agent runs passing a full audit, with the largest
  cited migration done by codemod and no agents *(sponsored)*.
- [Slack's Agentic E2E Testing Experiment](../../case-studies/slack-agentic-e2e-testing.md) — the
  inverse of eval-driven: using agents *to run* E2E tests. Goal-based vs journey-based testing,
  three execution models measured across 200+ runs, and the cost/reliability trade-offs that keep
  agents at the apex of the pyramid rather than in CI *(in case studies)*.
- [Skill Engineering Disciplines](skill-engineering-disciplines.md) — skills decay, so treat them
  as first-class code: linting, evals, security scanning, dependency management, and observability
  across the context development lifecycle.
- [Uber's Agent Skills Platform](../../case-studies/uber-agent-skills-platform.md) — those
  disciplines in production at 5,000+ skills: ablation (with vs without the skill), a 5/80/15 eval
  mix graded on trajectory, clean-room evals, agents filing their own papercuts, skills compiled
  from a spec per model, and cost per invocation *(in case-studies)*.
- [Perplexity's Harness Architecture](../../case-studies/perplexity-harness-architecture.md) — harness
  efficiency, measured: Code Mode A/B-tested, tools cut from 42 to about a dozen, prefix stability
  treated as an API contract with polling sized to the cache lifetime, and compaction made
  asynchronous *(in case-studies; vendor, leaderboard claims set aside)*.
- [External Sandboxes for Coding Agents](../../reading/external-sandboxes-for-coding-agents.md) —
  containment that does not depend on model judgment: commands run in a VM with folder mounts and
  an allow-list proxy as the only exits, credential replacement, and fail-closed tool routing
  *(in reading)*.
- [Harness Engineering](harness-engineering.md) — the component-level anatomy of an agent
  harness (the program agents run inside): core loop, tools, memory, patterns, trade-offs.
- [Agentic Autonomy Levels](agentic-autonomy-levels.md) — autonomy on two axes (agency ×
  orchestration) across six levels, with calibrated autonomy as the discipline: a safety property
  matched to your ability to verify and undo, not a status to climb.
- [CRESS Principles for Context Engineering](cress-context-engineering.md) — a mnemonic for the
  properties an LLM's context needs to generate code reliably.
- [Model Routing and AI Gateways](model-routing-and-ai-gateways.md) — routing each request to the
  cheapest model that is good enough, rather than sending everything to one frontier model.
- [Harness Design for Long-Running App Development](harness-design-experiments.md) — Anthropic's
  measured comparison of solo agents against elaborate harnesses (a ~22× cost multiple), the
  planner/generator/evaluator split, sprint contracts, context anxiety, and the finding that
  harness complexity should *shrink* as models improve.
- [Cursor's Agent Swarm Economics](../../case-studies/cursor-agent-swarm-economics.md) — the
  experiment pointing the other way, and the model-economics result: a frontier planner over
  cheap workers at similar quality for a fraction of the cost, because few moments in a large
  task need frontier intelligence. Also the thrash finding — 68,000 commits being worse than 971
  *(in case studies; Cursor's own swarm and own worker model)*.
- [Light and Dark Software Factories](light-and-dark-factories.md) — the lights-out analogy for
  deciding which loops run unattended: the loop → harness → factory nesting, why lit factories
  put judgement upstream at design, why the harness alone can't buy maintainability, and graphs
  over freeform loops.
- [Dark Factories Examined](dark-factories-examined.md) — the audit of that concept: the coiner
  stops short of it, the popularisers call it unproven, and the manufacturing precedent is
  thinner than cited. The real risk is the *accidental* version — Faros data showing review
  collapsing (+31.3% unreviewed merges, +242% incidents) while agents open under 1% of PRs.
- [Building Effective Agents — Workflow & Agent Patterns](../../reading/building-effective-agents.md)
  — Anthropic's composition patterns (prompt chaining, routing, parallelization,
  orchestrator–workers, evaluator–optimizer, autonomous agents), simplicity-first, and when *not*
  to use agents *(in reading)*.
- [Enterprise Agent Delivery](../../reading/enterprise-agent-delivery.md) — business-workflow
  agents from idea to regulated production: the build is rarely the long pole, two gates before
  building (agent-shaped? ready?), evals from production snapshots weighted by error cost,
  hill-climbing with a stop rule, and shadow mode graded on the same rubric as the human process
  *(in reading; Anthropic FDE, vendor-authored)*.
- [Rebuilding an Enterprise SDLC Around Coding Agents](../../reading/broker-workbench-agentic-sdlc.md)
  — Marsh's experience report, the one agentic-SDLC account here written as research: ceremonies
  retired rather than automated, estimation failing because agent throughput is non-linear,
  executable discovery from disposable prototypes, a state machine in the schema and falsifying
  review agents; ~12 months and ~60% cost saved, with threats to validity stated *(in reading)*.
- [Long-Running Agents](long-running-agents.md) — the durability layer: the three walls (context
  rot, no persistent state, no self-verification), brain/hands/session, checkpoints, and memory.
- [Long-Horizon Agents and Durable Execution](../../reading/durable-execution-for-agents.md) — what
  remains once durable execution works: unseen outcomes, stale facts, code changes mid-run, history
  growth and untrusted input, plus the log as a published interface migrated by parallel change
  *(in reading)*.
- [Multi-Agent Coding Without Worktree Chaos](../../reading/multi-agent-coding-coordination.md) —
  coordinating a *swarm* of coding agents on one branch via planning, a task graph, file
  reservations, and a coordinator, rather than one worktree per agent *(in reading)*.
- [Reactive Reducer Orchestration](../../reading/reactive-reducer-orchestration.md) — the opposite
  pole: remove the model from control flow entirely, so agents write values into a typed context
  store and a deterministic state machine fires the edges. Directly contradicts Cursor's frontier
  planner, and generalises the keep-models-out-of-scoring principle one layer up *(in reading;
  one practitioner's own framework, no prior art cited, no measurements)*.
- [Quality-First AI Coding](quality-first-ai-coding.md) — the practitioner workflow: multi-model
  bug review and quality-over-velocity use of AI to write better code more slowly.
- [How I Use LLMs as a Staff Engineer (2026)](../../reading/how-i-use-llms-2026.md) — a
  practitioner's delegation map: what to hand to agents (bugs, tests, config), what to review
  hard (code changes), and what to keep human (PR descriptions, ADRs, comms) *(in reading)*.
- [Migrating the Copilot Runtime to Rust With Agents](../../case-studies/github-copilot-rust-migration.md)
  — the counterweight to the 28-of-520 figure above, with its own conditions stated: in-place
  porting keeping the trunk shippable, and an interop-shim count driven to **zero**, which makes
  migration blindness impossible to fake. Also qualifies types-as-a-gate — the compiler caught
  mechanical errors at volume (borrow checker just 1.7%) and design errors not at all
  *(in case studies)*.
- [DoorDash's Multi-Agent Feature-Flag Cleanup](../../case-studies/doordash-flag-cleanup-agents.md)
  — peer-reviewed (ICSME 2026) agent work on a task with a natural oracle: flag removal should
  change no behaviour, so the build *is* the check. The human checkpoint sits at the judgement —
  confirm the flag's final value — not at a review step, and Uber's Piranha marks where
  deterministic refactoring stops *(in case studies)*.
- [Backpressure Loops for Coding Agents](agent-backpressure-loops.md) — move mechanical
  correctness feedback into agent-actionable loops (sensors) so agents self-correct and humans
  stop babysitting.
- [Own the Outer Loop](own-the-outer-loop.md) — the human-accountability framing: agents run the
  inner execution loop; humans own the outer *accountability boundary* (constraints, sampling,
  audit, ownership, governance) and the Quality → Verdict → Answerability decision.
- [Rust for Agentic Development](../../languages-and-frameworks/rust-for-agentic-development.md) — constraint strength over iteration speed, and proof as the licence for autonomy
- [Go as an Agentic Language](../../languages-and-frameworks/go-agentic-language.md) — language choice as agentic
  infrastructure: fast deterministic builds, compile-enforced types as a *gate*, and low
  distractor density tighten the loop and cut context rot *(in languages)*.
- [Loop-Driven Development](loop-driven-development.md) — the connective map: TDD scaled to agent
  loops (trigger/goal/harness/verifier/state) and the autocomplete→prompt→context→harness→loop
  leverage stack; plus the loop-engineering anatomy and the comprehension-debt / cognitive-surrender
  cautions.
- [Prompt Engineering for Programmers](prompt-engineering-for-programmers.md) — the ground-level
  craft: context, specificity, decomposition, few-shot, personas, and debugging/refactoring
  patterns. Prompt quality determines output quality.
- [Change Absorption Capacity (CATS)](../practices/change-absorption-capacity.md) — raising a system's
  capacity to safely absorb agent-speed change: contracts, automated verification, telemetry,
  simplification.

## Measurement — is it working?

- [DORA on AI — The Amplifier and the J-Curve](dora-ai-capabilities.md) — the primary source for
  two claims these notes held second-hand, from the lead of Google Cloud's DORA team: AI
  **amplifies** existing capability rather than creating it, and adoption runs a **J-curve**
  whose exit DORA openly says it cannot yet describe. **90%** adoption with **~35%** relying on
  it little or not at all, a **two-hour** median in an eight-hour day, and **delivery instability
  rising** — gains local, costs systemic. His proposal to *"throw out code reviews"* is where this
  repo disagrees on its own evidence.
- [The APEX Framework](apex-framework.md) — a measurement operating model (AI Leverage,
  Predictability, Flow Efficiency, Developer Experience) for judging whether AI adoption creates
  *sustainable* value, measured at the PR and in the critical path rather than by tool adoption.
- [Activity Metrics Under AI](activity-metrics-obsolete.md) — the evidence and the replacements:
  a **−19% to +40.5%** productivity scatter that rules out any single coefficient (METR's negative
  result came from mature repositories), six diagnostics with definitions including
  **rework per AI spend**, and the first AI-code vulnerability rates in these notes (Veracode 45%,
  Apiiro's 322% rise in privilege-escalation paths).
- [Anthropic's claude.ai Performance Sprint](../../case-studies/anthropic-claude-ai-performance-sprint.md)
  — what an agent needs in order to optimise something: not a better metric but a **deterministic**
  one. Wall-clock time was too noisy to gate on, so CI gated on CPU instruction counts and React
  commits, with a ratchet that only lowers the ceiling *(in case studies; Anthropic on its own
  model and product)*.
- [The State of the Tech Industry in 2026](../../reading/state-of-tech-2026.md) — scale
  indicators rather than effect estimates: GitHub's agent/human PR crossover in August 2026 after
  a ninefold rise in eight months, and **compute capacity** as a binding constraint this cluster
  otherwise ignores entirely. Also unsettles the ~3-parallel-agents ceiling *(in reading;
  interviews, not studies)*.
- [Agentic AI in the SDLC — A Research Survey](../../reading/agentic-sdlc-survey.md) — the empirical
  anchor under the cluster: a six-layer reference architecture, the SWE-bench/productivity evidence
  (and why benchmark gains ≠ team throughput), and five open problems mapped onto these notes
  *(in reading)*.
- [Platform Engineering for Production LLMs](../architecture/llm-platform-engineering.md) — the
  other side this cluster skips: *operating* LLM features in production rather than building
  software with agents. Hallucination becomes measurable via schema flags, prompts get runtime
  rollback, and authorisation moves to the resource server *(in architecture)*.
- [Data Readiness for Agents](../architecture/data-readiness-for-agents.md) — the input side this
  cluster otherwise ignores: it is almost entirely about generating *code*, and says little about
  the data agents act on. A human hesitates at data that looks wrong; an agent does not, so the
  scepticism has to be rebuilt as contracts, freshness SLAs and quality-signal gates
  *(in architecture)*.
- [Latency Patterns](../../concepts/latency-patterns.md) — the runtime measure this cluster
  otherwise lacks: AI applications lose most of their time *outside* the model call, so the
  quantity to optimise is time to first useful result across the whole critical path, not tokens
  per second *(in concepts)*.

## The through-line

When code generation is cheap, leverage moves to **intent, constraints, and judgement**.
Strategy sets direction; the SDLC and CI/CD move work; the stack and team supply capability;
design systems and evals keep output correct. See also the
[engineering leadership overview](../../leadership/engineering-leadership-overview.md) for the human/decision
side, much of which these notes depend on — and
[The Learning Organisation and AI Adoption](../../leadership/learning-organisation.md) for the
cultural prerequisite (psychological safety, slack, intelligent failure) that lets a team adopt
any of this faster than the tooling changes.
