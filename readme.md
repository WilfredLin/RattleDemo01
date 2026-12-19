# Rattle demo

This folder is a small Rattle program. It was not compiled or run.

`max` returns the larger of two bytes. `small` keeps the values below a limit. `find` returns the first index of a key, or nothing. Each of those functions is total and has a contract in AnTT. `main` runs them on `[3, 9, 1, 7, 4]` and writes one line:

```
kept 3 values, found 7 at index 3, max is 9
```

The contracts, loop invariants, and proofs follow the Rattle guide and `skills/rattle`. The compiler has not checked them.

## Why it was not built

A Rattle build needs the `rattle` compiler and Bazel. This machine has neither. The compiler is produced by `rattle/bootstrap.sh`, which the repository documents as four to six hours on 12 cores with 32 GiB of memory. This machine has 4 cores and 15 GiB of RAM. The upstream checkout was left unchanged.

## How it would be built

1. Check out `anthropics/rattle` at `3237c1496bb7566637d2bacf51c67d8c984d4e56`.
2. Bootstrap the compiler as `rattle/README.md` describes. The result is `rattle/build/rattle`.
3. Install Bazelisk as `bazel`.
4. In `MODULE.bazel`, replace `RATTLE_CHECKOUT` with the checkout path, so the override points at that checkout's `rattle/` folder.
5. From this folder:

```sh
bazel build //:demo
bazel-bin/demo
```

A successful proved build prints nothing about the proofs except any axioms, then the binary prints the line above. `bazel run //:demo.dev` rechecks proofs after an edit. It does not replace a full build.

## Tutorial

Lessons 1–6 are reading. Lessons 7–10 need the compiler.

1. [What Rattle is](../tutorial/01-what-rattle-is.md)
2. [What a verdict trusts](../tutorial/02-trust.md)
3. [The language](../tutorial/03-language.md)
4. [The Rust dialect](../tutorial/04-dialect.md)
5. [Enough AnTT to read a contract](../tutorial/05-antt.md)
6. [Contracts, invariants, and the demo](../tutorial/06-contracts.md)
7. [Bootstrap the compiler](../tutorial/07-bootstrap.md)
8. [A first dialect program](../tutorial/08-dialect-program.md)
9. [The first proved program](../tutorial/09-first-proved.md)
10. [A claim about IO](../tutorial/10-io-claim.md)
