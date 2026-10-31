# Part 6 — Execution: the SVM, Programs, and Native Programs

> **Status of this part: framing.** The execution model is described at
> the level of observable rules. Detailed tables (syscall inventory and
> compute costs, sysvar layouts, loader instruction formats) are marked
> TODO and must be filled in from primary sources.

## 6.1 The Solana Virtual Machine (SVM)

- Programs execute in the **SVM**: a register-based virtual machine
  running **sBPF** bytecode (a Solana profile of eBPF). Program code is
  distributed as an ELF shared object containing sBPF instructions and
  is verified before execution: control flow, memory access patterns,
  and instruction validity are checked by the verifier so that
  execution cannot escape the sandbox.
- Execution is metered in compute units (Part 4 §4.6). Each instruction
  and each syscall has a compute cost; a program that exhausts the
  transaction's compute budget aborts the transaction. TODO: include
  the syscall cost table (or normatively reference where it is
  maintained) — costs are consensus-critical and belong in this spec.
- Programs are (re)compiled/cached by the validator (interpreter and
  JIT backends exist); compilation strategy is an implementation detail
  provided the observable semantics — results, compute consumption, and
  errors — are identical. TODO: note any place where this equivalence
  is load-bearing (e.g. sBPF version differences across loaders).

## 6.2 The execution environment

A program is invoked with:

- its **program ID**;
- the **accounts** assigned to the instruction (address, ownership,
  lamports, data, and privilege flags: signer / writable as resolved by
  the message and any CPI privilege propagation);
- the **instruction data** bytes.

Rules enforced by the runtime (the "Sealevel" execution model):

- **Parallelism by account locks.** A transaction declares every
  account it may read or write. Transactions that write disjoint
  account sets (and only read shared state) may execute in parallel;
  transactions with conflicting write locks are serialised. This is a
  scheduling consequence of the message format (Part 4), not a program
  opt-in.
- **Ownership.** A program may modify data and debit lamports only for
  accounts it owns (Part 3). It may credit lamports to any account.
- **Privilege intersection.** In a cross-program invocation (§6.4), the
  callee receives at most the privileges the caller held for each
  account: a read-only account cannot become writable downstream, and
  signer privilege propagates only if the account signed the
  transaction or is a PDA of the calling program (§6.5).
- **Borrow rules.** Account data borrows during execution follow the
  runtime's shared/exclusive rules; conflicting borrows by nested calls
  fail the transaction rather than corrupting state. TODO: specify the
  borrow rules precisely.
- **Realloc.** Data growth is bounded per instruction (Part 3 §3.1);
  growth must be accompanied by lamports sufficient for the account's
  rent-exempt minimum at its new size.

## 6.3 Syscalls (framing)

Programs interact with the runtime through **syscalls**, including:

- logging (`sol_log_`, `sol_log_64_`, `sol_log_compute_units_`,
  `sol_log_pubkey_`);
- hashing (SHA-256, Keccak-256, Blake3) and signature recovery
  (secp256k1) and elliptic-curve operations (including alt_bn128
  operations and curve arithmetic syscalls added for pairing-based
  programs);
- memory operations and abort/panic reporting;
- cross-program invocation (`sol_invoke_signed_` — §6.4);
- PDA derivation (`sol_create_program_address`, `sol_try_find_program_address`);
- sysvar access (clock, rent, epoch schedule, recent blockhashes /
  slot hashes, stake history, and others, by syscall or by account);
- cryptographic helpers added by later features (e.g. Poseidon hash —
  note: the enforcement of Poseidon input-length padding is itself a
  feature-gated behaviour change, SIMD-0359; see Part 7 for why such
  changes are recorded as protocol changes).

TODO: the full syscall inventory with signatures, compute costs, and
the sBPF/loader versions at which each syscall is available. This table
is consensus-critical and is the largest single gap in Part 6.

## 6.4 Cross-program invocation (CPI)

- A program may invoke another program's instruction, passing a subset
  of its own accounts and arbitrary instruction data. The invoked
  program executes with the intersection of privileges described in
  §6.2.
- CPI nesting depth is bounded. TODO: state the current maximum invoke
  depth (historically 4) and any activated change to it.
- The total number of instruction executions and the serialized size of
  account inputs passed across CPI are bounded (in particular, CPI
  account-info limits have been raised by activated features — the
  SIMD mirror records an activated increase of the CPI account-info
  limit from 64 to 255 with cost changes; TODO: identify this change's
  SIMD number and cite it in Part 8).

## 6.5 Program-derived addresses (PDAs)

