---
type: reading
title: External Sandboxes for Coding Agents
description: "Simon Willison's external-sandbox pattern: the agent runs on the host but every command executes in a Linux VM whose only exits are mounted folders and an allow-list proxy — containment that does not depend on model judgment, credential replacement so the agent uses secrets it cannot read, and the gap where tools bypass the boundary."
tags: [security, ai-engineering, agentic-workflows, reading]
topic: reading
status: notes
level: intermediate
related:
  - engineering/security/agent-skill-security.md
  - case-studies/stripe-kai-agent-platform.md
  - engineering/ai-native/agentic-autonomy-levels.md
  - engineering/ai-native/ai-gateway-control-plane.md
  - engineering/ai-native/harness-engineering.md
  - case-studies/uber-agent-skills-platform.md
  - tools/claude-code-steering-mechanisms.md
  - reading/no-receipt-no-deploy.md
source: "https://blog.primeradiant.com/external-sandboxes-for-coding-agents/"
updated: 2026-12-27
---

# External Sandboxes for Coding Agents

Simon Willison (Prime Radiant blog, November 2026) names a pattern and ships three prototypes of
it. The coding agent — Claude Code, Codex, Pi — runs on the host as usual, but **every command it
executes runs inside a Linux sandbox that can see only the folders and hosts you allow**. "External"
means external to the agent, not to the machine: both run on the same laptop.

> A sandbox is a protection that doesn't depend on any model's judgment.

> **Provenance.** Willison is a widely-read independent voice on LLM security — the *lethal
> trifecta* below is his — but this is a release post on a company blog, linking Prime Radiant's
> Superpowers products throughout. The implementations are open source and described by the author
> as **"experimental prototypes"** not audited for sensitive workloads. The Codex integration rides
> an experimental protocol tested against a single CLI version; two of the three sandboxes need
> Apple silicon. No measurements of any kind — this is a mechanism, not an evaluation.

## Why containment instead of approval

The argument against the alternatives:

- **Approving every action** is slow and produces *decision fatigue* — the human approves by
  reflex, so the control decays into a ritual.
- **Vendor auto modes** (Claude Code's auto mode, Codex's auto-review) remove the fatigue by having
  a model judge each action — which means **the safety of the action depends on a model getting the
  judgment right**, including under prompt injection.

A sandbox bounds what a wrong judgment can reach. This matters most for **cheaper and local
models**, which make more mistakes and are easier to manipulate, and which teams increasingly route
work to on cost grounds.

That is a structural argument these notes already hold in other settings: the
[structurally independent verifier](../sre/ai-sre-and-the-incident-path.md) in AI SRE, and the
point in [Accountability for Unread Code](../engineering/ai-native/accountability-for-unread-code.md)
that an oracle written by the generator proves nothing. Here it arrives at containment: **a
boundary enforced by the thing being bounded is not a boundary.** It also reframes
[Agentic Autonomy Levels](../engineering/ai-native/agentic-autonomy-levels.md): raising autonomy
safely is easier when what the agent *can reach* is fixed independently of what it *decides*.

## The lethal trifecta, and which leg the sandbox removes

Willison's earlier framing, not previously held here: an agent becomes an exfiltration risk when it
combines **access to private data**, **exposure to untrusted content**, and **the ability to
communicate externally**. Any two are survivable; all three let a prompt injection read a secret
and send it somewhere.

A coding agent has the first two by construction — it reads your repository and it reads issues,
docs, dependencies and web pages. The sandbox removes the third: **by default, none of the three
implementations has any external network access.** Network becomes an explicit, logged exception
rather than the ambient default.

## Two ways out

The architecture: the agent sends commands to a sandbox server on localhost, which runs them in a
VM or container. There are, in the author's words, *"the only two ways out of the VM"*:

| Exit | Control |
|---|---|
| **Mounted folders** | Per-folder, read-only (`--mount-ro`) or read-write (`--mount-rw`); `--preserve-paths` mounts at the original host paths so commands mentioning them still work |
| **An allow-list proxy** | Per origin **and per HTTP method** — the example allows GET/HEAD to PyPI, GET to `files.pythonhosted.org`, GET to `api.github.com`, and nothing else. Proxy and CA-bundle variables are set automatically so traffic can be inspected; code that ignores the proxy settings and connects directly is still blocked |

Method-level allow-listing is the detail worth noticing. *Can reach PyPI* and *can POST to PyPI*
are different capabilities, and exfiltration usually needs a write. A web UI shows a live log of
allowed and denied requests and lets the policy be edited in place.

