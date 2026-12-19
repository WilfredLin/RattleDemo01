# Lesson 2. What a verdict trusts

Reading only. No build is required.

## What to read

Read `rattle/docs/THREAT_MODEL.md` in the Rattle checkout. Read these sections: What a verified build guarantees, What is trusted, and The machine. Skim Known holes and Known bugs in the front end. The longer lists are in `rattle/docs/THREAT_MODEL_DETAILS.md`; you do not need them for this lesson.

## What to do

Assuming the trusted base is correct, a verified executable:

- Has no undefined behavior, for any input and any thread schedule.
- Meets `main`'s contract, including never panicking if the contract says so.
- Terminates if `main` is total, no thread is starved, and Linux answers the runtime's calls. A system call may block, so a total program does no IO.

Write down what that verdict still does not give you:

- A verified program can abort by running out of stack, heap, or threads. The backend theorem allows a stack overflow at any call. A program that overflows its stack immediately satisfies any contract, so you still have to run it to know that it makes progress.
- There are no claims about time, memory use, or side channels.
- An IO contract describes system calls, not what ends up on disk.
- A program built without proofs has no guarantees. Even safe code can corrupt memory.

List the trusted pieces:

- AnTT: kernel, elaborator, cache, and the interface to them.
- The front end, because proofs are about MIR.
- The definitions: MIR semantics, the program logic, the theorem statements, and the standard library's contracts.
- The machine model of x86 and Linux. The match with real systems is tested, not proved.
- The driver that invokes AnTT and writes the executable.
- The `rattle` executable, which is unverified because it links AnTT and musl. The bootstrap is trusted too.
- The build: Bazel, the build rules, their caches, and SHA-256.

The borrow checker and the proof generator are not trusted, because AnTT checks their output. You still have to review the contracts and specifications. Proofs are checked for you.

Also note the machine assumptions: an x86-64-v3 processor the model covers, a kernel that behaves as Linux 6.18 intends, no debugger, and no other process modifying the program. Nothing checks these at run time.

## What done looks like

You can list the trusted pieces: AnTT, the front end, the logic, the machine model, the driver, and the bootstrap. You can also say that a verified program can still abort on stack or heap exhaustion.

Next: [Lesson 3](03-language.md).
