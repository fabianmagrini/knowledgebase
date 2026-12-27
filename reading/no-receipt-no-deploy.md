---
type: reading
title: No Receipt, No Deploy
description: "Paul Duvall on governing an agentic software factory by evidence rather than approval: every change carries a signed receipt of what ran, deploy admission checks it against a written policy, humans judge once upstream (the spec and the factory) — with SLSA, in-toto and Sigstore as the mechanism, three failure cases, and the author's own admission that his signer is editable by the agent."
tags: [security, ci-cd, governance, ai-engineering, reading]
topic: reading
status: notes
level: intermediate
related:
  - engineering/security/secure-sdlc.md
  - engineering/security/agent-skill-security.md
  - engineering/ai-native/review-replacement.md
  - engineering/ai-native/accountability-for-unread-code.md
  - engineering/practices/regulated-service-release-process.md
  - reading/external-sandboxes-for-coding-agents.md
  - engineering/ai-native/ai-factory.md
  - case-studies/anthropic-scion-source-control.md
source: "https://tessl.io/blog/no-receipt-no-deploy"
updated: 2026-12-27
---

# No Receipt, No Deploy

Paul Duvall (author of *Continuous Integration*), on Tessl's blog, 24 December 2026. The rule in
one line:

> The agents can write any code, but they cannot ship it.

What ships is decided by **evidence that travels with the change**, not by a person saying yes.
Every change carries a signed, tamper-evident **receipt** of what was checked. Production accepts
it only if the receipt satisfies a written **deploy policy**.

> **Provenance.** Published on a vendor blog, but Tessl's products do not appear in the article
> body; the tooling is open source (SLSA, in-toto, Sigstore, Rekor). The worked examples come from
> **the author's own reference factory and repositories**, deployed to a sandbox, not production.
> The figures are one run's (15 of 15 checks, 57 of 58 mutants caught), not a measured outcome
> across teams. The piece's strength is that it reports **where its own implementation falls
> short**, and those gaps are the most useful part.

## The argument against approval

Approval-based governance records the wrong thing. His example is a ServiceNow change request:

> The change request rates the risk as High, and the Comments field is empty.

A change advisory board (CAB) approval *"records that a person said yes"*, and nothing about what
was examined. At agent volume (he cites Anthropic's 2,500 → 30,000 merged changes a day in four
months, from [Scion](../case-studies/anthropic-scion-source-control.md)) inspecting every change in
batches is not slow: it is impossible. The manufacturing frame is Deming and **jidoka**: build
quality in at each step and stop the line at a defect, rather than inspecting the batch at the end.

Humans do not disappear. They **judge once, upstream**:

> They sign the specs that state intent. They also approve the factory itself: the pipeline, the
> checks, the deploy policy and the agent inputs.

That is the same relocation [Replacing Code Review With Upstream Verification](../engineering/ai-native/review-replacement.md)
argues for in review. This note is its **deploy-time end**: the upstream layers produce the
evidence, and the receipt is how deployment knows they ran.

## What a receipt contains

| Field | Why it is there |
|---|---|
| Each check and its result (SCA, secrets, SAST, mutation tests, property tests) | The evidence itself |
| **SHA-256 digest of the artifact** | What was checked is what deploys |
| Commit, and the **spec ID** it traces to (e.g. `SPEC-014-R7`) | Code links back to a stated intent |
| Agent and model that wrote it | Attribution, for audit and incident analysis |
| Whether a human signed the spec | The one upstream human judgement, recorded |
| Result of an **independent validator** | A separate agent comparing code to spec *without seeing the coding agent's reasoning* |
| Signer, which must be **the pipeline only** | Nobody else, agent included, can mint a receipt |

The validator is [Accountability for Unread Code](../engineering/ai-native/accountability-for-unread-code.md)'s
independence constraint built into the pipeline: an oracle that shares the generator's reasoning
proves little.

**Partial receipts are allowed.** *"A partial receipt deploys if it meets the deploy policy."* Gaps
are shown, not hidden, *"so that the deploy policy knows what it can rely on."* And manual
approvals become a backlog: each is a candidate check, and *"a new check can start as recorded
only"*, gathering evidence before it is allowed to block.

