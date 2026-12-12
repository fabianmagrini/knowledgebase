---
type: note
title: Theory of Constraints
description: "Goldratt's idea that a system's throughput is limited by a single bottleneck, and the five focusing steps for exploiting it."
tags: [decision-making, ci-cd, ai-engineering]
topic: concepts
status: notes
level: intermediate
related:
  - concepts/continuous-delivery.md
  - engineering/ai-native/agent-backpressure-loops.md
  - engineering/ai-native/ai-augmented-engineering-team.md
  - engineering/practices/change-absorption-capacity.md
  - leadership/managed-disruption.md
  - engineering/architecture/thinking-in-constraints.md
  - concepts/constraints-as-a-lens.md
  - leadership/revised-rules-engineering-leadership.md
  - concepts/optimal-stopping.md
  - leadership/magical-thinking.md
  - engineering/ai-native/agentic-sdlc-maturity-model.md
  - product/modelling-business-impact.md
  - concepts/positive-friction.md
  - case-studies/ramp-inspect-agent-platform.md
  - case-studies/two-person-software-factory.md
  - case-studies/imprint-bottleneck-sequence.md
  - engineering/ai-native/ai-factory.md
  - reading/broker-workbench-agentic-sdlc.md
source: "Eliyahu M. Goldratt — The Goal (1984) and Theory of Constraints (1990); https://cate.blog/2026/11/17/seeing-the-bottlenecks-in-the-software-factory/"
updated: 2026-12-13
---

# Theory of Constraints

The Theory of Constraints (ToC), introduced by Eliyahu Goldratt in *The Goal*,
rests on a single idea: **every system has exactly one constraint that limits its
throughput at any given time.** Effort spent improving anything other than the
constraint produces no gain in overall output — it only creates the illusion of
progress (more local efficiency, more inventory, more work-in-progress) while the
system's actual rate of delivering value stays flat.

The constraint is the bottleneck. An hour lost at the bottleneck is an hour lost
for the whole system; an hour saved anywhere else is a mirage.

## The five focusing steps

ToC prescribes a cycle for raising throughput:

1. **Identify** the constraint — the one resource or stage that sets the pace.
2. **Exploit** it — get the most out of the constraint without new investment
   (eliminate idle time, stop feeding it defective work, protect it from
   starvation).
3. **Subordinate** everything else to the constraint — non-bottleneck stages run
   at the constraint's pace, not their own maximum. Running them faster just piles
   up inventory in front of the bottleneck.
4. **Elevate** the constraint — if it still limits throughput, invest to increase
   its capacity (more people, automation, a structural change).
5. **Repeat** — once a constraint is broken, a new one emerges elsewhere. Go back
   to step 1, and beware inertia: yesterday's rules may now be the limit.

The deep point of step 5 is that **the constraint always moves**. Optimisation is
never finished; it relocates.

## Why local optima don't add up

A system is a chain, and a chain is only as strong as its weakest link.
Maximising the output of every link independently does not maximise the chain —
it usually makes things worse by burying the constraint in unfinished work. This
is why **work-in-progress limits** and **small batches** raise throughput: they
subordinate the fast stages to the slow one and shorten the feedback loop. It is
the same flow logic that underpins lean management and
[Continuous Delivery](continuous-delivery.md) (see the *Accelerate* lean-management
capabilities — make flow visible, limit WIP, work in small batches).

## ToC in software delivery

Software delivery is a value stream — idea → design → code → review → test →
deploy → release — and at any moment one stage is the constraint. Classic
examples: a manual QA gate, a shared staging environment, a single approver, a
flaky test suite that everyone waits on. ToC says: find that stage, and stop
optimising the others until it is fixed.

- A faster IDE or more code generation does nothing if **review** is the
  bottleneck — the extra code just queues.
- Subordinating means the team's WIP is paced by the constraint, not by how fast
  individuals can start new work.
- Elevating a review bottleneck might mean automating checks so humans review
  less — the logic behind
  [Code Review Policy](../engineering/practices/code-review-policy.md) and
  CI gates.

## The AI-native bottleneck shift

This is where ToC earns its place in an AI-assisted engineering practice. For
decades, **writing code** was treated as the constraint, and most tooling aimed
to make developers type faster. AI coding agents largely break that constraint —
and, exactly as step 5 predicts, the bottleneck moves downstream to **review,
testing, integration, and the human judgement needed to keep change safe.**

- [The AI-Augmented Engineering Team](../engineering/ai-native/ai-augmented-engineering-team.md)
  describes this re-balancing of where human effort is the limit.
- [Backpressure Loops for Coding Agents](../engineering/ai-native/agent-backpressure-loops.md)
  is, in ToC terms, subordination made explicit: agents are throttled to the pace
  the verification stage can absorb, instead of flooding it.
- [Change Absorption Capacity](../engineering/practices/change-absorption-capacity.md)
  is the same constraint viewed as a property — how much change the downstream
  system can take in before quality degrades.

The practical takeaway: when you adopt AI to remove the coding constraint, **find
the new constraint before celebrating.** Throughput is set by wherever the work
now queues, not by how much code you can generate.

