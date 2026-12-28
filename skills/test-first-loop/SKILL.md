---
name: test-first-loop
description: Build features or fix bugs test-first in small red-green cycles. Use when the user asks for test-driven development, red-green-refactor, or wants a regression test before a fix.
---

# Test-First Loop

Work one behavior at a time: write a failing test, make it pass with the
smallest change, clean up, repeat. Never write a batch of tests up front and
then a batch of implementation — bulk tests describe imagined behavior and
lock in structure before you understand the problem.

## Before the first test

1. Name the public boundary you will test at (the interface a caller actually
   uses). Tests observe behavior through that boundary; they never reach into
   private methods or internal collaborators.
2. List the boundaries worth covering and confirm the list with the user.
   You cannot test everything, so spend effort on critical paths and tricky
   logic, not every edge case.
3. If the project keeps a glossary or architecture decision records, match
   test names to that vocabulary.

## Each cycle

1. **Red** — write one test for one observable behavior. Run it and watch it
   fail for the expected reason. A test that passes immediately proves nothing.
2. **Green** — write the least code that makes it pass. Resist adding
   behavior no test asked for.
3. **Refactor** — tidy names and duplication while tests stay green.
4. Pick the next behavior based on what the last cycle taught you.

## What makes a test worth keeping

- It reads like a specification of a capability, not a mirror of the code.
- Expected values come from an independent source (a known literal, a worked
  example, the spec) — never recomputed with the same formula the code uses,
  which can never disagree with the code.
- Mocks behave the way the real dependency does, based on its docs, types,
  or a recorded response. A mock that returns something the real thing never
  would makes the test pass against fiction.
- It survives refactoring: if behavior is unchanged but the test breaks, the
  test was coupled to implementation details. Fix the test, not the refactor.

## Anti-patterns to refuse

- Testing private methods or verifying through a side channel (e.g. querying
  the database instead of using the public interface).
- Snapshot assertions whose expected value was derived from the code itself.
- Skipping the red step "because the fix is obvious" — for bug fixes, the
  failing test first is what proves the bug existed and stays fixed.

## Attribution

Mechanism adapted and rewritten from the `tdd` skill in
[mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock,
MIT License. This file is an independent rewrite, not a copy.
