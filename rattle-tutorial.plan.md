---
name: Rattle tutorial
overview: A reading-first tutorial for learning Rattle, from the language and its trust limits through AnTT contracts and a first proved program. Lessons that only read can be done now. An AnTT check needs a Cargo build of AnTT. Bootstrapping the compiler and proving the demo need a machine that can bootstrap Rattle.
todos:
  - id: lesson-1-what-rattle-is
    content: "Lesson 1, reading only: read the root README and say what Rattle, AnTT, and the x86 model each are, and that this is an unmaintained research preview."
    status: pending
  - id: lesson-2-trust
    content: "Lesson 2, reading only: read rattle/docs/THREAT_MODEL.md and state what a verified build guarantees, what it still trusts, and that a program can abort on stack or heap exhaustion."
    status: pending
  - id: lesson-3-language
    content: "Lesson 3, reading only: read rattle/docs/GUIDE.md through Contracts and The language. Note that plain Rattle does not check overflow or bounds at run time, and that types are linear unless they are Drop or Copy."
    status: pending
  - id: lesson-4-dialect
    content: "Lesson 4, reading only: read rattle/tests/dialect/README.md and rattle/tests/first_programs/word_frequency. A dialect verdict means memory safety only, not a functional contract."
    status: pending
  - id: lesson-5-antt
    content: "Lesson 5, reading now, checking later: read antt/docs/primer.md sections 1, 2, and 4, and skills/antt/SKILL.md. Running antt check needs a release build of AnTT, not the Rattle bootstrap."
    status: pending
  - id: lesson-6-contracts
    content: "Lesson 6, reading only: read the demo contracts in docs/demo and the guide sections on proofs, invariants, and measures. Trace max, small, and find to specs/Lib.antt and proofs/."
    status: pending
  - id: lesson-7-bootstrap
    content: "Lesson 7, needs a bootstrap machine: on x86-64 Linux with AVX2, 32 GiB of memory, and 12 cores, build AnTT, run rattle/bootstrap.sh, and install Bazelisk as bazel. The current agent VM cannot do this."
    status: pending
  - id: lesson-8-dialect-program
    content: "Lesson 8, needs the compiler: after the bootstrap, prove and run one dialect program, such as rattle/tests/first_programs/word_frequency, and record that the verdict is safety only."
    status: pending
  - id: lesson-9-first-proved
    content: "Lesson 9, needs the compiler: point docs/demo/MODULE.bazel at the Rattle checkout, run bazel build //:demo, fix any open goals with bazel run //:demo.dev, and run the binary. The expected line is kept 3 values, found 7 at index 3, max is 9."
    status: pending
  - id: lesson-10-io-claim
    content: "Lesson 10, needs the compiler, after the first proved program: read and run rattle/tests/programs/cat, and compare its IO contract with the demo, whose main is unconfined and promises nothing."
    status: pending
---

# Rattle tutorial plan

## Assumption

