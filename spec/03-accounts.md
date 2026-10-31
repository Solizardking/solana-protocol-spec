# Part 3 — Accounts, Ownership, and Rent

All protocol state lives in accounts. This part defines the account
model: what an account is, who may change it, and how storage is paid
for.

## 3.1 The account

An **account** is identified by a 32-byte **address** (a public key,
written in base58) and consists of:

| Field | Type | Meaning |
| --- | --- | --- |
| `lamports` | `u64` | Balance in lamports. |
| `data` | byte array | Opaque data whose interpretation is defined by the owner program. |
| `owner` | address | The program that owns this account. |
| `executable` | boolean | True if the account contains a program (or is a program's data account under a loader that says so); executable accounts cannot be used as data accounts. |
| `rent_epoch` | `u64` | The epoch at which rent is next due for this account (see §3.5; its role has narrowed as rent collection changed — TODO: state the current semantics precisely). |

Rules that apply to every account:

- An address with no account is equivalent to an account with zero
  lamports, empty data, owner = System Program, and `executable` false.
  Such accounts are not stored.
- Only the account's **owner program** may modify the account's data or
  debit its lamports during execution. Any program may credit lamports
  to any account. The runtime enforces this; a program cannot write an
  account it does not own, whatever the transaction asks.
- An account's owner may be changed only by its current owner (in
  practice, by the System Program when creating and assigning accounts,
  or by the owner program itself where it exposes such an operation).
- The maximum size of an account's data is **10 MiB**
  (10 × 1024 × 1024 bytes). During a single instruction, an account's
  data may grow by at most **10,240 bytes** (the realloc limit); a
  program that must grow an account further must do so across
  instructions. TODO: confirm both constants against the current runtime
  source and cite the feature state of the realloc limit.
- Accounts are versioned by the slot in which they were last modified;
  TODO: specify the accounts-database and snapshot semantics, or mark
  them implementation detail and out of scope.

## 3.2 System-owned accounts and defaults

- The **System Program** (program ID
  `11111111111111111111111111111111`) owns all ordinary user accounts.
  A system-owned account with empty data is a plain lamport balance —
  what users call a "wallet".
- The System Program creates accounts, allocates data space, assigns
  ownership to other programs, and transfers lamports between
  system-owned accounts.
- A newly created account MUST be funded to at least the rent-exempt
  minimum for its size (§3.5) unless it is created in a state the
  protocol permits to be rent-paying — in current Mainnet behaviour,
  creation below the rent-exempt threshold is rejected for most paths.
  TODO: state exactly which creation paths permit rent-paying accounts
  today.

## 3.3 Executable accounts and program accounts

- An account with `executable` true holds program code (native programs
  excepted, Part 6). Under the upgradeable BPF loader, the executable
  program account is a small header pointing at a separate
  program-data account that holds the code; see Part 6.
- Executable accounts' lamports and ownership are managed by their
  loader. Programs do not execute from writable state: program accounts
  are loaded read-only for execution.

## 3.4 Keys and signatures

- Ordinary addresses are Ed25519 public keys; control of an account as
  a signer is proven by an Ed25519 signature from the corresponding
  private key.
- Not all addresses have a private key: program-derived addresses
  (Part 6) are constructed to lie off the Ed25519 curve, so no private
  key can exist for them.
- Address creation is permissionless: any 32-byte value is a potential
  address; an account comes into existence when it is first funded.

## 3.5 Rent

Rent is the protocol's charge for storing account data in the state
that every validator must maintain.

- **Rate.** Rent is charged at **3,480 lamports per byte per year**,
  applied to the account's total stored size, which is its data length
  plus a fixed **128-byte** per-account storage overhead.
- **Rent exemption.** An account is **rent-exempt** if its balance is
  at least two years of rent for its size:
  `minimum_balance = (data_len + 128) × 3480 × 2` lamports
  — equivalently, `(data_len + 128) × 6,960` lamports. Rent-exempt
  accounts owe no rent. In current Mainnet behaviour the overwhelming
  majority of accounts are rent-exempt, and rent-exemption is the
  normal state of a funded account.
  - TODO: a five-step reduction of the rent constant has been proposed
    (SIMD-0437) and was reported as not yet activated on Mainnet Beta
    in the most recent primary-source reporting available to this
    draft. Verify against the feature-gate tracker; if any step has
    activated, the constant above changes and the activating PR must
    update this section.
- **Rent-paying accounts.** An account below the exemption threshold
  owes rent proportional to its size. Rent is collected by the runtime
  when the account is accessed for writing, and collected rent is
  distributed partly to validators and partly burned. TODO: specify the
  current collection trigger, the exact distribution split, and the
  treatment of the legacy `rent_epoch` field, from the runtime source.
- **Reaping.** An account whose balance reaches zero lamports ceases to
  exist as stored state: a zero-lamport account is indistinguishable
  from a never-created account (§3.1). Rent collection that would take
  an account to zero therefore destroys the account and its data.
- **Rent sysvar.** The Rent sysvar exposes the current rate
  (`lamports_per_byte_year`), the exemption threshold in years, and the
  burn percentage applied to collected rent, so programs can compute
  minimum balances on-chain. Programs SHOULD read these values from the
  sysvar rather than hard-coding this section's constants.

## 3.6 Sysvar accounts (overview)

The runtime maintains a set of special accounts at well-known addresses
that expose cluster state to programs: Clock, Rent, EpochSchedule,
RecentSlotHashes (SlotHashes), EpochRewards, Fees (deprecated), and
others. Programs may also query several sysvars through syscalls
without passing the account. The full sysvar list, addresses, and data
layouts are specified in Part 6. TODO: cross-check the sysvar inventory
against the current runtime before v0.2.
