---
type: note
title: Post-Quantum Migration and Crypto Agility
description: "The transition away from quantum-vulnerable public-key cryptography, from the primary documents: NIST IR 8547's deprecate-after-2030, disallow-after-2035 schedule and the earlier federal deadlines, ML-KEM-768 as the default, hybrids as a temporary hedge, and the December 2026 statement that AI-driven cryptographic discoveries are real but not an immediate and widespread threat — with Australia's stricter line (cease by end-2030, hybrids not recommended) and crypto agility as the durable practice."
tags: [security, governance, reading]
topic: engineering/security
status: notes
level: intermediate
related:
  - engineering/security/secure-sdlc.md
  - engineering/security/governing-ai-in-the-cloud.md
  - engineering/architecture/reversibility-decays.md
  - standards/finos-calm.md
source: "https://doi.org/10.6028/NIST.IR.8547; https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf; https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/; https://www.cyber.gov.au/publication/planning-for-post-quantum-cryptography"
updated: 2026-12-19
---

# Post-Quantum Migration and Crypto Agility

Most deployed public-key cryptography — RSA, Diffie-Hellman, elliptic-curve schemes — is vulnerable to
Shor's algorithm on a cryptanalytically relevant quantum computer. Symmetric cryptography and hash
functions largely are not. The migration to post-quantum cryptography (PQC) replaces the first group,
and in late 2026 it acquired both a firm schedule and a second reason for urgency.

This note is built from the **primary documents**: NIST IR 8547 *Transition to Post-Quantum
Cryptography Standards* (final, October 2026) and the ONCD / NSA / CISA *Joint Statement on Recent
Advances in Cryptographic and Cybersecurity Capabilities* (2 December 2026). Vendor and press accounts
are used only where marked.

## Why now: two threats, one of them already active

**Harvest now, decrypt later.** NIST's own statement of why the transition is urgent before any
quantum computer exists:

> Encrypted data remains at risk because of the "harvest now, decrypt later" threat in which
> adversaries collect encrypted data now with the goal of decrypting it once quantum technology
> matures.

Anything encrypted today with a quantum-vulnerable key exchange and still sensitive in a decade is
already exposed — so the risk is set by **how long the data must stay secret**, not by when the
computer arrives.

**AI-driven cryptanalysis.** The December joint statement adds a second, newer driver: frontier
models *"developed by U.S. companies"* have shown the capability to solve hard, previously unsolved
mathematical problems, and *"American SI companies have disclosed discoveries that impact the security
of some cryptography currently in use."* Its assessment, in full:

> Our current assessment, in consultation with these technology companies, is that recent SI
> advances do not present an immediate and widespread threat to that cryptography.

**Hold both halves.** The statement names **no company, no algorithm and no finding**, and its
conclusion is to accelerate the upgrade, not to declare anything broken. Vendor framing has been
louder: Microsoft's response describes *"an AI-accelerated threat landscape"* and brings its target for
critical products forward from 2029 to the end of 2027. Press coverage reports the UK NCSC saying the
related research does not threaten the standardised ML-KEM and ML-DSA — not verified here against a
primary NCSC source. The defensible reading: **a credible, not immediate, risk to classical public-key
cryptography, which strengthens the case for a migration whose target algorithms are not reported to be
affected.**

## The schedule

NIST IR 8547's general rule for quantum-vulnerable public-key cryptography (digital signatures and key
establishment alike):

| Status | When | Meaning (SP 800-131A terms) |
|---|---|---|
| **Deprecated** | after 2030 | May be used, but *"there is some security risk"*; the data owner must decide whether to continue |
| **Disallowed** | after 2035 | No longer allowed for the stated purpose under NIST standards |

*"The 2030-2035 deprecation window accommodates lower-risk systems and applications with legacy
constraints while full migration concludes."* The 2035 end date comes from National Security
Memorandum 10 and remains the overall target.

