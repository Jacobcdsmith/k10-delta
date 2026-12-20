# Contributing

K10-Δ is a solo research project with a running instance behind it. The repo
is a snapshot of a living system (`soul.json` and friends are live files, not
fixtures), so contributions land best when they are small, evidenced, and
easy to revert.

## Before you start

- Read the README's "What makes this different" section and
  `SYSTEMS_OVERVIEW.md` so your change fits the architecture that exists,
  not a generic agent template.
- Check open issues first. The voice-terminal round trip and other tracked
  work live there; duplicate effort helps no one.
- License status: there is currently no merged LICENSE file (a draft is in
  flight). Until the maintainer confirms the license, assume contributions
  are reviewed as proposals, not merged under assumed terms.

## Making a change

- One coherent change per pull request. Say what it does, why, and how you
  verified it (test run, device run, or plainly "untested on hardware").
- Hardware claims need hardware evidence: device/firmware version, what you
  ran, raw output with serials, MACs, SSIDs, and tokens redacted.
- Self-modification code (`selfmod.py`, tool proposal/hot-load paths) gets
  extra scrutiny: a change there changes what the agent can do to itself.
  Explain the failure mode your change prevents or introduces.
- Keep the snapshot/rollback story intact. Anything that writes source,
  identity, or state must leave a diff-able trail.
- Match the existing style of the file you are touching; run the relevant
  `test_*.py` files and say which ones you ran.

## Reporting bugs

Open an issue with: what you ran, on what (host OS, Python version, device
firmware if involved), what happened, what you expected, and the smallest log
excerpt that shows it — redacted. "It didn't work" with no output will be
asked for output.

## Scope rules

- No offensive/red-team tooling, credential harvesting, or guardrail-removal
  features.
- No committing live state: real `soul.json` contents, tokens, `.env` files,
  or personal data.
- Negative results are welcome. A documented dead end with evidence is a
  contribution.
