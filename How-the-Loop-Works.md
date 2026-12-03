# How the Loop Works

This page explains the AI development loop used to build `hello-world`, then walks through what actually happened in the two rounds that were run. Nothing here is hypothetical: the prompts, logs, reviews, and commits are in the repo under `.loop/` and in `git log`.

## The idea

Two different AI tools play two different roles, and a third party — the **orchestrator** — keeps them honest.

| Role | Tool | What it may do |
| --- | --- | --- |
| Writer | Claude Code, run as `claude -p` | Read the repo and edit files under `src/` and `tests/` only |
| Reviewer | Codex CLI, run as `codex exec` | Read the spec, code, tests, and test log; write a verdict. It must not modify files |
| Orchestrator | The person or script driving the loop | Write `SPEC.md`, run Claude, commit, run tests, run Codex, save artifacts, decide whether to stop or start another round |

The **specification** (`SPEC.md`) is the contract both AIs work from. It describes the `hello()` function, the command-line program, seven required test cases, the exact test command, and constraints such as "standard library only" and "edit only files under `src/` and `tests/`." Claude must implement that contract. Codex must judge against it literally.

The loop is capped at **3 rounds** so a disagreement cannot run forever. This demo finished in 2.

## One round, as a flowchart

```mermaid
flowchart TD
  S[SPEC.md already in the repo] --> P[Orchestrator writes a Claude prompt]
  P --> C["Claude runs: claude -p"]
  C --> C1[Claude edits src/ and tests/]
  C1 --> G1[git commit: Claude's work]
  G1 --> T["Run: python3 -m unittest discover -s tests -v"]
  T --> L[Save test.log and TEST_EXIT]
  L --> X["Codex runs: codex exec, read-only"]
  X --> R[Save REVIEW.md starting with VERDICT]
  R --> G2[git commit: tests and review]
  G2 --> V{VERDICT?}
  V -->|PASS| STOP[Stop and report]
  V -->|FAIL and rounds used is 3| STOP
  V -->|FAIL and rounds used is less than 3| P2[Next prompt includes the prior REVIEW.md]
  P2 --> C
```

## Who talks to whom

This sequence diagram shows the same process with the five participants named.

```mermaid
sequenceDiagram
  participant O as Orchestrator
  participant C as Claude
  participant T as Tests
  participant X as Codex
  participant G as git

  O->>G: Initial commit of SPEC.md and empty packages
  loop Up to 3 rounds
    O->>C: Prompt (implement or fix); tools limited to file edits
    C->>G: Write or update src/ and tests/
    O->>G: Commit Claude's work
    O->>T: python3 -m unittest discover -s tests -v
    T-->>O: test.log and an exit code
    O->>X: Review prompt plus spec, code, tests, and test.log
    Note over X: sandbox is read-only
    X-->>O: REVIEW.md with VERDICT PASS or FAIL
    O->>G: Commit the test log and the review
    alt VERDICT is PASS
      O->>O: Stop
    else VERDICT is FAIL and another round remains
      O->>C: New prompt includes the prior review
    end
  end
```

## What is saved each round

For every round `N`, the orchestrator writes a folder `.loop/round-N/`. In this repo you can open:

| File | Meaning |
| --- | --- |
| `claude-prompt.txt` | The exact instructions given to Claude |
| `claude.log` | Claude's reply, with `CLAUDE_EXIT=...` appended |
| `test.log` | Verbose test output, with `TEST_EXIT=...` appended |
| `codex-prompt.txt` | The exact instructions given to Codex, often including a diff or the current files |
| `codex.log` | The Codex session, ending with the verdict and `CODEX_EXIT=...` |
| `REVIEW.md` | The short review used as the official verdict |

