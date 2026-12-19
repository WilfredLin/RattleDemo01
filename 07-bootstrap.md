# Lesson 7. Bootstrap the compiler

This lesson needs a machine that can bootstrap Rattle. The machine used to write this tutorial cannot. It has 4 cores and 15 GiB of RAM. Do not start the bootstrap there and treat a failure as a lesson result.

## What to read

Read `rattle/README.md`, sections Bootstrapping and Building from source.

Read `rattle/bootstrap/README.md` for the stages and what is trusted.

Read `AGENTS.md`. It says the compiler has to be built from source, that the build takes hours, and to check for `rattle/build/rattle` before starting.

## What to do

Use an x86-64 Linux machine with AVX2, rustup, Bash 4.4 or later, GNU coreutils 8.31 or later, network access, and the x86 model checkout beside `rattle/`. The repository documents the bootstrap as four to six hours on 12 cores with 32 GiB of memory.

From the checkout:

```sh
(cd antt && rustup target add x86_64-unknown-linux-musl)
cd rattle && ./bootstrap.sh
```

The stages are:

1. Cargo builds AnTT.
2. AnTT builds a first compiler, with a reference front end and a simple verified backend.
3. That compiler rebuilds the real compiler.
4. A dev build follows.
5. Two O3 builds must match byte for byte.

The result is `rattle/build/rattle`. The script prints that no theorem covers that executable. A healthy run can be silent for an hour. After editing the compiler or the logic, `./bootstrap.sh build/rattle` rebuilds from an existing compiler, documented as about 45 minutes.

Then install Bazelisk as `bazel`. Using Rattle after the compiler exists is documented as x86-64 Linux with AVX2, 16 GiB of memory, about 10 GB of disk, gcc, and Bazel.

A later rebuild from an existing compiler still trusts that compiler. The final `rattle` executable is not verified, because it links AnTT and musl and is built without checking proofs.

## What done looks like

`rattle/build/rattle` exists, and `bazel` runs. You can say that this executable is not covered by a theorem.

If the machine cannot meet the bootstrap requirements, stop here. Lessons 8 through 10 cannot be finished without this compiler.

Next: [Lesson 8](08-dialect-program.md).