- A **PDA** is derived by hashing, with SHA-256, a set of seed byte
  strings (at most 16 seeds, each at most 32 bytes), a **bump seed**
  byte, the program's ID, and the constant string
  `"ProgramDerivedAddress"`. The result is accepted only if it is
  **not** a valid Ed25519 curve point, guaranteeing no private key
  exists for it.
- `find_program_address` searches bump seeds from 255 down to 0 for the
  first that yields a valid (off-curve) address — the *canonical bump*.
- During CPI, the owning program may "sign" for its PDA by supplying
  the seeds and bump; the runtime derives the address and grants signer
  privilege for that invocation only.

## 6.6 Loaders

On-chain programs are deployed through **loader** programs, which own
the program and program-data accounts and govern deployment and (where
permitted) upgrade:

| Loader | Program ID | State |
| --- | --- | --- |
| BPF Loader (v1) | `BPFLoader1111111111111111111111111111111111` | Deprecated; existing programs remain executable |
| BPF Loader 2 | `BPFLoader2111111111111111111111111111111111` | Deprecated for new deployments |
| BPF Upgradeable Loader | `BPFLoaderUpgradeab1e11111111111111111111111` | The standard loader; supports upgrade, close, and authority transfer |
| Loader v4 | `LoaderV411111111111111111111111111111111111` | Newer loader, feature-gated rollout; TODO: confirm its Mainnet activation state and cite it in Part 8 |

Under the upgradeable loader, an executable **program account** points
to a **program-data account** holding the ELF bytes and the upgrade
authority (which may be set to none, making the program immutable).
Redeployment and upgrade rules, buffer accounts, and the deployment
compute/verification steps are TODO: specify from the loader source.

## 6.7 Native programs and precompiles

**Native programs** are built into the validator and identified by
well-known program IDs. The core set:

| Program | Program ID | Role |
| --- | --- | --- |
| System Program | `11111111111111111111111111111111` | Account creation, transfers, nonce accounts (Part 4) |
| Vote Program | `Vote111111111111111111111111111111111111111` | Validator vote accounts, voting, commission |
| Stake Program | `Stake11111111111111111111111111111111111111` | Stake delegation, activation/deactivation (Part 2 §2.4) |
| Config Program | `Config1111111111111111111111111111111111111` | Cluster configuration accounts (e.g. validator identity lists) |
| Compute Budget Program | `ComputeBudget111111111111111111111111111111` | Per-transaction metering parameters (Part 4 §4.6) |
| Address Lookup Table Program | `AddressLookupTab1e1111111111111111111111111` | Lookup tables for v0 messages (Part 4 §4.3) |
| Feature Gate Program | `Feature111111111111111111111111111111111111` | Owns all feature accounts (Part 7) |
| BPF loaders | see §6.6 | Program deployment |
| Ed25519 precompile | `Ed25519SigVerify111111111111111111111111111` | Verifies Ed25519 signatures as an instruction |
| Secp256k1 precompile | `KeccakSecp256k11111111111111111111111111111` | Verifies secp256k1 signature recovery against Keccak hashes |
| ZK ElGamal Proof program | TODO | Verifies zero-knowledge ElGamal proofs (used by Token extensions); program ID to be verified before asserting |
| Secp256r1 precompile | TODO | WebAuthn/passkey signature verification; SIMD and program ID to be verified |

Notes:

- The Vote and Stake programs are consensus-adjacent: their state
  machines implement Parts 2 and 5's economics and MUST be specified in
  full in a later revision of this part (vote state versions, including
  the SIMD-0185 vote-account v4 state, are protocol changes recorded in
  Part 8 once their activation is verified — TODO).
- Precompiles are native programs with a single purpose: they verify
  that the signatures/proofs embedded in their instruction data are
  valid for the current transaction's other instructions, and fail the
  transaction otherwise. They keep no state.
- The complete native program inventory is longer than this table
  (it includes, among others, the Address Lookup Table and Feature
  programs above and various loader and sysvar-adjacent programs).
  TODO: publish the exhaustive inventory with IDs, each verified
  against the runtime's builtin registry.

## 6.8 Sysvars

Sysvars are runtime-maintained read-only accounts exposing cluster
state: Clock (slot, epoch, timestamps), Rent, EpochSchedule,
SlotHashes (recent slot hashes), EpochRewards, StakeHistory,
LastRestartSlot, and Fees (deprecated). Programs may read sysvars
either by passing the sysvar account or via dedicated syscalls; the
two paths MUST return consistent values. TODO: full sysvar table with
addresses, layouts, and access paths.
