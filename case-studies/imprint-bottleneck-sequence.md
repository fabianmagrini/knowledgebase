---
type: case-study
title: Imprint's Bottleneck Sequence
description: "Will Larson working ten dated constraints at a six-year-old fintech, from 5–10 to 100+ merged PRs a week: context poison cleared before anything agent-specific, the discovery that the bottleneck was approvable PRs rather than approvals, verification files as the review artifact, running out of easy work — and hard work as where the constraint lands."
tags: [ai-engineering, agentic-workflows, leadership, reading]
topic: case-studies
status: notes
level: intermediate
related:
  - concepts/theory-of-constraints.md
  - case-studies/two-person-software-factory.md
  - case-studies/ramp-inspect-agent-platform.md
  - leadership/revised-rules-engineering-leadership.md
  - engineering/ai-native/activity-metrics-obsolete.md
  - standards/open-knowledge-format.md
  - engineering/architecture/data-readiness-for-agents.md
  - case-studies/rootly-pr-size-risk-labels.md
  - engineering/ai-native/agentic-verification.md
source: "https://lethain.com/passing-100-prs-in-a-week/"
updated: 2026-12-13
---

# Imprint's Bottleneck Sequence

Will Larson (*Irrational Exuberance*, November 2026) on how he went from 5–10 merged PRs a week to
100+ at Imprint, a six-year-old fintech: 115 in the week of 9 November, and a peak of 170 in his best
rolling seven days. Of those 170, 17 nuanced UX changes came from a harness on his laptop and 153 from
Imprint's cloud harness, `fleet`; ~150 deployed to production. He frames it as *"50x our
p50 PRs/week/engineer from a year ago."*

His frame is the point of the piece:

> Fundamentally, productivity with AI tooling comes down to optimizing the same software development
> loop we've been optimizing since I entered the industry.

Each jump in throughput came from working a different place in that loop. The result is the most
detailed dated bottleneck sequence in these notes — ten constraints over a year, in a company with
real correctness, security and compliance obligations that **retrofitted** its practices rather than
starting AI-native.

> **Provenance.** One leader's own output, self-reported. He admits to *"cook[ing] the numbers
> slightly"* by taking the best seven-day window, and concedes *"many of the PRs I work on are
> objectively much simpler than the PRs that our senior-most engineers work on."* His own verdict on
> the headline: *"Merged PRs per week is just a number that **asks** questions, not a number that
> **answers** questions."* Several mechanisms are described in his other posts rather than here.

## The sequence

| # | When (2026) | Constraint | What fixed it |
|---|---|---|---|
| 1 | Dec–Jan | Deploy and release | Modern CI/CD and feature flags — *"without this work, we would have never hit the subsequent bottlenecks"* (the subject of [Revised Rules](../leadership/revised-rules-engineering-leadership.md)) |
| 2 | Feb | **Context poison** — RFCs and docs surfaced to agents were wrong | Configuration moved into the repository (Terraform, so the harness sees networking and orchestration); Notion audited to remove inaccurate documents; later, loops that update stale docs from code changes |
| 3 | Jun | No structured issues for the harness to work from | The whole company moved from Jira to Linear, with issues created via UX, Slack and agents |
| 4 | Jul–Oct | Laptop-local agents — too many tasks to track, too much grooming (merge conflicts, review comments, CI failures) | The `fleet` cloud harness: unlimited concurrency, runs with the laptop closed, tools available by default, **triggered by events rather than polling** |
| 5 | Sep | Configuration needing human checks | An internal MCP mirroring the config UX: **agents can read everything and propose changes; humans in task-specific roles approve them** |
| 6 | Oct | Slow approvals | A `small-change` path for clearly safe changes, and single-approver for some `fleet` changes — about half of changes now use one |
| 7 | Oct | **Not approvals — approvable PRs** | Verification files, adapted from poteto's pstack including its formal-verification approach |
| 8 | Oct–Nov | **Ran out of easy work** | Maintenance loops, a software-factory pattern, event sources (static-analysis findings, error logs, support calls), and a `distress` tool for harnesses to flag problems |
| 9 | Nov | Orchestration overhead at volume | `/my-open-work`, a skill run once or twice a day to triage, recover failed runs, schedule new work and surface questions for him |
| 10 | Nov– | **Hard work** | The Explorer pattern, still being tried |

Two details on step 4 worth keeping: the first version was quick to build, but adoption needed it to
be **better than the local experience**, not merely equivalent — the same finding as
[Ramp](ramp-inspect-agent-platform.md), whose list of things that did not work starts with local
agents.

## What the case adds

### The bottleneck was approvable PRs, not approvals

