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
This CIP examines how a potential weakening of elliptic-curve cryptography could affect Cardano’s security and outlines a possible path to hardening the network. The work attempts to not introduce novel PQC cryptography as these primitives are not battle-tested, have implementation risk and loads of unknown engineering overhead due to large signatures. Moreover, some functionality that Cardano consensus relies on, such as VRFs and key-evolving signatures (KES), does not yet have efficient, well-established post-quantum versions.

> [!IMPORTANT]
> **This CIP does not make Cardano secure against a quantum adversary.** An adversary able to run Shor's algorithm breaks every elliptic-curve key the moment it is revealed, and all keys in this CIP are eventually revealed. The CIP only shortens and delays the exposure of keys, which raises the cost for a classical adversary that weakens elliptic-curve cryptography. It offers no protection for history already on chain. See [Quantum adversaries](#quantum-adversaries).

The same changes also improve the public key infrastructure of stake pools. A pool's cold key can be rotated without changing the pool ID, which makes a pool recoverable after a suspected compromise and transferable to another operator. Day-to-day ledger actions move from the cold key to a hot credential, extending CIP-0175, which can be a key or a script.

## Motivation: Why is this CIP necessary?

The security of modern public key elliptic-curve cryptography is rooted in the assumption that certain mathematical problems are computationally hard to solve. More explicitly, recovering a secret key from its public key is theoretically possible, but the resources required by the best known attacks make it practically infeasible. This security depends on the gap between the work an attacker must perform and the computational resources available to them.

The size of this gap is commonly expressed in **bits of security**. A security level of $s$ bits represents an estimated attack cost on the order of $2^s$ operations. For elliptic curves, generic attacks such as Pollard’s rho require work proportional to the square root of the subgroup order. Consequently, a subgroup of approximately $2^{256}$ elements provides roughly 128 bits of security. Each additional bit of security approximately doubles the required work.[^nist-sp800-57]

Cardano uses Ed25519 signatures[^rfc8032] and an elliptic-curve verifiable random function (VRF) built over the curve **edwards25519**. This curve is a twisted Edwards form of Curve25519, with the same underlying discrete-logarithm difficulty. The Ed25519 signature scheme is commonly described as targeting approximately 128 bits of classical security.[^safecurves] Cardano’s Praos VRF implementation[^praos-vrf03] and its batch-compatible implementation[^praos-vrf13] also use the curve edwards25519. Although signatures and VRFs serve different purposes, both therefore depend on the hardness of the discrete-logarithm problem on the same curve.

> **Note:** The KES scheme used by Cardano follows the MMM[^mmm] construction over Ed25519. So the above conclusion also holds for KES. Leios[^cip-0164], in contrast, introduces BLS voting keys over the pairing-friendly curve **BLS12-381**, whose security rests on different hardness assumptions than edwards25519.

These security estimates depend on the attacks known to us. Improvements in cryptanalysis could reduce the effective bits of security without changing the keys themselves. For example, a reduction from 128 to 100 bits would reduce the estimated attack work by a factor of $2^{28}$, or approximately 268 million. Improvements in hardware can separately reduce the time and financial cost of performing that work. A problem that is infeasible under one set of assumptions may therefore become feasible under another.

The consequences also depend on how long a key remains valid. A public key that remains authorized for many years gives an attacker a correspondingly long period in which to attempt recovery and exploit the result. This motivates considering **key lifetime** alongside **cryptographic strength**. More frequent key rotation does not increase the underlying curve’s bits of security, but, where attacks still require substantial time, it can reduce the opportunity to exploit a recovered key. This CIP aims to strengthen Cardano’s consensus under reduced elliptic-curve security assumptions by addressing that period of exposure.

### Consensus keys and authority

A stake pool's cold key anchors its identity and authorizes its operational credentials.[^cardano-key-pairs] KES, VRF, and BLS keys fulfill separate operational roles and are generated independently. The hierarchy below describes authorization relationships rather than cryptographic key derivation.

| Authority level | Key | Purpose | Authorization mechanism | Private-key storage |
| --- | --- | --- | --- | --- |
| Pool authority | **Cold** | Establishes pool identity and authorizes pool registration, updates, retirement, and operational certificates. The pool ID is derived from its public key. | Root of the pool's authority. | Offline. |
| Operational | **KES** | Signs block headers on behalf of the pool. | An operational certificate signed by the cold key authorizes the KES verification key. | Online block producer. |
| Operational | **VRF** | Produces proofs of slot-leader eligibility and contributes to the consensus randomness calculation. | The VRF public-key hash is included in the pool registration authorized by the cold key. | Online block producer. |
| Operational | **BLS — Leios/Peras** | Signs votes concerning endorser blocks and boosts. Multiple votes can be aggregated into a Leios/Peras certificate. | Under the Leios design[^cip-0164], the public key and proof of possession are included in the pool registration authorized by the cold key. | Online voting node. |

