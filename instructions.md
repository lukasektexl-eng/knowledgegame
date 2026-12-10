# instructions.md — how we work on Repo together

This file is for both humans and both Claudes. Read it before you do anything.

## 1. The project in one minute

Repo is a browser game where players guess numbers (heights, distances, weights, years...) and are scored by percentage accuracy. Five questions per game. Full details: [game-design.md](game-design.md).

## 2. People

| Human | GitHub | Notes |
|---|---|---|
| Lukas | lukasektexl-eng | Repo owner |
| Kristian | (add GitHub username here) | Collaborator on the repo; use `kristian` in log file names |

Use your first name in lowercase in log file names (for example `lukas`, `kristian`).

## 3. Daily workflow

1. **Pull first.** `git pull --rebase` on `main`.
2. **Pick a task** from "Next up" in [progress.md](progress.md). Move it to "In progress" and write your name and the date. Commit and push this small change straight away so the other person sees it.
3. **Make a branch** for bigger work: `git checkout -b <name>/<short-topic>` (example: `lukas/scoring-function`).
4. **Work in small steps.** Commit often with clear messages (`area: what changed`).
5. **Open a pull request** into `main` when the task is done. The other person reviews it (a human check, even if Claude wrote it).
6. **Write the log** in `logs/` (see section 5) and update [progress.md](progress.md).
7. **Merge, then delete the branch.**

Small docs-only changes (progress, logs) may go straight to `main`. Always `git pull --rebase` before pushing.

## 4. Avoiding conflicts

- Do not both edit the same file at the same time. Say in `progress.md` which files you are touching.
- Questions live in separate category files (see [question-database.md](question-database.md)) so each person can add questions without conflicts.
- Logs are one file per session, so they never conflict.
- `progress.md` and `decisions.md` are shared. Keep edits short and pull right before editing.

## 5. Recording rule (everything our Claudes do is recorded)

Every Claude session, from either person, must end with:

1. A new file in `logs/` named `YYYY-MM-DD_<human>_<topic>.md`, created from [logs/TEMPLATE.md](logs/TEMPLATE.md).
2. An updated [progress.md](progress.md).
3. New entries in [decisions.md](decisions.md) for any rule or design choice.
4. Everything committed and pushed.

Git history is the second record: it shows exactly what changed and when. Do not rewrite history (no force push to `main`).

`CLAUDE.md` in the repo root tells Claude Code to follow this automatically. If you use Claude somewhere else (chat, another tool), paste this section into the first message.

## 6. Rules for questions

- Simple English, B1 or easier, short sentences.
- Every question has an ID, number answer, unit, category, source and (if it can change) a reference date.
- Check the answer in a reliable source before adding. Write the source down.
- Avoid answers that are 0, negative, or very unclear. See [question-database.md](question-database.md).

## 7. Rules for code

- Keep it simple and readable. The game must run in a normal browser.
- Scoring and number parsing must match [scoring-and-input.md](scoring-and-input.md) exactly. Add tests for every example in that file.
- Do not add tracking, ads or paid features in the MVP.
- Tech stack is still open. See [decisions.md](decisions.md).

## 8. When unsure

Ask the human. If the human is not available, choose the simplest option, write the choice in [decisions.md](decisions.md) as "Proposed", and move on.