**Earlier deadlines override the window** for US federal systems. Executive Order 14412 (June 2026)
and OMB M-26-15 require high-value assets and high-impact systems — and others with highly sensitive or
long-lived data — to adopt PQC for **key establishment by 31 December 2030** and **digital signatures by
31 December 2031**, and agencies to support **TLS 1.3 by 2 January 2030**. NIST is explicit that the
deprecation window *"does not alter the earlier deadlines."* Two further points:

- Key establishment comes first because it is what harvest-now-decrypt-later attacks; signatures
  matter only once a quantum computer exists to forge them.
- *"Measured against the 10 to 20 years that previous cryptographic transitions have taken, these
  deadlines leave little margin."*

Symmetric standards at the **112-bit** security level are disallowed in 2030 too; NIST-approved
symmetric primitives at 128 bits and above (AES-128/192/256, SHA-2, SHA-3) are believed to meet at
least the lowest post-quantum security category.

## What to migrate to

| Use | Standard | Notes |
|---|---|---|
| **Key establishment** | **ML-KEM** (FIPS 203) | The only approved post-quantum public-key scheme. **NIST recommends ML-KEM-768 as the default** — *"a large security margin at a reasonable performance cost."* HQC selected as an alternative, FIPS in development |
| **Digital signatures** | **ML-DSA** (FIPS 204), **SLH-DSA** (FIPS 205) | A FALCON-derived standard is in development; further schemes under evaluation |
| **Firmware and software signing** | **LMS/HSS, XMSS** (SP 800-208) | Stateful hash-based — the signer must never reuse a one-time key, so *"not intended for general use"* |

NIST does not anticipate standardising any further public-key algorithm that is not quantum-resistant.

## Hybrids: a hedge, and a second migration

A hybrid combines a classical and a post-quantum algorithm (or two post-quantum ones on different
mathematical assumptions) so it stays secure if either component holds. NIST's view is balanced
rather than enthusiastic:

- **For:** a hedge against a flaw in a new algorithm or its implementation, and a path where a sector
  still mandates a classical algorithm. A hybrid key-establishment scheme can be FIPS 140-validated as
  long as one input comes from an approved scheme, *"even if other inputs are disallowed."*
- **Against:** *"hybrid solutions add complexity to implementations and architectures, which can
  increase security risks and costs."*
- **Expected life:** *"typically expected to be temporary measures that lead to a second transition"*
  to PQC-only.

So adopting a hybrid commits you to migrating twice. It is still the right first step for most
internet-facing key exchange — the AI-cryptanalysis news is precisely the kind of surprise a hybrid
hedges — but it is a step, not a destination.

## Australia: a stricter line

The Australian Signals Directorate's [*Planning for post-quantum cryptography*](https://www.cyber.gov.au/publication/planning-for-post-quantum-cryptography)
(first published 2022, last updated September 2025) differs from NIST in three concrete ways:

| | NIST IR 8547 (US) | ASD (Australia) |
|---|---|---|
| **End of traditional asymmetric cryptography** | Deprecated after 2030, disallowed after 2035 — earlier for federal high-value systems | **Cease use by the end of 2030** — RSA, DH, ECDH, ECDSA — with no 2030–2035 window |
| **PQ/traditional hybrids** | Accommodated, as a hedge expected to be temporary | *"ASD does not recommend, but does not prohibit"* them: the traditional half becomes obsolete once a quantum computer exists, so *"all organisations should expect to transition to purely post-quantum cryptographic algorithms"* |
| **Quantum key distribution** | — | **Not supported**, citing specialised hardware and concerns about availability and native authentication |

ASD's milestones, one of which falls now:

| By | Milestone |
|---|---|
| **End of 2026** | A refined transition plan, accounting for security goals, risk tolerance, dependencies and the value of the data |
| **End of 2028** | Transition commenced, starting with critical systems, highly sensitive or long-lived data, and systems likely to be slow to update |
| **End of 2030** | Transition complete |
| **After 2030** | Continuous monitoring and validation of the PQC implementation |

