# Part 7 — Feature Gates and Activation

This part is the heartbeat of the specification. It defines how the
protocol changes: how a rule can exist in client code without being a
rule of the protocol, and the exact moment it becomes one. The
governance of this document (GOVERNANCE.md) is built on the mechanism
defined here.

## 7.1 Definitions

- A **feature** is a named, individually activatable protocol change:
  a change to validity rules, execution semantics, limits, fee
  behaviour, state formats, or consensus behaviour.
- A **feature gate** is the on-chain switch for a feature. Each feature
  has a **feature ID**: a public key (address) that identifies it in
  client code and on-chain.
- A feature is in exactly one of these states **per cluster**:
  - *Proposed* — a SIMD exists (or, for pre-SIMD work, a design exists)
    but no shipped client implements it.
  - *Implemented (inactive)* — at least one client release contains the
    change, guarded so that behaviour is unchanged while the gate is
    inactive.
  - *Activated* — the gate has been switched on for the cluster, and
    the change is part of the protocol from the activation epoch
    (§7.3).
- Only Mainnet Beta activation makes a feature part of this
  specification. Testnet and devnet activations are rehearsals.

## 7.2 The feature account

- Each feature gate has a corresponding **feature account** at the
  feature ID address, owned by the **Feature Gate Program**
  (`Feature111111111111111111111111111111111111`).
- The account's data is a `Feature` structure containing a single
  field: `activated_at`, of type `Option<Slot>`:
  - `None` — the feature is implemented at most, not activated;
  - `Some(slot)` — the feature was activated, and `slot` is the slot at
    which the activation was recorded.
- The serialized form is 9 bytes (one option-tag byte followed by the
  little-endian `u64` slot when present). TODO: confirm the serialized
  layout against the feature program source before v0.2.
- The feature account is created (funded to rent exemption) before
  activation, by the party coordinating the rollout; its mere existence
  does not activate anything. Activation is the act of writing
  `activated_at = Some(current_slot)`.
- There is **no un-activation**. Once `activated_at` is set it is never
  cleared. Reversing an activated feature is itself a new protocol
  change, requiring its own SIMD, feature gate, and activation.

## 7.3 Activation semantics

- Activation takes effect at an **epoch boundary**. The feature set of
  an epoch — the set of features whose behaviour applies to every slot
  of that epoch — is determined from the features whose `activated_at`
  slot falls in an **earlier** epoch. A feature activated during epoch
  `E` is therefore live for all slots of epoch `E + 1` and later, and
  for no slot of epoch `E` or earlier.
  - This snapshot rule is what makes activation safe: every validator
    replaying any slot of an epoch applies exactly the same rules,
    regardless of when during the previous epoch the activation
    transaction landed.
  - TODO: a small number of features in client history have been
    defined to apply at slot granularity rather than epoch granularity.
    Enumerate any such exceptions explicitly here; the default rule is
    epoch-boundary application.
- Activation is ordered and recorded on-chain, so the full history of
  what the protocol was at any past epoch is recoverable from chain
  state: for any epoch, the applicable feature set is derivable from
  the feature accounts' `activated_at` values.
- The **activation epoch** of a feature — the first epoch in which its
  behaviour applies — is the value this specification records in Part 8
  and that every spec PR MUST cite (GOVERNANCE.md §2).

## 7.4 The rollout process

The conventional path of a feature to Mainnet activation:

1. **Proposal.** A SIMD describes the change (or the change predates
   the SIMD process). Governance-significant changes may additionally
   go through a stake-weighted validator signalling vote; the vote is
   advisory — activation, not the vote, is what changes the protocol.
2. **Implementation.** Client teams implement the change behind the
   feature gate: code paths check the feature set, and while the gate
   is inactive the old behaviour is preserved bit-for-bit. A
   consensus-critical feature MUST be implemented by every client that
   holds meaningful stake before Mainnet activation, because after
   activation any client lacking the feature will follow different
   rules and fall out of consensus.
3. **Testnet activation.** The gate is activated on testnet and the
   behaviour is exercised, typically for several epochs.
4. **Devnet activation.** The gate is activated on devnet for
   application and tooling compatibility testing.
5. **Adoption threshold.** Mainnet activation is coordinated once a
   supermajority of Mainnet stake runs client versions that implement
   the feature, so that the cluster applies the new rule uniformly from
   the activation epoch.
6. **Mainnet activation.** The activation transaction sets
   `activated_at` during some epoch `E`; the change is protocol from
   epoch `E + 1`.
7. **Spec merge.** A PR recording the change — SIMD, feature gate key,
   activation epoch, shipping client versions — is merged into this
   specification (GOVERNANCE.md §1). Before this step the change is
   live but unrecorded; after it, the record is complete.

Deviations happen (emergency fixes, features activated to resolve
incidents). A deviation does not change the recording rule: whatever
activated is what gets written down, with the deviation noted.

## 7.5 Feature cleanup

- Client code accumulates gates. After a feature has been active long
  enough that no supported client version can replay current epochs
  without it, the gate check is typically removed and the behaviour
  becomes unconditional ("feature cleanup").
- Cleanup is a client-side simplification, **not** a protocol change:
  the behaviour does not change, so cleanup requires no SIMD, no new
  gate, and no spec PR. The spec text already describes the behaviour.
- TODO: record, per change in Part 8, the client versions in which the
  gate was cleaned up, as informative metadata (useful when replaying
  very old epochs is required, e.g. for archival nodes).

## 7.6 Worked example (shape of a complete record)

A fully recorded change in Part 8 looks like this (values shown as
placeholders — real rows must use verified values only):

| Field | Value |
| --- | --- |
| Change | One-line description of the behavioural change |
| SIMD | SIMD-NNNN, linked |
| Feature gate key | base58 feature ID |
| `activated_at` slot | integer slot |
| Activation epoch | integer epoch (first epoch the behaviour applies) |
| Client versions | Agave x.y.z / Firedancer a.b.c that shipped it |
| Spec section | the part(s) of this spec the change amended |

Any row in Part 8 that cannot yet fill a field shows `TODO` in that
field. A `TODO` in Part 8 is a defect in the record, and closing it —
by reading the value from chain state or the feature-gate tracker — is
always welcome as an editorial PR under GOVERNANCE.md §4.