The cold key therefore has a broader scope of authority than any individual operational key. Recovering it could allow an attacker to authorize replacement KES credentials or submit malicious pool-parameter updates, subject to the applicable ledger and consensus rules.

### Key lifetimes and rotation

For this analysis, three mechanisms must be distinguished:

- **Evolution:** advancing a KES signing state while retaining the same verification key.
- **Replacement:** generating a fresh key pair and authorizing its use.
- **Expiry:** a protocol rule that stops accepting a credential for new activity after a defined period.

Replacing a key only bounds its authorization lifetime if the previous key also ceases to be accepted.

| Key or mechanism | Rotation or evolution period | Expiry and replacement behavior | Relevance under weakened cryptography |
| --- | --- | --- | --- |
| **Cold key** | No scheduled rotation or protocol-enforced key expiry. May remain in use for the pool's lifetime. | Changing the cold key changes the pool ID; ordinary operational-key rotation does not replace it. | A long-lived target with authority to authorize new operational credentials. Offline storage protects against key theft, but does not prevent recovery from an exposed public key. |
| **VRF key** | No protocol-enforced periodic rotation. | Can be replaced through a pool-registration update, subject to stake-snapshot activation rules. | A key retained for years provides a long attack window. Recovery exposes the pool's leader schedule and enables production of its VRF proofs; block production still requires valid signing credentials. |
| **KES signing state** | Evolves every **36 hours** under mainnet parameters. | Evolution updates the secret signing state without replacing the verification key or operational certificate. | Provides forward security against later secret-state compromise, assuming secure erasure and the security of the underlying primitives. This is not automatically a 36-hour limit on public-key cryptanalysis. |
| **KES key pair and operational certificate** | Replaced before the operational certificate's validity window ends: **62 KES periods**, approximately **93 days**, under mainnet parameters. | A fresh KES key pair requires a new operational certificate signed by the cold key. | Bounds the operational credential's validity for new blocks. Its protection remains dependent on the cold-key authorization and the KES construction. |
| **BLS voting key** | CIP-0164[^cip-0164] targets replacement on a cadence comparable to KES replacement, approximately **93 days** (rounded to ~90 days in CIP-0164). | The Leios blueprint[^leios-committee] derives a registration-age limit of **21 epochs**, equivalent to **105 days** with mainnet epoch lengths, counted from registration and including the activation delay (see the note below). | Bounds voting-key authorization if expiry is enforced and a fresh key is installed. Re-registering the same key does not reset its age, and would not reset the cryptanalytic work already performed against it either. |

The KES figures follow the mainnet Shelley genesis parameters[^shelley-genesis]: `slotsPerKESPeriod = 129600`, `slotLength = 1`, and `maxKESEvolutions = 62`. The 93-day window is measured from the operational certificate's starting KES period, rather than from the moment the operator installs it.

> **Note:** The KES and BLS limits differ because they are enforced in different units. An operational certificate is valid for a fixed number of slots (`slotsPerKESPeriod × maxKESEvolutions`), so its lifetime is a fixed duration of about 93 days, checked during block-header validation. A BLS voting key, in contrast, only matters per epoch: the Leios committee of an epoch, including its keys, is selected from the stake snapshot taken at the start of the previous epoch, the same snapshot that becomes the leader-election stake distribution, so a key can only become active, and be honored, in whole epochs. The Leios blueprint[^leios-committee] therefore bounds the key's registration age in epochs, derived from the KES lifetime rather than set as a separate parameter:
>
> `maxKeyAgeEpochs = ceil(slotsPerKESPeriod × maxKESEvolutions / epochLength) + 2`
>
> With `epochLength = 432000` slots (5 days), the ceiling rounds the 93-day KES lifetime up to 19 epochs (95 days), and the `+ 2` covers the delay between registration and the stake snapshot in which the key becomes active. On mainnet this gives **21 epochs (105 days)** counted from the epoch in which the registration takes effect, of which at most about 19 to 20 epochs can be used for voting. A pool that has not registered a new key by then keeps its committee seat but can no longer witness a certificate.

### Limits of rotation

The relevant exposure window begins when an attacker can obtain the public material needed for an attack and ends when the recovered credential can no longer authorize the activity being targeted. This window can include publication before activation, activation delays, and overlap between old and new credentials. Rotation shortens this window for operational keys, but cannot compensate for a compromised cold key, which authorizes the replacements.

Rotation also does not protect history. Historical public keys remain on-chain after replacement or expiry, and recovering them would allow an attacker to forge blocks in the past. In particular, KES forward security[^mmm] protects against later compromise of the secret signing state, not against recovering keys from public material: an attacker who recovers a pool's cold key can sign a fresh operational certificate for any past KES period, and, together with the pool's recovered VRF key, produce valid blocks for slots the pool led.

