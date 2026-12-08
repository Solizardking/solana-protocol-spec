# Part 8 — Protocol Changes Index

The record of activated protocol changes. Under the merge rule
(GOVERNANCE.md §1), a change belongs here only once it is live on
Mainnet Beta, with its SIMD, feature gate key, activation epoch, and
shipping client versions cited.

**Verification discipline.** In this v0.1 draft, every row below names a
change whose *activation* (not merely acceptance) was verified against
at least one source independent of this document: the SIMD index's
status records, client source code, or multiple independent reports.
Activation **epochs** are stated only where verified against chain
state or a primary tracker; in v0.1 no row's epoch met that bar, so
epochs are marked `TODO` rather than estimated. Closing those TODOs by
reading the feature accounts' `activated_at` slots is the index's
first maintenance task.

## 8.1 Activated changes (seed rows)

| # | Change | SIMD | Feature gate key | Activation epoch (Mainnet) | First shipped in | Spec sections |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Versioned (v0) transactions and address lookup tables | Pre-SIMD design (no SIMD number) | Not feature-gated as a single gate (runtime capability shipped by version) — TODO: confirm whether a gate applied | TODO (live since October 2022) | Solana v1.14 (October 2022) | Part 4 §§4.1, 4.3 |
| 2 | Timely vote credits: vote credits weighted by vote latency | [SIMD-0033](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0033-timely-vote-credits.md) | `tvcF6b1TRz353zKuhBjinZkKzjmihXmBAHJdjNYw1sQ` (one of the two gates implementing the feature; second key TODO) | TODO (activated; approved by validator vote April 2024 with 98.4% YES) | TODO | Part 5 §5.3 |
| 3 | Full priority fee to validators: 100% of prioritization fees to the block producer (previously 50% burned) | SIMD-0096 | TODO | TODO (reported activated February 2025) | TODO | Part 4 §4.5 |
| 4 | Block compute limit 48M → 50M CUs | SIMD-0207 | TODO | TODO | TODO | Part 4 §4.6 |
| 5 | Block compute limit 50M → 60M CUs | SIMD-0256 | TODO | TODO (status "Activated" in the SIMD index; `MAX_BLOCK_UNITS = 60,000,000` in current client cost-model source) | TODO | Part 4 §4.6 |

## 8.2 Known changes not yet recorded (verification pending)

The following are real proposals or changes that this draft is aware of
but has **not** verified as activated on Mainnet Beta from a primary
source. They are therefore **not part of the spec**. Each moves into
§8.1 — with the spec sections amended in the same PR — only when its
activation is verified:

- **SIMD-0326 — Alpenglow** (Votor + Rotor consensus, replacing PoH and
  Tower BFT). Approved by stake-weighted vote (September 2025, reported
  98.27% in favour). An independent client project reports it active
  from epoch 1064 (2026-10-21); that is a secondary source, so the
  activation is still unverified here. It determines whether Part 5
  stands or is replaced. Highest priority verification item.
- **SIMD-0286 — block compute limit to 100M CUs.** Client source
  carries the 100,000,000 constant and a "upon activation of SIMD-0286"
  path; one secondary source reports activation on 2026-07-29. Verify
  against the feature-gate tracker before recording.
- **SIMD-0525 — staged slot-time reductions** (400 ms toward 200 ms in
  four steps). Reported pending on Mainnet in Anza's feature-gate
  tracker as of August 2026. Affects Part 2 §2.1 and Part 5 timing.
- **SIMD-0437 — staged rent reductions** (five gates reducing the
  rent-exemption constant). Reported inactive on Mainnet as of August
  2026. Affects Part 3 §3.5.
- **SIMD-0296 / SIMD-0385 — larger transactions / transaction v1**
  (up to 4,096-byte transactions in a new format). Reported as staged
  behind feature gates in the Agave 4.2 cycle. Affects Part 4 §4.1.
- **SIMD-0185 — vote account v4** and **SIMD-0123 — block revenue
  distribution / priority-fee sharing.** Both feature-gated in recent
  client cycles; activation states and epochs to be verified. Affect
  Parts 5–6 and Part 4 §4.5 respectively.
- **SIMD-0359 — Poseidon syscall input-length enforcement.** A
  behaviour-tightening syscall change behind a feature gate
  (`poUdAqRXXsNmfqAZ6UqpjbeYgwBygbfQLEvWSqVhSnb`); rollout in progress
  in late 2025 reporting. Affects Part 6 §6.3.
- **CPI account-info limit increase (64 → 255).** Recorded as activated
  in the SIMD index; SIMD number and gate key to be identified, then
  moved to §8.1. Affects Part 6 §6.4.

## 8.3 How this index grows

One row per merged change PR, appended in activation-epoch order once
epochs are known (until then, in verification order). Rows are never
edited to change history: if a change is superseded, the superseding
change gets its own row and the old row gains a "superseded by" note.
