---
CIP: "?"
Title: Hardening consensus against weakened EC cryptography
Category: Ledger
Status: Proposed
Authors:
    - Thomas Vellekoop <thomas.vellekoop@iohk.io>
Implementors: []
Discussions:
    - Original PR: https://github.com/cardano-foundation/CIPs/pull/?
Created: 2026-12-05
License: CC-BY-4.0
---

## Abstract
<!-- A short (\~200 word) description of the proposed solution and the technical issue being addressed. -->
This CIP examines how a potential weakening of elliptic-curve cryptography could affect Cardano’s security and outlines a possible path to hardening the network. The work attempts to not introduce novel PQC cryptograpy as these primitives are not battle-tested, have implementation risk and loads of unknown engineering overhead due large signatures.

## Motivation: Why is this CIP necessary?

The security of modern public key elliptic-curve cryptography is rooted in the assumption that certain mathematical problems are computationally hard to solve. More explicitly, recovering a secret key from its public key is theoretically possible, but the resources required by the best known attacks make it practically infeasible. This security depends on the gap between the work an attacker must perform and the computational resources available to them.

The size of this gap is commonly expressed in **bits of security**. A security level of $s$ bits represents an estimated attack cost on the order of $2^s$ operations. For elliptic curves, generic attacks such as Pollard’s rho require work proportional to the square root of the subgroup order. Consequently, a subgroup of approximately $2^{256}$ elements provides roughly 128 bits of security. Each additional bit of security approximately doubles the required work.[^nist-sp800-57]

Cardano uses Ed25519 signatures[^rfc8032] and an elliptic-curve verifiable random function (VRF) built over the curve **edwards25519**. This curve is a twisted Edwards form of Curve25519, with the same underlying discrete-logarithm difficulty. The Ed25519 signature scheme is commonly described as targeting approximately 128 bits of classical security.[^safecurves] Cardano’s Praos VRF implementation[^praos-vrf03] and its batch-compatible implementation[^praos-vrf13] also use the curve edwards25519. Although signatures and VRFs serve different purposes, both therefore depend on the hardness of the discrete-logarithm problem on the same curve.

> **Note:** The KES scheme used by Cardano follows the MMM[^mmm] construction over Ed25519. So the above conclusion also holds for KES. Leios[^cip-0164], in contrast, introduces BLS voting keys over the pairing-friendly curve **BLS12-381**, whose security rests on different hardness assumptions than edwards25519.

These security estimates depend on the attacks known to us. Improvements in cryptanalysis could reduce the effective bits of security without changing the keys themselves. For example, a reduction from 128 to 100 bits would reduce the estimated attack work by a factor of $2^{28}$, or approximately 268 million. Improvements in hardware can separately reduce the time and financial cost of performing that work. A problem that is infeasible under one set of assumptions may therefore become feasible under another.

The consequences also depend on how long a key remains valid. A public key that remains authorized for many years gives an attacker a correspondingly long period in which to attempt recovery and exploit the result. This motivates considering **key lifetime** alongside **cryptographic strength**. More frequent key rotation does not increase the underlying curve’s bits of security, but, where attacks still require substantial time, it can reduce the opportunity to exploit a recovered key. This CIP aims to strengthen Cardano’s consensus under reduced elliptic-curve security assumptions by addressing that period of exposure.

## Specification
<!-- The technical specification should describe the proposed improvement in sufficient technical detail. In particular, it should provide enough information that an implementation can be performed solely on the basis of the design in the CIP. This is necessary to facilitate multiple, interoperable implementations. This must include how the CIP should be versioned, if not covered under an optional Versioning main heading. If a proposal defines structure of on-chain data it must include a CDDL schema in its specification.-->

## Rationale: How does this CIP achieve its goals?
<!-- The rationale fleshes out the specification by describing what motivated the design and what led to particular design decisions. It should describe alternate designs considered and related work. The rationale should provide evidence of consensus within the community and discuss significant objections or concerns raised during the discussion.

It must also explain how the proposal affects the backward compatibility of existing solutions when applicable. If the proposal responds to a CPS, the 'Rationale' section should explain how it addresses the CPS, and answer any questions that the CPS poses for potential solutions.
-->

## Path to Active

### Acceptance Criteria
<!-- Describes what are the acceptance criteria whereby a proposal becomes 'Active' -->

<!-- For core categories (Ledger, Plutus, Network, Consensus) the following SHOULD be included:
- [ ] Implementation present within block producing nodes used by 80%+ of stake
-->

### Implementation Plan
<!-- A plan to meet those criteria or `N/A` if an implementation plan is not applicable. -->

<!--
OPTIONAL SECTIONS (see CIP-0001 > Document > Structure table for details):
These may appear here, between 'Path to Active' and 'Copyright', in any order
and at author/editor discretion. To use one, add it as an H2 below.

## Versioning            — if versioning is not addressed in Specification
## References            — external documents, prior art, related CIPs/CPSs
## Appendices            — supplementary material
## Acknowledgements      — contributors and discussion participants

Note: 'Open Questions' is a CPS-only section. Unresolved design questions in a
CIP belong in the Rationale section, e.g. as an '### Open Questions' subsection.
-->

## References

[^nist-sp800-57]: NIST, [SP 800-57 Part 1 Rev. 5: Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf).
[^rfc8032]: [RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA)](https://www.rfc-editor.org/rfc/rfc8032.html).
[^safecurves]: [SafeCurves: Rho](https://safecurves.cr.yp.to/rho.html).
[^praos-vrf03]: cardano-base, [Praos VRF implementation (`vrf03/prove.c`)](https://github.com/IntersectMBO/cardano-base/blob/master/cardano-crypto-praos/cbits/vrf03/prove.c).
[^praos-vrf13]: cardano-base, [batch-compatible Praos VRF implementation (`vrf13_batchcompat/prove.c`)](https://github.com/IntersectMBO/cardano-base/blob/master/cardano-crypto-praos/cbits/vrf13_batchcompat/prove.c).
[^mmm]: [MMM: Composition and Efficiency Tradeoffs for Forward-Secure Digital Signatures](https://eprint.iacr.org/2001/034).
[^cip-0164]: [CIP-0164: Ouroboros Linear Leios](https://cips.cardano.org/cip/CIP-0164).

## Copyright
<!-- The CIP must be explicitly licensed under acceptable copyright terms. Uncomment the license you wish to use (delete the other one) and ensure it matches the License field in the header.

If AI/LLMs were used in the creation of the copyright text, the author may choose to include a disclaimer to describe their application within the proposal.
-->

<!-- This CIP is licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/legalcode). -->
<!-- This CIP is licensed under [Apache-2.0](http://www.apache.org/licenses/LICENSE-2.0). -->
