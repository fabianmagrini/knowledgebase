---
type: case-study
title: A Two-Person Software Factory
description: "Cate Huston's two-person agent factory, April–November 2026: 31 to 931 merged PRs a month with hotfixes flat, a validation stack where every check must first be shown to fail, CI costing more than AI — and epics piling up at 35 → 76 open while resolution plateaus, the next constraint measured."
tags: [ai-engineering, agentic-workflows, testing, ci-cd, reading]
topic: case-studies
status: notes
level: intermediate
related:
  - concepts/theory-of-constraints.md
  - engineering/practices/change-absorption-capacity.md
  - engineering/ai-native/agentic-verification.md
  - engineering/ai-native/accountability-for-unread-code.md
  - engineering/ai-native/agent-backpressure-loops.md
  - case-studies/ramp-inspect-agent-platform.md
  - engineering/ai-native/activity-metrics-obsolete.md
  - case-studies/imprint-bottleneck-sequence.md
source: "https://cate.blog/2026/12/01/what-validation-looks-like-in-a-two-person-software-factory/; https://cate.blog/2026/11/17/seeing-the-bottlenecks-in-the-software-factory/"
updated: 2026-12-13
---

# A Two-Person Software Factory

Cate Huston (*Accidentally in Code*) runs engineering for a small team whose "software factory" —
an orchestrator dispatching agents, with two people around it — merges **more than 30 PRs a day
around the clock**, about 2 an hour at peak. Two posts describe it: [the bottlenecks it hit in
sequence](https://cate.blog/2026/11/17/seeing-the-bottlenecks-in-the-software-factory/) (November
2026, folded into [Theory of Constraints](../concepts/theory-of-constraints.md#a-worked-sequence))
and [what validation looks like](https://cate.blog/2026/12/01/what-validation-looks-like-in-a-two-person-software-factory/)
(December 2026), which adds month-by-month data.

It is the only factory in these notes at this scale. Every other one — [Ramp](ramp-inspect-agent-platform.md),
[Uber](uber-agent-skills-platform.md), [Stripe](stripe-kai-agent-platform.md),
[Intercom](intercom-ai-pr-approval.md), [OpenAI](openai-agent-first-harness.md) — is a company of
hundreds to thousands of engineers. The claim worth testing against them is that **a two-person
team can now run the multilayered validation that used to exist only in large organisations**.

> **Provenance.** One team, self-reported, with no independent check of any figure; both posts
> promote the author's coaching, book and course. She says herself the setup *"might seem absurd"*,
> is tuned to a tiny team (*"we over-alert and then tune down, which is viable at our size"*), and
> that some of it was previously too expensive to be worth doing. She does not run the factory
> full-time, and a second engineer handles larger features and validates database changes.

## The data

| | Apr | Jul | Aug | Sep | Oct | Nov |
|---|---|---|---|---|---|---|
| **PRs merged** | 31 | | | | | **931** |
| **Hotfixes** (of which defects) | | 1 | 8 (7) | 1 | 4 (2) | 4 (1) |
| **Large tasks and epics open** at month end | | | 35 | 50 | 58 | **76** |
| **Large tasks and epics resolved** | | | 3 | 14 | 15 | 17 |

Two readings.

**Output scaled 30×; hotfixes did not.** August was the platform launch, *"when theoretical
validation met actual users"* — seven of that month's eight hotfixes were defects. By November one
of four was, and the other three were urgent business changes. Each failure added a check for its
bug class, so the stack below is *"part good practice, part scar tissue"*.

**The big work is piling up.** Open epics roughly doubled in four months while resolution plateaued
at ~15 a month. Her own conclusion: *"The factory handles the small stuff. The big stuff keeps piling
up… This is the next bottleneck to figure out."* That is Little's Law made visible — arrivals
outpacing completions, so work in progress grows without bound — and it measures the constraint the
bottlenecks post left unsolved (*"I dispatched too many epics"*). It is the same shape as
[Ramp's 6× code with flat product releases](ramp-inspect-agent-platform.md#the-number-that-matters-6-the-code-flat-releases),
but at a scale where the cause is visible: **per-PR validation is solved, and epic-level validation —
the least developed layer below — is the constraint.**

## The validation stack

**Infrastructure.** A staging version of every production dependency (database, auth, payments,
object storage); a testable deploy per PR; a new staging version on every merge; backups tested by
restoring them; Sentry and PostHog with every failure alerting.

**Per PR**, run by the orchestrator and a merge queue:

- The PR explains itself — title matches the commit, body links the issue it closes.
- **The PR proves its test catches the bug**: break the fix, show a named test failing, restore it,
  and record that in the PR body. The merge queue re-checks this and any other claim the PR makes,
  and looks for conflicts across PRs.
- Review agents from both the orchestrator and the merge queue, plus adversarial security and design
  review where useful. Database changes need an owner's approval.
- The suite: lint and Docker build; **70% coverage on changed lines**; ~900 API test files against a
  real Postgres with the real schema (~730 over real HTTP, no mocks); ~800 Vitest files plus a
  **timezone-pinned run**, *"because date bugs hide in the runner's timezone"*; ~600 Storybook
  stories rendered in a real browser at desktop and phone width, with **axe set to fail the build**;
  ~80 Playwright specs against a production build.
- Migrations proven against a schema mirror, and destructive ones against the binary currently on
  staging, so a migration cannot break code that is still running.
- **Repo-specific guards**: dozens of rules, each born from a bug or near miss with the issue number
  in the step name (every email goes through one send path), plus ~20 web guards including a
  duplication ratchet and a test-file-size ratchet. **The guards test themselves**: a self-test step
  proves each guard can fail before it is trusted to pass.

**Nightly**: race detection, full-stack end-to-end, dependency vulnerability scans, performance
tests, evals for AI features, schema drift against production, smoke tests.

**Epics**: a spec and slices, with PRs evaluated against the spec and deviations justified; built
behind a feature flag and validated on staging against a written test plan; rollout planned by risk.

**Release**: pin an exact commit; Chromatic visual diffs against the last release, **accepted by a
human**; nightly and Stripe test-mode suites re-run green on the pinned commit; guards that block a
release dropping or renaming anything live code still reads; migrations rehearsed on a restored
production copy, dry-run, then applied after ~40 read-only SQL checks count affected rows and **a
human reviews the counts**; after deploy, poll until the pinned version is live, check the schema,
sweep the logs, and **a human signs in and clicks through**.

**Cost**: *"our CI bill is consistently higher than our AI bill."* Generation is the cheap part;
the spending has moved to checking.

## What the case adds

### Every check must first be shown to fail

The mutation check and the guard self-test are the same principle applied at two levels: **a check
is not trusted until it has been seen to fail.** A test that passes proves nothing unless it could
have failed; a guard that has never fired may be checking nothing.

That is the sharpest practical answer in these notes to the oracle problem in
[Accountability for Unread Code](../engineering/ai-native/accountability-for-unread-code.md), where
tests written by the system that wrote the code *"prove very little"*. Huston does not try to make
the test independent of the generator; she makes the generator **demonstrate the test's
sensitivity** — a targeted, per-PR form of mutation testing, which
[Backpressure Loops](../engineering/ai-native/agent-backpressure-loops.md) lists only as a
scheduled, periodic check. The merge queue re-verifying the claim stops the demonstration being
asserted rather than performed.

It also complements [Agentic Verification](../engineering/ai-native/agentic-verification.md):
that note's case for real end-to-end tests over mocks is practised here (no mocks against the API,
real Postgres, production builds), and the mutation check covers what E2E cannot — whether this
particular test would notice this particular regression.

### Scar tissue, with issue numbers

Each guard carries the issue number of the incident that created it. That makes the stack an
**incident history in executable form**: the reason for every check is one lookup away, which is
what keeps an accumulating rule set from becoming unexplained ritual. It is the per-repository
version of what [Enforced Architecture Rules](../engineering/architecture/enforced-architecture-rules.md)
argues for, grown by failure rather than designed up front.

### Where humans stay

The human touchpoints are few and specific: approving database changes, scoping epics and judging
spec deviations, planning rollout, accepting visual diffs, reviewing migration row counts, and
clicking through after deploy. Everything else is automated. Note the pattern: humans sit where
**the consequence is hard to reverse** (data, schema, what users see) or where **judgement about
intent** is needed (epics), not on routine code.

She also pushes back on the idea that *"AI can fix things so quickly it's okay to break them"* —
as a leader (*"why not prevent what you can?"*) and as a user annoyed by software that fails with
nobody caring. Incidents, time to detect and time to resolution remain her primary measure of team
functioning, unchanged from running a larger team.

### What the job becomes

> Validation at this level is the baseline — it makes output a given. So the work of software
> engineers moves to the "epics": the bigger things that perhaps require changes to the factory,
> or more nuanced validation.

That is the [Theory of Constraints](../concepts/theory-of-constraints.md) step 5 again, now with the
data to locate the next constraint, and it matches the human-decision bottleneck the bottlenecks post
arrived at. The epic layer is the one she has least to say about — *"it's the newest, and it's where
the work is now"*.

## Relationship to other notes

- [Theory of Constraints](../concepts/theory-of-constraints.md) — holds the bottleneck sequence from
  the first post; this is the data that followed, with the next constraint measured.
- [Ramp's Inspect Agent Platform](ramp-inspect-agent-platform.md) — the same quality-gates-first
  stance and the same flat-outcome shape, at about 150 times the headcount.
- [Change Absorption Capacity](../engineering/practices/change-absorption-capacity.md) — why output
  can rise 30× without delivered value following: the epic queue is the absorption limit.
- [Accountability for Unread Code](../engineering/ai-native/accountability-for-unread-code.md) and
  [Agentic Verification](../engineering/ai-native/agentic-verification.md) — the oracle problem and
  the E2E argument, both answered in practice here.
- [Backpressure Loops](../engineering/ai-native/agent-backpressure-loops.md) — mutation testing moved
  from the scheduled layer to every PR.
- [Activity Metrics Under AI](../engineering/ai-native/activity-metrics-obsolete.md) — epics resolved
  per month as an outcome measure beside the PR count.