### A worked sequence

Step 5 — *the constraint always moves* — is easy to state and rarely shown. [Cate
Huston](https://cate.blog/2026/11/17/seeing-the-bottlenecks-in-the-software-factory/) (November 2026)
shows it in a small team's "software factory" shipping about 2 PRs an hour, roughly 50 a day. Her
framing: *"If software development used to be like carrying buckets of water, now it's more like a
river."* Three constraints, each fixed and then replaced:

| Constraint | Symptom | Fix |
|---|---|---|
| **Stuck at 80%** | Nearly-done work stalls near completion | A standing habit of pushing almost-finished items through; tidying the board and clearing the "ready" column so stalls become visible |
| **Too big to move** | Large features do not fit the orchestrator's flow | A **"needs spec"** column: a spec with wireframes for human review, a feature flag, slicing for orchestration, a rollout checklist — and a dedicated **"product-owner Claude"**, a pinned chat separate from the orchestrator that holds the whole feature's context, answers status queries and brings back clear asks |
| **Out of sight** | At volume, nobody knows what is where or who is blocking | Two views: *Mine* (priorities, plus questions for her as **tappable options** the orchestrator acts on at its next check-in) and *the team's* (questions grouped by who must answer, refreshed three times a day, with **fulfilled requests counted** because people *"fixate on the thing they want that we haven't built (yet)"*) |

And the next one, unsolved by her own account: *"I dispatched too many epics."* How many epics
can be in flight at once is a **WIP limit** — subordination to the constraint, the classic remedy,
rediscovered from scratch.

Two things the sequence adds to the section above:

- **The constraint ends up being one person's attention.** The last two fixes are not about code,
  review or tests. They are interfaces for routing decisions to the one person who has to make
  them: batched questions, multiple-choice answers, a view per person. That goes one step past
  "review, testing, integration": **the human's decision bandwidth becomes the stage everything
  else is subordinated to**, and elevating it means designing how decisions reach them, not
  adding reviewers.
- **An agent that holds context, separate from the one that does work.** The product-owner agent
  does not build anything. It is the human's interface to one body of in-flight work, which
  separates *holding a feature's context* from *orchestrating its tasks*. She notes the more
  expensive model earns its keep in that role, which is a cost-placement decision as much as an
  architectural one.

> **Provenance.** One practitioner's account of one small team, with PR counts (and November on
> track to double September–October) as the only figures — throughput, not outcomes. She describes
> the system as *"still settling"*, does not run it full-time, and notes the flow is
> non-deterministic: some work stalls for no visible reason. The post also promotes her course,
> book and coaching.

Her follow-up post measures what came next — epics open rising 35 → 76 in four months while
resolution plateaued at ~15 a month — in
[A Two-Person Software Factory](../case-studies/two-person-software-factory.md).

**Three sequences, one destination.** Two further dated accounts have since been recorded:
[Imprint](../case-studies/imprint-bottleneck-sequence.md) (Will Larson; ten constraints over a year,
from deploy and release through *approvable* PRs to running out of easy work) and
[Ramp](../case-studies/ramp-inspect-agent-platform.md) (~300 engineers). At three very different
scales they end in the same place. Huston's epics pile up (35 → 76 open); Ramp commits 6× the code
with product releases flat; Larson names **hard work** as the bottleneck, noting that *"the
bottleneck a year ago was development bandwidth, but that's not true today."* Once generation,
review and validation have been worked through, **the constraint arrives at the judgement-heavy
work no harness yet speeds up**. Three self-reported accounts are a convergence, not a proof —
but it is the strongest pattern these sources jointly support, and it is what the step-5 prediction
says should happen. It also has a 50-year precedent: SDC's 1970s software factory delivered nine
of ten projects on time and broke on the tenth, whose requirements were unfamiliar — see the
history in [The AI Factory](../engineering/ai-native/ai-factory.md#the-term-is-from-1968-and-the-first-factories-have-a-lesson).

## Two faces of one principle

ToC is the **dynamic** (run-time) face of a single law — *a system's behaviour is
governed by its binding constraint, and effort spent anywhere else is wasted*. The
**static** (design-time) face is
[Thinking in Constraints](../engineering/architecture/thinking-in-constraints.md):
constraints as the boundary conditions that bound a solution's structure. The two
feed each other — a design constraint becomes a runtime bottleneck, and a
discovered bottleneck (step 5 — *the constraint always moves*) becomes the next
design constraint. The full three-way synthesis is in
**[Constraints as a Lens](constraints-as-a-lens.md)**.

## Related ideas

- **Drum-buffer-rope** — Goldratt's scheduling mechanism: the constraint sets the
  drum (pace), a buffer protects it from starvation, and a rope ties the release
  of new work to the constraint's consumption. Modern WIP-limited / pull systems
  are a generalisation of this.
- **Theory of Constraints vs Lean vs Six Sigma** — Lean attacks waste, Six Sigma
  attacks variation, ToC attacks the bottleneck. They are complementary lenses on
  the same flow problem.
