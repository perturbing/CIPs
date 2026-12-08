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

This CIP changes how the keys of a stake pool are authorized so that elliptic-curve public keys stay exposed only briefly, if at all, while they still carry authority. In doing so it gives pools a public key infrastructure in which the cold key can be rotated and the pool transferred, and in which ledger actions are authorized by a credential that can be a script (see [Pool key management](#pool-key-management)):

1. The **cold key** becomes a chain of one-time keys. Every action of a cold key appoints the hash of the key allowed to perform the next action. The pool ID remains the hash of the first cold key at registration.
2. A **pool hot credential**, appointed by the cold key, authorizes all ledger actions of the pool. This extends the hot credential that CIP-0175[^cip-0175] introduces for SPO votes. The cold key itself only appoints operational credentials.
3. **KES** is unchanged.
4. The **VRF key** is replaced by a list of key hashes, one per epoch. Each key is revealed only in the headers of the epoch it is valid for.
5. The **BLS voting key** of CIP-0164[^cip-0164] is replaced by a list of key hashes, one per epoch. Each key is revealed off-chain, together with its proof of possession, shortly before the epoch it is valid for.

### Terminology

- **Pool ID**: the blake2b-224 hash of the cold verification key used to register the pool (`c_0`). The pool ID never changes.
- **Cold key chain**: the sequence of cold keys `c_0, c_1, …` of a pool. Key `c_{n+1}` is appointed by its hash in an action signed by `c_n`.
- **Cold key action**: an operational certificate (OCert) carried in a block header, or a cold key rotation certificate carried in a transaction (see [Rotation via a transaction](#rotation-via-a-transaction)).
- **Hot credential**: a `credential` (key hash or script hash) appointed by the cold key chain to authorize the pool's ledger actions.
- **Activation epoch** `E_act`: the first epoch whose leader-election stake distribution, and Leios committee, is taken from a snapshot containing a given VRF or BLS key list (see [Pool parameters](#pool-parameters)).
- **Key list**: the hashes of `N` per-epoch keys that a pool registers for one key role (VRF or BLS). `N = 32` is a protocol constant.
- **Reveal**: an off-chain message that discloses a pool's BLS key for one epoch, with its proof of possession (see [Per-epoch BLS keys](#per-epoch-bls-keys)).

### Cold key chain

#### State

Consensus (chain-dependent state, next to the OCert counters that Praos keeps today) and the ledger each store, per pool:

| Field | Meaning |
| --- | --- |
| `counter` | Sequence number of the active OCert (the existing OCert counter). |
| `activeOCert` | Hash of the body of the active OCert. |
| `nextColdKeyHash` | Hash of the only cold key that may perform the next cold key action. |

Praos keeps its OCert counters keyed by the hash of `issuer_vkey`, which today equals the pool ID. Under this CIP the consensus state is keyed by `pool_id` instead.

When the hard fork is enacted, every registered pool is initialized with its current OCert counter and `nextColdKeyHash = poolId`, and `activeOCert` is left empty. A pool registered after the hard fork starts with `counter = 0` and `nextColdKeyHash = poolId`. Until its first rotation, a pool's cold key is therefore its original cold key, as it is today.

#### Rotation via the operational certificate

The operational certificate gains two fields covered by the cold-key signature `sigma`, and the header body carries the pool ID explicitly, because after a rotation the pool ID can no longer be derived from `issuer_vkey`. All CDDL diffs in this CIP are against the Dijkstra era CDDL of `cardano-ledger`, which already contains the CIP-0164 changes:

```diff
 header_body =
   [ block_number                   : block_number
   , slot                           : slot
   , prev_hash                      : hash32/ nil
+  , pool_id                        : pool_keyhash
   , issuer_vkey                    : vkey
   , vrf_vkey                       : vrf_vkey
   , vrf_result                     : vrf_cert
   , block_body_size                : uint .size 4
   , block_body_hash                : hash32                           ; merkle triple root
   , operational_cert
   , header_version_info
   , block_body_contains_leios_cert : bool
   , eb_references_announcement     : eb_references_announcement/ nil
   ]

 operational_cert =
   [ hot_vkey           : kes_vkey
   , sequence_number    : sequence_number
   , kes_period         : kes_period
+  , next_cold_key_hash : addr_keyhash
+  , hot_credential     : credential/ nil
   , sigma              : signature
   ]
```

Let `m` be the stored `counter` and `n` the `sequence_number` of the header's OCert. In addition to the existing KES and signature checks, a header is valid only if one of the following holds:

1. **Reuse**: `n = m`, the hash of the OCert body equals `activeOCert`, and `hash(issuer_vkey)` is the key that signed it. The state is unchanged.
2. **Rotation**: `n = m + 1` and `hash(issuer_vkey) = nextColdKeyHash`. The state becomes `counter := n`, `activeOCert := hash(OCert body)` and `nextColdKeyHash := next_cold_key_hash`.

Every new OCert is therefore a rotation. Today an operator can sign a new OCert for the same counter; under this CIP a new KES key always requires a counter increment and a signature by the appointed next cold key. An operator who does not want to rotate the cold key appoints the same key again (`next_cold_key_hash = hash(issuer_vkey)`).

After the first block carrying an OCert signed by `c_n` is adopted, `c_n` can no longer authorize any new OCert. It can only be reused through the exact OCert it already signed. The public key `c_n` stays visible in headers for the lifetime of that OCert, but recovering it gives no authority beyond that OCert.

The ledger also processes the OCert when it applies a block, using the same rules against its own copy of the state. The header's cold key action is applied **before** the transactions of the block body, so a block can rotate the hot credential and contain transactions authorized by the new one. Block production is counted per `pool_id` rather than per `hash(issuer_vkey)`.

#### Rotation via a transaction

A pool that produces no blocks must still be able to rotate. A new certificate performs the same cold key action in a transaction:

```cddl
cold_key_rotation_cert =
  ( 19
  , pool_id            : pool_keyhash
  , sequence_number    : sequence_number
  , next_cold_key_hash : addr_keyhash
  , hot_credential     : credential/ nil
  )
```

Validation, against the ledger's copy of the state:

1. `pool_id` is a registered pool.
2. `sequence_number = counter + 1`.
3. The transaction carries a vkey witness whose key hash equals `nextColdKeyHash`.

The ledger applies the certificate immediately: `counter := sequence_number`, `nextColdKeyHash := next_cold_key_hash`, and the hot credential is updated (see [Hot credential](#hot-credential)). Multiple certificates for the same pool in one transaction are processed in order, each requiring a witness by the key appointed by the previous one.

Certificate tags 0 to 4 and 7 to 18 are in use; 5 and 6 belonged to the retired genesis delegation and MIR certificates and are not reused. This CIP takes the first free tag, 19.

Consensus cannot depend on transaction state when it validates headers ahead of their bodies: headers are validated against the chain-dependent state and a ledger view forecast at most `3k/f` slots ahead, whose stake distribution comes from the stake snapshot. A rotation by transaction therefore reaches the chain-dependent state with the same delay as other pool parameters: the stake snapshot taken at the end of epoch `e` records the ledger's `counter` and `nextColdKeyHash`, and when that snapshot becomes the leader-election distribution at the start of epoch `e + 2`, consensus adopts them if the ledger's `counter` is higher than its own. Until then consensus still accepts an OCert signed by the key the ledger has already consumed. See [Open questions](#open-questions) for the case of two different actions signed by the same cold key.

#### Legacy cold-key witnesses

Today the cold key directly witnesses pool registrations, pool retirements and SPO votes, and under CIP-0175[^cip-0175] also the assignment of a hot credential. Such witnesses remain valid only while `nextColdKeyHash = poolId`, that is, while the pool has not rotated away from its original cold key. Once a pool rotates, the hot credential is the only way to authorize its ledger actions. This keeps existing pools and tooling working until an operator opts in, and makes opting in irreversible.

### Hot credential

This CIP builds on CIP-0175[^cip-0175], which lets a pool's cold key authorize a hot credential for SPO votes. CIP-0175 is motivated by operations: day-to-day voting without bringing the cold key online. Here the hot credential has a further role: it is what lets a cold key act once and never appear on-chain again. This CIP keeps CIP-0175's ledger state (`poolGovHotCreds : Map PoolId Credential`), its SPO voter representation (`StakePoolVoter poolId (Just hotCred)` for a hot vote), its tracking of each vote's source (`Cold` or `Hot`), and its rule that a change of hot credential removes the pool's `Hot` votes on governance actions that can still be ratified. It extends CIP-0175 in three ways:

1. **Appointment.** A cold key action (header or transaction) sets the pool's entry to its `hot_credential`, or removes it when `hot_credential` is `nil`. CIP-0175's `AssignStakePoolHotCredential` certificate is witnessed by the cold key, so it is a legacy cold-key witness and remains available only until the pool's first rotation.
2. **Scope.** The hot credential authorizes all ledger actions of the pool, not only votes:
   - pool re-registration (parameter updates, including the VRF and BLS key lists);
   - pool retirement;
   - SPO governance votes, as in CIP-0175.
3. **Cold votes.** CIP-0175 lets a `Cold` vote override a `Hot` one. After a rotation the cold key can no longer witness a transaction, so a rotated pool votes only through its hot credential. `Cold` votes recorded before the rotation are unaffected.

For a key hash credential, the corresponding vkey witness is required. For a script hash credential, the script must be satisfied, using the existing `Certifying` and `Voting` script purposes. A script hot credential cannot lock a pool out of its ledger actions, for example when a future ledger feature is not visible to the script's Plutus version: the cold key chain can always replace it.

> **Note:** The hot credential is long-lived unless it is replaced. Its exposure is bounded by appointing a fresh credential with every OCert, or by using a script credential that enforces rotation (see [Rationale](#rotating-script-credentials)).

### Per-epoch keys

#### Key lists

VRF and BLS keys are committed in the same way. A pool commits to `N` keys `vk_0, …, vk_{N-1}` by registering their hashes, computed with blake2b-256:

```text
leaf(i) = blake2b-256( role || pool_id || u32(i) || vk_i )
```

Here `role` is one byte, `0x00` for VRF keys and `0x01` for BLS keys, `pool_id` is the 28-byte pool ID and `u32(i)` is the position as a 4-byte big-endian integer.

```cddl
key_list = [32*32 hash32]   ; leaf(0) … leaf(N - 1), N = 32
```

Key `vk_i` is valid only for epoch `E_act + i`. A pool has no valid key for epochs outside `[E_act, E_act + N)`. A key is checked by recomputing its leaf hash for the position derived from the epoch and comparing it with the registered one, so no index or proof travels with the key.

Binding a position to a single key rests on the preimage and collision resistance of blake2b-256 alone. The role, pool ID and position are not needed for that. They make every leaf hash of every pool a distinct target, so an attacker who tries to find another key for someone else's leaf must attack that single hash, and gains nothing from attacking the leaves of all pools at once (see [Rationale](#comparison-with-xmss-and-lms)). The role also keeps a VRF key from being accepted as a BLS key and vice versa.

#### Pool parameters

```diff
 pool_params =
   (   operator       : pool_keyhash
-  ,   vrf_keyhash    : vrf_keyhash
+  ,   vrf_keys       : key_list
-  , ? bls_key        : bls_key/ nil
+  , ? bls_keys       : key_list/ nil
   ,   pledge         : coin
   ,   cost           : coin
   ,   margin         : unit_interval
   ,   reward_account : reward_account
   ,   pool_owners    : set<addr_keyhash>
   ,   relays         : [* relay]
   ,   pool_metadata  : pool_metadata / nil
   )
```

The ledger stores an activation epoch `E_act` for each key list, separately for the VRF and the BLS list. When a registration or update in epoch `e` sets a list different from the pool's current one, the new list's activation epoch is `E_act = e + 2`. A new registration takes effect immediately and an update is staged as future pool parameters; in the Dijkstra era both reach the stake snapshot taken at the end of epoch `e`, because the epoch boundary adopts staged parameters before it takes the snapshot, and that snapshot becomes the leader-election distribution and Leios committee of epoch `e + 2`. (Up to Conway the snapshot was taken before staged parameters were adopted, which delayed an update to `e + 3`.) An update that keeps the same list keeps its activation epoch, so resubmitting a list never makes already revealed keys valid again. The old list remains in effect until the new one activates.

The two-epoch delay is the one that applies to VRF keys today, and it serves the same purpose: a list, and with it every key it commits to, is fixed before the epoch nonces it will be used with are known, so it cannot be ground against them. The individual keys add nothing to this; they only select which committed key is used in which epoch.

An operator must submit a new list no later than epoch `E_act + N - 2` to avoid a gap.

A re-registration that changes only `vrf_keys`, `bls_keys` or both is authorized by the hot credential alone and does not require the pool owners' signatures. This extends the Dijkstra exemption for re-registrations that change only the BLS key: like the BLS key, the key lists are operational keys, and the owners' consent covers the pledge and the other economic parameters, which such a re-registration leaves unchanged.

Operators must use a fresh key at every position of every list. The ledger no longer checks that VRF and BLS keys are unique across pools, as it does today, because it only sees leaf hashes, which include the pool ID and therefore differ between pools even for the same key. It does not need to: a pool can commit to another pool's key only if it knows that key before its own list is fixed, at least one epoch before the key is used, and a fresh key is not public until it is used. A key that is reused, by its owner, across positions or lists is no longer protected by this argument. Freshness is therefore the operator's responsibility and is not checked by the protocol. Checking it would require every node to keep every key ever revealed and compare each new reveal or header against them, a store that grows without bound. The ledger's existing maps of registered VRF and BLS key hashes, which serve today's uniqueness checks, are dropped.

#### VRF

The snapshot that becomes the leader-election stake distribution of epoch `E` records, per pool, the leaf hash `leaf(i)` of its VRF key list for `i = E - E_act`, in place of today's VRF key hash and of the same size. A pool whose list does not cover `E` has no leaf hash recorded and cannot lead in `E`. Header validation recomputes `leaf(i)` from `vrf_vkey` and the header's `pool_id` and compares it with the recorded one, just as it compares the hash of `vrf_vkey` today. The VRF proof is then checked against `vrf_vkey` as today. A header can thus still be validated on its own against the forecast ledger view, without state from earlier headers.

A VRF key is revealed in the first header the pool produces in its epoch and is useless after that epoch ends.

### Per-epoch BLS keys

The BLS key list replaces CIP-0164's `bls_key`. Key `vk_i` of the list is the pool's voting key for epoch `E_act + i` only. It is not published on-chain. The pool discloses it, with its proof of possession, in an off-chain reveal shortly before that epoch, so that it is public for about one epoch instead of for its whole registration.

#### Committee

The Leios committee is selected as in CIP-0164, from the snapshot taken at the start of the epoch before the one it serves. Only the rule that makes a seat keyed changes. For the committee of epoch `E`, a seat is **keyed** if its pool has a BLS key list with `0 ≤ E - E_act < N`, and keyless otherwise. The committee records the leaf hash `leaf(i)` for `i = E - E_act` instead of a key. CIP-0164's registration-age bound (`maxKeyAgeEpochs`) and its proof-of-possession check at registration no longer apply to the list: each key is bound to a single epoch, and its proof of possession is checked when it is revealed.

#### Reveal

```cddl
bls_key_reveal =
  [ pool_id              : pool_keyhash
  , epoch                : epoch
  , bls_pubkey           : bytes .size 96   ; compressed G2 point
  , bls_possession_proof : bytes .size 48   ; compressed G1 point
  ]
```

A reveal is valid if:

1. the pool holds a keyed seat in the committee of `epoch`;
2. `leaf(i)` computed from `bls_pubkey` equals the seat's recorded leaf hash, for `i = epoch - E_act`;
3. `bls_possession_proof` verifies for `bls_pubkey`, as in CIP-0164.

A reveal needs no signature. It is self-authenticating: the leaf hash admits only one key per epoch, and only its owner can produce the proof of possession. Nodes diffuse valid reveals to their peers and verify each one once. A reveal for epoch `E` can only be validated once the committee of `E` is known, at the start of epoch `E - 1`, so it is diffused from then on. A pool should reveal its key shortly before epoch `E` starts, which keeps the key public for about one epoch while giving it time to reach all nodes. This is guidance only: no validity rule depends on when a reveal arrives.

A node that lacks a reveal cannot validate a certificate that depends on it. This risk is confined to the start of an epoch: a node forwards a vote only if it holds the seat's reveal, so once a seat has voted, its reveal is available wherever its vote is. Nodes keep the reveals of past epochs and serve them on request, so that a syncing node obtains them together with the blocks it validates, in the same way that a syncing Peras node obtains the certificates of the chain it catches up on[^cip-0140].

#### Votes and certificates

A node verifies a vote only once it holds a valid reveal for the vote's seat. Votes for seats whose key it does not hold are not forwarded, so a pool that has not revealed in time is, to its peers, a pool that does not vote.

A certificate is verified as in CIP-0164, except that each seat marked in `signers` resolves to the key of that seat's valid reveal. A mark on a keyless seat still makes the certificate invalid. If a node does not hold the reveal for a marked keyed seat, the certificate is neither valid nor invalid yet: like an endorser block whose transactions the node has not received, the block cannot be validated until the node has fetched the missing reveal. A node forwards a block carrying a certificate only once it holds every reveal the certificate depends on, and serves those reveals to its peers. A block producer includes a signer only if it holds and serves that seat's reveal.

The quorum threshold stays a fraction of the total active stake, as in CIP-0164. Stake whose key has not been revealed therefore counts as stake that did not vote: it raises the effective threshold for the others, but it never lowers it. The validity of a certificate thus does not depend on which reveals a node had received when, only on whether it can obtain them.

Peras votes use the Leios voting key, so Peras votes and certificates follow the same rules and use the same reveals.

### Size impact

| Structure | Change |
| --- | --- |
| Block header | `pool_id` (28 B), `next_cold_key_hash` (28 B), `hot_credential` (28 B hash, or `nil`): at most about 92 B more per header, including CBOR overhead. |
| Pool registration | VRF key list (about 1.1 KB) replaces the VRF key hash (32 B). BLS key list (about 1.1 KB) replaces the BLS key and proof of possession (144 B). Registered once per `N` epochs. |
| Ledger state | Up to about 2.2 KB per pool for the two key lists. The stake snapshot and the leader-election distribution record one 32 B leaf hash per pool and role, as today. |
| BLS reveal (off-chain) | About 185 B per keyed seat and epoch: `pool_id` (28 B), epoch, key (96 B), proof of possession (48 B). Each node verifies one proof of possession per keyed seat and epoch. |

A Conway header encodes to about 860 B, most of it the 448 B KES signature, and the Dijkstra header adds up to about 45 B. With this CIP a header grows to about 1,000 B, below the 1,100 B `maxBlockHeaderSize` used on mainnet, so the parameter need not change. Any network-layer limit derived from the header size, such as the reply-size bound of the Leios notification protocol, must still be checked against the new size.

## Rationale: How does this CIP achieve its goals?
<!-- The rationale fleshes out the specification by describing what motivated the design and what led to particular design decisions. It should describe alternate designs considered and related work. The rationale should provide evidence of consensus within the community and discuss significant objections or concerns raised during the discussion.

It must also explain how the proposal affects the backward compatibility of existing solutions when applicable. If the proposal responds to a CPS, the 'Rationale' section should explain how it addresses the CPS, and answer any questions that the CPS poses for potential solutions.
-->

### Hiding the next key

Appointing the *hash* of the next key keeps its public key unpublished until it is used. Once used, the key loses its authority. Under weakened elliptic-curve assumptions, an attacker must recover a key within the short interval between its publication and the adoption of the action that consumes it, instead of having years.

### Why rotate through the OCert

Operators can rotate KES today without anyone else including a transaction: the new OCert travels in their own block header. This CIP keeps that property by making the OCert itself the cold key action, so a pool's cold key chain cannot be censored.

Header validation must not depend on state that transactions change within an epoch, because headers are validated ahead of their bodies using the chain-dependent state and a forecast of the ledger view, at most `3k/f` slots ahead. The ledger view's stake distribution, which carries each pool's VRF key hash, comes from the stake snapshot and only changes at epoch boundaries. The opposite direction is unproblematic: the ledger already reads the issuer from the header when it applies a block, to count blocks made. This is why:

- OCerts take effect immediately in both consensus and the ledger;
- rotations by transaction take effect in the ledger immediately but reach consensus only through the stake distribution snapshot;
- the ledger actions of a pool are authorized by a hot credential, so the cold key needs no further on-chain role.

### Why the cold key is not a script

Every block header carries the operational certificate and the cold key's signature over it, and a header must be validated on its own, without the ledger state that transactions change. A script cold credential would have to travel in every header together with a verification key and a signature for each required signer. Even a native script, which cannot be bricked by future ledger features because it checks only signers and a validity interval, would make a 2-of-3 policy add about 290 bytes to every header, exceeding `maxBlockHeaderSize`, and would require consensus to evaluate scripts during header validation. A Plutus script additionally cannot be evaluated by consensus at all and could be bricked by a future feature its version cannot see. The cold key therefore remains a single Ed25519 key. Multi-party control of it is still possible off-chain, with threshold Ed25519 signing that produces an ordinary signature.

### Per-epoch VRF keys instead of re-registration

VRF keys only matter per epoch, because the leader-election stake distribution is fixed per epoch. Binding each key to one epoch bounds its exposure to that epoch. The key list lets the operator commit to many epochs in one registration rather than re-registering every epoch. Its length `N` is a trade-off between registration frequency and registration size: `N = 32` gives 32 epochs (160 days), comparable to the KES and Leios rotation cadence, for about 1.1 KB per list. The keys are committed before the epoch nonces they will be used with are known, so per-epoch VRF keys give no additional grinding opportunity.

**Why a list instead of a Merkle root.** A Merkle root over the same keys, as MMM uses for KES[^mmm], would shrink the registration to 32 B, but every use of a key would then carry its authentication path: `log2(N)` hashes, 160 B for `N = 32`, in every header and every reveal. Headers must remain verifiable on their own, against the forecast ledger view only, because nodes validate headers on competing forks and ahead of their bodies, so the path cannot be sent once per epoch and remembered. Registering the leaf hashes instead moves this cost from every header to one registration per `N` epochs, and keeps the header below the current `maxBlockHeaderSize`. The ledger view still carries one hash per pool, as today.

#### Comparison with XMSS and LMS

XMSS[^rfc8391] and LMS[^rfc8554] commit to many keys in the same way, except that they publish only the root of a Merkle tree over the leaf hashes, and each use reveals one leaf key with its authentication path. This CIP publishes the leaf hashes themselves (see above). It differs in four further ways:

- **Leaf keys.** XMSS and LMS use one-time hash-based signature keys (WOTS+ and LM-OTS). A VRF requires a unique and pseudorandom output, and Leios requires aggregation; hash-based one-time signatures provide neither. The leaves are therefore EC keys, each used for every VRF evaluation or vote in its epoch.
- **Security goal.** XMSS and LMS are post-quantum signature schemes whose security rests on the hash function alone. Here each leaf is only as strong as its curve, and the list only bounds its exposure: a revealed leaf that is broken can be used until its epoch ends. This is the counterpart of MMM's goal. MMM protects past periods against a later compromise of the secret signing state, by erasing old secrets; these key lists protect future epochs against cryptanalysis of public keys, by not publishing their keys before their epoch.
- **No signer state.** In XMSS and LMS the signer chooses the leaf, carries its index in the signature and must never reuse it, so losing or restoring the signer's counter is catastrophic. Here the verifier derives the leaf from the epoch, and using a leaf key many times within its epoch is intended. The only remaining requirement is to put a fresh key at every position of every list.
- **Same hashing discipline.** Like LMS, which hashes a tree identifier `I` and node number `q` into every node, this CIP hashes the pool ID, the key role and the position into every leaf. This prevents multi-target attacks, in which an attacker attacks the leaves of all pools at once. Without it, an attacker facing about a thousand pools, each with two lists of 32 leaves, would gain a factor of about `2^16` in a second-preimage search, a margin blake2b-256 can afford but need not give away.

XMSS or LMS fits the cold key chain directly: every cold key signs exactly one action, which is the security model of a one-time signature.

### Why BLS keys are revealed per epoch

BLS voting keys are a larger target than any single pool key. A Leios certificate is checked against the aggregate of its signers' public keys, so forging certificates does not require recovering the keys of many pools: it is enough to recover the secret key of one aggregate public key, that of any set of seats that together hold at least the quorum threshold of stake. Under CIP-0164 the keys are public from their registration until they age out, about 21 epochs on mainnet, and an attacker has that long to solve this one discrete logarithm. With per-epoch keys revealed shortly before use, the aggregate is known for about one epoch, and recovering it gives authority over that epoch only.

**Why the reveal is off-chain.** A Leios vote carries only the voter's seat index, and a certificate carries only a bitfield of signers and one aggregate signature, so a node needs the signers' keys from elsewhere. CIP-0164 takes them from the stake snapshot. A key recorded on-chain reaches the snapshot only at the next epoch boundary and is used one epoch later, so the key for epoch `E + 2` would have to be on-chain by the end of epoch `E`, and would be public for about three epochs. Recording keys in the ledger as they first appear would instead make certificate validation depend on ledger state within the epoch, the dependency this CIP avoids for headers. Carrying the key in every certificate would add 96 B per signer and give up the compactness that aggregation buys. An off-chain reveal avoids all three. The leaf hash, already in the snapshot, binds each seat to exactly one key per epoch, so a reveal needs no further authorization, and every node that holds it reaches the same verdict on every certificate. What a node may lack is the reveal itself. That is a question of data availability, of the same kind Leios already accepts for the transactions of an endorser block, which a node must also obtain before it can process the block. Peras similarly relies on votes and certificates diffused off-chain.

**Proof of possession.** A rogue-key attack aggregates a key crafted from other pools' keys, such as `g^x · pk_victim⁻¹`, whose secret key the attacker does not know, so that a signature by the attacker alone verifies as one by the victim and the attacker together. CIP-0164 prevents this by verifying a proof of possession before a key can occupy a seat. A key list cannot carry proofs for the hidden keys it commits to, and proving possession of committed but hidden keys would need zero-knowledge proofs, which this CIP avoids. It does not need to: a key is aggregated only after it is revealed, and it is revealed together with its proof of possession, which every node checks. The commitment adds a second barrier. The key lists for epoch `E` are fixed in the snapshot taken at the start of epoch `E - 1`, before honest pools reveal their keys for `E`, so an attacker cannot choose a key relative to them. The proof of possession remains required, because a key could become public earlier by other means, for example when an operator reuses it, and because checking it costs only one proof per seat and epoch.

**No deadline and a fixed quorum base.** Leios and Peras are optimistic: a seat that does not vote, for whatever reason, only costs liveness. This CIP treats an unrevealed key the same way. A deadline for reveals cannot be part of a validity rule, because nodes receive a reveal at different times and would disagree near the boundary. Excluding unrevealed stake from the quorum base would have the same problem, and would also let an attacker who delays honest reveals lower the stake needed for a certificate. Keeping the threshold a fraction of the total active stake makes a missing reveal at worst a missing vote.

### Rotation, recovery and transfer

Because the pool ID no longer depends on the current cold key, a cold key action can hand control of a pool to any key, including one held by someone else. This gives pools three capabilities they lack today:

- **Recovery.** An operator who suspects that the current cold key is compromised appoints a new one, together with a new hot credential, and keeps the pool ID, its delegations and its history.
- **Transfer.** An operator hands a pool over by appointing, as the next cold key and hot credential, keys supplied by the new operator. The new operator should check on-chain that `nextColdKeyHash` is the key they supplied, and then immediately perform a cold key action of their own. That action raises the OCert counter, which invalidates every OCert of the previous operator, and replaces the hot credential, which drops any votes cast through it. The new hot credential can then update the reward account, owners and other parameters by re-registration, with the signatures of any new owners as today. The previous operator still holds the secret keys behind the current VRF and BLS key lists, so the new operator must also register new lists. Until they activate, two epochs later, the previous operator can still cast the pool's Leios and Peras votes. VRF keys alone cannot produce blocks without a valid OCert.
- **Separation of duties.** The cold key only appoints credentials and can stay offline between rotations, while the hot credential handles routine ledger actions. A script hot credential allows multi-signature, threshold or time-locked control of these actions, and the cold key chain can always replace it.

### KES is unchanged

KES already reveals a fresh Ed25519 key for each 36-hour period. The remaining exposure of KES is the cold-key signature on the OCert, which the cold key chain addresses.

### Rotating script credentials

A Plutus script credential can enforce rotation without ledger support: the script stores the hash of the currently authorized key in its datum and requires every spend to appoint the next one. Using such a script as the pool hot credential bounds the exposure of the hot key in the same way the cold key chain does. The same pattern applies to other long-lived credentials, such as DRep, constitutional committee and stake credentials. Those are out of scope for this CIP.

### Backward compatibility

- The pool ID is unchanged, so delegation, rewards and every reference to a pool keep working.
- Existing pools keep their cold key until they rotate, and legacy cold-key witnesses remain valid until then.
- The header, OCert and pool parameters change, so this CIP requires a hard fork.
- The BLS key list replaces CIP-0164's `bls_key`, and certificate verification resolves keys from reveals rather than from the snapshot. This CIP therefore amends CIP-0164 and must be enacted with it or after it.
- This CIP builds on CIP-0175 and amends it only for pools that have rotated their cold key: they can no longer use CIP-0175's certificate or cast `Cold` votes (votes witnessed by the cold key), because their cold key no longer witnesses transactions. They keep voting through their hot credential, as CIP-0175 `Hot` votes. For pools that never rotate, CIP-0175 applies unchanged.

### Quantum adversaries

This CIP is **not** quantum secure, and does not claim to be. A quantum computer running Shor's algorithm recovers any elliptic-curve secret key from its public key. What this CIP changes is how long each public key is both public and useful. Against a quantum adversary it therefore only *delays* attacks: it protects consensus as long as recovering a key takes longer than that key's exposure window, and gives no protection once recovery is faster.

The hash functions are affected far less. Grover's algorithm reduces a preimage search over an `n`-bit hash from about `2^n` to about `2^(n/2)` evaluations, so on paper blake2b-224 key hashes keep about 112 bits and blake2b-256 leaf hashes about 128 bits. These figures are a lower bound on the cost of an attack, not an estimate of it. Grover's algorithm is one long serial computation: splitting it across `k` quantum computers shortens each run by only a factor of `√k`, so the total work grows with the parallelism needed to finish in reasonable time. Under realistic limits on circuit depth, a Grover search costs far more than `2^(n/2)`, which is why NIST places AES-128 in its lowest post-quantum security category and why symmetric keys and hashes of this size need not be doubled[^128-bits]. Keys that are still hidden behind a hash (the next cold key, future VRF and BLS leaves) therefore remain safe against any quantum adversary until they are revealed, and public keys cannot be collected now to be broken later.

| Key | Public and useful for | What a recovered key gives | Assessment |
| --- | --- | --- | --- |
| **BLS (Leios/Peras)** | About one epoch (5 days) | Forged Leios and Peras certificates. It suffices to recover the secret key of one aggregate public key of seats holding at least the quorum threshold, so one quantum computation per epoch. Forged Peras certificates break fast settlement. | Weakest point. |
| **Hot credential** | Unbounded, unless rotated | Re-registration of the pool's VRF and BLS key lists: two epochs later the attacker votes with the pool's stake and blocks its block production, until the cold key chain replaces the hot credential. | Weak if long-lived. A script credential can enforce rotation (see [Rotating script credentials](#rotating-script-credentials)), and because it can be a Plutus script, it can in principle verify a post-quantum signature, such as a hash-based one, without any change to the ledger. |
| **VRF** | Up to one epoch | The pool's leader schedule, enabling targeted denial of service, and its VRF proofs. Producing blocks also requires the KES key. | Medium. |
| **KES leaf** | About 36 to 72 hours: Sum KES signatures carry both bottom-level Ed25519 keys, so the next period's key is public one period early | Forged headers in that period; together with the VRF key, competing blocks for the pool. | Medium. One recovery per pool. |
| **Cold key** | From the appearance of the rotation until it is settled: seconds in the mempool on the transaction path, until the block is sufficiently buried on the header path | A race against the rotation: front-running the transaction, or a fork carrying a competing rotation, which also needs the pool's VRF and KES keys. | Fairly strong. Requires a very fast recovery. |
| **History** | Forever | Long-range forks with recovered historical keys, limited only by the Genesis density rule. | No protection (see [Limitations](#limitations)). |

Against a quantum adversary that needs weeks per key, this CIP keeps consensus secure, which the current design does not: today's cold and VRF keys are public for years. Against one that needs hours to days per key, BLS keys fall first, followed by KES and VRF keys pool by pool. Against one that needs minutes, only keys still hidden behind a hash survive. Closing these gaps requires post-quantum primitives for aggregation, VRF and KES, and protecting history requires post-quantum signatures on the chain itself, for example hash-based one-time cold keys and stake-signed post-quantum checkpoints. Both are out of scope for this CIP.

### Limitations

- Historical keys remain on-chain. A recovered past cold key can still sign an alternative OCert on a fork from before it was consumed. This CIP does not address long-range attacks.
- **Peras is affected far more than Leios.** Both use the same BLS keys, and a key remains public after its epoch ends, so an attacker has unlimited time to recover the keys of past epochs. A Leios certificate only endorses the transactions of an endorser block and carries no weight in chain selection, so a forged past Leios certificate helps only on a fork that already wins chain selection by other means. A Peras certificate, in contrast, boosts the weight of the chain that contains its block[^cip-0140]. An attacker who recovers the secret key of one aggregate public key of a quorum in a past epoch can forge certificates for every round of that epoch, boost the blocks of a fork of their own, built for example from the blocks of their own pools, and make it heavier than the honest chain. Online nodes are protected by not rolling back more than `k` blocks, but syncing nodes cannot tell whether a certificate existed at the time it claims. Peras therefore assumes that certificates cannot be forged retroactively, at any point in the future. Per-epoch keys cannot provide this: they bound how long a key is useful going forward, not how long it remains useful for rewriting history. Under weakened elliptic-curve assumptions, this CIP cannot make Peras secure. That would require certificates that remain unforgeable after their epoch, or checkpoints that syncing nodes trust.
- The hot credential is as long-lived as the operator chooses to make it.
- A pool that never rotates gains no protection.

### Open questions

- **Equivocation by the same cold key.** If `c_n` signs both an OCert and a rotation certificate with the same sequence number but different contents, consensus and the ledger can temporarily disagree. A deterministic rule is needed; one option is that the transaction path prevails when both reach the same counter.
- **Rotation by transaction of a pool that produces blocks.** After a rotation by transaction in epoch `e`, the ledger's `counter` is one ahead of consensus until epoch `e + 2`. During that time no OCert satisfies both: consensus requires a signature by the consumed key, and the ledger rejects the pool's active OCert because its counter is no longer current. A pool that rotates by transaction can therefore not produce valid blocks for up to two epochs, and a header signed by an attacker who recovered the consumed key passes header validation and is only rejected when its body is applied. Either the ledger must keep accepting OCerts against the state that consensus will adopt, or rotations by transaction must be restricted.
- **Ledger copy of the OCert counter at the hard fork.** The ledger has no OCert counters today; since Babbage they live only in the Praos chain-dependent state, which the ledger's era translation cannot read. The ledger copy must be initialized some other way, for example from the first OCert of each pool that the ledger processes.
- **Binding the OCert to the pool.** The OCert signature does not cover `pool_id`; the header binds it only through the KES signature. If two pools appoint the same next cold key, an OCert signed for one can be presented for the other. Including `pool_id` in the signed OCert body would rule this out.
- **Reveal diffusion.** Whether reveals travel in a new mini-protocol or in an extension of the Leios vote diffusion, and whether a vote should carry its seat's reveal the first time the seat votes in an epoch, is open.
- **Long-range attacks.** Quantify the stake held by pools with unchanged cold and VRF keys (see the TODO in the Motivation).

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
[^rfc8391]: [RFC 8391: XMSS: eXtended Merkle Signature Scheme](https://www.rfc-editor.org/rfc/rfc8391.html).
[^rfc8554]: [RFC 8554: Leighton-Micali Hash-Based Signatures](https://www.rfc-editor.org/rfc/rfc8554.html).
[^mmm]: [MMM: Composition and Efficiency Tradeoffs for Forward-Secure Digital Signatures](https://eprint.iacr.org/2001/034).
[^cip-0140]: [CIP-0140: Ouroboros Peras - Faster Settlement](https://cips.cardano.org/cip/CIP-0140).
[^cip-0164]: [CIP-0164: Ouroboros Linear Leios](https://cips.cardano.org/cip/CIP-0164).
[^cip-0175]: [CIP-0175: Stake Pool Hot Credentials](https://github.com/cardano-foundation/CIPs/tree/master/CIP-0175).
[^cardano-key-pairs]: Cardano Developer Portal, [Cardano key pairs](https://developers.cardano.org/docs/operate-a-stake-pool/basics/cardano-key-pairs/).
[^shelley-genesis]: cardano-node, [mainnet Shelley genesis parameters](https://github.com/IntersectMBO/cardano-node/blob/master/configuration/cardano/mainnet-shelley-genesis.json).
[^leios-committee]: Cardano Blueprint, [Leios key registration and committee selection](https://cardano-scaling.github.io/cardano-blueprint/consensus/leios-committee.html).
[^ouroboros-genesis]: [Ouroboros Genesis: Composable Proof-of-Stake Blockchains with Dynamic Availability](https://eprint.iacr.org/2018/378).
[^128-bits]: Filippo Valsorda, [Quantum Computers Are Not a Threat to 128-bit Symmetric Keys](https://words.filippo.io/128-bits/).

## Copyright
<!-- The CIP must be explicitly licensed under acceptable copyright terms. Uncomment the license you wish to use (delete the other one) and ensure it matches the License field in the header.

If AI/LLMs were used in the creation of the copyright text, the author may choose to include a disclaimer to describe their application within the proposal.
-->

<!-- This CIP is licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/legalcode). -->
<!-- This CIP is licensed under [Apache-2.0](http://www.apache.org/licenses/LICENSE-2.0). -->
