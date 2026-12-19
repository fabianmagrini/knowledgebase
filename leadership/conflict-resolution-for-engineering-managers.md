---
type: note
title: Conflict Resolution for Engineering Managers
description: "Alex Ponomarev on handling disputes between other people: five conflict categories whose value is that each needs a different response — structural conflict needs incentives changed, conduct needs HR — plus the manager-as-arbiter bottleneck, positions versus concerns, and the recurring argument as the sign of a miscategorised one."
tags: [leadership, culture, decision-making, reading]
topic: leadership
status: notes
level: intermediate
related:
  - leadership/decision-facilitation.md
  - leadership/arguing-to-win.md
  - leadership/principal-engineer-consensus.md
  - leadership/coach-and-judge.md
  - leadership/engineering-manager-role.md
  - leadership/raising-problems-without-complaining.md
  - engineering/architecture/adr.md
  - leadership/engineering-leadership-overview.md
source: "https://thrivinginengineering.substack.com/p/conflict-resolution-for-engineering-managers; https://louisedeason.substack.com/p/seven-phrases-i-stole-from-staff"
updated: 2026-12-19
---

# Conflict Resolution for Engineering Managers

Alex Ponomarev (*Thriving In Engineering*, October 2026) on the part of management these notes
had not covered: not resolving a disagreement you are in, but handling one **between other
people**. His starting claim is that conflict among engineers is usually a symptom — of hidden
assumptions, unclear ownership, or structural pressure — and the manager's job is to diagnose
which, keep the disagreement productive, and build a team that does not need the manager to settle
it.

> Your goal is not to eliminate disagreement.

> **Provenance.** One practitioner's newsletter, built on first-person examples from his own
> management, with no evidence beyond experience. The frameworks it reaches for are borrowed and
> credited — Bain's **RAPID** decision-rights model, GitLab's handbook on conflict approaches
> (competing, accommodating, compromising, collaborating), and Harvard's Program on Negotiation on
> listening before problem-solving. Promotion is limited to the usual Substack prompts.

## Five categories, five different responses

The taxonomy is not the useful part. The **mapping from category to response** is, because the
characteristic failure is applying one category's response to another's problem:

| Category | What it looks like | What it actually needs |
|---|---|---|
| **Technical** | How to build, test, operate or maintain something | Usually healthy. Intervene only when it blocks a decision or turns into preference |
| **Process / ownership** | Two people claiming a component; no rule for who approves scope changes | **Decision rights**, not mediation |
| **Interpersonal** | Damaged relationship, assumed motives, avoidance | Repairing the relationship |
| **Structural** | Roles set against each other by incentives — speed against reliability | **Changed priorities or resources**, *not* better communication |
| **Behavioural / conduct** | Personal attacks, intimidation, retaliation, discrimination, harassment, deliberate obstruction | **Boundaries and HR or leadership involvement**, *not* informal mediation |

He notes the categories overlap. The two warnings carry the table:

- **Treating structural conflict as interpersonal blames people for the organisation's design.** If
  one role is measured on shipping and another on uptime, two people arguing in good faith are doing
  their jobs, and a communication workshop will not help. The fix belongs to whoever sets the
  incentives — often the manager's manager.
- **Mediating conduct treats harassment as a disagreement.** Informal mediation implies both sides
  have a legitimate position to reconcile. In a conduct case, one of them does not. This is where
  [Coach and Judge](coach-and-judge.md) applies with no coaching range at all: the response starts
  at *judge*.

His example of the boundary: a junior engineer repeatedly dismissed by a senior colleague is **not**
a peer disagreement, even if it presents as one.

## The manager as arbiter is a bottleneck

> I try with all my strength not to be the person who makes the decision.

The argument is structural rather than modest: if every dispute escalates to the manager, *"the
leader will always be a bottleneck."* The alternative is **ownership zones** — the owner decides,
and others may challenge and propose alternatives, but the challenge does not transfer the decision.

His own example is the instructive one. He prefers documentation in each application's repository;
the engineer who owns the work prefers a separate repository; he goes with the engineer.

> You can believe your approach is better without insisting that everyone else uses it.

> Collaboration is valuable, but it doesn't mean every decision needs consensus.

