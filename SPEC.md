# The Solana Protocol Specification — Index

This file is the front door to the normative specification. The rules
themselves live in the [`spec/`](spec/) directory, one file per part.
Read this page first.

## Status

Community draft v0.1. Not an official Solana Foundation document. See
[README.md](README.md) for the founding idea and status, and
[GOVERNANCE.md](GOVERNANCE.md) for how this document changes (in short:
only when Mainnet Beta does).

## Conventions

- **Normative language.** MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are
  used as in RFC 2119. Text without those keywords is explanatory.
- **Ground truth.** Statements in these files describe Mainnet Beta as
  activated. Where a statement could not be verified against a primary
  source (the SIMD text, client source, or chain state) it is followed
  by `TODO` rather than asserted.
- **TODO markers.** A `TODO` marks a known gap: a missing table, an
  unverified constant, a section awaiting a primary source. TODOs are
  part of the draft's honesty contract and are removed only by filling
  them with verified content.
- **Numbers.** Byte counts are in bytes, time in slots unless stated,
  and currency in lamports (1 SOL = 1,000,000,000 lamports) unless
  stated.

## Contents

| Part | File | Contents | Draft state |
| --- | --- | --- | --- |
| 1 | [spec/01-terminology.md](spec/01-terminology.md) | Terminology and notation | Drafted |
| 2 | [spec/02-time.md](spec/02-time.md) | Slots, epochs, leader schedule | Drafted |
| 3 | [spec/03-accounts.md](spec/03-accounts.md) | Accounts, ownership, rent | Drafted |
| 4 | [spec/04-transactions.md](spec/04-transactions.md) | Transactions, messages, fees, compute budget | Drafted; some limits TODO |
| 5 | [spec/05-consensus.md](spec/05-consensus.md) | Proof of History, Tower BFT, finality | Framing; details TODO |
| 6 | [spec/06-execution.md](spec/06-execution.md) | The SVM, loaders, syscalls, native programs | Framing; tables TODO |
| 7 | [spec/07-feature-gates.md](spec/07-feature-gates.md) | Feature gates and activation | Drafted |
| 8 | [spec/08-protocol-changes.md](spec/08-protocol-changes.md) | Index of activated protocol changes | Drafted; epochs TODO where unverified |

## How a rule gets here

1. A change is proposed and accepted as a SIMD.
2. Clients implement it behind a feature gate (or as a versioned
   behaviour change), inactive on Mainnet.
3. The feature activates on testnet, then devnet, then — at an epoch
   boundary — on Mainnet Beta.
4. Only then does a PR describing the change merge here, with the SIMD,
   the feature gate key, the activation epoch, and the shipping client
   versions cited (see GOVERNANCE.md §2).

If you are looking for a rule and cannot find it, either it has not
activated on Mainnet (check the SIMD), or this draft has a gap (the
section's TODOs are the first place to look).
