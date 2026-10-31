# Part 4 — Transactions and Messages

A transaction is the only way state changes. This part defines the
transaction and message formats, validity rules, fees, and the compute
budget.

## 4.1 Structure

A **transaction** consists of:

- a vector of **signatures** (64-byte Ed25519 signatures), and
- a **message**.

A **message** consists of:

- a **header** (see §4.2),
- a vector of **account addresses** (the statically loaded account
  keys),
- a **recent blockhash** (§4.4), and
- a vector of **instructions**.

An **instruction** consists of a program ID (given as an index into the
message's account addresses), a vector of account indices, and an opaque
byte string of instruction data whose meaning is defined by the program.

Two message versions exist:

- **Legacy messages** carry no version prefix; all account addresses
  are inline in the message.
- **Version 0 (v0) messages** are prefixed with the version byte `0x80`
  and may additionally load addresses from on-chain **address lookup
  tables** (§4.3). Versioned transactions and address lookup tables
  predate the SIMD process and have been live on Mainnet since October
  2022 (see Part 8).
- A maximum **transaction size** of **1,232 bytes** applies to the
  serialized transaction (sized to fit a single IPv6 packet's payload
  after headers). Transactions larger than this are invalid.
  - Note: a larger transaction format (transaction v1, SIMD-0296 /
    SIMD-0385) has been proposed. It is not part of this spec unless
    and until it activates on Mainnet Beta; see Part 8's pending list.

## 4.2 Account keys, header, and ordering

The message header contains three counts:

- `num_required_signatures` — the number of leading account keys that
  must sign the transaction;
- `num_readonly_signed_accounts` — of those signers, how many are
  read-only;
- `num_readonly_unsigned_accounts` — of the remaining keys, how many
  trailing keys are read-only.

Account keys in a message MUST be ordered: writable signers first
(the first of these is the **fee payer**), then read-only signers, then
writable non-signers, then read-only non-signers. Each address appears
at most once in a message; if an address is required with two privilege
levels, the stronger privilege wins and the address is listed once.

- The **fee payer** is the first account key. It MUST be a writable
  signer, and the transaction fee (§4.5) is debited from it whether or
  not execution succeeds.
- In a v0 message, addresses loaded from lookup tables are appended in
  two further classes — writable loaded addresses, then read-only
  loaded addresses — in the order given by the message's table lookups.
- The total number of account addresses a transaction may lock is
  limited. TODO: state the current limit (historically 64) and whether
  it has been raised by an activated feature; verify against the
  runtime source rather than asserting from memory.

## 4.3 Address lookup tables

An **address lookup table** is an on-chain account, owned by the
Address Lookup Table program
(`AddressLookupTab1e1111111111111111111111111`), holding up to **256**
addresses. A v0 message may reference tables by address and select
addresses from them by index, allowing a transaction to touch far more
accounts than fit in 1,232 bytes inline.

- A table has an **authority** that may extend the table with new
  addresses, freeze it (irreversibly removing the authority), deactivate
  it, and — after a cool-down during which recently-deactivated state
  expires from the slot-hash sysvar — close it and reclaim its
  lamports.
- Addresses newly added to a table become usable by transactions only
  after they are no longer "recent" (they must be old enough to be
  provably in the table for all validators replaying the slot).
  TODO: state the exact activation delay rule for newly extended
  addresses.
- Lookup tables are the only mechanism by which a v0 message loads
  addresses beyond its static keys; lookup results are resolved at
  execution time from the table account's state in the slot being
  executed.

## 4.4 Freshness: recent blockhash and durable nonce

- A message's **recent blockhash** binds the transaction to a recent
  state of the ledger and prevents replay. A transaction is valid only
  while its blockhash remains in the runtime's recent blockhash queue;
  a blockhash ages out after **150 slots** of processing age, after
  which transactions citing it are rejected as expired.
- Signatures are verified against the message including its blockhash,
  so a transaction cannot be replayed in a later fork or epoch once its
  blockhash has aged out and been replaced.
- **Durable nonce.** As an alternative, a transaction may use a
  **nonce account**: a system-owned account holding a stored blockhash
  value and a nonce authority. Such a transaction MUST begin with the
  System Program's *Advance Nonce Account* instruction; execution
  advances the stored nonce, and the transaction's "recent blockhash"
  field must equal the nonce value stored before the advance. This
  allows transactions to be signed offline and submitted at any later
  time, at the cost of managing the nonce account. Each nonce value can
  be used by exactly one transaction, which is what preserves replay
  protection.

## 4.5 Fees

Every transaction pays a fee, debited from the fee payer before
execution and kept (not refunded) even if execution fails.

- **Base fee.** The base fee is **5,000 lamports per signature** in the
  transaction. Of the collected base fees, **50% are burned** and 50%
  are paid to the leader that produced the block (via the fee
  distribution mechanism). TODO: describe the fee-collector account and
  the timing of distribution precisely.
- **Prioritization fee.** A transaction may request a compute-unit
  limit and offer a compute-unit **price** (in micro-lamports per
  compute unit) through the Compute Budget program (§4.6). The
  prioritization fee is
  `ceil(compute_unit_price × compute_unit_limit / 1,000,000)` lamports.
  Since the activation of SIMD-0096 (Part 8), **100% of the
  prioritization fee is paid to the block-producing validator**; before
  that change it was split 50/50 between the validator and a burn.
- Fees are a validity condition: a transaction whose fee payer cannot
  cover the total fee (base plus prioritization) is invalid and is not
  executed.
- Fee behaviour is identical for legacy and v0 transactions.

## 4.6 The compute budget

Execution is metered in **compute units** (CUs). The Compute Budget
program (`ComputeBudget111111111111111111111111111111`) lets a
transaction set its own metering parameters via instructions processed
before the rest of the transaction:

- **Compute-unit limit.** If unset, the default limit is 200,000 CUs
  per (non-builtin) instruction. A transaction may request a specific
  limit with `SetComputeUnitLimit`, up to a maximum of **1,400,000 CUs
  per transaction**. A transaction that exceeds its limit during
  execution fails; consumed fees are still charged.
- **Compute-unit price.** Set with `SetComputeUnitPrice`; used for the
  prioritization fee (§4.5) and for leader-side scheduling priority.
- **Heap.** Programs execute with a heap frame of 32 KiB by default. A
  transaction may request a larger heap with `RequestHeapFrame`, in
  multiples of 1,024 bytes, up to a maximum of 256 KiB. (TODO: verify
  the maximum heap size against the current runtime.)
- **Loaded accounts data size.** A transaction may set a limit on the
  total bytes of account data it loads
  (`SetLoadedAccountsDataSizeLimit`); a default limit applies when
  unset. TODO: state the current default value and the feature that
  introduced it.
- Block-level limits bound the total compute a leader may include in
  one block: the maximum block compute is **60,000,000 CUs**
  (raised from 48,000,000 by SIMD-0207 to 50,000,000 and then by
  SIMD-0256 to 60,000,000 — see Part 8), the maximum vote compute is
  36,000,000 CUs, and the maximum compute charged against a single
  writable account in one block is limited separately.
  TODO: state the current writable-account block limit (the cost-model
  source has carried both 12,000,000 and 24,000,000 in different client
  versions) and the SIMD-0286 status (a further raise to 100,000,000
  block CUs), verifying both before asserting either.

## 4.7 Validity and execution semantics (summary)

A transaction is executed only if it sanitizes and verifies: correct
signature count and validity, a live recent blockhash or a matching
durable nonce, a fee payer able to pay, account key limits respected,
and version supported. Execution is **atomic**: either all instructions
succeed and all state changes commit, or no state change commits (the
fee is still charged). Programs execute under the account-ownership and
privilege rules of Parts 3 and 6; an instruction that violates them
fails the whole transaction.

TODO: expand this section into the full sanitization pipeline
(duplicate-signature detection, signature-count rules for lookup-table
messages, program-ID validity checks) from the runtime source.
