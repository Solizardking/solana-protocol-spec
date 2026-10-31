<!-- Spec PR checklist — every item is required. See GOVERNANCE.md. -->

- [ ] This PR describes exactly one protocol change (or is marked as an
      editorial correction under GOVERNANCE.md §4).
- [ ] SIMD number and link: ______ (or "pre-SIMD change").
- [ ] Feature gate key: ______ (or "not feature-gated").
- [ ] Mainnet activation epoch: ______ (`activated_at` slot: ______).
- [ ] Evidence of activation: link to the feature account / feature-gate
      tracker entry / release notes relied upon.
- [ ] Client versions that shipped the change: Agave ______, Firedancer
      ______ (or "not shipped by this client at activation").
- [ ] The normative text describes the change **as activated**, including
      any parameter adjustments made during rollout.
- [ ] The protocol-changes index (spec/08-protocol-changes.md) is
      updated in this PR.
- [ ] CHANGELOG.md is updated in this PR.
- [ ] No other section's normative meaning is changed by this PR.

**Reminder: a spec PR merges only when the change it describes is live
on Mainnet Beta. SIMD acceptance, a client release, and testnet/devnet
activation do not trigger a merge.**
