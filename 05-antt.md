# Lesson 5. Enough AnTT to read a contract

Reading needs no build. Checking a file needs a release build of AnTT. That build does not need the Rattle bootstrap. It has not been tried on the current machine.

## What to read

Read these parts of `antt/docs/primer.md`:

- Section 1, What AnTT is, and what it lacks
- Section 2, The loop: `antt check`, holes, goals, errors, exit status
- Section 4, The language, especially names, declarations, modules, and unfolding

Also read `skills/antt/SKILL.md`, at least the opening, the project and loop, and the table of Lean or Agda habits to drop.

Then open the demo specs:

`/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/specs/Lib.antt`

## What to do

A Rattle contract is an AnTT proposition. It never runs. Learn these readings:

- `≡` is equality.
- `×` is and.
- `⊎` is or.
- `→` is implies, or a function type.
- `ℕ` is the type of a `u8`, `u32`, or `usize` in a clause. Subtraction on `ℕ` stops at 0.
- `List` is how a clause sees a `Vec` or a slice.
- `.now` is the current value of a shared reference.

An AnTT file imports nothing by itself, not even `ℕ` or `≡`. Missing imports are the usual error.

Definitions are opaque unless they are marked `abbrev`. The demo marks `larger` and `below` as `abbrev pub`, so a contract and a tactic can see inside them.

A hole is `?` or `?name`. `_` asks AnTT to infer. There is no `sorry`. `antt check --allow-holes FILE` is the working command. `antt check src` finishes only when no hole and no error remain. Exit 0 means accepted.

In the demo specs, read these two definitions:

```antt
abbrev pub larger : ℕ → ℕ → ℕ
larger x y = cond (ltb x y) y x

abbrev pub below : ℕ → List ℕ → List ℕ
below _ [] = []
below limit (x ∷ rest) = cond (ltb x limit) [ x ] [] ++ below limit rest
```

`larger x y` is `y` if `x < y`, otherwise `x`. `below limit items` keeps the elements that are less than `limit`, in order.

If you later build AnTT, do it in the checkout's `antt/` folder:

```sh
cargo build --release -p antt -p antt-core
```

The repository documents that build as about 15 minutes and 9 GiB, on the pinned nightly `nightly-2026-08-15`. Do not treat a failed build on a smaller machine as a lesson result. The Rattle compiler is not required for this check.

## What done looks like

You can read `specs.larger x y` and `specs.below limit items.now` in the demo, and say what each one means.

Next: [Lesson 6](06-contracts.md).
