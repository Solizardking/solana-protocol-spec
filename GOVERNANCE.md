# Governance of the Living Solana Protocol Specification

This document defines how the specification changes. It is part of the
specification's founding contract: the merge rule below is the whole
reason the document can be trusted as a record of the live protocol.

## 1. The merge rule

> **Every change to the protocol becomes a pull request against this
> spec, and a spec PR is merged only when the change it describes goes
> live on Mainnet Beta.**

Concretely:

- One protocol change = one spec PR. Unrelated changes MUST NOT be
  bundled into a single PR.
- A PR MAY be opened at any time — while the SIMD is in discussion, while
  the client code is in review, while the feature is activating on
  testnet. Opening early is encouraged: the PR is where the exact
  normative wording gets reviewed.
- A PR MUST NOT be merged before the change is activated on Mainnet
  Beta. SIMD acceptance does not trigger a merge. A client release does
  not trigger a merge. Testnet or devnet activation does not trigger a
  merge. **Mainnet activation is the only trigger.**
- If a change activates in a modified form (parameters adjusted during
  rollout), the PR MUST be updated to describe the change as activated,
  not as originally proposed. The spec records what went live.
- If a change is abandoned, its PR is closed, not merged. Abandoned
  changes are not part of the protocol and MUST NOT appear in the spec,
  except where a historical note is needed to explain current behaviour.

## 2. Required citations

Every spec PR that records a protocol change MUST cite all of the
following. A PR missing any item is not mergeable, even after activation.

- **SIMD**: the SIMD number and a link to the merged proposal in the
  solana-improvement-documents repository, where one exists. Changes
  that predate the SIMD process MUST say so explicitly.
- **Feature gate key**: the base58 public key of the feature gate that
  controls the change, where the change is feature-gated. Changes that
  are not feature-gated (for example, changes that shipped before the
  feature-gate mechanism or that activate by client version alone) MUST
  state that explicitly — "not feature-gated" is a required answer, not
  an omission.
- **Activation epoch**: the Mainnet Beta epoch at whose boundary the
  change took effect, together with the `activated_at` slot recorded in
  the feature account where one exists. This value MUST be read from
  chain state or the client feature-gate trackers, never estimated from
  dates.
- **Client versions**: the versions of each Mainnet validator client
  that shipped the change in an activated-capable form (for example,
  "Agave 2.1.x", "Firedancer 0.x"). If only one client had shipped the
  change at activation time, the PR MUST say so.

These citations are recorded in two places: the PR description (using the
checklist in §6) and the protocol-changes index
([spec/08-protocol-changes.md](spec/08-protocol-changes.md)).

## 3. Versioning

The spec is versioned by what it covers, not by when it was edited.

- Each merged spec release is tagged. A tag has the form
  `spec-vMAJOR.MINOR-epochNNNN`, where `NNNN` is the greatest Mainnet
  Beta activation epoch whose changes are fully incorporated in the
  release.
- `MAJOR` increments when the document's structure or normative
  conventions change (for example, a reorganisation of sections).
  `MINOR` increments for each release that folds in newly activated
  protocol changes under the existing structure.
- Between releases, `main` may run ahead of the latest tag only by
  editorial (non-normative) changes. Normative text merges only via the
  merge rule in §1, so `main` never describes an unactivated protocol.
- Every release updates [CHANGELOG.md](CHANGELOG.md) with the changes
  folded in, their SIMDs, and their activation epochs.
- TODO: pin the baseline epoch for v0.1 (the greatest activation epoch
  fully incorporated by the initial draft) before tagging v0.1. Until
  then the draft is untagged.

## 4. Spec versus code: the disagreement rule

Where the spec and a client disagree, **one of them has a bug**. The
spec describes Mainnet behaviour as activated; it is not a wish list and
clients are not obliged to conform to text that misdescribes the live
network.

When a disagreement is found:

1. Establish the ground truth from Mainnet behaviour: the activated
   feature set, chain state, and the behaviour of the stake-supermajority
   of validators.
2. If the spec misdescribes activated behaviour, fix the spec with a PR.
   A spec bug fix is an editorial correction of the record; it does not
   require a protocol change, a SIMD, or an activation, and the PR MUST
   say it is a correction and cite the evidence.
3. If a client misimplements the activated protocol, the defect belongs
   to that client's own issue tracker and release process. The spec does
   not change to match a client bug. Until the client is fixed, a known
   divergence MAY be noted in the spec as an informative remark, clearly
   marked non-normative.
4. During a live network incident, operational reality wins: validators
   follow the behaviour that keeps the cluster in consensus, and the
   record is reconciled afterwards under steps 2–3. The spec never
   instructs anyone to break consensus to match its text.

## 5. Scope

### In scope

- **Consensus**: slots, forks, voting, lockouts, finality, and the rules
  by which validators agree on the ledger.
- **Execution**: the Solana Virtual Machine, transaction processing,
  scheduling, compute metering, syscalls, and cross-program invocation.
- **State**: accounts, ownership rules, rent, sysvars, and the state
  transition function at the level of observable behaviour.
- **Transactions**: transaction and message formats, signatures, fees,
  and validity rules.
- **Native programs**: the built-in programs and precompiles that ship
  with the protocol, and the feature-gate program itself.
- **Feature activation**: the feature-gate mechanism and the record of
  activated changes.

### Out of scope (noted, not specified)

- **RPC APIs.** The JSON-RPC interface is a client and service surface,
  not a protocol rule. RPC behaviour is documented by its providers.
- **Wallet standards.** Wallet-adapter interfaces, signing UX, and
  wallet discovery are application-layer standards, not protocol.
- **Individual on-chain programs.** Programs deployed to the network
  (including core ecosystem programs such as the SPL Token program) are
  users of the protocol, not part of it. Only native (built-in) programs
  are in scope.
- **Networking internals.** Gossip, Turbine block propagation, and
  transaction forwarding are specified only where they change observable
  protocol behaviour (for example, finality timing); their wire formats
  and peer protocols are out of scope for v0.1. TODO: revisit whether
  block propagation belongs in a later version.
- **Economics policy.** Inflation parameters and fee policy are recorded
  where they are protocol rules (for example, the fee split), but the
  rationale and policy debate live in the SIMDs, not here.

## 6. PR template checklist

Every spec PR MUST complete this checklist in its description (also
available as the repository's pull request template):

- [ ] This PR describes exactly one protocol change (or is marked as an
      editorial correction under §4).
- [ ] SIMD number and link: ______ (or "pre-SIMD change").
- [ ] Feature gate key: ______ (or "not feature-gated").
- [ ] Mainnet activation epoch: ______ (`activated_at` slot: ______).
- [ ] Evidence of activation: link to the feature account / feature-gate
      tracker entry / release notes relied upon.
- [ ] Client versions that shipped the change: Agave ______, Firedancer
      ______ (or "not shipped by this client at activation").
- [ ] The normative text describes the change **as activated**, including
      any parameter adjustments made during rollout.
- [ ] The protocol-changes index (spec/08) is updated in this PR.
- [ ] CHANGELOG.md is updated in this PR.
- [ ] No other section's normative meaning is changed by this PR.

## 7. Maintainers

TODO: name the initial editor group and the review quorum (proposed: two
editor approvals, at least one from a reviewer who verified the
activation evidence against chain state). Until this section is filled
in, this repository is a community draft and merges are by the
repository owner.
