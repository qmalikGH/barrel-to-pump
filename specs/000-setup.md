# 000 Setup

Status: approved

## Goal

After a fresh clone, one command sets the project up, one runs the tests and one runs the linter. Every pull request runs the tests and the linter automatically.

## Context

Every later package ends with a check Q can run (rule 7 in `CLAUDE.md`). That needs a working test command first. The "Commands" section of `CLAUDE.md` is waiting for this package. There is no project code yet, so this is the cheapest moment to set the tools up.

GitHub Actions is already part of the stack for schedules, so using it for the checks adds no new service.

## In scope

- A Python environment that is created with one documented command
- One file that lists the project's dependencies with fixed versions
- One first test, so the test command has something to run
- Configuration for the linter and the formatter
- A GitHub Actions workflow that runs the linter and the tests on every pull request
- `.env.example`, without keys for now, with a comment that says what the file is for
- `.gitignore` entries for the environment folder and the tool caches
- The "Commands" section in `CLAUDE.md`: setup, test, lint

## Out of scope

- Any collector, database, forecast, agent or web code
- Empty folders for later packages. A folder appears with its first file
- Accounts or keys for Supabase, Mapbox or Vercel
- Scheduled workflows. They come with the first collector
- README text

## Acceptance criteria

1. On a fresh clone, the setup command finishes without errors.
2. Every dependency in the dependency file has one exact version.
3. The test command reports at least one passed test and no failed test.
4. The lint command checks the style rules and the formatting, and reports no findings.
5. A pull request starts the workflow, and the workflow finishes green.
6. With one test broken on purpose, the workflow finishes red.
7. Git ignores a file named `.env`.
8. After the setup, test and lint commands have run, git shows no new untracked files.
9. `.env.example` exists and contains no secret.
10. `CLAUDE.md` lists the three commands, and each works exactly as written.
11. The pull request adds nothing that is listed under "Out of scope".

## How to check

The three commands:

- Setup: `python3 -m venv .venv && .venv/bin/python -m pip install -r requirements.txt`
- Test: `.venv/bin/pytest`
- Lint: `.venv/bin/ruff check . && .venv/bin/ruff format --check .`

Steps 1 to 4 and 7 to 8 run in a fresh clone. Steps 5 and 6 are on GitHub.

1. Clone the repository into a new folder and run the setup command from `CLAUDE.md`. Expected: it ends without an error.
2. Open the dependency file. Expected: every dependency has one exact version, not a range.
3. Run the test command. Expected: a line that reports at least 1 passed and 0 failed.
4. Run the lint command. Expected: a message that nothing was found, for the style rules and for the formatting.
5. Open the pull request on GitHub and look at the "Checks" tab. Expected: the workflow is listed with a green tick.
6. Change the first test so that it fails, push that as a temporary commit, and look at "Checks" again. Expected: a red cross. Then remove the temporary commit before merging.
7. Run `touch .env` and then `git status --short`. Expected: `.env` is not in the output.
8. After steps 1, 3, 4 and 7, run `git status --short`. Expected: no output at all.
9. Open `.env.example`. Expected: comments only, no values.
10. Compare the three commands used in steps 1, 3 and 4 with the "Commands" section in `CLAUDE.md`. Expected: they are identical.
11. Run `git diff --stat main` on the package branch. Expected: only files from the "In scope" list.

## Decisions needed

The recommended choice comes first. Q decides.

| Decision | Recommended | Reason | Alternative |
|---|---|---|---|
| Environment and installing | `venv` and `pip` with a `requirements.txt` | Built into Python and known from CS50. Every step is visible | `uv`: faster, one tool for everything, already installed on Q's machine. It hides steps that are worth seeing once |
| Test runner | `pytest` | Known from CS50. Tests are short and readable | `unittest`: built into Python, no dependency, more code per test |
| Linter and formatter | `ruff` | One tool does both jobs, with one configuration | `flake8` and `black`: two tools, two configurations |
| Python version | 3.14, the version installed on Q's machine | The same version locally and in the workflow avoids "works on my machine" | 3.13, if a library needed later does not support 3.14 |

Decided by Q on 2026-12-04: the recommended choice in all four rows.

## Open questions

1. What does the first test check? There is no project code yet. Proposal: it checks that the running Python version is the agreed one. That is a real check (it catches a wrong environment) and it needs no invented code. The other option is a small helper function that a later package needs, but no spec asks for one yet.

   Answered by Q on 2026-12-04: the first test checks that the running Python version is 3.14.

## New concepts

- **Virtual environment**: a folder that holds this project's own Python packages, so that projects do not disturb each other.
- **Fixed (pinned) versions**: writing the exact version of every dependency, so the project installs the same way tomorrow, on another machine and in the workflow.
- **Linter**: a program that reads code without running it and points out likely mistakes and style problems.
- **Formatter**: a program that rewrites the layout of code (spaces, line breaks) in one fixed style.
- **Continuous integration (CI)**: a server runs the checks on every pull request, so a broken change is noticed before it is merged.
- **Exit code**: the number a command returns when it ends. 0 means success. The workflow turns red when a command returns anything else.
