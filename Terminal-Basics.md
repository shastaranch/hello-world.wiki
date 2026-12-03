# Terminal Basics

This page is a short introduction to the terminal — the text interface where you type commands — using the same ideas that appear in the hello-world loop. If you can open a terminal, move into a folder, run the tests, and look at a log file, you already know enough to follow this project.

## What a terminal and a shell are

A **terminal** (also called a terminal emulator, or sometimes just "the command line") is a window that accepts text commands instead of mouse clicks.

A **shell** is the program inside that window that interprets what you type. On the Mac that ran this loop, the shell is **zsh**. Other computers might use `bash`. The commands in this wiki work in both.

You type a command, press Return, the shell runs it, and then you get a new prompt.

## The prompt

A **prompt** is the shell's way of saying "I'm ready." It often looks a little like this:

```text
%
```

or:

```text
user@computer ~/projects/ai-dev-loop/hello-world %
```

The exact look varies. You do not type the prompt itself. You type *after* it. In this wiki, examples show only the command, not the prompt:

```bash
pwd
```

## Paths: `~`, `.`, and `..`

A **path** is the address of a file or folder.

| Path | Meaning |
| --- | --- |
| `/Users/akuksin/projects/ai-dev-loop/hello-world` | An **absolute** path. It starts at the root of the disk (`/`) and names every folder along the way. This is the real working directory recorded in the Codex logs. |
| `src/hello.py` | A **relative** path. It is looked up from the folder you are in right now. |
| `~` | Your home folder. `~/projects` is the `projects` folder inside your home directory. |
| `.` | The current folder. |
| `..` | The folder one level up. From `hello-world/src`, `..` is `hello-world`. |

The tests use this idea in Python: they take the path of `tests/test_hello.py`, go up twice (`..` and `..`), and arrive at the repo root.

## Everyday commands

Run these in a terminal to get a feel for them. None of them changes a remote server; they only look at or change files on your machine.

| Command | What it does | Example |
| --- | --- | --- |
| `pwd` | **P**rint **w**orking **d**irectory: tell you where you are | `pwd` |
| `ls` | **L**i**s**t the files in the current folder | `ls`, or `ls -la` for hidden files and details |
| `cd` | **C**hange **d**irectory | `cd ~/projects/ai-dev-loop/hello-world` |
| `cd ..` | Go up one folder | `cd ..` |
| `cat` | Print a whole file to the screen | `cat SPEC.md` |
| `less` | Page through a long file (`q` to quit, arrow keys to move) | `less .loop/round-1/codex.log` |
| `mkdir` | **M**a**k**e a **dir**ectory | `mkdir notes` |
| `cp` | **C**o**p**y a file | `cp SPEC.md SPEC.bak.md` |
| `mv` | **M**o**v**e or rename | `mv SPEC.bak.md /tmp/` |
| `rm` | **R**e**m**ove (delete) a file | `rm /tmp/SPEC.bak.md` |

### A warning about `rm`

`rm` deletes immediately. It does not move the file to a Trash folder. Be especially careful with `rm -r` (delete a folder and everything inside it) and never experiment with `rm -rf /` or `rm -rf ~`. If you are not sure, do not run `rm`. Listing with `ls` and reading with `cat` or `less` is always safe.

Hidden files and folders start with a dot, such as `.gitignore` and `.loop/`. Plain `ls` hides them; `ls -la` shows them.

## Pipes and redirection

Commands can send their output places other than the screen. The hello-world logs are built this way.

| Symbol | Name | Meaning |
| --- | --- | --- |
| `>` | Redirect | Write output to a file, **replacing** the file if it exists |
| `>>` | Append | Write output to the end of a file, keeping what was already there |
| `\|` | Pipe | Send the output of one command to the input of the next |
| `2>&1` | Merge streams | Send error output (stream 2) to the same place as normal output (stream 1) |

Examples:

```bash
# Save test output to a file, including any errors
python3 -m unittest discover -s tests -v > test.log 2>&1

# Add one more line to that file without erasing it
echo "TEST_EXIT=$?" >> test.log

# Page through a long log
less .loop/round-1/codex.log

# Search a log (the part after the pipe is a second command)
grep VERDICT .loop/round-1/REVIEW.md
```

The orchestrator saved each round's test output in `.loop/round-N/test.log` and then appended `TEST_EXIT=...`. The same pattern appears in `claude.log` (`CLAUDE_EXIT=...`) and `codex.log` (`CODEX_EXIT=...`).

## Exit codes and `$?`

When a command finishes, it returns a small integer called an **exit code** (or status).

- `0` means success.
- Any other number means failure. For example, `python3 -m unittest` returns non-zero if a test failed.

In the shell, `$?` is the exit code of the command that just finished:

```bash
python3 -m unittest discover -s tests -v
echo $?
```

If the tests passed, that prints `0`.

That is how `TEST_EXIT` works in this repo. The test log from round 1 ends with:

```
OK
TEST_EXIT=0
```

`OK` was printed by unittest. `TEST_EXIT=0` was recorded by the orchestrator from the exit code. The same idea applies to `CLAUDE_EXIT=0` and `CODEX_EXIT=0`.