The 2030 date *"includes contingencies for disruptive technology breakthroughs"*, and organisations
are told to add contingency of their own for internal delays. Two further points of practice: use
standardised, reputable libraries — *"do not rush ahead of standardised and verified
implementations"* — and expect mild increases in data sizes and computation from the new algorithms.

> **Limits of this section.** ASD's page defers approved algorithms, key sizes and parameters to the
> **Information Security Manual (ISM)**, which was not read for this note; it is reported to approve
> only the highest-strength parameter sets, in contrast to NIST's ML-KEM-768 default, but that is
> unverified here. The page also predates both December 2026 statements — it links NIST IR 8547's
> 2024 draft and says nothing about AI-driven cryptanalysis. Read via a reader proxy; the site
> refuses automated fetch.

## Crypto agility is the actual practice

NIST's closing requirement is not an algorithm:

> Ultimately, ensuring this smooth transition requires building long-term cryptographic agility into
> organizational infrastructure to allow for seamless updates as post-quantum standards evolve.

Three reasons that should outlast this particular migration: the hybrid's second transition; the
alternates still arriving (HQC, a FALCON-derived signature); and the demonstration in December that
assumptions about which mathematics is hard can move faster than a decade-long migration plan.

What agility means in practice, from NIST and the industry responses:

1. **Inventory first.** NIST: *"beginning with cryptographic inventories, migration planning, and
   early deployments."* You cannot migrate what you cannot find — certificates, protocols, libraries,
   hard-coded algorithm choices, and what partners and suppliers use on your behalf. Microsoft
   describes discovery across applications, infrastructure and source code, surfacing findings as code
   scanning alerts; the Linux Foundation's Post-Quantum Cryptography Alliance is working on letting
   algorithms change *"through a configuration update"* rather than code changes. ASD names the
   artefact: a **cryptographic bill of materials (CBOM)** — like an SBOM, capturing the products,
   libraries, algorithms, protocols, parameters, versions and configurations a system relies on, in
   the context they are used. It can start as *"a simple list of critical security functions"*.
   ASD's **LATICE** phases make the whole sequence explicit: **L**ocate, **A**ssess, **T**riage,
   **I**mplement, **C**ommunicate and **E**ducate — with triage weighing whether a system is bespoke
   or commodity, interacts externally, has non-cryptographic protections, and its refresh cadence.
2. **Prioritise by data lifetime and exposure.** *"Systems that protect data with long-term
   confidentiality needs warrant the earliest transitions"* — then internet-facing paths, remote
   access and sensitive data crossing the open internet.
3. **Isolate what cannot move.** *"Systems that cannot support post-quantum cryptography should be
   identified and prioritized for replacement or decommissioning"*; until then, segment, restrict and
   monitor them.
4. **Make algorithm choice a control, not a constant.** An algorithm hard-coded in application logic
   is a migration project; one selected by configuration and enforced centrally is a change. The
   worked example in [FINOS CALM](../../standards/finos-calm.md) — an architecture pattern requiring a
   TLS 1.3 control and failing an agent's change that weakened it — is the same idea as a CI gate.

This is [Reversibility Decays](../architecture/reversibility-decays.md) at the scale of an industry:
the choice of RSA or elliptic curves was a two-way door that, through decades of accumulated
dependencies, locked. Agility is the deliberate maintenance of that door's exit — re-costing it, rather
than discovering it locked when the deadline arrives.

## Relationship to other notes

- [Secure SDLC (DevSecOps)](secure-sdlc.md) — where cryptographic inventory and scanning belong as
  continuous checks rather than a one-off audit.
- [Governing AI in the Cloud](governing-ai-in-the-cloud.md) — the other security note on AI changing
  the threat model; this is the cryptographic instance.
- [Reversibility Decays](../architecture/reversibility-decays.md) — the migration as a locked door, and
  agility as maintained optionality.
- [FINOS CALM](../../standards/finos-calm.md) — algorithm and protocol requirements expressed as
  validated architecture controls.
