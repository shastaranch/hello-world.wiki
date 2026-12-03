# File by File

This page walks through every file in [shastaranch/hello-world](https://github.com/shastaranch/hello-world): what it is for, who writes it, and what is actually in it. Excerpts are copied from the repo, not invented.

If you are new to the layout of a project, start with the tree and the "who writes what" diagram, then read the Python files line by line.

## Repo tree

What you will find in the repository (generated files under `__pycache__/` may appear on disk after you run the tests, but they are listed in `.gitignore` and are not part of the current git commit):

```
hello-world/
├── SPEC.md
├── README.md
├── .gitignore
├── src/
│   ├── __init__.py
│   └── hello.py
├── tests/
│   ├── __init__.py
│   └── test_hello.py
└── .loop/
    ├── STATE.md
    ├── round-1/
    │   ├── claude-prompt.txt
    │   ├── claude.log
    │   ├── claude-help.txt
    │   ├── test.log
    │   ├── codex-prompt.txt
    │   ├── codex.log
    │   ├── codex-help.txt
    │   └── REVIEW.md
    └── round-2/
        ├── claude-prompt.txt
        ├── claude.log
        ├── test.log
        ├── codex-prompt.txt
        ├── codex.log
        └── REVIEW.md
```

```mermaid
flowchart TB
  ROOT[hello-world]
  ROOT --> SPEC[SPEC.md]
  ROOT --> README[README.md]
  ROOT --> GI[.gitignore]
  ROOT --> SRC[src/]
  ROOT --> TESTS[tests/]
  ROOT --> LOOP[.loop/]
  SRC --> SINIT[__init__.py]
  SRC --> HELLO[hello.py]
  TESTS --> TINIT[__init__.py]
  TESTS --> THELLO[test_hello.py]
  LOOP --> STATE[STATE.md]
  LOOP --> R1[round-1/]
  LOOP --> R2[round-2/]
```

## Who writes what

```mermaid
flowchart LR
  subgraph Orchestrator
    SPEC2[SPEC.md]
    README2[README.md]
    GI2[.gitignore]
    INIT["empty __init__.py files"]
    STATE2[.loop/STATE.md]
    PROMPTS["claude-prompt.txt<br/>codex-prompt.txt<br/>help text"]
  end
  subgraph Claude
    HELLO2[src/hello.py]
    TESTS2[tests/test_hello.py]
  end
  subgraph TestRunner
    TLOG[test.log]
  end
  subgraph Codex
    REV[REVIEW.md]
  end
  SPEC2 --> Claude
  SPEC2 --> Codex
  Claude --> TestRunner
  TLOG --> Codex
  HELLO2 --> Codex
  TESTS2 --> Codex
```

| File | Who writes it | When |
| --- | --- | --- |
| `SPEC.md` | Orchestrator | Before the loop, in the initial commit `3c52333` |
| `src/__init__.py`, `tests/__init__.py` | Orchestrator | Same initial commit; both files are empty |
| `src/hello.py`, `tests/test_hello.py` | Claude | Round 1 commit `6e85f59`. Unchanged in later commits |
| `.loop/STATE.md` | Orchestrator | Created in the initial commit, updated after each review |
| `.loop/round-N/claude-prompt.txt` | Orchestrator | Just before Claude runs, each round |
| `.loop/round-N/claude.log` | Claude's reply, saved by the orchestrator | After Claude exits; the orchestrator appends `CLAUDE_EXIT=...` |
| `.loop/round-1/claude-help.txt` | Orchestrator (output of `claude --help`) | Round 1 only |
| `.loop/round-N/test.log` | Python's test runner, plus the orchestrator | After the tests; the orchestrator appends `TEST_EXIT=...` |
| `.loop/round-N/codex-prompt.txt` | Orchestrator | Just before Codex runs; includes the review instructions and supporting evidence |
| `.loop/round-N/codex.log` | Codex session, saved by the orchestrator | After Codex exits; the orchestrator appends `CODEX_EXIT=...` |
| `.loop/round-1/codex-help.txt` | Orchestrator (output of `codex exec --help`) | Round 1 only, in the review commit |
| `.loop/round-N/REVIEW.md` | Codex, saved by the orchestrator | After the review. Starts with `VERDICT: PASS` or `VERDICT: FAIL` |
| `README.md`, `.gitignore` | Orchestrator, after the loop | Commit `a366db2` |

## The contract: `SPEC.md`

`SPEC.md` is the source of truth. Claude implements it. Codex judges against it. Nobody is supposed to edit it during the loop (one of the constraints is "Do not modify this SPEC.md file").

It has these sections:

- **Goal** — implement a tiny greeting helper and a command-line entry point.
- **Implementation** — a function `def hello(name: str = "World") -> str` that returns `"Hello, <name>!"`, strips surrounding whitespace, and falls back to `"World"` when the name is missing, empty, or only whitespace.
- **CLI** — `python3 -m src.hello [name]` must print the greeting and a newline. Several arguments are joined with a single space, so `python3 -m src.hello Ada Lovelace` prints `Hello, Ada Lovelace!`.
- **Tests** — live in `tests/test_hello.py`, use the standard library `unittest` module, and must cover at least seven cases (default, named, stripped whitespace, empty, whitespace-only, CLI with no args, CLI with a name).
- **Test command** — exactly:

  ```bash
  python3 -m unittest discover -s tests -v
  ```

- **Constraints** — edit only `src/` and `tests/`; standard library only; do not modify `SPEC.md`.

That last constraint is what caused the round-1 FAIL. See [[How the Loop Works]].

## Documentation added later: `README.md`

`README.md` was not part of the loop. It was added in `a366db2` after the demo passed, to explain the loop, show the same flowchart you saw on the [[Home]] page, list the commits, and show how to run the tests. This wiki goes further, especially on a file-by-file level and on terminal and git basics.

## `.gitignore`

Also added in `a366db2`. The whole file is:

```
__pycache__/
*.pyc
```

`__pycache__/` is a folder Python creates to store compiled bytecode. `*.pyc` is a single compiled file. Neither should be committed. They were committed in `7f7fdf1` because this file did not exist yet, and then removed in `a366db2`.

## Package markers: `src/__init__.py` and `tests/__init__.py`

Both files exist and are **empty** (zero bytes). They were created in the initial commit, before Claude ran.

In Python, an `__init__.py` file marks a directory as a **package**. That matters here for two reasons:

- `python3 -m src.hello` looks for a package named `src` with a module named `hello`.
- The tests do `from src.hello import hello`, which also needs `src` to be a package, and they add the repo root to `sys.path` so that import works.

Claude's prompt said to keep or add these files if needed. They were already there, so Claude left them alone.

## `src/hello.py` — line-by-line

Claude wrote this 26-line file in round 1. It has not changed since. Here is the full file, then a walkthrough.

```python
"""Tiny greeting helper with a command-line entry point."""

import sys

DEFAULT_NAME = "World"


def hello(name: str = DEFAULT_NAME) -> str:
    """Return a greeting for ``name``, falling back to "World" if blank."""
    cleaned = (name or "").strip()
    if not cleaned:
        cleaned = DEFAULT_NAME
    return f"Hello, {cleaned}!"


def main(argv=None) -> int:
    """CLI entry point: greet the space-joined arguments, or the world."""
    if argv is None:
        argv = sys.argv[1:]
    name = " ".join(argv) if argv else DEFAULT_NAME
    print(hello(name))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

**Line 1.** A module docstring: a short description of the file. Python stores this as `src.hello.__doc__`. It does not affect the greeting.

**Line 3.** `import sys` brings in Python's system module. The command-line function needs `sys.argv` (the list of arguments) and `sys.exit` (to return an exit code to the shell).

**Line 5.** `DEFAULT_NAME = "World"` names the fallback once, so the function and the CLI cannot drift apart. The spec says the default argument is `"World"`.

**Lines 8–13. The `hello()` function.**

- Line 8 declares the function the spec asked for: one argument `name`, with default `"World"` (via `DEFAULT_NAME`), returning a `str`.
- Line 9 is a docstring for the function.
- Line 10 is the careful part: `(name or "").strip()`. `.strip()` removes leading and trailing whitespace, as the spec requires. `name or ""` protects against a `None` or other "empty" value: if `name` is falsy, Python uses `""` before stripping. The required tests pass ordinary strings, including `""` and `"   "`.
- Lines 11–12: if nothing is left after stripping, use `"World"`. This covers the empty string and whitespace-only cases.
- Line 13: an f-string builds `"Hello, {cleaned}!"`. So `hello("Ada")` is `"Hello, Ada!"`, and `hello()` is `"Hello, World!"`.

**Lines 16–22. The `main()` function — the command-line entry point.**

- `argv=None` means "if the caller did not pass an argument list, read it from the process."
- Lines 18–19: when `argv` is `None`, use `sys.argv[1:]`. `sys.argv[0]` is the program name; the slice drops it and keeps only the user arguments. The tests do not rely on that path: they call `main` indirectly by launching a subprocess, or more precisely they launch `python3 -m src.hello` and so exercise this same `sys.argv` path in a child process.
- Line 20: if there are any arguments, join them with a single space (`" ".join(argv)`). That is how `Ada Lovelace` becomes one name. If there are no arguments, use `"World"`. Then `hello()` still strips whitespace, so a single argument of `"   "` also falls back to World.
- Line 21: `print(hello(name))` writes the greeting and a newline. The spec requires that trailing newline. `print()` adds it by default.
- Line 22: return `0`, the conventional shell exit code for success. See [[Terminal Basics]] for exit codes.

**Lines 25–26. The `__main__` guard.**

`python3 -m src.hello` sets `__name__` to `"__main__"` inside this file, so `main()` runs. When another file *imports* `hello`, this block does not run. That is why the unit tests can `from src.hello import hello` without accidentally printing a greeting.

## `tests/test_hello.py` — line-by-line

Claude wrote this 58-line file in round 1, also unchanged later. It uses only the standard library, as required. There are **9 tests** in two classes: five for the `hello()` function, and four for the CLI (the spec required two CLI tests; Claude added two more).

```python
import os
import subprocess
import sys
import unittest

REPO_ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
if REPO_ROOT not in sys.path:
    sys.path.insert(0, REPO_ROOT)

from src.hello import hello  # noqa: E402


class TestHelloFunction(unittest.TestCase):
    def test_default(self):
        self.assertEqual(hello(), "Hello, World!")

    def test_named(self):
        self.assertEqual(hello("Ada"), "Hello, Ada!")

    def test_strips_surrounding_whitespace(self):
        self.assertEqual(hello("  Ada  "), "Hello, Ada!")

    def test_empty_falls_back_to_world(self):
        self.assertEqual(hello(""), "Hello, World!")

    def test_whitespace_only_falls_back_to_world(self):
        self.assertEqual(hello("   "), "Hello, World!")


class TestHelloCLI(unittest.TestCase):
    def run_cli(self, *args):
        return subprocess.run(
            [sys.executable, "-m", "src.hello", *args],
            cwd=REPO_ROOT,
            capture_output=True,
            text=True,
            check=True,
        )

    def test_cli_no_args(self):
        result = self.run_cli()
        self.assertEqual(result.stdout, "Hello, World!\n")

    def test_cli_with_name(self):
        result = self.run_cli("Ada")
        self.assertEqual(result.stdout, "Hello, Ada!\n")

    def test_cli_multiple_args_joined(self):
        result = self.run_cli("Ada", "Lovelace")
        self.assertEqual(result.stdout, "Hello, Ada Lovelace!\n")

    def test_cli_whitespace_arg_falls_back_to_world(self):
        result = self.run_cli("   ")
        self.assertEqual(result.stdout, "Hello, World!\n")


if __name__ == "__main__":
    unittest.main()
```

**Lines 1–4.** Imports:

- `os` and `sys` are used to find the repo root and put it on the module search path.
- `subprocess` is used to launch the CLI as a real program, the same way you would type it in a terminal.
- `unittest` is Python's built-in test framework, required by the spec.

**Lines 6–8.** `__file__` is the path of this test file (`.../tests/test_hello.py`). `os.path.abspath` makes it absolute, the first `dirname` is the `tests/` folder, and the second is the **repo root**. That path is inserted at the front of `sys.path` so `from src.hello import hello` works when the test runner starts inside `tests/`.

**Line 10.** Import the function under test. `# noqa: E402` tells style checkers "yes, this import is intentionally after some code," because imports are usually at the top of a file. The path setup has to happen first.

**Lines 13–27. `TestHelloFunction`.** Each method name starts with `test_`, which is how `unittest` discovers tests. `self.assertEqual(actual, expected)` fails the test if the two values differ. These five methods are exactly the first five required cases in `SPEC.md`:

| Test method | Call | Expected result |
| --- | --- | --- |
| `test_default` | `hello()` | `"Hello, World!"` |
| `test_named` | `hello("Ada")` | `"Hello, Ada!"` |
| `test_strips_surrounding_whitespace` | `hello("  Ada  ")` | `"Hello, Ada!"` |
| `test_empty_falls_back_to_world` | `hello("")` | `"Hello, World!"` |
| `test_whitespace_only_falls_back_to_world` | `hello("   ")` | `"Hello, World!"` |

**Lines 30–38. `run_cli`, a helper, not a test.** It is not named `test_...`, so the runner will not treat it as its own test. It starts a new Python process:

- `sys.executable` is the same Python that is running the tests (so you do not accidentally call a different Python).
- `"-m", "src.hello"` is the same form as `python3 -m src.hello`.
- `*args` appends any CLI arguments, such as `"Ada"`.
- `cwd=REPO_ROOT` runs the command from the repo root, which is what you would do by hand.
- `capture_output=True` and `text=True` collect stdout as a string, so the test can check it.
- `check=True` raises an error if the process exits with a non-zero code.

**Lines 40–54. `TestHelloCLI`.** The first two tests are required by the spec. The last two are extras Claude added, and they match extra CLI rules that *are* in the spec (joining multiple arguments, and whitespace falling back to World):

| Test method | Command, in effect | Expected stdout |
| --- | --- | --- |
| `test_cli_no_args` | `python3 -m src.hello` | `"Hello, World!\n"` |
| `test_cli_with_name` | `python3 -m src.hello Ada` | `"Hello, Ada!\n"` |
| `test_cli_multiple_args_joined` | `python3 -m src.hello Ada Lovelace` | `"Hello, Ada Lovelace!\n"` |
| `test_cli_whitespace_arg_falls_back_to_world` | `python3 -m src.hello` with a whitespace argument | `"Hello, World!\n"` |

Notice the expected strings end with `\n`. The spec says the CLI must print a trailing newline. The tests check that precisely.

**Lines 57–58.** If you run this file directly with `python3 tests/test_hello.py`, `unittest.main()` runs the suite. The official command, though, is `python3 -m unittest discover -s tests -v`, which finds this file automatically.

## `.loop/STATE.md`

This is the orchestrator's scoreboard. After round 2 it reads:

```
# Loop State

- Round: 2
- Status: pass
- Claude exit: 0
- Claude changed src/tests: 1
- Test exit: 0
- Codex exit: 0
- Verdict: PASS
- Notes: Round 2 follow-up after prior FAIL. Implementation re-checked against SPEC.md; .loop/ metadata is out of review scope.
```

How to read the numbers:

- Exit `0` means "the command succeeded." See [[Terminal Basics]].
- `Verdict: PASS` is copied from Codex's review.
- `Claude changed src/tests: 1` is a little misleading in round 2: Claude did not edit `hello.py` or the tests. The value is almost certainly `1` because `__pycache__` files appeared under `src/` and `tests/` after the tests ran, and the repo did not yet ignore them.

## `.loop/round-1/` — the first attempt

### `claude-prompt.txt`

The orchestrator's instructions to Claude. The important rules, quoted in substance from the real file:

- Implement the task exactly as specified in `SPEC.md`.
- "You may only create or edit files under src/ and tests/. Do not modify SPEC.md, .loop/, or any other paths."
- Implement `hello(name: str = "World") -> str`, strip whitespace, fall back to `"World"`, and provide the CLI, including joining multiple arguments.
- Write `unittest` tests covering all acceptance criteria, including CLI tests.
- "Do not run the test suite yourself. Do not install packages."

Keeping tests out of Claude's hands is deliberate: the orchestrator runs them the same way every round, and Codex reviews the recorded log.

### `claude.log`

Claude's short report. It created `src/hello.py` and `tests/test_hello.py`, left the `__init__.py` files alone, and listed the two extra CLI tests. It ends with:

```
CLAUDE_EXIT=0
```

That last line is added by the orchestrator from the process exit code.

### `claude-help.txt`

312 lines of `claude --help`, captured in round 1. Useful if you want to see flags such as `-p` / `--print`. It is reference material, not part of the greeting program.

### `test.log`

The real recorded run (9 tests, all `ok`):

```
test_cli_multiple_args_joined (test_hello.TestHelloCLI.test_cli_multiple_args_joined) ... ok
test_cli_no_args (test_hello.TestHelloCLI.test_cli_no_args) ... ok
test_cli_whitespace_arg_falls_back_to_world (test_hello.TestHelloCLI.test_cli_whitespace_arg_falls_back_to_world) ... ok
test_cli_with_name (test_hello.TestHelloCLI.test_cli_with_name) ... ok
test_default (test_hello.TestHelloFunction.test_default) ... ok
test_empty_falls_back_to_world (test_hello.TestHelloFunction.test_empty_falls_back_to_world) ... ok
test_named (test_hello.TestHelloFunction.test_named) ... ok
test_strips_surrounding_whitespace (test_hello.TestHelloFunction.test_strips_surrounding_whitespace) ... ok
test_whitespace_only_falls_back_to_world (test_hello.TestHelloFunction.test_whitespace_only_falls_back_to_world) ... ok

----------------------------------------------------------------------
Ran 9 tests in 0.107s

OK
TEST_EXIT=0
```

`OK` is unittest's summary. `TEST_EXIT=0` is the orchestrator recording `$?`, the shell exit code.

### `codex-prompt.txt`

Tells Codex this is an automated review. It must start with exactly `VERDICT: PASS` or `VERDICT: FAIL`, list numbered issues, pass only if the implementation matches `SPEC.md` and the tests are adequate and passing, and must not modify any files.

The prompt then pastes evidence: `git show` for commit `6e85f59`, and the test log above. That `git show` is why Codex noticed the `.loop/` files — they are listed in the commit alongside `src/hello.py` and `tests/test_hello.py`.

### `codex.log`

A session transcript. The header records how Codex was configured for this run (the exact argv was not saved as its own file, but the log header is first-hand):

```
OpenAI Codex v0.166.0
workdir: /Users/akuksin/projects/ai-dev-loop/hello-world
model: gpt-5.6-sol
provider: openai
approval: never
sandbox: read-only
reasoning effort: xhigh
reasoning summaries: none
```

It also says `Reading additional input from stdin...`, which means the review prompt was piped into `codex exec`. Codex then inspected the spec, the code, the tests, and the commit, and ended with the FAIL verdict and `CODEX_EXIT=0`. Exit 0 here means "Codex itself ran successfully," not "the review passed." The verdict is a separate line of text.

### `codex-help.txt`

118 lines of `codex exec --help`, captured in the round-1 review commit. It documents flags such as `--sandbox` (`read-only`, `workspace-write`, `danger-full-access`) and `-c` / `--config`.

### `REVIEW.md`

The official verdict for the round. Quoted in full on [[How the Loop Works]]: `VERDICT: FAIL` because commit `6e85f59` added `.loop/round-1/` files, which `SPEC.md` line 67 does not allow, even though the product code and all nine tests were fine.

## `.loop/round-2/` — the passing follow-up

There are no help files in this folder; those were only captured in round 1.

### `claude-prompt.txt`

A fix-up prompt, not a blank-slate one. It tells Claude to read `SPEC.md` and `.loop/round-1/REVIEW.md`, fix real problems in `src/` or `tests/`, and **ignore** issues about `.loop/` bookkeeping. If the code already satisfies the spec, make no file changes and say so. Again: do not run tests, do not install packages, do not modify `SPEC.md`, `.loop/`, or git history.

### `claude.log`

Claude reports that no changes were needed, restates that `hello()` and the CLI already match the spec, and explains that the round-1 failure was about `.loop/` files. It ends with `CLAUDE_EXIT=0`.

### `test.log`

Same 9 tests, all `ok`, this time `Ran 9 tests in 0.110s`, then `OK` and `TEST_EXIT=0`.

### `codex-prompt.txt`

Same verdict format as round 1, plus the clarified scope: only judge product code and tests; `.loop/` files must not cause a FAIL; the edit-only rule applies to the coding agent, not to metadata commits. The prompt pastes the current `src/hello.py`, the current tests, the test log, the prior FAIL review, and a short `git log`.

### `codex.log`

The header is the same shape as round 1 (Codex v0.166.0, `sandbox: read-only`, `approval: never`, `reasoning effort: xhigh`, model `gpt-5.6-sol`, prompt from stdin). The session ends with `VERDICT: PASS` and `CODEX_EXIT=0`.

### `REVIEW.md`

```
VERDICT: PASS

1. No issues. Implementation matches `SPEC.md`, required coverage is present, and all 9 tests passed with `TEST_EXIT=0`.
```

## What is *not* a source file

If you clone the repo and run the tests, Python may create `src/__pycache__/` and `tests/__pycache__/`. Those directories hold compiled `.pyc` files. They are ignored by git now. You can delete them any time; Python will recreate them as needed.

Next: [[Terminal Basics]] explains the shell commands behind these logs, including exit codes and how Claude and Codex were invoked.