Round 1 also saved `claude-help.txt` and `codex-help.txt` (the tools' `--help` text). `.loop/STATE.md` is a short running scoreboard, updated after each review.

## What happened in this demo

The repo has six commits. The first five are the loop; the sixth was added afterward so the public repo would have a README and a `.gitignore`. Times below are Pacific (America/Los_Angeles).

| Hash | Pacific time | Commit |
| --- | --- | --- |
| `3c52333` | Dec 2, 2026, 21:27 | Initial commit: `SPEC.md` and loop state |
| `6e85f59` | Dec 2, 2026, 21:29 | Round 1: Claude implementation of `hello()` and tests |
| `c958dc1` | Dec 2, 21:29 | Round 1: tests (exit 0) and Codex review (**FAIL**) |
| `7f7fdf1` | Dec 2, 21:30 | Round 2: Claude fixes per prior review |
| `150a40e` | Dec 2, 21:30 | Round 2: tests (exit 0) and Codex review (**PASS**) |
| `a366db2` | Dec 2, 21:43 | Add README, add `.gitignore`, drop `__pycache__` |

### Round 1 — tests passed, review failed

Claude's prompt asked it to implement `SPEC.md` exactly, to touch only `src/` and `tests/`, and **not** to run the tests itself. Claude created:

- `src/hello.py` — `hello()` plus a `main()` command-line entry point
- `tests/test_hello.py` — 9 unit tests (the 7 required cases, plus 2 extra CLI cases)

It left the already-empty `src/__init__.py` and `tests/__init__.py` alone. Its log ends with `CLAUDE_EXIT=0`.

The orchestrator then ran:

```bash
python3 -m unittest discover -s tests -v
```

All 9 tests passed in 0.107 seconds. The log ends with `TEST_EXIT=0`.

Codex reviewed in a read-only sandbox (`sandbox: read-only`, `approval: never` in its session log). It agreed that the code and tests matched the spec, and that all nine recorded tests passed. It still returned **FAIL**, for one reason. Here is the real `REVIEW.md` from `.loop/round-1/REVIEW.md`:

```
VERDICT: FAIL

1. The commit adds `.loop/round-1/claude-help.txt`, `claude-prompt.txt`, and `claude.log`, violating `SPEC.md:67`, which permits edits only under `src/` and `tests/`.

The implementation and test coverage otherwise match the specification, and all nine recorded tests passed.
```

`SPEC.md` line 67 is the constraint "Edit only files under `src/` and `tests/`." The **implementation commit** `6e85f59` really did include three orchestrator files under `.loop/round-1/` along with `src/hello.py` and `tests/test_hello.py`. Claude's prompt had told it not to modify `.loop/`. Those log files were written and committed by the orchestrator, not by Claude. Codex enforced the spec literally against the commit, so the round failed.

That is a spec-and-process issue, not a bug in `hello()`.

### Round 2 — no code change, then PASS

The round-2 Claude prompt pointed at the prior review and added clearer rules: fix real mismatches in `src/` or `tests/`; **ignore** complaints about `.loop/` bookkeeping; if the code already satisfies the spec, change nothing.

Claude changed no product files. Its log says the code already did everything `SPEC.md` asked for, and that the only round-1 failure was the `.loop/` files, which it correctly left alone. `CLAUDE_EXIT=0` again.

The "fixes" commit `7f7fdf1` therefore contains **no changes to `src/hello.py` or the tests**. The only files it picked up were Python cache files:

- `src/__pycache__/__init__.cpython-312.pyc`
- `src/__pycache__/hello.cpython-312.pyc`
- `tests/__pycache__/test_hello.cpython-312.pyc`

Those files appear automatically when Python imports modules. The repo had no `.gitignore` yet, so they were committed by accident.

The tests were run again: 9 tests, 0.110 seconds, `OK`, `TEST_EXIT=0`.

The round-2 Codex prompt was updated with an **IMPORTANT SCOPE** section: judge only product code and tests under `src/` and `tests/`; files under `.loop/` must not cause a FAIL; the "edit only `src/` and `tests/`" rule applies to the coding agent, not to the loop's own metadata commits.

Codex then passed. The real `.loop/round-2/REVIEW.md` is:

```
VERDICT: PASS

1. No issues. Implementation matches `SPEC.md`, required coverage is present, and all 9 tests passed with `TEST_EXIT=0`.
```

`.loop/STATE.md` now records `Round: 2`, `Status: pass`, and `Verdict: PASS`. One slightly confusing line is `Claude changed src/tests: 1`. Claude did not change the source or tests; the orchestrator likely saw a change under those directories because the `__pycache__` files appeared.

After the loop, commit `a366db2` added `README.md`, added a `.gitignore` for `__pycache__/` and `*.pyc`, and removed those cache files from git.

## Lessons

1. **Codex enforces the spec literally.** If the spec says "edit only `src/` and `tests/`," a commit that also adds `.loop/` files can be a FAIL even when the product code is perfect.
2. **The spec has to be precise about scope.** Bookkeeping the orchestrator writes (prompts, logs, reviews, state) should be exempt from the coding agent's edit rule. The round-2 review prompt did that, and the review passed.
3. **Add a `.gitignore` early.** Without one, Python's `__pycache__` files can sneak into a commit. They are machine-generated and do not belong in history.
4. **Two commits per round make the story readable.** `git show 6e85f59` is Claude's work. `git show c958dc1` is the tests and the verdict. You can always tell who did what.
5. **A FAIL is not always a code bug.** Here the loop worked as designed: the reviewer caught a process mismatch, the next prompt clarified scope, Claude rightly made no product changes, and the reviewer passed.

The next page, [[File by File]], opens every file in the repo and explains it, including a line-by-line reading of `src/hello.py` and `tests/test_hello.py`.
