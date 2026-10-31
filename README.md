# The Living Solana Protocol Specification

**Status: community draft v0.1. This is not an official Solana Foundation
document, and it is not published or endorsed by the Solana Foundation,
Anza, Jump Crypto, or any validator client team. It is a community draft
offered for review.**

## Why this document exists

Solana has no single document that sets out its protocol rules. They are
spread across years of improvement proposals (SIMDs) and the code of its
validator clients.

This repository is the proposed alternative: **one living Solana protocol
specification**. It is a single, versioned document that sets out what the
protocol *is* — the rules that Mainnet Beta actually enforces today.

The founding rules are simple:

1. **Every change to the protocol becomes a pull request against this
   spec.** A protocol change that is not reflected here has not finished
   landing.
2. **A spec PR is merged only when the change it describes goes live on
   Mainnet Beta.** Not when the SIMD is accepted. Not when the code is
   merged into a client. Not when it activates on testnet or devnet. When
   it is live on Mainnet.
3. **SIMDs remain the proposal and discussion venue.** Proposals are
   debated, designed, and accepted there. This document records activated
   truth.
4. **Where the spec and a client disagree, one of them has a bug.** The
   spec describes Mainnet behaviour as activated. A disagreement is never
   "just documentation" — it is a defect in the spec or in the client, and
   it is tracked down and fixed in whichever one is wrong.

## How to read this spec

- Start with [SPEC.md](SPEC.md), the index and reading guide. The
  normative text lives in the [`spec/`](spec/) directory.
- The key words **MUST**, **MUST NOT**, **SHOULD**, and **MAY** are to be
  interpreted as in RFC 2119. Everything else is explanatory.
- Text marked `TODO` is a known gap. A `TODO` is a promise that the
  section is incomplete, never a licence to guess: where this draft could
  not verify a value against a primary source, it says `TODO` instead of
  inventing one. This applies in particular to activation epochs — see
  [spec/08-protocol-changes.md](spec/08-protocol-changes.md).
- Constants stated in the spec are Mainnet Beta values as activated. If a
  value differs across clusters, the spec says so explicitly.

## Relationship to SIMDs

[SIMDs](https://github.com/solana-foundation/solana-improvement-documents)
are where protocol changes are proposed, discussed, and accepted. A SIMD
explains *why* a change should happen and *what* it should do. This spec
explains *what the protocol is* once changes have activated. Every
normative change recorded here cites the SIMD that proposed it, where one
exists. Some early protocol features predate the SIMD process; those are
cited as pre-SIMD designs.

## Relationship to validator clients

Agave (maintained by Anza) and Firedancer (maintained by Jump Crypto) are
the validator clients that enforce these rules on Mainnet Beta. The spec
is **client-neutral**: it describes protocol behaviour, not the internal
architecture of any client. Client code is evidence for what the protocol
is, and the strongest single source used when drafting — but code is not
the spec, because code also contains bugs, dead paths, and unactivated
features. Unactivated code is not protocol. Only activation makes a rule.

## Governance

Changes to this repository follow [GOVERNANCE.md](GOVERNANCE.md): the
merge rule, the required citations for every change (SIMD, feature gate
key, activation epoch, shipping client versions), versioning, scope, and
the spec-versus-code disagreement rule.

## Current state of this draft

v0.1 is a skeleton with several load-bearing sections written properly:

- Fully drafted: terminology, time (slots and epochs), accounts and
  rent, feature gates and activation, and the governance model.
- Drafted at framing level with explicit TODOs: consensus (Proof of
  History and Tower BFT), and parts of execution.
- The protocol-changes index lists only real, verified-activated changes;
  every activation epoch that could not be verified against a primary
  source is marked `TODO`, deliberately.

See [CHANGELOG.md](CHANGELOG.md) for the v0.1 notes.