One important nuance: **Codex exiting 0 does not mean the review passed.** It means the `codex exec` program itself ran successfully. The review result is a line of text, `VERDICT: PASS` or `VERDICT: FAIL`, in `REVIEW.md`. In round 1, `CODEX_EXIT=0` and `VERDICT: FAIL` appear together, and that is consistent.

## Environment variables and `PATH`

An **environment variable** is a named value the shell provides to programs. You can see some of them with:

```bash
env
echo $PATH
```

`PATH` is a list of folders the shell searches when you type a command name such as `python3`, `git`, `claude`, or `codex`. If a program is "installed" but the shell says `command not found`, it usually is not on `PATH`.

You do not need to change `PATH` to use this repo. You only need `python3` (and, if you want to repeat the AI steps, `claude` and `codex` signed in on that machine).

## Running the tests

From the repo root:

```bash
python3 -m unittest discover -s tests -v
```

What the pieces mean:

| Piece | Meaning |
| --- | --- |
| `python3` | The Python 3 program |
| `-m unittest` | Run the standard library `unittest` module as a program |
| `discover` | Find tests automatically (files named `test_*.py`) |
| `-s tests` | Start the search in the `tests/` folder |
| `-v` | Verbose: print each test name and `ok` or `FAIL` |

This is the exact command in `SPEC.md`, and it is the command whose output was saved in both `test.log` files. All 9 tests passed in both rounds.

To run the greeting program itself:

```bash
python3 -m src.hello
python3 -m src.hello Ada
python3 -m src.hello Ada Lovelace
```

## The Claude and Codex commands used in the loop

The orchestrator saved the **prompts**, the **session logs**, and (in round 1) the tools' **help text**. It did not save a separate file whose only contents are the exact command lines. What follows is taken from those real artifacts, not from guesswork about unrecorded flags.

### Claude Code: `claude -p`

`-p` (also called `--print`) is the non-interactive flag. From the captured `.loop/round-1/claude-help.txt`:

> Claude Code - starts an interactive session by default, use `-p`/`--print` for non-interactive output

The loop used that print mode so Claude would read the prompt, edit files, print a short report, and exit. The prompt for each round is in `.loop/round-N/claude-prompt.txt`. Claude's report is in `.loop/round-N/claude.log`.

The prompt and the README both say Claude was limited to reading and editing files (not running the test suite, not installing packages, not touching `SPEC.md` or `.loop/`). The help text documents the flags that can restrict tools, including `--allowedTools` / `--allowed-tools` and `--tools`, but the precise flag list from the orchestrator's invocation was not written down in the repo.

A typical non-interactive shape, with the prompt provided as input, looks like:

```bash
claude -p < .loop/round-1/claude-prompt.txt
```

Do not treat that one-liner as a bit-for-bit copy of the original argv; it is the documented `-p` mode plus the saved prompt file.

### Codex CLI: `codex exec`

The captured `.loop/round-1/codex-help.txt` starts:

```text
Usage: codex exec [OPTIONS] [PROMPT]
```

and notes that if no prompt argument is given, instructions are read from **stdin**. That matches the session logs, which begin with:

```text
Reading additional input from stdin...
```

The same logs record the settings Codex actually ran with, in both rounds:

```text
OpenAI Codex v0.166.0
workdir: /Users/akuksin/projects/ai-dev-loop/hello-world
model: gpt-5.6-sol
provider: openai
approval: never
sandbox: read-only
reasoning effort: xhigh
reasoning summaries: none
```

Those values line up with flags documented in the captured help, especially:

- `codex exec` — non-interactive mode
- `-s` / `--sandbox read-only` — Codex can inspect the repo but cannot change files
- `-m` / `--model` — select the model (`gpt-5.6-sol` in the log)
- `-c` / `--config` — override other settings from config, such as reasoning effort

A command that matches the log header and the help text looks like this (prompt piped on stdin, sandbox read-only):

```bash
codex exec --sandbox read-only --model gpt-5.6-sol < .loop/round-2/codex-prompt.txt
```

Again, the **header in `codex.log`** is the authoritative record of how the review was configured. The line above is the shape that help text and that header agree on; the orchestrator did not check in the literal argv.

After Codex exited, the orchestrator saved the short verdict as `REVIEW.md` and appended `CODEX_EXIT=0` to the log.

## Cheat sheet

| You want to... | Command |
| --- | --- |
| See where you are | `pwd` |
| List files, including hidden ones | `ls -la` |
| Enter the repo | `cd ~/projects/ai-dev-loop/hello-world` |
| Read a short file | `cat SPEC.md` |
| Page a long log | `less .loop/round-1/codex.log` |
| Run the tests | `python3 -m unittest discover -s tests -v` |
| Save test output and its exit code | `python3 -m unittest discover -s tests -v > test.log 2>&1; echo "TEST_EXIT=$?" >> test.log` |
| Run the greeting CLI | `python3 -m src.hello Ada` |
| See if the last command succeeded | `echo $?` |
| Find the verdict | `cat .loop/round-2/REVIEW.md` |

When you are ready to look at history instead of files, go to [[Git Basics]]. To try the commands on a clone of this repo, go to [[Try It Yourself]].