> **Note:** Forging an alternative history is nevertheless significantly harder than recovering a single key. Online nodes do not roll back more than `k` blocks. Syncing nodes following Ouroboros Genesis[^ouroboros-genesis] prefer the chain that is denser in the slots immediately after the fork point, and under Peras certificates add weight that requires a stake-weighted quorum of votes. To win either comparison, an attacker must recover the keys of pools that together held a substantial share of the stake at the fork point, rather than the keys of a single pool. This bar is not out of reach, however. A cold key cannot be rotated without changing the pool ID, so many pools have kept the same cold key since they were registered. With roughly a thousand active pools, a group of long-lived pools has held a significant share of the stake for long periods, and recovering their cold and VRF keys could be enough to mount a long-range attack from a fork point within that period.
>
> **TODO:** Quantify this attack: for historical fork points, determine the minimum set of long-lived pools (unchanged cold and VRF keys) whose combined stake suffices to out-compete the honest chain under the Genesis density rule and, prospectively.

### Pool key management

Independently of the strength of the curve, the way pools manage their keys has shortcomings of its own:

- **The cold key does everything.** It signs operational certificates, registrations, parameter updates, retirements and governance votes. A key that is meant to stay offline must therefore be brought into use for routine operations. CIP-0175[^cip-0175] addresses this for votes only.
- **The cold key cannot be replaced.** The pool ID is the hash of the cold key, so an operator who suspects that the key is compromised, or who loses it, can only register a new pool and ask every delegator to move. For the same reason a pool cannot be handed over to another operator without handing over its secret key.
- **The cold key cannot be a script.** Multi-signature, threshold or time-locked control of a pool, which is available for stake credentials, DReps and the constitutional committee, is not available for pools.

This CIP addresses the first two, with the hot credential and the cold key chain. It does not address the third: the cold key signs the operational certificate carried in every block header, so it must remain an ordinary key (see [Why the cold key is not a script](#why-the-cold-key-is-not-a-script)).

## Specification
<!-- The technical specification should describe the proposed improvement in sufficient technical detail. In particular, it should provide enough information that an implementation can be performed solely on the basis of the design in the CIP. This is necessary to facilitate multiple, interoperable implementations. This must include how the CIP should be versioned, if not covered under an optional Versioning main heading. If a proposal defines structure of on-chain data it must include a CDDL schema in its specification.-->

## Rationale: How does this CIP achieve its goals?
<!-- The rationale fleshes out the specification by describing what motivated the design and what led to particular design decisions. It should describe alternate designs considered and related work. The rationale should provide evidence of consensus within the community and discuss significant objections or concerns raised during the discussion.

It must also explain how the proposal affects the backward compatibility of existing solutions when applicable. If the proposal responds to a CPS, the 'Rationale' section should explain how it addresses the CPS, and answer any questions that the CPS poses for potential solutions.
-->

### Why the cold key is not a script

Every block header carries the operational certificate and the cold key's signature over it, and a header must be validated on its own, without the ledger state that transactions change. A script cold credential would have to travel in every header together with a verification key and a signature for each required signer. Even a native script, which cannot be bricked by future ledger features because it checks only signers and a validity interval, would make a 2-of-3 policy add about 290 bytes to every header, exceeding `maxBlockHeaderSize`, and would require consensus to evaluate scripts during header validation. A Plutus script additionally cannot be evaluated by consensus at all and could be bricked by a future feature its version cannot see. The cold key therefore remains a single Ed25519 key. Multi-party control of it is still possible off-chain, with threshold Ed25519 signing that produces an ordinary signature.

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
[^cip-0175]: [CIP-0175: Stake Pool Hot Credentials](https://github.com/cardano-foundation/CIPs/tree/master/CIP-0175).
[^cardano-key-pairs]: Cardano Developer Portal, [Cardano key pairs](https://developers.cardano.org/docs/operate-a-stake-pool/basics/cardano-key-pairs/).
[^shelley-genesis]: cardano-node, [mainnet Shelley genesis parameters](https://github.com/IntersectMBO/cardano-node/blob/master/configuration/cardano/mainnet-shelley-genesis.json).
[^leios-committee]: Cardano Blueprint, [Leios key registration and committee selection](https://cardano-scaling.github.io/cardano-blueprint/consensus/leios-committee.html).
[^ouroboros-genesis]: [Ouroboros Genesis: Composable Proof-of-Stake Blockchains with Dynamic Availability](https://eprint.iacr.org/2018/378).

## Copyright
<!-- The CIP must be explicitly licensed under acceptable copyright terms. Uncomment the license you wish to use (delete the other one) and ensure it matches the License field in the header.

If AI/LLMs were used in the creation of the copyright text, the author may choose to include a disclaimer to describe their application within the proposal.
-->

<!-- This CIP is licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/legalcode). -->
<!-- This CIP is licensed under [Apache-2.0](http://www.apache.org/licenses/LICENSE-2.0). -->
