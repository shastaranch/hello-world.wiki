# Git Basics

Git is the tool that recorded every step of this AI loop. You do not need to be a git expert to follow the demo, but a few ideas make `git log` and `git show` much easier to read.

## What a repository is

A **repository** (or **repo**) is a project folder plus a hidden `.git/` directory where git stores history. This project's public repo is [shastaranch/hello-world](https://github.com/shastaranch/hello-world).

Three layers matter:

```mermaid
flowchart TB
  subgraph WT["Working tree (the files you see)"]
    F[SPEC.md, src/hello.py, tests/, .loop/, ...]
  end
  subgraph ST[Staging area]
    S["The snapshot you have chosen for the next commit<br/>git add puts files here"]
  end
  subgraph HIST[Commit history]
    C1[3c52333 SPEC.md]
    C2[6e85f59 Claude's code]
    C3[c958dc1 tests and FAIL review]
    C2 --> C3
    C1 --> C2
  end
  F -->|git add| S
  S -->|git commit| HIST
```

1. The **working tree** is the files in front of you. You edit these.
2. The **staging area** (also called the index) is a holding area. `git add` says "include this change in the next snapshot."
3. A **commit** is a saved snapshot with a message, an author, and a timestamp. Once committed, that snapshot has a permanent id (until someone rewrites history, which this project does not do).

## Commit hashes

Every commit has a **hash**: a long string of hexadecimal characters that identifies it. People usually quote the first 7 characters, which is enough to be unique inside this repo.

This project's commits, oldest first, with the short hashes you will see in docs and the full hashes git printed:

| Short | Full hash | Message |
| --- | --- | --- |
| `3c52333` | `3c523333baceecdd4a86de09861b8d1ffa5134ea` | Initial commit: SPEC.md and loop state for hello-world |
| `6e85f59` | `6e85f59cd68680f1d5af2dee973816c02f0d1aeb` | Round 1: Claude implementation of hello() and tests |
| `c958dc1` | `c958dc1c828231c1eb77c81b83532ed9701bd517` | Round 1: tests (exit 0) and Codex review (FAIL) |
| `7f7fdf1` | `7f7fdf17b32b53c7f5f0724587c4be721a69193b` | Round 2: Claude fixes per prior review |
| `150a40e` | `150a40e807b310b5c13f4baef864ecfd322f3b97` | Round 2: tests (exit 0) and Codex review (PASS) |
| `a366db2` | `a366db28683487c1051bde79ac01f939f30bb72e` | Add README explaining the loop; add .gitignore and drop `__pycache__` |

Any of the short forms works with the commands below, for example `git show 6e85f59`.

## Everyday git commands

Run these from inside a clone of the repo.

### `git init`

Creates a new, empty repository in the current folder (it writes a `.git/` directory). The orchestrator used this once, before the initial commit. You do **not** need `git init` if you are cloning the existing project; `git clone` already gives you a repo.

### `git status`

Shows what is different between the working tree, the staging area, and the latest commit. Use it often. A clean tree after a successful clone looks like:

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

If you run the tests, Python may create `__pycache__/` folders. With the current `.gitignore`, `git status` should still stay clean, because those files are ignored.

### `git add`

Copies a change from the working tree into the staging area.

```bash
git add src/hello.py tests/test_hello.py
git add .          # stage everything that is not ignored; use thoughtfully
```

### `git commit`

Turns the staging area into a new commit.

```bash
git commit -m "Round 1: Claude implementation of hello() and tests"
```

The `-m` flag sets the commit message. This repo's messages are written so that you can see, from `git log` alone, whether a commit is Claude's work or a test-and-review snapshot.

### `git log`

Shows history, newest first.

```bash
git log --oneline
git log --stat
```

`--oneline` prints one short line per commit. `--stat` adds a file summary. On `main` as pushed, `git log --oneline` is:

```text
a366db2 Add README explaining the loop; add .gitignore and drop __pycache__
150a40e Round 2: tests (exit 0) and Codex review (PASS)
7f7fdf1 Round 2: Claude fixes per prior review
c958dc1 Round 1: tests (exit 0) and Codex review (FAIL)
6e85f59 Round 1: Claude implementation of hello() and tests
3c52333 Initial commit: SPEC.md and loop state for hello-world
```

### `git show`

Opens one commit: the message, the author, the date, and the diff (what changed).

