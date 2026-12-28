---
name: thin-slice-delivery
description: Deliver multi-file changes in thin, independently verifiable slices. Use when a feature or refactor touches several files, a task feels too big for one pass, or a change rolls out behind a flag.
---

# Thin-Slice Delivery

Do not implement a whole feature in one pass. Cut it into slices where each
slice leaves the system working and testable, then deliver slice by slice.

## The slice cycle

For every slice, in order:

1. Implement the smallest complete piece.
2. Run the relevant tests (write one first if none covers the piece).
3. Verify the slice actually works — tests green, build succeeds, or a manual
   check you can describe.
4. Commit with a message that says what the slice delivers.
5. Move to the next slice carrying what you learned; do not restart.

If you are about to write a large amount of code before testing anything,
stop and cut a smaller slice.

## How to cut

- **Vertical (default):** one complete path through the stack per slice —
  e.g. create-task end to end, then list, then edit, then delete. Each slice
  is demonstrable on its own.
- **Contract-first:** when two sides are built in parallel, freeze the shared
  interface (types, API shape) as slice zero, then build each side against it
   with its own tests, then integrate.
- **Risk-first:** when one part might not work at all (a connection, a
  protocol, a performance assumption), prove or kill that part first, before
  investing in the rest.

## Simplicity check before each slice

- What is the simplest thing that could work here?
- Can this be done in fewer lines without losing clarity?
- Is each new abstraction earning its complexity, or built for a hypothetical
  future requirement? Build for the current task; generalize on the third
  real use, not the first imagined one.

## When not to use

Single-file, single-function changes that are already minimal. Slicing those
adds ceremony without reducing risk.

## Attribution

Mechanism adapted and rewritten from the `incremental-implementation` skill in
[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) by
Addy Osmani, MIT License. This file is an independent rewrite, not a copy.
