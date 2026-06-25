---
name: tdd-bugfix
description: Use when asked to fix a specific, identified bug or defect — e.g. "fix this bug", "there's a bug where…", "this is broken", a reproducible wrong-output or crash case, or a stack trace with intent to fix. Not for greenfield feature work, and not for open-ended investigation with no fix intended.
metadata:
  origin: dbb-skills
---

# TDD Bug Fix

## Overview

A bug fix is not done until a test **failed because of the bug, then passed because of the fix.** A fix you only eyeballed proves nothing, and the bug can silently return later. This skill enforces one loop — **reproduce → red → green → regression** — and leaves a permanent regression test behind.

It is an orchestrator: it sequences the work and guards the gates, delegating the reasoning.

- **REQUIRED SUB-SKILL:** Use superpowers:systematic-debugging to find the root cause (not just the symptom) before changing code.
- **REQUIRED SUB-SKILL:** Use superpowers:test-driven-development for the red→green discipline.
- If those skills are unavailable, perform the equivalent steps inline. The gates below are non-negotiable either way.

## When to use

- A specific defect is reported: wrong output, crash, exception, "this is broken".
- You can state expected behavior vs. actual behavior.

**When NOT to use:**
- New feature, no existing defect → plain TDD (superpowers:test-driven-development).
- Symptom not yet understood, no fix intended → debugging only (superpowers:systematic-debugging).

## The workflow

1. **Reproduce.** Pin down the exact trigger and expected-vs-actual. Find the root cause before touching code.
2. **Red — write a test that fails because of the bug.** Run it and watch it FAIL for the expected reason. A test that passes now reproduces nothing — fix the test, not the code.
3. **Green — make the minimal fix** addressing the root cause. Re-run that test and watch it PASS.
4. **Regression — run the full suite.** Confirm nothing else broke.

For a deterministic unit-level bug, the Red test **is** your reproduction — don't duplicate it with a throwaway script. A separate manual repro earns its keep for stateful, integration, or intermittent bugs.

Claim "fixed" only after all three gates are observed green, with the command output in hand (superpowers:verification-before-completion).

## The gates (non-negotiable)

| Gate | You must observe… |
|---|---|
| **Red** | the reproducing test FAILING before the fix |
| **Green** | the same test PASSING after the fix |
| **Regression** | the broader suite PASSING after the fix |

**The fix already exists** — someone else's, or you wrote the fix and test together in one pass? You still owe the red gate: confirm the new test fails against the pre-fix code — revert/stash the fix or reconstruct the buggy behavior — before trusting it. A test authored against already-fixed code can pass vacuously and verify nothing.

## Escape hatch — bugs that resist an automated test

Visual, timing/flaky, or environment-specific bugs may not fit a clean automated test. Do NOT skip verification — substitute a **documented manual reproduction**: record the exact repro steps, confirm the symptom BEFORE the fix, fix, then confirm the symptom is gone with the same steps. Prefer an automated test (integration/e2e if not unit) whenever feasible before falling back to manual.

## Red flags — STOP and return to the gate you skipped

| Rationalization | Reality |
|---|---|
| "It's a one-liner / obvious — skip the test" | Obvious fixes break things too. The failing test is what makes "obvious" true. |
| "Prod is down, no time for tests" | The reproducing test costs seconds and is the proof the outage is actually fixed. |
| "I'll add the test after the fix" | A test that passes on the first run never proved it catches the bug. Watch it fail first. |
| "The fix is already in, just add a test" | Then revert/stash the fix and watch the test fail, or you're verifying nothing. |
| "The bug's test passes, ship it" | Run the full suite — the fix may have broken something else. |
| "Found where it crashes, patched there" | Patch the root cause, not the symptom, or it resurfaces elsewhere. |
