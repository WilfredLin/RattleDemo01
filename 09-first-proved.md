# Lesson 9. The first proved program

This lesson needs the compiler from lesson 7. The demo has not been compiled. Its proofs are unchecked, so the first build may fail.

## What to read

Read `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/README.md`.

Read `skills/rattle/SKILL.md`, The loop. Open goals are normal. Copy the printed goal and the facts. Do not guess a name.

Read `rattle/tests/outside/MODULE.bazel` to see how another Bazel module points at the `rattle/` folder.

## What to do

In `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/MODULE.bazel`, replace `RATTLE_CHECKOUT` with the path of the Rattle checkout, so the override points at that checkout's `rattle/` folder.

Then, from the demo folder:

```sh
bazel run //:demo.dev
bazel build //:demo
bazel-bin/demo
```

`bazel run //:demo.dev` rechecks what changed and prints open goals. It gives no verdict. `bazel build //:demo` is the verdict. A passing build prints nothing about the proofs except any axioms.

If a goal stays open:

1. Read the goal and the facts printed above it.
2. If the goal is false from those facts, strengthen a loop invariant or a callee's `ensures`.
3. If it is true, add a lemma to the default tactic, or answer that one goal.
4. Do not weaken a contract, strengthen a `requires`, or add `proved = False`, `unproved`, or `axioms` to get a pass.

The expected output is:

```
kept 3 values, found 7 at index 3, max is 9
```

That line is a check that `main` ran. The claim is in the contracts of `max`, `small`, and `find`. After the build passes, break one body on purpose, for example by keeping a value that is not below the limit, and confirm that the build refuses it. Then restore the body and build again.

The demo's `MODULE.bazel` currently contains the placeholder `RATTLE_CHECKOUT/rattle`. The build cannot succeed until that path is real and the compiler exists.

## What done looks like

`bazel build //:demo` exits 0, and `bazel-bin/demo` prints the expected line. You can say which contracts were proved, and that `main` itself carries no `ensures`.

Next: [Lesson 10](10-io-claim.md).
