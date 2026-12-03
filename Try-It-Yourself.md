# Try It Yourself

This page is a short hands-on path through the public repo. You need a terminal, `git`, and `python3`. You do **not** need Claude or Codex just to run the greeting program, run the tests, or read the history.

Commands assume you are starting from a folder where you are happy to create a `hello-world` directory, for example your home folder or a `projects` folder.

## 1. Clone the repository

With SSH (the form used to publish this repo):

```bash
git clone git@github.com:shastaranch/hello-world.git
cd hello-world
```

If SSH is not set up on your machine, use HTTPS instead:

```bash
git clone https://github.com/shastaranch/hello-world.git
cd hello-world
```

Check that you are on `main` and that the files are there:

```bash
git status
ls -la
```

You should see `SPEC.md`, `README.md`, `src/`, `tests/`, and `.loop/`.

## 2. Run the tests

From the repo root, use the command in `SPEC.md`:

```bash
python3 -m unittest discover -s tests -v
```

You should see nine lines ending in `ok`, then something like:

```text
----------------------------------------------------------------------
Ran 9 tests in 0.1s

OK
```

The exact time will vary. If a test failed, the output would say `FAIL` and the process would exit with a non-zero code (`echo $?` would not print `0`). On this repo as published, they should all pass.

## 3. Run the command-line program

```bash
python3 -m src.hello
python3 -m src.hello Ada
python3 -m src.hello Ada Lovelace
python3 -m src.hello "  Ada  "
```

Expected output, in order:

```text
Hello, World!
Hello, Ada!
Hello, Ada Lovelace!
Hello, Ada!
```

The last one is whitespace being stripped, then greeted. A whitespace-only name falls back to World:

```bash
python3 -m src.hello "   "
```

```text
Hello, World!
```

## 4. Explore the history

Newest first:

```bash
git log --oneline
```

That should print:

```text
a366db2 Add README explaining the loop; add .gitignore and drop __pycache__
150a40e Round 2: tests (exit 0) and Codex review (PASS)
7f7fdf1 Round 2: Claude fixes per prior review
c958dc1 Round 1: tests (exit 0) and Codex review (FAIL)
6e85f59 Round 1: Claude implementation of hello() and tests
3c52333 Initial commit: SPEC.md and loop state for hello-world
```

Then open individual commits. `q` quits the pager if git opens one.

```bash
git show 3c52333
git show 6e85f59
git show c958dc1
git show 7f7fdf1
git show 150a40e
git show a366db2
```

Things to notice:

- `6e85f59` adds both the Python files *and* `.loop/round-1/` prompt and log files.
- `c958dc1` is where Codex writes `VERDICT: FAIL` about those `.loop/` files, even though `test.log` says `OK` and `TEST_EXIT=0`.
- `7f7fdf1` does not change `src/hello.py` or the tests. It only adds `__pycache__` files.
- `150a40e` is the passing review.
- `a366db2` adds the README and `.gitignore`, and removes the cache files.

You can also read the saved artifacts directly, without git:

```bash
cat SPEC.md
cat src/hello.py
cat tests/test_hello.py
cat .loop/STATE.md
cat .loop/round-1/REVIEW.md
cat .loop/round-2/REVIEW.md
less .loop/round-1/claude-prompt.txt
less .loop/round-2/codex-prompt.txt
```

For more on each command, see [[Git Basics]] and [[Terminal Basics]]. For what each file means, see [[File by File]].

## 5. Optional: walk a round by hand

This section is for curiosity, not a required exercise. Repeating the *AI* steps needs Claude Code and the Codex CLI installed and signed in on your machine, and it may use paid quota on those tools. Reading the saved prompts and logs is enough to understand the demo.

If you do try it, use a **copy** of the repo or a throwaway branch so you do not rewrite the published history by accident:

```bash
git checkout -b practice-round
```

A manual round follows the same order as [[How the Loop Works]]:

1. Read `SPEC.md`. That is the contract.
2. Run Claude in non-interactive print mode with a prompt like `.loop/round-1/claude-prompt.txt` (first attempt) or `.loop/round-2/claude-prompt.txt` (fix-up). The documented flag is `claude -p`. Limit Claude to file edits, and do not ask it to run the tests. See [[Terminal Basics]] for what the logs actually recorded.
3. Look at `git status`, then commit only what you intend to commit (`git add` the paths you want, then `git commit`).
4. Run the official test command and save both the output and the exit code:

   ```bash
   python3 -m unittest discover -s tests -v > /tmp/hello-test.log 2>&1
   echo "TEST_EXIT=$?" >> /tmp/hello-test.log
   cat /tmp/hello-test.log
   ```

5. Run Codex in **read-only** review mode with a prompt like `.loop/round-2/codex-prompt.txt` (or a trimmed version you write yourself). The session logs show `codex exec`, `sandbox: read-only`, and the prompt supplied on stdin. Codex must not modify files. Its first line of review should be `VERDICT: PASS` or `VERDICT: FAIL`.
6. Save that verdict and compare it with `.loop/round-1/REVIEW.md` and `.loop/round-2/REVIEW.md`.

If you only want to practice the *non-AI* parts — tests, CLI, git history — steps 1 through 4 of this page are the whole exercise.

## Optional: clone the wiki

The wiki is a second git repository. You do not need it to run the code.

```bash
git clone git@github.com:shastaranch/hello-world.wiki.git
# or: git clone https://github.com/shastaranch/hello-world.wiki.git
cd hello-world.wiki
ls
git log --oneline
```

The default branch is `master`. The pages you are reading are the Markdown files in that repo.

## If something looks different

- `__pycache__` folders may appear after you run the tests. That is normal. They are listed in `.gitignore` and should not show up in `git status`.
- Test times will not match the saved logs (0.107s and 0.110s) exactly.
- If `python3` is not found, try `python` and check that you have Python 3 (`python3 --version`).
- If `git clone` with SSH asks for a key and you do not have one, use the HTTPS URL instead.

Back to the [[Home]] page, or into [[How the Loop Works]] if you want the story of the two rounds again.
