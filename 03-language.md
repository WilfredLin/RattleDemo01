# Lesson 3. The language

Reading only. No build is required.

## What to read

Read `rattle/docs/GUIDE.md` in the Rattle checkout, at least these sections:

- Setting up a crate
- Contracts
- The language, especially Operators need proofs, and Types are linear unless they implement `Drop`

Then look at the demo source, which is not part of the upstream repo:

`/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/src/main.rt`

## What to do

A crate keeps code in `src/`, specifications in `specs/`, proofs in `proofs/`, and a `BUILD.bazel` with `rattle_library` or `rattle_binary`. The crate name comes from the Bazel file. The root is `src/main.rt` or `src/lib.rt`.

Plain Rattle looks like Rust: ownership, `&` and `&mut`, structs, enums, pattern matching, generics, and traits. The difference is that Rattle asks for a proof wherever the type system cannot show that the code is safe.

In plain Rattle, these are proof obligations, not run-time checks:

| You write | You prove |
|---|---|
| `a + b`, `a - b`, `a * b`, `-a` | It does not overflow |
| `a / b`, `a % b` | `b` is not zero, and the quotient does not overflow |
| `a << n`, `a >> n` | The shift fits in the width of `a` |
| `a[i]` | `i` is in bounds |
| `n as u8` | The number fits |

A value is linear by default: it must be consumed exactly once. A type that implements `Drop` may go out of scope. A `Copy` type may be duplicated.

Contract marks to remember:

- `requires { P }`: each verified caller must prove `P`. Nothing checks it at run time.
- `ensures { Q }`: `Q` holds if the function returns.
- `#[never_panics]`: the function does not panic.
- `#[total]`: the function does not panic, and it terminates if no thread is starved. Total code does no IO.
- `#[unconfined]`: the function may exit and do IO, such as printing. A `main` that prints must be unconfined, and then it cannot be total or carry an `ensures`.

In the demo, `find` indexes with `items[i]`. In plain Rattle that index is a proof obligation. The loop invariant in lesson 6 is what makes the index stay in bounds. `main` writes a line, so it is `#[unconfined]`.

`#![targets("x86_64-linux")]` matters because a `usize` may otherwise have 32 bits, and each goal would also have to hold for that width.

## What done looks like

You can explain why `items[i]` in the demo's `find` needs a proof, and why the demo's `main` is unconfined.

Next: [Lesson 4](04-dialect.md).
