---
type: index
title: Security
description: "Notes on security principles, threat modeling, and common vulnerabilities."
tags: [meta, security]
status: complete
updated: 2026-12-05
---

# Security

Notes on security principles, threat modeling, and common vulnerabilities.

## Notes

- [Secure SDLC (DevSecOps)](secure-sdlc.md) — shifting security left, automated pipeline gates, and beyond-the-pipeline practices
- [Governing AI in the Cloud](governing-ai-in-the-cloud.md) — shadow AI and the layered control architecture for cloud AI governance: discovery (CASB/service mesh/API gateway), classification at write time, fail-secure IAM/VPC enforcement, policy-as-code (OPA/Cedar), model registries, and risk-based approvals
- [Securing AI Agent Skills](agent-skill-security.md) — skills as a supply-chain artefact: the intent/capability/substrate model, control points from pre-install scanning through signed provenance to runtime sandboxing, and what each control structurally cannot see — notably that signatures prove origin, not harmlessness
- [External Sandboxes for Coding Agents](../../reading/external-sandboxes-for-coding-agents.md) — runtime containment for coding agents: every command runs in a Linux VM whose only exits are mounted folders and a per-method allow-list proxy, default-deny network to break the *lethal trifecta*, **credential replacement** so secrets are usable but unreadable, and the bypass when an agent's own file tools are not routed through the boundary *(in reading; Simon Willison, experimental prototypes)*
