# CLAUDE.md — rules for every Claude working on this repo

This repo is a two-person project (two humans, each with their own Claude). Claude Code loads this file automatically. These rules are mandatory.

## Before you start

1. Run `git pull --rebase` to get the newest work.
2. Read `instructions.md` (how we work together).
3. Read `progress.md` (what is done, what is in progress, what is next).
4. Read the 3 newest files in `logs/` so you know what the other Claude did.
5. Do not start work that `progress.md` shows as "In progress" by someone else. Ask the human first.

## While you work

- Follow `game-design.md`, `scoring-and-input.md` and `question-database.md`. They are the source of truth for the game.
- If you want to change a game rule, do not change it silently. Add an entry to `decisions.md` and tell the human.
- Mark the task you take as "In progress" in `progress.md` with the date and your human's name.
- Keep commits small. Use clear messages: `area: what changed` (for example `scoring: add edge case for zero answer`).

## Recording rule (everything must be recorded)

Before you finish ANY session, even a short one:

1. Create a log file `logs/YYYY-MM-DD_<human-name>_<short-topic>.md` from `logs/TEMPLATE.md`. List what you did, which files you changed, what you decided, what is unfinished, and what the next Claude should do.
2. Update `progress.md` (move tasks between sections, set the "Last updated" line).
3. If you made or changed a decision, add it to `decisions.md`.
4. Commit and push everything: code, docs and log. Never leave work only on the local machine.

If a session was only a question with no file changes, still write a short log entry saying what was asked and answered.

## Style

- Write all docs and in-game text in simple English.
- Never invent facts for questions. Every answer needs a real source (see `question-database.md`).
- Do not put secrets (passwords, API keys, tokens) in the repo.
