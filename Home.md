# Hello World — AI Dev Loop

This wiki is a beginner-friendly tour of [shastaranch/hello-world](https://github.com/shastaranch/hello-world), a tiny first demo of an **AI development loop**.

The program itself is small on purpose: a Python function `hello(name)` that returns a greeting such as `Hello, Ada!`, plus a command-line program you can run in a terminal. The interesting part is **how the code was written**:

- An **orchestrator** (a person or script driving the process) writes a specification, `SPEC.md`. That file is the contract.
- **Claude Code** reads the spec and writes the code and tests. It is only allowed to edit files under `src/` and `tests/`.
- The **test runner** (`python3 -m unittest`) checks whether the tests pass.
- **Codex** reviews the result in a **read-only** sandbox: it can look, but it cannot change any files. It must start its review with `VERDICT: PASS` or `VERDICT: FAIL`.
- If Codex fails the work and fewer than **3 rounds** have been used, the orchestrator sends Codex's review back to Claude and the cycle repeats.

In this demo the loop **passed on round 2**. Round 1 failed for a wording issue in the spec, not a bug in the greeting code. That is a useful lesson, and this wiki walks through it with the real files and commits.

## Big picture

```mermaid
flowchart LR
  A["SPEC.md<br/>task + tests + rules"] --> B["Claude<br/>claude -p<br/>edit tools only"]
  B -->|writes src/ and tests/| C[git commit]
  C --> D["Run tests<br/>python3 -m unittest"]
  D -->|test.log| E["Codex<br/>codex exec<br/>read-only"]
  E -->|REVIEW.md| F{VERDICT?}
  F -->|PASS| G[Stop and report]
  F -->|FAIL and round less than 3| B
```

Each round makes **two git commits**: one for what Claude wrote, and one for the test log plus Codex's verdict. You can follow every step with `git log` and `git show`. After the loop passed, a follow-up commit added this repo's README, a `.gitignore`, and removed some Python cache files that had been committed by accident.

## Suggested reading order

1. **[[How the Loop Works]]** — the round-by-round flow, a sequence diagram, and what actually happened in rounds 1 and 2.
2. **[[File by File]]** — every file in the repo: who writes it, when, what it contains, and a line-by-line walkthrough of the Python code and tests.
3. **[[Terminal Basics]]** — the shell commands used here, including pipes, exit codes, and how Claude and Codex were invoked.
4. **[[Git Basics]]** — repositories, commits, branches, remotes, and how to read this project's real history.
5. **[[Try It Yourself]]** — clone the repo, run the tests and the greeting command, and explore the commits.

The code lives in the [hello-world repository](https://github.com/shastaranch/hello-world). This wiki is a separate git repository of its own; see [[Git Basics]] if that sounds surprising.
