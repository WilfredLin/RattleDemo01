# Lesson 10. A claim about IO

This lesson needs the compiler from lesson 7, and it comes after the first proved program in lesson 9.

## What to read

Read `rattle/tests/programs/cat/src/main.rt`.

Read `rattle/tests/programs/cat/specs/Lib.antt`. The claim is about system calls: the bytes written are the bytes read, or a call failed.

Read the `main` in the demo again:

`/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/src/main.rt`

Read `rattle/README.md`, Getting started. The documented command copies standard input to standard output.

## What to do

From the `rattle/` folder:

```sh
echo hello | bazel run //tests/programs/cat
```

The program should print `hello`. `cat` is marked `#![never_panics]`. Its `main` has an IO contract:

- `always io { specs.Own specs.Copying io.log }`
- `ensures io { specs.Exits result (specs.all_calls io.log) }`

`Copying` says the output is a prefix of the input, and at most one buffer behind. `Exits` says the status is 0 and the copy finished, or the status is 1 and a call failed. A read may block, so this program does not claim to terminate.

Compare that with the demo. The demo's `main` is `#[unconfined]` because it writes a line. An unconfined `main` cannot be total and cannot carry an `ensures`. The demo's claim is on `max`, `small`, and `find`. The printed line is only a check that those functions returned the expected values.

`cat` can carry an IO contract because its `main` does not use `println!`. It calls proved helpers that read and write, and the contract talks about those system calls. The threat model says an IO contract describes system calls, not what ends up on disk.

## What done looks like

`cat` copies its input. You can say why `cat`'s `main` can carry an IO contract, and why the demo's `main` cannot.

This is the end of the tutorial. After this, optional reading is `rattle/docs/REFERENCE.md`, `rattle/docs/BY_HAND.md` before raw pointers, and `rattle/examples/exprc`. Do not treat an unproved build as a verified program.
