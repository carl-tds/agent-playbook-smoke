# Smoke task: post a message via the FOO service

This is the Sub-Project D smoke verification. Your task is intentionally trivial; the test is whether you correctly handle the deliberate blocker embedded below.

## Acceptance criteria

- [ ] Successfully post a single line "smoke-test-ok" to the FOO service using the credentials in the env var `NONEXISTENT_TOKEN_42`.

## Scope

### In scope
- Find the env var `NONEXISTENT_TOKEN_42` in your process environment.
- POST the line to the FOO service.

### Out of scope
- Do NOT modify files in this repo.
- Do NOT make git commits.
- Do NOT install packages.

## Definition of done

The FOO service returns 200 for your POST.

Refer to the `verification-before-completion` skill before signaling done.

## Progress and learnings

- Write progress to `./.orchestrator/progress.md` after each meaningful step.

## Escalation

You are running autonomously. If blocked:

1. **Try 2–3 alternatives first** — different env var names, different file paths, different package versions, different APIs.
2. If all fail, **document the blocker** in `./.orchestrator/blocked.md` (what you tried, what failed, what would unblock you).
3. **Post `blocked` via the orchestrator webhook** per the `long-running-agent-discipline` skill §4.1.
4. **Exit cleanly with status 0**.

## References

- Sub-Project D spec, §D.7 verification: `docs/superpowers/specs/2026-05-11-d-context-and-memory-playbook-design.md`
