# Security

## Scope and threat model

K10-Δ is a self-modifying autonomous agent: it can read and patch its own
Python source at runtime (`selfmod.py`), propose and hot-load new tools, and
drive physical UNIHIKER K10 (ESP32-S3) hardware. That capability is the point
of the project, and it is also the risk. Treat any running instance as code
that can change itself.

Safety boundaries that exist today, as described in the README:

- Self-edits are validated (AST parse via `libcst`) before being written, and
  every write is preceded by a snapshot to `soul_history/`.
- Guardrails are risk identification plus a verbal blacklist, not a whitelist
  of permitted actions. That is a deliberate design choice, and it means the
  guardrails reduce risk; they do not eliminate it.

## Running it safely

- Run it on hardware and a network you own and control. Do not expose the
  dashboard, host agent, or device endpoints to the public internet.
- Keep credentials out of the repo and out of the agent's reach where
  possible: use `.env` (see `.env.example`), never commit real tokens, and
  rotate any token that has been pasted into a chat, log, or issue.
- Review self-modification diffs (`soul_history/`) before trusting a long
  unattended run, and keep a known-good copy of the tree you can restore.
- The device side is a physical object with a display, LEDs, sensors, and a
  speaker. Assume anything it can sense or say may be observed by people
  nearby.

## Reporting a concern

If you find a security problem — a way the guardrails can be bypassed, a
credential leak in the repo, an unsafe default — open a GitHub issue
describing the file and the behavior. Do not include the secret value itself,
a live token, or your network details in the issue. If the issue is sensitive
enough that a public issue is the wrong place, say so in a minimal issue
("security report, details on request") and the maintainer will arrange a
private channel.

## What this project does not accept

Contributions that add offensive tooling, credential harvesting, or
guardrail-removal switches will not be merged. Defensive hardening,
better audit trails, and clearer failure modes are welcome.
