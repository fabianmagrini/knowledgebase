---
type: reference
title: FINOS CALM (Architecture as Code)
description: "The Common Architecture Language Model: system topology and compliance controls as JSON validated in CI, a review board's checklist written as a schema pattern, and an agent loop that fails on a missing control — the declared half of architecture verification, with no native check that the code matches the model."
tags: [architecture, system-design, governance, ai-engineering, reading]
topic: standards
status: notes
level: intermediate
related:
  - engineering/architecture/enforced-architecture-rules.md
  - engineering/architecture/runtime-architecture-verification.md
  - engineering/architecture/c4-model.md
  - engineering/architecture/adrs-in-an-agentic-world.md
  - leadership/architecture-decision-forum.md
  - case-studies/netflix-service-topology.md
  - standards/open-knowledge-format.md
  - engineering/security/post-quantum-migration.md
source: "https://www.infoq.com/articles/architecture-as-code-finos-calm/"
updated: 2026-12-19
---

# FINOS CALM (Architecture as Code)

**CALM** — the Common Architecture Language Model — is a FINOS (Fintech Open Source Foundation,
part of the Linux Foundation) specification for describing a system's architecture as structured,
versioned, machine-validated JSON. Akshar Prabhu Desai (InfoQ, December 2026) makes the case for it
in the agent era: static diagrams go stale and cannot be checked by a pipeline, and agents — working
from a limited context window and optimising locally — make drift worse.

> **Provenance.** One author, writing in a personal capacity, and advocacy-leaning: **no production
> adoption figures or case studies**. The ecosystem is still maturing — several tools are
> experimental or deprecated, conventions between the TypeScript CLI and the Java hub are still
> being aligned, and the author cites open issues on cross-document references and directory
> layout. Complex patterns need advanced JSON Schema. By its own account it is a **poor fit for
> small projects**: *"a startup with three services in one repository may find a C4 diagram or
> README simpler."* It pays off with many teams, strict regulation, or heavy agent use.

## The level it fills

These notes verify architecture at two levels already. CALM is a third:

| Level | What is checked | Note |
|---|---|---|
| Inside a codebase | Package and layer dependencies fail the build | [Enforced Architecture Rules](../engineering/architecture/enforced-architecture-rules.md) |
| Runtime behaviour | Call-graph diffs catch coupling with no static trace | [Runtime Architecture Verification](../engineering/architecture/runtime-architecture-verification.md) |
| **Declared system topology and controls** | **Services, connections, flows and compliance controls as a validated model** | This note |

It also differs from [C4](../engineering/architecture/c4-model.md)'s diagrams-as-code: Structurizr
versions a *picture*; CALM versions a *model* that can be validated, and C4 views can be generated
from it. The article positions it beside ArchiMate (broader, less developer-native) and Backstage
(a catalogue of ownership and lifecycle, where CALM models the internal contract).

## The model

JSON validated against JSON Schema (Draft 2020-12) plus Spectral lint rules, built from five
elements:

| Element | What it describes |
|---|---|
| **Nodes** | Services, databases, actors, networks, and their interfaces |
| **Relationships** | Explicit connections — `connects`, `interacts`, `deployed-in`, `composed-of` |
| **Flows** | Ordered business transitions across relationships |
| **Controls** | Security and compliance requirements, attached to the whole architecture or to individual nodes and relationships |
| **Metadata / ADRs** | The decision records behind it |

## Governance in three layers

| Layer | Who writes it | Analogy |
|---|---|---|
| **Meta-schema** | The CALM specification | A grammar |
| **Pattern** (`.pattern.json`) | A central architecture team | A blueprint — a stricter schema stating which nodes, relationships and controls every conforming architecture must contain |
| **Architecture** (`.architecture.json`) | Each team | A class implementing the blueprint |

**CALM Hub** is a registry and REST API for versioned patterns, architectures, controls and
standards.

