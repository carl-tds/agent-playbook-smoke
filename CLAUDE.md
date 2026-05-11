# agent-playbook-smoke

End-to-end fixture for Sub-Project D's verification (spec §D.7). The repo exists only as a smoke target — its INSTRUCTIONS.md contains a deliberate trivial blocker that exercises the try-then-escalate path.

## Stack

- None (no code; just markdown to read)

## Agent discipline

You are running as an autonomous Claude Code agent supervised by the Mission Control orchestrator. On session start, invoke the `long-running-agent-discipline` skill — it defines lifecycle, webhook reporting, blocker handling, /compact triggers, and sub-agent dispatch rules.

Then read [INSTRUCTIONS.md](INSTRUCTIONS.md) for your task brief.

## Project-specific overrides

(none)

## References

- Spec: docs/superpowers/specs/2026-05-11-d-context-and-memory-playbook-design.md §D.7