## Signing without a key to steal

The pipeline's attest job exchanges a short-lived **GitHub Actions OIDC token** for a **Fulcio**
certificate valid for ten minutes, naming the repository, workflow, branch and commit. The signed
statements (**SLSA** provenance, **in-toto** attestations) are recorded in **Rekor**, a public
transparency log. No long-lived signing key exists, so there is none to exfiltrate.

This fills in the row [Secure SDLC](../engineering/security/secure-sdlc.md) lists as *"SBOM +
provenance/signing"* without developing.

## Deploy admission: six checks

Before anything deploys:

1. The signature is valid.
2. The signer is **the one trusted signer**.
3. The artifact digest matches.
4. The commit is **the tip of main**.
5. Every spec ID traces to a **signed spec**.
6. Every required check passed.

Any failure stops the deploy.

## Three failure cases

| Attack | What happened | What catches it |
|---|---|---|
| **Skip the pipeline** | Clinejection (February 2026): a stolen npm token published a Cline release with no pipeline at all, downloaded about 4,000 times in eight hours | Nothing in the pipeline can. *"Deploy admission must run where the package arrives: in the registry, or when each user installs it"* |
| **Loosen the checks** | `continue-on-error: true` added to a check step, so failures pass | A signatures check on changes to `.github/`, which he concedes **runs from the same editable pipeline file** |
| **Replay a receipt** | Reproducible builds gave two commits the same digest, so a valid receipt fit a different commit | Admission comparing the **commit field**, not only the signature and digest |

The first is the general lesson: **a gate only covers the path that goes through it.** A check in
the release pipeline does nothing against a release that never touched the pipeline.

## The signer the agent can edit

His own worked receipt (main run 114) is candid. Next to `SIGNED` it reads **`editable by the
agent`**, because *"the signer is in the repository that it signs."* The model was *not recorded*,
and the 15 check results came from the **unsigned** run log, not the signed statement.

The fix he names is to move build, attest and deploy into a reusable workflow in a **separate signer
repository** the agent cannot change. Until then, a receipt signed by a pipeline the agent can
rewrite proves only that the agent's pipeline ran.

This is the same structural point [External Sandboxes for Coding
Agents](external-sandboxes-for-coding-agents.md) reaches at runtime: **a boundary the bounded thing
can edit is not a boundary.** There, the agent's file tools bypassed the sandbox. Here, the agent
can edit the signer. The control is only as strong as its separation from what it controls.

## What a receipt does not prove

A receipt proves **what ran and that it was not tampered with**, not that the change is good. A
weak test suite produces a valid receipt. That is the point [Securing AI Agent
Skills](../engineering/security/agent-skill-security.md) makes about signatures (*origin, not
harmlessness*), applied to deployment. The receipt moves trust onto the factory: the checks, the
policy and the specs humans signed. If those are wrong, the receipt is a well-signed record of the
wrong thing.

## Relationship to other notes

- [Secure SDLC (DevSecOps)](../engineering/security/secure-sdlc.md): the pipeline gates; this note
  develops the provenance and signing row into a deploy gate.
- [Replacing Code Review With Upstream Verification](../engineering/ai-native/review-replacement.md):
  the upstream layers whose results the receipt carries to deployment.
- [Accountability for Unread Code](../engineering/ai-native/accountability-for-unread-code.md): the
  independent validator as the oracle-independence rule, made a receipt field.
- [Release Process for Regulated and High-Risk Services](../engineering/practices/regulated-service-release-process.md):
  the approval-gate model this argues should become evidence-gated over time.
- [External Sandboxes for Coding Agents](external-sandboxes-for-coding-agents.md): the runtime twin;
  containment, where this is admission. Both fail when the agent can reach the control.
- [Securing AI Agent Skills](../engineering/security/agent-skill-security.md): signed provenance for
  skills, and the limit that signatures prove origin.
- [The AI Factory](../engineering/ai-native/ai-factory.md): the factory frame. Here, humans approve
  the factory, not its output.
- [Anthropic's Scion](../case-studies/anthropic-scion-source-control.md): the volume figure that
  makes per-change approval impossible.
