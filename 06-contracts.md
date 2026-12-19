# Lesson 6. Contracts, invariants, and the demo

Reading only. The demo has not been compiled. Its proofs are unchecked. Building it waits until lesson 9.

## What to read

Read `skills/rattle/SKILL.md`, especially The loop, A whole crate, Invariants, and the warning that a contract can be too weak and still prove.

In `rattle/docs/GUIDE.md`, read Proofs, including the `max` proof, the default tactic, and the paragraph on invariants and measures.

Then read every file of the demo:

- `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/README.md`
- `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/src/main.rt`
- `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/specs/Lib.antt`
- `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/proofs/Invariants.antt`
- `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/proofs/Lib.antt`
- `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/BUILD.bazel`

## What to do

Trace each function from its contract to the spec and the proof.

`max` returns the larger of two bytes:

```rattle
#[total]
fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
```

Its proof splits on the `if` and calls `grind_qf` in each arm. That proof is the one the guide shows for `max`.

`small` keeps the values below a limit:

```rattle
ensures { result ≡ specs.below limit items.now }
```

The `for` loop is named `x`. Its invariant says that the values kept so far, followed by `below` of what the iterator has left, equal `below` of the whole input.

`find` returns the first index of a key, or nothing:

```rattle
ensures hit { (i : ℕ) → result ≡ Some i → item_at items.now i ≡ Some key }
ensures miss { result ≡ None → (i : ℕ) → item_at items.now i ≢ Some key }
```

The `while` loop is named `i`. Its invariant says that no earlier index held the key. Its measure is `length now.items - now.i`, which decreases so the total loop can finish. The miss case is proved by hand in `proofs/Lib.antt`. Other goals are left to the default tactic.

`main` is not the claim. It runs the three functions on `[3, 9, 1, 7, 4]` and writes one line if the results match. Because it prints, it is unconfined and has no `ensures`.

A reviewer of this crate has to read the contracts, `specs/Lib.antt`, the definitions those specs import, and `BUILD.bazel`. The proofs are checked by AnTT. A contract can still be too weak and prove. After a successful build, break one body on purpose and confirm the build refuses it. That check waits until lesson 9.

The skill's loop, once a compiler exists, is: write the spec, code, and contracts; run `bazel run //:demo.dev`; give every loop its invariant; answer the goals that remain; finish with `bazel build`. `.dev` gives no verdict.

## What done looks like

You can point from each `ensures` to the spec it names, name the two loop invariants, and list the files a reviewer has to read.

Next: [Lesson 7](07-bootstrap.md).
