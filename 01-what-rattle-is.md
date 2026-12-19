# Lesson 1. What Rattle is

Reading only. No build is required.

## What to read

Read the root `README.md` of the `anthropics/rattle` checkout, at commit `3237c1496bb7566637d2bacf51c67d8c984d4e56`. Read the opening, the table of folders, and the Overview. Skim Getting Started. Do not start a build.

## What to do

Write down, in your own words:

1. What Rattle is.
2. What AnTT is.
3. What the x86 model is.
4. That this repository is a research preview: not maintained, and not accepting contributions.
5. That Rattle is not security audited, and should not be used to deploy or verify untrusted or malicious code.

The three folders to name are:

| Folder | What it holds |
|---|---|
| `rattle/` | The language, compiler, program logic, standard library, and examples |
| `antt/` | The proof assistant in which contracts and proofs are written |
| `x86-model/` | A formal model of x86 processors and Linux processes, in Lean and AnTT |

From the Overview, note two facts that later lessons depend on. Functions carry `requires` and `ensures` contracts written in AnTT. Proofs are about MIR, the compiler's intermediate representation. The surface language has no defined semantics, so lowering source to MIR is trusted.

## What done looks like

You can name `rattle/`, `antt/`, and `x86-model/`, say what each one is for, and say that a passing proof is not a production guarantee.

Next: [Lesson 2](02-trust.md).