The residual risk is stated plainly: **a read-write mount still lets the agent damage anything in
that folder**, so keep it under version control and prefer read-only.

## Credential replacement

The mechanism most worth carrying. The sandbox never sees a real secret — it sees a placeholder
such as `placeholder-github-token`. The host-side proxy recognises matching outbound requests and
**substitutes the real value** from a host environment variable (`GITHUB_TOKEN`) on the way out.

The agent can *use* the credential and can never *read* it, so a prompt injection that dumps the
environment gets a string that is worthless outside the proxy. The caveat is precise: if an allowed
host echoes request headers back in a response, the real secret leaks into the sandbox — so
credential rules belong only on trusted services and narrow paths.

This is the laptop-scale form of a control the
[AI gateway note](../engineering/ai-native/ai-gateway-control-plane.md) argues for at the
architecture level: authority held at the seam, not handed to the caller.

## The boundary only covers what is routed through it

The integration details are where the real lesson is:

| Agent | How it connects | What stays outside |
|---|---|---|
| **Claude Code** | `CLAUDE_CODE_SHELL_PREFIX` wraps each Bash command | **Native Read and Edit tools still run on the host** — Claude can read and edit Mac files directly |
| **Codex** | `codex exec-server` JSON-RPC over a WebSocket, run with `danger-full-access` so Codex does not layer its own sandbox | Nothing, but the external sandbox is now the *only* boundary |
| **Pi** | An extension replacing seven tools (`bash`, `read`, `write`, `edit`, `grep`, `find`, `ls`), launched with `--no-builtin-tools` | Nothing — and if the extension fails, **nothing runs on the host** |

Read as a set, these are three positions on one question: what happens to the tools you did not
route? Claude Code's integration leaves a bypass — the file tools are a second path off the
machine's filesystem that the sandbox never sees. Codex trades its own boundary for the external
one. Pi is the only configuration that **fails closed**. The general rule: a sandbox's protection is
its coverage of the tool surface, and the safe default when the wrapper breaks is no execution, not
host execution.

## Why outside rather than inside

The alternative — running the agent itself inside the sandbox, as Fly's Sprites does — was
considered and rejected: *"This avoids weird behavior where the agent can modify itself or its
direct environment, and keeps the sandbox boundary well defined and easier to audit."*

The same choice, independently, is the one
[Stripe's Kai](../case-studies/stripe-kai-agent-platform.md) made at platform scale (*the sandbox is
a tool, not the environment*). Two very different contexts — an enterprise agent platform and a
developer laptop — arriving at the agent-as-caller design is reasonable evidence it is the stable
answer.

## An open protocol

All three servers expose the same localhost web API, defined in a published specification with a
conformance-testing tool:

| Implementation | Isolation |
|---|---|
| `external-sandbox-v86` | Alpine Linux in v86, an x86 emulator compiled to WebAssembly, in Node.js — cross-platform |
| `external-sandbox-container` | Apple Containers (Apple silicon) |
| `external-sandbox-quicksand` | Microsoft Quicksand, a QEMU VM (Apple silicon) |

Separating the agent integration from the isolation technology means either side can change
without the other — the same decoupling move as [Agent Interop
Protocols](../standards/agent-interop-protocols.md), applied to execution rather than to tools.

## Practical notes

- Reinstall macOS-built dependencies (`node_modules`, `.venv`) inside the sandbox — they are Linux
  now.
- Keep Claude Code's temporary directory inside the writable mount.
- Verify you are actually sandboxed: `uname -a` should report Linux, not Darwin.

## Relationship to other notes

- [Securing AI Agent Skills](../engineering/security/agent-skill-security.md) — names a
  **Capability layer** (*can this process reach that resource?*) enforced by process sandboxes over
  filesystem and network, without developing it. This is that layer, worked out for a laptop.
- [Stripe's Kai Agent Platform](../case-studies/stripe-kai-agent-platform.md) — the same
  agent-outside, sandbox-as-tool design at platform scale.
- [The AI Gateway as a Governance Control Plane](../engineering/ai-native/ai-gateway-control-plane.md)
  — the Intent layer (*is this action allowed?*); containment is what still holds when an allowed
  action goes wrong.
- [Harness Engineering](../engineering/ai-native/harness-engineering.md) — lists the sandbox as an
  *optional* harness component; the argument here is that it is the one component that does not
  depend on the model.
- [Uber's Agent Skills Platform](../case-studies/uber-agent-skills-platform.md) — runs skills in
  remote sandboxes for the opposite reason: not to limit what a skill can reach, but to discover
  what it silently depends on.