The user asked for a tutorial plan. This plan teaches Rattle from the read-only checkout of [anthropics/rattle](https://github.com/anthropics/rattle) at `3237c1496bb7566637d2bacf51c67d8c984d4e56`, the project plan at `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/plans/rattle.plan.md`, and the demo at `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/`. It does not build, bootstrap, or change that repository.

Lessons 1 through 6 are reading. Lesson 5 can add a local AnTT check after `cargo build --release -p antt`, which does not need the Rattle bootstrap. Lessons 7 through 10 need a machine that can bootstrap the compiler. The agent VM used so far has 4 cores and 15 GiB of RAM. The repository documents the bootstrap as four to six hours on 12 cores with 32 GiB of memory.

## What needs a bootstrap machine

| Step | Needs |
|---|---|
| Read the language, contracts, threat model, and demo source | The checkout and the demo files only |
| `antt check` on a small file | Rust nightly `nightly-2026-08-15`, a C compiler, about 9 GiB. Not the Rattle bootstrap |
| `rattle/bootstrap.sh` | x86-64 Linux, AVX2, rustup, musl target, 32 GiB, 12 cores, the x86 model checkout |
| Prove and run a Rattle program | The bootstrapped `rattle/build/rattle`, Bazelisk as `bazel`, x86-64 Linux with AVX2, 16 GiB |

Do not start the bootstrap on the current VM and treat a failure as a tutorial result. The demo has not been compiled. Its proofs are unchecked.

## Lessons, in order

### Lesson 1. What Rattle is

Read `README.md`. Rattle is a Rust-like language. Contracts and proofs are written in AnTT. Proofs are about MIR, and the front end from source to MIR is trusted. The x86 model is the machine the backend theorem talks about. The project is not maintained and is not accepting contributions.

Done when you can name the three folders `rattle/`, `antt/`, and `x86-model/`, and say that a passing proof is not a production guarantee.

### Lesson 2. What a verdict trusts

Read `rattle/docs/THREAT_MODEL.md`. A verified executable has no undefined behavior and meets `main`'s contract, assuming the trusted base. It can still abort if it runs out of stack or heap. The `rattle` executable itself is unverified. Contracts can say less than they appear to.

Done when you can list the trusted pieces: AnTT, the front end, the logic, the machine model, the driver, and the bootstrap.

### Lesson 3. The language

Read `rattle/docs/GUIDE.md`, at least Setting up a crate, Contracts, and The language. Plain Rattle looks like Rust, with ownership, borrows, structs, enums, and traits. Overflow, division by zero, shifts, and indexing are proof obligations, not run-time checks. A value is linear unless its type is `Drop` or `Copy`. `#[total]` means the function does not panic and terminates if no thread is starved. `main` that prints must be `#[unconfined]`, and then it cannot be total or carry an `ensures`.

Done when you can explain why `items[i]` in `find` needs a proof, and why the demo's `main` is unconfined.

### Lesson 4. The Rust dialect

Read `rattle/tests/dialect/README.md` and `rattle/tests/first_programs/word_frequency/src/main.rt`. `#![dialect(Rust)]` or a `.rs` file makes overflow and bad indices panic. Rattle can prove such a program safe with no contracts. That verdict does not say the program prints the right answer.

Done when you can say what a dialect verdict does and does not claim.

### Lesson 5. Enough AnTT to read a contract

Read `antt/docs/primer.md` sections 1, 2, and 4, and `skills/antt/SKILL.md`. A contract is an AnTT proposition. `≡` is equality, `×` is and, `ℕ` is the type of a `u32` or `usize` in a clause. Definitions are opaque unless marked `abbrev`. A hole is `?`, not `sorry`.

Reading needs no build. Checking a file needs `cargo build --release -p antt` in `antt/`. That build is separate from the Rattle bootstrap. On this VM it may fit in memory; it has not been tried.

Done when you can read `specs.larger x y` and `specs.below limit items.now` in the demo specs.

### Lesson 6. Contracts, invariants, and the demo

Read `skills/rattle/SKILL.md`, the guide sections Proofs and Invariants and models, and every file under `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/`.

The demo is the first proved program this tutorial aims at:

- `max` ensures the result is `specs.larger`.
- `small` ensures the result is `specs.below`.
- `find` ensures a hit points at the key, and a miss means the key is absent.
- Loops need the invariants in `proofs/Invariants.antt`.
- `main` checks the results and writes one line. It is not the claim.

A contract can be too weak and still prove. After a successful build, break one body on purpose and confirm the build refuses it.

Done when you can point from each `ensures` to the spec it names, and say which files a reviewer has to read.

### Lesson 7. Bootstrap the compiler

This lesson needs a machine that meets the bootstrap requirements. Follow `rattle/README.md`:

```sh
(cd antt && rustup target add x86_64-unknown-linux-musl)
cd rattle && ./bootstrap.sh
```

The result is `rattle/build/rattle`. No theorem covers that executable. Then install Bazelisk as `bazel`. The current VM cannot do this lesson.

Done when `rattle/build/rattle` exists and `bazel` runs.

### Lesson 8. A first dialect program

Needs the compiler from lesson 7. From `rattle/`, build and run one dialect program, for example the word-frequency program under `tests/first_programs/`. Record the output and that the verdict is safety only.

Done when that program builds and runs, and the note says what was not proved.

### Lesson 9. The first proved program

Needs the compiler from lesson 7. In `/cursor/stores/bc-d13122ab-abe8-46a0-945b-caa8253347fc/docs/demo/MODULE.bazel`, replace `RATTLE_CHECKOUT` with the checkout path. Then, from the demo folder:

```sh
bazel run //:demo.dev
bazel build //:demo
bazel-bin/demo
```

`.dev` prints open goals. A full build is the verdict. The expected output is `kept 3 values, found 7 at index 3, max is 9`. If a goal stays open, copy the printed goal and facts; do not weaken the contract to get a pass. The proofs in the demo have not been checked yet, so the first build may fail.

Done when `bazel build //:demo` exits 0 and the binary prints the expected line.

### Lesson 10. A claim about IO

Needs the compiler. Read `rattle/tests/programs/cat/src/main.rt` and its specs. `cat` promises that the bytes written are the bytes read, or that a call failed. From `rattle/`:

```sh
echo hello | bazel run //tests/programs/cat
```

Compare that with the demo: the demo's `main` writes a line and promises nothing about IO.

Done when `cat` copies its input, and you can say why its `main` can carry an IO contract and the demo's `main` cannot.

## After the first proved program

These are not required to finish the tutorial. Read them only after lesson 9: `rattle/docs/REFERENCE.md`, `rattle/docs/BY_HAND.md` before raw pointers, `rattle/examples/exprc`, and the threat-model details on contracts that mislead. Do not treat an unproved build as a verified program.
