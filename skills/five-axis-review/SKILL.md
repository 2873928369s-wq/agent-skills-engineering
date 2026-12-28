---
name: five-axis-review
description: Review a diff or pull request across five axes before merging. Use when asked to review code (yours, another agent's, or a human's), or before any change lands on the main branch.
---

# Five-Axis Review

Review every change before it merges, even small-looking ones and even when
the diff is pasted inline. Approve when the change clearly improves overall
code health — it does not need to be perfect, and it does not need to be how
you would have written it. Block on real problems, not taste.

## The five axes

1. **Correctness** — Does it do what the task claims? Edge cases (empty,
   boundary, null), error paths (not just the happy path), off-by-one,
   races, inconsistent state. Do the tests test the right things, and does a
   bug fix come with a regression test?
2. **Readability** — Can someone else follow it without the author explaining?
   Descriptive names, straightforward control flow, no clever tricks, no dead
   code or leftover compatibility shims. Could it be much shorter? Is a new
   conditional bolted onto an unrelated flow instead of living in its own
   helper or policy? Repeated conditionals on the shape usually mean a
   missing model.
3. **Architecture** — Does it fit existing patterns, or introduce a new one
   without justification? Clean module boundaries, dependencies flowing the
   right way, no needless duplication. A refactor should reduce the number of
   concepts a reader must hold, not just move complexity around.
4. **Security** — Inputs validated at boundaries, no secrets in code or logs,
   authorization checked where data is accessed, no unsafe string building
   for queries or commands, sensitive data not leaked in errors.
   authorization checked where data is accessed, no unsafe string building
   for queries or commands, sensitive data not leaked in errors.
5. **Performance** — No accidental quadratic loops or N+1 queries on hot
   paths, no unbounded work per request, caching only where invalidation is
   understood. Flag measured problems, not speculative micro-optimizations.

## How to report

- Lead with blocking findings, each tied to a specific location and a
  concrete failure scenario.
- Separate nits from blockers; label them as nits.
- Say what you checked and what you did not check (e.g. "did not run the
  integration suite"). Never claim a check you did not perform.
- If the change is good, approve plainly and note anything worth a follow-up.

## Attribution

Mechanism adapted and rewritten from the `code-review-and-quality` skill in
[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) by
Addy Osmani, MIT License. This file is an independent rewrite, not a copy.
