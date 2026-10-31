# Part 2 — Time: Slots, Epochs, and the Leader Schedule

Time in the protocol is counted in slots, not wall-clock seconds. Every
other part of this spec refers back to the definitions here.

## 2.1 Slots

- A **slot** is the basic unit of protocol time. Slots are numbered
  consecutively from 0 (the genesis slot) with no gaps in numbering,
  whether or not a block is produced.
- In each slot, exactly one **leader** is scheduled (see §2.3). The
  leader is expected to produce one block for the slot. If it does not,
  the slot is **skipped**: the slot number is consumed, no block exists
  for it, and the next slot proceeds with its own scheduled leader.
- The **target slot duration** is 400 milliseconds. Slot duration is a
  target that the Proof of History clock is calibrated to (Part 5),
  not a guarantee: actual slot times vary with network conditions.
  - TODO: staged slot-time reductions below 400 ms have been proposed
    (SIMD-0525) and were reported as not yet activated on Mainnet Beta
    in the most recent primary-source reporting available to this
    draft. Verify against the feature-gate tracker; if any reduction
    has activated, this value and the merge rule require this section
    to be updated in the same PR that records the gate.
- Slots are grouped into **ticks** for the Proof of History clock: each
  slot comprises 64 ticks. See Part 5.

## 2.2 Epochs

- An **epoch** is a span of exactly **432,000 slots**. At the target
  slot duration this is approximately two days of wall-clock time.
- Epochs are numbered from 0. Epoch `E` covers slots
  `[E * 432000, (E + 1) * 432000)`.
- The following are determined per epoch, at or before the epoch
  boundary (the first slot of the epoch):
  - the **leader schedule** for the epoch (§2.3);
  - the set of **active feature gates** for the epoch (Part 7 — features
    activated in earlier epochs take effect; features do not take
    effect mid-epoch);
  - **stake weights** used for leader selection and voting, taken from
    the stake state as of the epoch boundary (with the warmup/cooldown
    rules of §2.4);
  - distribution of staking and voting **rewards** earned in the
    preceding epoch, paid into stake and vote accounts at the start of
    the epoch.
- The EpochSchedule sysvar exposes the epoch parameters: slots per
  epoch, the leader schedule's slot offset, whether warmup epochs
  apply, and the first epoch and slot for which a given epoch's
  schedule is valid.
- The earliest epochs of a cluster MAY use shorter "warmup" epochs that
  grow geometrically to the full length. On Mainnet Beta warmup is long
  past; the parameter is retained for correctness of the sysvar
  definition. TODO: state the Mainnet Beta genesis warmup parameters
  from the genesis configuration.

## 2.3 The leader schedule

- For each epoch, a **leader schedule** assigns every slot to exactly
  one leader (a vote account's validator identity).
- The schedule is a deterministic function of the epoch number and the
  stake distribution at the epoch boundary: validators are sampled in
  proportion to their active stake. Any validator can compute the same
  schedule from the same stake state.
- By default a selected leader is assigned **4 consecutive slots**
  before the schedule moves on. (This run length is a protocol
  parameter: *slots per leader run*. TODO: cite the parameter's
  definition and whether it is feature-gated.)
- The schedule for an epoch is computed one epoch ahead: the schedule
  used in epoch `E + 1` is derived from the stake state sampled during
  epoch `E` (the `leader_schedule_slot_offset` is one epoch, i.e.
  432,000 slots), so every validator knows the next epoch's leaders
  before the epoch begins.
- A validator that is delinquent (not voting) remains in the schedule;
  its slots are simply skipped when it fails to produce blocks. The
  schedule does not adapt within an epoch.

## 2.4 Stake activation and deactivation (timing rules)

- Newly delegated stake does not become active immediately: it **warms
  up** over subsequent epochs, with the warming fraction bounded per
  epoch (historically at most 25% of the total staked supply may warm
  up or cool down per epoch — TODO: verify the current warmup/cooldown
  rate parameter and its exact definition against the stake program
  source before asserting it normatively).
- Deactivating stake **cools down** symmetrically and can be withdrawn
  only once fully inactive.
- Only **active stake** counts toward leader selection, voting weight,
  and rewards.

## 2.5 What time means elsewhere in the spec

- Transaction freshness is expressed in slots via the recent blockhash
  queue (Part 4).
- Feature activation is recorded by slot and takes effect by epoch
  (Part 7).
- Vote lockouts are denominated in slots (Part 5).
- Programs can read the current slot, epoch, and an approximate Unix
  timestamp from the Clock sysvar. The timestamp is leader-supplied
  within protocol tolerances and MUST NOT be treated as a trusted
  wall-clock source. TODO: state the timestamp drift tolerance rules.
