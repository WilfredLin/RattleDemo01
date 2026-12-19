# Lesson 8. A first dialect program

This lesson needs the compiler from lesson 7. Without `rattle/build/rattle` and `bazel`, stop and do not treat a missing tool as a failed program.

## What to read

Read again `rattle/tests/first_programs/word_frequency/src/main.rt` and `rattle/tests/first_programs/word_frequency/expected.txt`.

Read `rattle/README.md`, Getting started. After the compiler exists, the documented first commands are run from the `rattle/` folder.

## What to do

From the `rattle/` folder of the checkout:

```sh
bazel build //tests/first_programs/word_frequency
bazel run //tests/first_programs/word_frequency
```

The first build checks the logic and the standard library. The repository says that takes about 5 minutes on 12 cores. This program is in the Rust dialect. The build proves it safe with no contracts and no handwritten proofs.

Compare the output with `expected.txt`. That file starts with the word count, the sentence count, and the most common words. The expected output is a test oracle. It is not part of the verdict.

Then write down what was proved and what was not:

- Proved: the program is safe. It has no undefined behavior.
- Not proved: that it terminates, that it never panics, or that the printed counts are the right counts. The match with `expected.txt` is a test, not a theorem.

Do not use `rattle build --unproved` for this lesson. An unproved build gives no guarantee, even for safe code.

The first build of the logic and library is separate from bootstrapping the compiler. Both need a machine that can run Rattle. The current tutorial machine has neither the compiler nor Bazel.

## What done looks like

`word_frequency` builds and runs, the output matches `expected.txt`, and your note says the verdict is safety only.

Next: [Lesson 9](09-first-proved.md).
