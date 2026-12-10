# decisions.md — decision log

Add a new entry for every rule or design decision. Never delete old entries. If a decision changes, add a new entry and mark the old one "Superseded by D-xxx".

Status: **Decided**, **Proposed** (needs the other person's OK), **Open** (not discussed yet), **Superseded**.

| ID | Date | Decision | Status | Who |
|---|---|---|---|---|
| D-000 | 2026-12-10 | Game is called "Repo". Core rules (5 questions, percentage accuracy, equal weight, no bonuses) come from the original concept in [game-design.md](game-design.md) and [scoring-and-input.md](scoring-and-input.md). | Decided | Lukas |
| D-001 | 2026-12-10 | Tech stack. Suggestion: plain HTML + CSS + JavaScript, no build step, so it runs in any browser and is easy to host (GitHub Pages). Questions stored as JSON files. | Open (suggestion only) | |
| D-002 | 2026-12-10 | Question file format: JSON, one file per category, fields as in [question-database.md](question-database.md). | Proposed | |
| D-003 | 2026-12-10 | Accuracy shown rounded to 1 decimal place; calculated at full precision. Final score = mean of the unrounded accuracies. | Proposed | |
| D-004 | 2026-12-10 | Daily reset time and time zone for the daily game (version 2). | Open | |
| D-005 | 2026-12-10 | Metric and imperial: how to support both (player toggle? conversion of the guess?). The scoring must stay fair. | Open | |
| D-006 | 2026-12-10 | Emoji colour thresholds for share results (🟩🟨🟧🟥). | Open | |
| D-007 | 2026-12-10 | Collaboration: feature branches + pull requests into `main`; docs-only changes (progress, logs) may go straight to `main`. Every Claude session writes a log in `logs/` and updates `progress.md`. | Decided | Lukas |

## Template for a new entry

```
| D-0xx | YYYY-MM-DD | What was decided and why (one or two sentences). | Decided / Proposed / Open | Name |
```