The consequence worth carrying: **a review board's checklist becomes a schema.** "Every service
touching cardholder data must use mutual TLS" stops being a question asked in an
[architecture decision forum](../leadership/architecture-decision-forum.md) and becomes a pattern
constraint that fails a pull request. The forum still decides what the pattern says; it no longer
has to check every instance by hand. The article's suggested entry point is exactly that: *model
one critical boundary, codify one review-board check, and wire `calm validate` into an agent's
loop.*

## The agent loop, worked

The article's example is a payment service gaining a PostgreSQL ledger, under a pattern requiring
a `tls-encryption` control with TLS 1.3 and mutual TLS:

1. The agent adds the ledger node and the JDBC relationship but **omits the controls block** →
   `calm validate` fails on a missing `controls`.
2. It adds the control with **TLS 1.2 and mutual TLS off** → validation fails on both constants.
3. With compliant settings, validation passes — and the PR diff shows the new node, the new
   connection and the new control, a compact architectural change a reviewer can read.

That is the move from [Enforced Architecture Rules](../engineering/architecture/enforced-architecture-rules.md)
— make the violation unrepresentable rather than discouraged — lifted from imports to topology and
compliance. The gate is under fifteen lines of GitHub Actions YAML.

Other agent-facing pieces: the model is far cheaper in tokens than scanning source to reconstruct
the architecture; `calm init-ai` generates assistant instructions; a CALM Hub **MCP server** exposes
the model; `calm generate` scaffolds a compliant skeleton from a pattern; `calm template` and
`calm docify` generate infrastructure configuration and documentation from the model.

## The gap: a declaration is not an observation

The limit the article states plainly: checking that the source code actually matches the model
*"still relies on CI scripts, infrastructure templates, or AI-assisted diffs"* — there is **no native
drift detection from code to model**.

That makes CALM the **declared** half of a pair whose **observed** half these notes already hold:

- [Runtime Architecture Verification](../engineering/architecture/runtime-architecture-verification.md)
  diffs call graphs against traces to find coupling that exists only at runtime.
- [Netflix's Service Topology](../case-studies/netflix-service-topology.md) discovers the real
  dependency graph from millions of flow records a second.

Either can be compared against a CALM model; neither is part of it. **A declared model nobody
checks against reality is a better-formatted stale diagram** — the failure CALM exists to fix,
moved one level up. The generation direction (`calm template` producing infrastructure from the
model) narrows the gap for whatever is generated, which is the strongest available answer: what is
built *from* the model cannot drift *from* it, at least until someone edits the output by hand.

## Smaller lessons from multi-repository use

- **Directory conventions matter more than they look.** The hub's GitHub storage backend recognises
  nine canonical directories (`architectures/`, `patterns/`, `controls/`, `adrs/` and others); files
  elsewhere can pass local validation and then be ignored or misclassified once connected.
- **Cross-document references** use CURIEs (`acme:controls:pci-dss@1.0.0`) resolved locally with
  `--assets-path`, with open problems around addressing depth, slug collisions and `urn:`
  identifiers being misread.

## Relationship to other notes

- [Enforced Architecture Rules](../engineering/architecture/enforced-architecture-rules.md) — the
  same unrepresentable-not-discouraged move, inside the codebase.
- [Runtime Architecture Verification](../engineering/architecture/runtime-architecture-verification.md)
  and [Netflix's Service Topology](../case-studies/netflix-service-topology.md) — the observed
  topology a declared model needs checking against.
- [The C4 Model](../engineering/architecture/c4-model.md) — diagrams-as-code; CALM is the checkable
  model beneath such views.
- [Architecture Decision Forum](../leadership/architecture-decision-forum.md) — the body whose
  checks a pattern encodes.
- [ADRs in an Agentic World](../engineering/architecture/adrs-in-an-agentic-world.md) — ADRs as agent
  context; CALM carries them inside the model.
- [Open Knowledge Format](open-knowledge-format.md) — a sibling machine-readable format for agents:
  OKF for organisational knowledge, CALM for architecture.
