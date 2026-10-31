# Part 1 — Terminology and Notation

## 1.1 Core terms

- **Account.** The unit of state. An account holds lamports and data and
  is owned by exactly one program. See Part 3.
- **Address.** The 32-byte public key that identifies an account,
  conventionally written in base58. An account's address is often called
  its public key or pubkey.
- **Block.** The set of entries and transactions a leader produces for a
  slot, together with the votes that later confirm it. A slot may have
  no block (a *skipped slot*) if the leader fails to produce one.
- **Blockhash.** A hash from the recent blockhash queue used by
  transactions to bind themselves to a recent state of the ledger (see
  Part 4). Despite the name, a "recent blockhash" is a Proof of History
  hash sampled from a recent slot.
- **Client.** A validator implementation. The Mainnet Beta clients are
  Agave and Firedancer. The spec is written against protocol behaviour,
  not against either client.
- **Cluster.** A set of validators running the same protocol against a
  shared genesis. Mainnet Beta is the production cluster; testnet and
  devnet are testing clusters. This spec describes Mainnet Beta only.
- **Compute unit (CU).** The unit in which execution cost is metered.
  Instructions consume compute units; transactions and blocks have
  compute-unit budgets and limits (see Parts 4 and 6).
- **Cross-program invocation (CPI).** A call from one program into
  another during execution, carrying a subset of the caller's accounts
  and (for signed CPIs) its signer privileges.
- **Epoch.** A fixed span of 432,000 consecutive slots. Stakes, leader
  schedules, rewards, and feature activations are organised by epoch.
  See Part 2.
- **Feature gate.** An on-chain switch, identified by a public key, that
  keeps a protocol change inactive until it is activated at an epoch
  boundary. See Part 7.
- **Lamport.** The smallest unit of SOL. 1 SOL = 1,000,000,000 lamports.
  Balances are integers of lamports; there is no fractional lamport.
- **Leader.** The validator scheduled to produce blocks for a slot (in
  practice, for a run of consecutive slots). See Part 2.
- **Native program.** A program built into the validator itself rather
  than deployed on-chain; identified by a well-known program ID. See
  Part 6.
- **Program.** Code that owns accounts and processes instructions. A
  program is itself an account marked executable, or a native program.
- **Program-derived address (PDA).** An address derived from a program
  ID and a set of seed bytes such that no private key exists for it; the
  owning program can "sign" for it during CPI. See Part 6.
- **SIMD.** A Solana Improvement Document: the proposal and discussion
  record for a protocol change. SIMDs propose; this spec records what
  activated.
- **Slot.** The basic unit of time: the interval in which one leader is
  expected to produce one block. Target slot duration is 400 ms (see
  Part 2 and its TODO regarding staged slot-time reductions).
- **Stake.** SOL delegated to a validator's vote account, determining
  its weight in the leader schedule and in consensus voting.
- **Sysvar.** A special read-only account maintained by the runtime that
  exposes cluster state (clock, rent parameters, epoch schedule, recent
  slot hashes, and others) to programs.
- **Transaction.** A signed set of instructions executed atomically: all
  of its instructions succeed, or none of its state changes apply (fees
  are still charged). See Part 4.
- **Vote.** A validator's signed statement, recorded on-chain by its
  vote account, that a slot (and its ancestors) is on the fork the
  validator considers canonical. Votes carry lockouts; see Part 5.

## 1.2 Confirmation and finality terms

- **Processed.** A transaction has been executed by the node reporting
  it. No cluster-wide agreement is implied.
- **Optimistically confirmed.** A block has been voted for by validators
  holding at least two-thirds of active stake, but the finality
  condition of Part 5 has not yet been met. Optimistically confirmed
  blocks are not expected to be rolled back, but rollback is not yet
  impossible by the lockout rules.
- **Finalized (rooted).** A slot has become a *root*: the lockout rules
  of Tower BFT make it impossible for any validator following the
  protocol to roll it back. Finalized state is permanent.
- These are protocol states, not RPC commitment labels; RPC terminology
  is out of scope (see GOVERNANCE.md §5) and may not map one-to-one.

## 1.3 Notation

- `u8`, `u16`, `u32`, `u64`, `i64` denote unsigned/signed integers of the
  given width. Multi-byte integers in account data and protocol
  structures are little-endian unless a section states otherwise.
- Variable-length counts in transaction messages use **shortvec**
  (compact-u16) encoding: a little-endian base-128 encoding in which
  each byte carries 7 payload bits and the high bit signals
  continuation, encoding values 0–65535 in at most 3 bytes.
- `A || B` denotes byte concatenation. `SHA-256(x)` is the SHA-256 hash.
- "Rent-exempt minimum" for an account means the balance at or above
  which the account owes no rent (Part 3).
- Slots, epochs, and lamports are always integers. Epoch `E` contains
  slots `[E * 432000, (E + 1) * 432000)`.
- `TODO` marks content that is known to be missing or unverified in this
  draft. A TODO is normative about the draft, not about the protocol:
  it means "not yet specified here", never "unspecified behaviour".

TODO: add a symbol table for the consensus part (stake weights, lockout
exponents) once Part 5 is written out in full.
