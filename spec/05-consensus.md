# Part 5 — Consensus: Proof of History and Tower BFT

> **Status of this part: framing.** The mechanisms below are described
> at the level needed to read the rest of the spec. Exact thresholds and
> several derivations are marked TODO and must be filled in from primary
> sources before this part is treated as complete.
>
> **Pending replacement — read first.** Alpenglow (SIMD-0326), a new
> consensus protocol (Votor finality plus Rotor block dissemination,
> replacing Proof of History and Tower BFT), was approved by a
> stake-weighted validator vote in September 2025 (reported support:
> 98.27%). **Secondary evidence now says it is live:** an independent
> client project reports Alpenglow active on Mainnet Beta from epoch
> 1064 (2026-10-21) on Agave 4.4.2, with validators voting by BLS
> messages aggregated into certificates rather than by vote
> transactions, and the old `UpdateVoteState` path no longer accepted.
> That report is not a primary source for this spec (no feature-account
> key, activation slot or release note has been checked here), so under
> the merge rule (GOVERNANCE.md §1) this part is **not yet replaced**.
> **Treat Sections 5.1 to 5.4 as probably stale for current Mainnet:**
> they describe Proof of History and Tower BFT as they stood before
> that activation. The replacement PR must cite the feature-gate entry,
> the activation epoch and slot, and the client versions, and it
> replaces this whole part. This is the spec's highest-priority open
> item.

## 5.1 Overview

Consensus has two cooperating components:

- **Proof of History (PoH)** provides a verifiable ordering clock: a
  cryptographic record that time has passed and events happened in a
  particular order, which lets the leader schedule and timestamp
  blocks.
- **Tower BFT** is the stake-weighted Byzantine fault tolerant voting
  protocol by which validators agree on one fork's history and make
  prefixes of it irreversible (finalized).

Validators are identified by vote accounts holding delegated stake
(Parts 2–3). Voting weight is proportional to active stake. The
protocol tolerates up to (but not including) one-third of stake being
Byzantine, under the usual BFT assumptions.

## 5.2 Proof of History

- PoH is a sequential hash chain: starting from a seed hash, the leader
  repeatedly computes `hash = SHA-256(previous_hash)`. Because each
  step depends on the previous output, producing the chain takes real
  sequential time, and anyone can verify its duration by recomputing
  it.
- Periodically the chain records **ticks**: pure hash entries that mark
  the passage of time. A slot comprises 64 ticks; the default tick rate
  is calibrated so that 64 ticks span the 400 ms target slot duration
  (by default 12,500 hashes per tick — TODO: confirm the current
  default hashes-per-tick parameter and its source).
- Transactions are recorded by mixing their signatures into the chain,
  producing **entries**: an entry either is a tick or records a batch of
  transactions between two points of the hash chain. The resulting
  sequence proves the transactions were seen by the leader in that
  order, after that much time had passed.
- PoH is not itself consensus. It gives all validators a shared,
  verifiable clock and a canonical within-block ordering, which the
  voting protocol (§5.3) then agrees upon.
- A validator verifies a leader's PoH by recomputing the chain
  (parallelised across the hash sequence); a block whose PoH does not
  verify is not voted for.

## 5.3 Tower BFT: votes and lockouts

- Each validator, through its vote account, votes for slots on the fork
  it judges canonical. A vote for a slot is implicitly a vote for all
  of that slot's ancestors.
- Every vote carries a **lockout**: after voting for a slot, the
  validator may not vote for a conflicting fork that excludes that slot
  until the lockout expires. A first vote locks out for 2 slots; each
  subsequent vote on top of the previous one **doubles** the lockout of
  the earlier votes (2, 4, 8, … slots). Lockouts are tracked as a stack
  of up to 31 votes (the maximum lockout exponent is 31, at which point
  the lockout is effectively unbounded for practical purposes).
- This doubling makes switching forks increasingly expensive the longer
  a validator has voted consistently: to vote on a conflicting fork, a
  validator must wait until the lockouts on its prior votes expire, or
  present a **switch proof** — evidence that sufficient stake (the
  switch threshold, TODO: state the exact fraction; the value used in
  client implementations is 38% of stake locked out on the other fork)
  is itself locked out from the fork being abandoned.
- **Vote credits** are earned for votes that land on the canonical fork
  and form the basis of voting rewards. Since the activation of
  SIMD-0033 (**timely vote credits**, Part 8), credits are weighted by
  how promptly a vote was cast relative to the slot it votes on: votes
  landing within a short grace window earn full credit and later votes
  earn progressively less, removing the incentive to deliberately delay
  ("lag") votes. TODO: state the exact credit schedule (the latency
  buckets and per-bucket credit values) from the vote program / SIMD
  text.

## 5.4 Fork choice

- Each validator continuously selects the **heaviest fork**: the fork
  with the greatest stake-weighted support from the votes it has
  observed, evaluating support through the lockout structure (a fork's
  weight counts the stake whose votes support it, including stake that
  is locked out from switching away).
- Validators vote on the heaviest fork they can legally vote on given
  their own lockouts and the switch rule (§5.3).
- TODO: specify the fork-choice computation precisely (subtree stake
  aggregation, the role of the "best slot" / last-voted slot, and the
  handling of duplicate-confirmed slots) from the client consensus
  source.

## 5.5 Confirmation and finalization

- **Optimistic confirmation.** A block is optimistically confirmed when
  validators holding at least two-thirds of active stake have voted for
  it (i.e. for a descendant-or-self relationship covering it — TODO:
  state the precise counting rule). Optimistic confirmation is fast
  (typically about one slot's worth of votes) but is not finality: the
  lockout rules alone do not yet make rollback impossible.
- **Finalization (rooting).** A slot becomes **finalized** — a *root* —
  when the lockout condition is met: informally, when a supermajority
  of stake has accumulated the maximum effective lockout on descendants
  of the slot (a tower of 31 votes on top of it), so that no participant
  following the protocol could ever vote for a fork excluding it
  without first idling longer than any feasible lockout horizon. At the
  target slot time this takes roughly 32 slots, about 12.8 seconds.
  TODO: state the finalization rule exactly (the `MAX_LOCKOUT_HISTORY`
  stack rule and the supermajority threshold check used in the client
  implementations).
- A validator's root only advances. Finalized slots and their state are
  the basis for snapshots and for the accounts state that new or
  restarting validators sync from.
- Safety framing: two conflicting slots cannot both be finalized unless
  at least one-third of stake has violated the lockout rules, which is
  attributable on-chain from the conflicting votes. TODO: state the
  slashing position precisely — note that Solana's protocol as
  activated does not automatically slash for lockout violations; do not
  assert slashing exists.

## 5.6 Block production and propagation (framing)

- The leader for a slot (Part 2) assembles entries into a block,
  executes transactions (Part 6), and disseminates the block. Turbine
  (stake-weighted fan-out of block shreds) and transaction forwarding
  are networking mechanisms; they are noted here only because their
  timing affects observable confirmation behaviour, and are otherwise
  out of scope (GOVERNANCE.md §5). TODO: decide whether shred format
  and FEC parameters are protocol (they affect replay) and, if so,
  specify them.

TODO (whole part): fill in vote transaction format and vote program
state layout cross-reference (Part 6), the exact optimistic-confirmation
counting rule, the switch threshold, fork choice, and the finalization
rule — all from primary sources — and resolve the Alpenglow status flag
at the top of this part.