Steps 6 and 7 are the sharpest finding. Faster approval paths helped, and then stopped helping:

> In this case, the bottleneck wasn't pull request approval, but instead generating approvable pull
> requests.

Agents produced PRs that were hard to approve because they had not fully verified their work, or it
was ambiguous what they had verified. That reframes the review-throughput debate these notes have
followed through [Rootly](rootly-pr-size-risk-labels.md), [Intercom](intercom-ai-pr-approval.md),
[Rewind](rewind-ai-pr-approval.md) and Ramp's Stamp Buddy: **making approval cheaper only helps
until the evidence attached to a change is what's missing.** His end state:

> At this point, I largely review verification files and from that decide whether I need to review
> the pull request in more detail.

The verification file becomes the review artifact and the diff becomes the thing you look at only if
the evidence is insufficient. It is the same move as
[A Two-Person Software Factory](two-person-software-factory.md)'s requirement that each PR prove its
test catches the bug — evidence produced by the author, checked by the reviewer — and close to
[Agentic Verification](../engineering/ai-native/agentic-verification.md)'s argument that the
verification method matters more than the review.

### Context poison, fixed early

Step 2 came before anything agent-specific: wrong documentation actively misleads agents, so the
knowledge base had to be made true before it was useful. Two moves: put context **in the
repository** where it is versioned with the code (Terraform for infrastructure), and **remove**
inaccurate documents rather than leaving them for a reader to discount — an agent will not discount
them. It is the operational case for [Open Knowledge Format](../standards/open-knowledge-format.md)'s
premise and the documentation counterpart to
[Data Readiness for Agents](../engineering/architecture/data-readiness-for-agents.md).

### Running out of easy work

Once verification made review fast, the constraint became **supply**: there was not enough
well-specified work queued. The fixes all generate work rather than do it — loops, a factory for a
scoped problem (*"very much like having a mid-level engineer proactively thinking about a
problem"*), and event sources including a `distress` tool the harness itself can call.

His explanation of why the supply existed is worth keeping:

> Many of these are categories of work that we've trained ourselves to stop thinking about because
> it's valuable but has an insufficient return-on-attention to actually do… but now that's not true.

That is the same observation as Ramp's *"there is very little work that's not worth doing"*, with a
name for the economics: **return on attention**. Cheap generation does not make the work more
valuable; it makes it cheap enough to clear the attention bar.

### Agents propose, roles approve

Step 5 is a clean pattern for agent access to operational systems. The internal MCP gives agents the
same view as the configuration UX, and anyone — human or agent — can draft a change that gets
automated safety review, but **approval stays with task-specific human roles available only through
the UX**. A side effect: most people no longer need access to vendor tools (feature flags among
them), because they and their agents reach the data through one internal surface.

### Scepticism about "CI/CD is dead"

> I'm not a buyer on these memes yet.

For software with substantial correctness, security and compliance obligations, he sees no evidence
that review and pipelines are dispensable — perhaps at thousands of PRs per engineer per week, not
here. And the hedge that applies to this whole note: *"best-practice is shifting so quickly these
days that I suspect everything we are doing today is long-term wrong."*

## Where it lands

His three remaining bottlenecks: accelerate **hard work**, widen **verification coverage** to complex
changes (a reusable tool for simulating feature-flag changes rather than one-off shims), and run
orchestration **without human involvement** (automating the morning triage).

> The bottleneck a year ago was development bandwidth, but that's not true today.

That is the same destination as [A Two-Person Software Factory](two-person-software-factory.md)
(epics piling up) and [Ramp](ramp-inspect-agent-platform.md) (6× the code, flat releases) — see the
convergence noted in [Theory of Constraints](../concepts/theory-of-constraints.md#a-worked-sequence).

## Relationship to other notes

- [Theory of Constraints](../concepts/theory-of-constraints.md) — the frame he uses without naming it:
  work one constraint, watch it move.
- [A Two-Person Software Factory](two-person-software-factory.md) and
  [Ramp's Inspect Agent Platform](ramp-inspect-agent-platform.md) — the other two dated sequences, at
  two people and ~300 engineers.
- [Revised Rules of Engineering Leadership](../leadership/revised-rules-engineering-leadership.md) —
  step 1 in full, and the same author's argument that choosing what to execute stays hard.
- [Activity Metrics Under AI](../engineering/ai-native/activity-metrics-obsolete.md) — "a number that
  asks questions" is the right status for every PR count in these notes.
- [Rootly Dropped Its Small-PR Rule](rootly-pr-size-risk-labels.md) — approval paths by risk; this is
  where they stopped being the constraint.