```bash
git show 3c52333    # the spec and empty packages
git show 6e85f59    # Claude's hello() and tests
git show c958dc1    # test.log and the FAIL review
git show 7f7fdf1    # only __pycache__ files; no product-code change
git show 150a40e    # test.log and the PASS review
git show a366db2    # README, .gitignore, cache files removed
```

This is the best way to read the loop. Each round is two commits, on purpose.

### `git diff`

Shows changes that are **not** yet committed (or compares two commits).

```bash
git diff                # unstaged changes in the working tree
git diff --staged       # what is staged for the next commit
git diff 6e85f59 c958dc1
```

The last form answers "what did the review commit add on top of Claude's implementation?"

## `.gitignore`

A `.gitignore` file lists paths git should not track. This repo's file, added in `a366db2`, is:

```
__pycache__/
*.pyc
```

Without it, Python's cache files were committed in `7f7fdf1`. Ignoring them is the usual practice: they are generated, machine-specific, and can be rebuilt by running the tests.

Ignored files can still exist on disk. They just will not show up in `git status` or in new commits.

## Branches and `main`

A **branch** is a named line of history. This project uses a single branch called `main`. After you clone it, `git status` will say `On branch main`.

Other projects often create short-lived branches for a feature or a fix, then merge them into `main`. This demo did not need that: every loop step was committed directly on `main`, in order.

## Remotes, `origin`, push, pull, and clone

A **remote** is a copy of the repo that lives somewhere else, usually on GitHub. The conventional name for "the main remote" is `origin`.

In this project:

```text
origin  git@github.com:shastaranch/hello-world.git
```

That address uses **SSH** (`git@github.com:...`). You can also clone with HTTPS:

```text
https://github.com/shastaranch/hello-world.git
```

Useful commands:

| Command | What it does |
| --- | --- |
| `git clone <url>` | Copy a remote repo onto your machine, including history, and set `origin` |
| `git remote -v` | Show remote names and URLs |
| `git push` | Send your new commits to the remote (needs permission) |
| `git pull` | Fetch new commits from the remote and update your current branch |

`git clone` is the right starting point for exploring this project. See [[Try It Yourself]].

## How GitHub relates

[GitHub](https://github.com/) is a website that hosts git repositories, plus extras such as issues, pull requests, and **wikis**.

- The code is the git repo [shastaranch/hello-world](https://github.com/shastaranch/hello-world).
- Pushing `main` there is what made the commits visible on the web.
- The commit pages, for example [6e85f59](https://github.com/shastaranch/hello-world/commit/6e85f59cd68680f1d5af2dee973816c02f0d1aeb), are the same snapshots `git show 6e85f59` displays locally.

GitHub is not git itself. Git can work entirely on your computer. GitHub is one place a repo can be published.

## How to read this repo's history

A good path through the six commits:

1. `git log --oneline` — get the map.
2. `git show 3c52333` — read the contract and see the empty `src/` and `tests/` packages.
3. `git show 6e85f59` — see Claude add `src/hello.py` and `tests/test_hello.py`, and also the orchestrator's `.loop/round-1/` prompt and log files. That mix is why Codex failed the round.
4. `git show c958dc1` — read `test.log` (`TEST_EXIT=0`) and `REVIEW.md` (`VERDICT: FAIL`).
5. `git show 7f7fdf1` — confirm there is no product-code change, only `__pycache__` files.
6. `git show 150a40e` — read the passing review.
7. `git show a366db2` — see the README, the `.gitignore`, and the cache files being removed.

Times on these commits are Pacific (America/Los_Angeles, UTC-8): the initial commit at 21:27 on December 2, 2026, the two rounds at 21:29–21:30, and the README commit at 21:43.

## The wiki is its own git repo

This wiki is not a folder inside `hello-world`. GitHub stores it as a **separate** repository:

```text
git@github.com:shastaranch/hello-world.wiki.git
```

You can clone it the same way:

```bash
git clone git@github.com:shastaranch/hello-world.wiki.git
```

or:

```bash
git clone https://github.com/shastaranch/hello-world.wiki.git
```

A few differences from the code repo:

- The default branch is **`master`**, not `main`. That is still GitHub's usual default for wikis.
- Pages are Markdown files such as `Home.md` and `How-the-Loop-Works.md`.
- Special files such as `_Sidebar.md` are used by GitHub to draw the menu on the right.
- Publishing a change is the same idea as the code repo: edit, `git add`, `git commit`, `git push` to `origin`.

So when you hear "the hello-world repo" and "the hello-world wiki," think of two git repositories that belong to the same GitHub project, not one folder with two roles.

Ready to try the commands? Continue to [[Try It Yourself]].
