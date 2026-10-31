# Changelog

Releases of the specification, tagged per GOVERNANCE.md §3. Each entry
records which activated protocol changes were folded in. The initial
draft below records the document's own creation; it is not a protocol
change.

## v0.1 — initial draft (untagged)

Date: 2026-10-31. Baseline activation epoch: TODO (to be pinned before
tagging, per GOVERNANCE.md §3).

- Initial skeleton of the living specification: README, governance
  (merge rule, required citations, versioning, disagreement rule,
  scope), index, and eight spec parts.
- Fully drafted parts: terminology and notation; time (slots, epochs,
  leader schedule); accounts, ownership, and rent; feature gates and
  activation.
- Framing-level parts with explicit TODOs: consensus (Proof of History,
  Tower BFT, finality — including a flagged TODO to confirm the
  activation status of Alpenglow, SIMD-0326, which if live replaces
  this part); execution (SVM, loaders, syscalls, native programs —
  several program-ID and cost tables left as TODO rather than
  asserted).
- Protocol-changes index seeded with five verified-activated changes
  (versioned transactions and address lookup tables; SIMD-0033 timely
  vote credits; SIMD-0096 full priority fee to validators; SIMD-0207
  and SIMD-0256 block compute-limit increases). Activation epochs are
  marked TODO wherever they could not be verified against a primary
  source; no epoch has been estimated or inferred from dates.
- Known fast-moving areas deliberately left as TODO rather than
  described from secondary reporting: the SIMD-0525 slot-time
  reductions, the SIMD-0437 rent reductions, transaction v1
  (SIMD-0296 / SIMD-0385), and the SIMD-0286 block-limit increase to
  100M compute units. Each enters the spec only when its Mainnet
  activation is verified, per the merge rule.
