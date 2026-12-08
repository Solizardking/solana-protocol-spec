# Contributing

This is a community draft, not an official Solana Foundation document. The
rules for what may enter the spec, how changes are cited, and how
disagreements are settled are in [GOVERNANCE.md](GOVERNANCE.md); read it
first.

In short:

- A spec change merges only when the protocol change it describes is live on
  Mainnet Beta, with a primary source (feature-gate entry, activation slot,
  release notes). Fill in every item of the pull request template.
- Do not estimate epochs or constants from dates or secondary reporting.
  Leave a `TODO` instead, as the draft already does.
- One protocol change per pull request, and update
  `spec/08-protocol-changes.md` and `CHANGELOG.md` in the same pull request.
- Editorial fixes (typos, wording, links) say so in the description and
  change no normative meaning.

By contributing you agree your contribution is licensed under
[CC BY 4.0](LICENSE).
