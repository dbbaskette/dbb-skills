# tdd-bugfix — Design

**Date:** 2026-06-25
**Status:** Approved design, pre-implementation

## Purpose

A skill that turns "fix this bug" into a disciplined, verifiable workflow:
reproduce the bug with a failing test, fix it, then re-run the test to prove the
fix. The bug-reproducing test is left behind as a permanent regression test.

## Why this exists

Fixing a bug without first reproducing it in a test is guesswork — you can't
prove the fix works, and the bug can silently return later. This skill makes the
"see it fail, then see it pass" loop non-skippable.

## Scope

- **Language-agnostic.** No assumptions about language or test runner. The skill
  detects the project's existing test framework (pytest, JUnit, Jest, Go test,
  RSpec, etc.) and follows its conventions.
- **Orchestrator.** The skill sequences and enforces the workflow; it delegates
  the hard reasoning to existing skills rather than re-teaching them:
  - Diagnosis / root cause → `superpowers:systematic-debugging`
  - Red→green test discipline → `superpowers:test-driven-development`
- **Graceful fallback.** If the superpowers skills are not installed, the skill
  instructs the model to perform the equivalent steps inline so it still works
  standalone.

## The enforced workflow

```
1. Reproduce    Understand the defect and confirm how to trigger it.
                → invoke superpowers:systematic-debugging to find root cause
                  (not just symptoms) before writing any code.

2. Red          Write a test that fails BECAUSE of the bug.
                GATE: run the test and confirm it fails for the expected
                reason. A test that passes before the fix proves nothing —
                if it doesn't fail, the test is wrong, not the bug.

3. Green        Make the minimal change that fixes the root cause.
                GATE: re-run the same test; confirm it now passes.

4. Regression   Run the broader test suite.  (REQUIRED gate)
                GATE: confirm the fix introduced no new failures before
                declaring the bug fixed.
```

### Gates (the core value)

- **Red gate:** the reproducing test must be observed *failing* before the fix.
- **Green gate:** the same test must be observed *passing* after the fix.
- **Regression gate:** the full suite must be green before completion. Required,
  not optional.

No success may be claimed until all applicable gates have been observed passing
(consistent with `superpowers:verification-before-completion`).

### Escape hatch

Some bugs resist a clean automated test (visual rendering, true flakiness,
environment-specific behavior). In that case the skill does **not** skip
verification — it routes to an explicit, documented manual reproduction:
record the manual repro steps, confirm the symptom before the fix, fix, then
confirm the symptom is gone with the same steps. Automated test is strongly
preferred whenever feasible.

## Triggering

`description` is written to fire when the user describes a specific defect to
fix — e.g. "fix this bug", "there's a bug where…", "this is broken",
"reproduce and fix…", a stack trace plus "fix it". It should NOT fire for
greenfield feature work (that's plain TDD) or for open-ended investigation with
no fix intended (that's debugging alone).

## Packaging

New plugin in the existing marketplace, following repo convention:

```
plugins/tdd-bugfix/
├── .claude-plugin/plugin.json      # name, displayName, version, description, author, keywords, license
└── skills/tdd-bugfix/SKILL.md      # frontmatter (name, description, metadata) + body
```

Plus:
- Append a `plugins[]` entry to `.claude-plugin/marketplace.json`.
- Add a row to the README "Skills in this marketplace" table.

Slash command: `/tdd-bugfix:tdd-bugfix`.

## Out of scope (YAGNI)

- No language-specific command tables or framework-specific examples baked in
  (the skill detects the framework at runtime).
- No new tooling, scripts, or config — it's instructional content only.
- No changes to the existing spring-ai skill.
