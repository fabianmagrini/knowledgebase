---
type: note
title: Backpressure Loops for Coding Agents
description: "Coding agents generate output faster than humans can validate it."
tags: [ai-engineering, ci-cd, testing, reading, agentic-workflows]
topic: engineering/ai-native
status: notes
level: intermediate
related:
  - engineering/ai-native/own-the-outer-loop.md
  - engineering/ai-native/quality-first-ai-coding.md
  - engineering/ai-native/ci-cd-ai-engineering.md
  - engineering/ai-native/harness-engineering.md
  - engineering/ai-native/eval-driven-ai-development.md
  - engineering/ai-native/modern-engineering-values.md
  - engineering/ai-native/loop-driven-development.md
  - concepts/theory-of-constraints.md
  - languages-and-frameworks/go-agentic-language.md
  - engineering/ai-native/agentic-code-review.md
  - engineering/ai-native/long-running-agents.md
  - engineering/ai-native/ci-speed-with-ai-agents.md
  - engineering/ai-native/agentic-autonomy-levels.md
  - engineering/ai-native/light-and-dark-factories.md
  - case-studies/openai-agent-first-harness.md
  - reading/ai-productivity-research.md
  - case-studies/vercel-v0-instant-navigations.md
  - engineering/ai-native/tdd-in-the-agent-loop.md
  - engineering/architecture/enforced-architecture-rules.md
  - engineering/ai-native/linters-over-ai-review.md
  - engineering/ai-native/brownfield-agentic-engineering.md
  - engineering/ai-native/agentic-verification.md
  - languages-and-frameworks/rust-for-agentic-development.md
  - case-studies/two-person-software-factory.md
  - case-studies/uber-agent-skills-platform.md
source: "https://generativeprogrammer.com/p/stop-babysitting-your-coding-agent; https://tessl.io/blog/the-engineering-loops-that-make-a-software-factory-trustworthy"
updated: 2026-12-27
---

# Backpressure Loops for Coding Agents

Coding agents generate output faster than humans can validate it. When the only feedback is
human review, every mistake becomes review work — the agent produces code, a human spots the
failure, explains it, the agent retries. That is **babysitting**, not review, and it does not
scale. The proposal is to move inexpensive correctness checks out of the human loop and into
machine-readable loops the agent can act on itself, so humans are left to focus on intent,
design, and architectural trade-offs.

Marc Brooker is cited for the underlying framing: agents are feedback loops around imperfect
models, so the leverage is in *where* the feedback closes — in an agent loop a machine can detect
and repair, rather than in a human loop.

## The backpressure loop pattern

| | |
|---|---|
| **Intent** | Move inexpensive correctness checks from human review into the agent's workflow. |
| **Problem** | Agents produce code faster than humans can validate. |
| **Solution** | Expose machine-readable **feedback sensors** the agent can run and interpret immediately. |
| **Result** | Agents fix mechanical failures autonomously; humans handle intent and design. |

**Feedback sensors** include type checkers, tests, linters, builds, browser/screenshot checks,
logs and traces, structural rules, and evals.

## Backpressure vs. gates

- **Backpressure (good):** signals the agent encounters *during* coding that trigger
  self-correction — type failures, failing tests, lint warnings, build errors, screenshot
  mismatches.
- **Gates (insufficient alone):** CI failures *after* the agent finishes. A green build proves
  only that the code compiles and existing tests pass — not that product requirements survived or
  that generated tests assert anything meaningful.

This is the in-loop complement to
[CI/CD as the control plane](ci-cd-ai-engineering.md): the pipeline gate is necessary but late;
backpressure closes the loop earlier.

## Concrete practices

**Start with boring checks.** Put explicit commands in project documentation (`AGENTS.md` or
equivalent) so the agent runs them as a matter of course:

- run typecheck after TypeScript changes;
- run the linter;
- run affected tests;
- fix failures before requesting review.

**Make feedback context-efficient.** Success should be compressed; failure should be actionable.
Dumping hundreds of lines of passing output wastes tokens and clarity. A useful shape:

```
✓ typecheck
✓ lint
✗ auth tests
FAIL auth/session.test.ts
Expected redirect to /login for expired session.
Received 200 from /dashboard.
```