That is the same position as disagree-and-commit in
[Consensus Among Principal Engineers](principal-engineer-consensus.md), arrived at from the
manager's chair rather than among peers. It also connects to the point in
[Theory of Constraints](../concepts/theory-of-constraints.md#a-worked-sequence) that one person's
decision bandwidth becomes the binding constraint: a manager who arbitrates every disagreement has
made themselves that constraint.

## Positions are not concerns

> Two engineers can argue about an architecture decision for an hour without either of them arguing
> about the architecture.

Two of his examples show the mechanism:

- An estimate looked inflated until he learned the engineer planned extra improvements he had not
  mentioned. The disagreement was about scope, not effort; splitting the work into stages resolved
  it.
- He called part of a developer's design unnecessary. His real concern was **schedule risk**; the
  developer's was **future maintainability**. They had been arguing about the design while
  disagreeing about something else.

The tool is a set of trade-off questions that force the concern into the open: *Does this increase
time? What risk does it add or remove? What do we lose by cutting scope? How reversible is it? Who
makes the final call?* The last question is the one that turns an argument back into a decision,
and its answer is the ownership zone above.

One more question, from [Louise Deason](https://louisedeason.substack.com/p/seven-phrases-i-stole-from-staff)
(May 2026), does a job none of those do: it tells you **in the room** whether a technical
disagreement is actually technical. Ask each side **"What would change your mind?"** If both can
name the evidence that would prove them wrong, the dispute is testable — go and get the evidence.
If they cannot, it is probably not about the technical issue at all, and belongs in another row of
the table above. That is the in-the-moment counterpart to the post-conflict check below, which only
catches a miscategorised argument after it recurs. Two cautions she gives: the wording matters —
*"what would change your mind"* reads as curious, *"what would convince you you were wrong"* as
adversarial — and she asks it of herself too.

Listening comes first. Acknowledge the concern before problem-solving (*"I understand that you're
concerned about how long this will take"*), ask for specific examples rather than accepting
"always" and "never", and keep the meeting from becoming *"a trial about who is the better
person."* This is the listener's discipline in
[Facilitating Technical Decisions](decision-facilitation.md), applied by a third party.

## Mechanisms worth stealing

- **Asynchronous voice messages.** Each person records an uninterrupted explanation and the next
  replies; a call only if that fails. It removes interruption, which is most of what makes a heated
  exchange heated.
- **Pause, with a time to resume.** Stopping an unproductive conversation is fine; abandoning it is
  not. *"But there needs to be a tomorrow."*
- **Re-open honestly.** *"Good fight yesterday. I got carried away. Let's try this again."* He
  describes doing this after becoming defensive himself with a strong engineer — the manager can be
  a party to the conflict too, which is [Why Arguing to Win Fails](arguing-to-win.md) from the other
  side.
- **Write down the decision and the commitments**, so everyone leaves with the same understanding —
  the same instinct as an [ADR](../engineering/architecture/adr.md), at the scale of a single
  disagreement.

## The post-conflict check

Four questions afterwards: *Was a decision made? Is ownership clear? Were the changes implemented?
Does the argument recur?*

The last one is the diagnostic. **An argument that keeps coming back was probably miscategorised** —
handled as technical or interpersonal when the cause was structural or an ownership gap, so the
response addressed a symptom and the cause regenerated it. That closes the loop on the taxonomy: the
check is how you find out you used the wrong row.

## What the piece does not cover

- **Cross-team conflict.** Everything here is within one manager's team; disputes between teams,
  where no single owner exists, are the harder case and closer to
  [Managing Sideways](managing-sideways.md).
- **When the manager is the structural cause** — the incentives they set, or the ambiguity they left.
- **Remote and asynchronous teams** beyond the voice-message device, despite the author linking his
  own posts on remote team systems.

## Relationship to other notes

- [Facilitating Technical Decisions](decision-facilitation.md) — driving alignment in a decision you
  are running; this is mediating one between others.
- [Why Arguing to Win Fails](arguing-to-win.md) — the arguer's habit; this is the manager's response
  to it, including when the manager is the one arguing.
- [Consensus Among Principal Engineers](principal-engineer-consensus.md) — disagree-and-commit among
  peers; ownership zones are the managerial form.
- [Coach and Judge](coach-and-judge.md) — conduct conflict is where coaching does not apply.
- [The Engineering Manager Role](engineering-manager-role.md) — removing obstacles to team
  effectiveness, of which unresolved conflict is one.
- [Raising Problems Without Complaining](raising-problems-without-complaining.md) — the report's
  side of surfacing a disagreement constructively.
