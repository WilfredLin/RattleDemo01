# Lesson 4. The Rust dialect

Reading only. No build is required. Running a dialect program waits until lesson 8, after the compiler exists.

## What to read

Read `rattle/tests/dialect/README.md`, at least the opening and the section on `.rs` files.

Then read `rattle/tests/first_programs/word_frequency/src/main.rt`. The guide's example of starting without proofs is the `normalize` function in that file.

Also read the short note at the top of `rattle/tests/first_programs/README.md`.

## What to do

The dialect is how a Rust-like program starts without contracts.

- `#![dialect(Rust)]` on a `.rt` file, or a file whose name ends in `.rs`, turns the dialect on.
- Integer overflow, division by zero, an out-of-range shift, and a bad index all panic. A panic aborts.
- An integer cast truncates. A float may be NaN. Types are dropped with no `derive`.
- The dialect is sugar for ordinary Rattle. The borrow checker, MIR, the logic, and the backends never see it. The desugaring is trusted, like the rest of the front end.

Rattle can prove a dialect program safe with no contracts and no handwritten proofs. That verdict means memory safety only. The program may still panic, run forever, or print the wrong answer. The dialect has no spec. Only tests check what it does.

A `.rs` file cannot contain a contract, ghost code, or `#![dialect(...)]`. To add a contract, rename the file to `.rt` and use the attribute. As a crate root, a `.rs` file makes the crate unconfined.

`word_frequency` starts with `#![dialect(Rust)]` and counts words. Read `normalize`. It filters alphabetic characters and lowercases the word. Nothing in that function states what the count means.

The first-programs note says each of those programs gets a verdict with no contract and no proof by hand, so the verdict says only that the program is safe. Six of them end in a panic.

## What done looks like

You can say what a dialect verdict claims: the program is safe. You can also say what it does not claim: that the program terminates, avoids panics, or prints the right answer.

Next: [Lesson 5](05-antt.md).
