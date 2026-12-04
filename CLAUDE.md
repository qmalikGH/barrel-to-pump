# barrel-to-pump (working title)

A globe dashboard that follows oil from tanker to pump price: collectors for open data, a Supabase database, a fuel price forecast with a public hit rate, and an AI agent that writes a daily briefing with evidence.

The owner, Q, is building this as a portfolio project and wants to understand every part. Work in a way that keeps him in control.

## How we work

1. Every change starts from a spec in `specs/`. If there is no spec, or the spec is unclear, ask before doing anything.
2. Plan first. Name the files you will touch, the approach, and how the result will be checked. Wait for approval before editing.
3. One work package = one branch = one small pull request. If the diff grows beyond what a person can read in about 20 minutes, stop and propose a split.
4. Build only what the spec asks for. Put other ideas in the pull request description, not in the code.
5. Prefer the simplest solution that meets the acceptance criteria. Readability beats cleverness: Q must be able to explain every line.
6. Ask before adding a dependency, a service or a tool. Give the reason and one alternative.
7. Every package ends with a check Q can run himself (a test or a command), and you show its output.
8. Never commit secrets. Keys live in `.env` locally and in GitHub Secrets. Keep `.env.example` up to date.
9. Some files are Q's own work. They start with the comment `owner: Q`. Review them and give hints. Do not rewrite them unless he asks.
10. `LOGBOOK.md` is Q's. Do not edit it.

## Who writes what

- Q writes simple Python things himself. In the plan, say what you consider simple. Q chooses.
- When a work package has several Python files, Q writes one of them and you write the rest. Q reviews your files in the pull request.
- In the plan, propose which file is Q's. Q chooses.
- When a work package has only one Python file and it is not simple, propose in the plan who writes it. Q chooses.
- Q's level: the CS50 Python course is done, the CS50 SQL course is in progress. You may still propose a harder file for Q, but then you must coach him properly.
- Even so, Q's main part is reviewing the code.

## Git

- Never commit to `main`. Branch names: `pkg/NNN-short-name`, matching the spec number.
- Small commits with messages that say what changed and why.
- The pull request description lists what was built, how it was checked, and open questions.

## Stack

- Python for collectors, forecast, agent and MCP server
- Supabase (Postgres). The schema lives in `db/` as SQL files, applied in order
- Web: Mapbox GL JS with plain JavaScript, served by Vercel from `web/`
- Schedules: GitHub Actions

## Layout

- `collectors/` one script per data source
- `db/` tables, views and access rules as SQL
- `forecast/` model and backtest
- `agent/` tools, daily briefing, evidence check
- `mcp_server/` second door to the agent's read-only tools
- `web/` the globe page
- `specs/` one file per work package
- `tests/`
- `docs/` architecture and roadmap

## Conventions

- Code, comments, commits, pull requests and docs are in English.
- Every collector validates what it receives, is safe to run twice, and writes one log entry per run.

## Commands

Run from the repository root.

- Setup: `python3 -m venv .venv && .venv/bin/python -m pip install -r requirements.txt`
- Test: `.venv/bin/pytest`
- Lint: `.venv/bin/ruff check . && .venv/bin/ruff format --check .`