Generic errors ("the code is wrong") do not guide correction; specific expected-vs-actual detail
lets the agent reason about a fix. Moss Banay's term **wasted human backpressure** names the
attention spent on mistakes the agent should have caught itself (missing imports, broken builds,
visual errors).

## Layered feedback architecture

Not every check belongs in the same loop (the layering draws on Birgitta Böckeler's distinction
between sensors for live sessions and those for pipelines/monitoring):

| Layer | When | Examples |
|---|---|---|
| **Inner loop** | Fast, per-session | Typecheck, lint, focused tests, build, screenshots |
| **Before PR** | On completion | Full and integration test suites, structural rules, security checks |
| **Scheduled / explicit** | Periodic | Mutation testing, fuzzing, semantic evals, architecture drift review |

The trade-off is **speed vs. comprehensiveness**: fast sensors aid iterative flow, slow ones
bottleneck it. Layering keeps expensive checks out of the rapid self-correction loop. A related
research framing, **Effective Feedback Compute**, holds that feedback is only useful when it is
informative, valid, non-redundant, and retained for later decisions.

## Anti-patterns

- Relying solely on human review for mechanical errors.
- Running every possible check in the inner loop.
- Dumping large volumes of passing output into the agent's context.
- Using unstructured, non-actionable error messages.

## The scaling rule

> When you correct the same agent mistake twice, turn it into backpressure.

Instrument the system so that category of error is caught automatically from then on — via a
test, type, linter rule, build check, browser assertion, error message, or script. The emerging
skill is less about asking agents to try harder and more about **designing feedback loops that
make poor output hard to accept**, shifting the human role from continuous validator to architect
of the validation system.

### Two limits on the rule, from Knox

Dru Knox (Tessl, December 2026, [from a conference talk](https://tessl.io/blog/the-engineering-loops-that-make-a-software-factory-trustworthy))
states the same principle (*"a comment that repairs one diff has local value; a better environment
can prevent the same mistake across many diffs"*) and adds two things the rule above misses. His
account is practice from his own team's factory, **with no figures of any kind**.

**The rule only fires on mistakes someone sees.** "Correct it twice" needs a human to notice. Some
waste never reaches a human:

> A coding agent can open a perfectly usable pull request while quietly wasting six attempts on an
> issue-tracker API.

The output passed. The waste showed up only in the **traces**, as failed attempts before the useful
work. The fix was a small script that performed the API operations. So the trigger needs a second
source: a recurring pass over agent traces, CI results and PR comments, looking for unusually long
runs and repeated failures, and filing environment changes for what it finds. That is the inferred
counterpart to the *papercuts* channel in [Uber's Agent Skills
Platform](../../case-studies/uber-agent-skills-platform.md), where the agent **reports** the friction
itself.

**The rule only adds.** Every repeated mistake becomes another check, and nothing in the rule ever
removes one. Knox treats test weight as a defect too:

> A larger suite is not automatically a stronger suite.

Tests that duplicate guarantees the language already gives, and elaborate fixtures that cause
filesystem races and flaky tests, cost feedback speed and erode trust in red builds. His test-health
loop runs both ways. A nightly mutation run (Stryker, for TypeScript) files issues for surviving
mutants, because *"high coverage can coexist with weak assertions"*, while the same loop prunes the
weight. A flaky test is especially expensive here, because an agent cannot tell a flake from a real
failure.

One guard applies to both. The signals that drive these loops (PR volume, cost per PR, review rounds,
time to merge, file length, cohesion) are **baselines for spotting divergence, not targets**: a
file-length threshold is *"a reason to investigate, rather than proof that a module is badly
designed."*

## Relationship to other notes

- [Quality-First AI Coding](quality-first-ai-coding.md) — the human-orchestrated counterpart
  (multi-model review). This note moves the cheap, mechanical feedback *out* of the human loop;
  that note keeps the judgement-heavy review *in* it.
- [CI/CD as the Control Plane for AI-Assisted Engineering](ci-cd-ai-engineering.md) — the gate
  layer; backpressure is the earlier, in-session feedback that precedes it.
- [Harness Engineering](harness-engineering.md) — feedback sensors are wired into the harness's
  core loop; this note is the feedback pattern, that note is the machinery.
- [Eval-Driven Development for AI Capabilities](eval-driven-ai-development.md) — evals are one of
  the sensors, especially in the scheduled layer.
