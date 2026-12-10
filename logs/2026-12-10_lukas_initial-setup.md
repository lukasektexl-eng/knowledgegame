# Session log — initial setup

- **Date:** 2026-12-10
- **Human:** Lukas
- **Claude:** Claude (Sonnet 5.5) in the Claude app
- **Branch / PR:** main (direct push, docs only)

## Goal

Connect to the `knowledgegame` GitHub repo and create the project documentation from Lukas's game concept, so Lukas and a friend can work on it together with their Claudes. All Claude work must be recorded.

## What I did

- Attached and cloned `lukasektexl-eng/knowledgegame` (it only had a one-line README).
- Turned the full "Repo" game concept into separate docs: overview, game design, scoring and number input, question database rules, roadmap.
- Wrote `instructions.md` (workflow for both humans and Claudes) and `progress.md` (status board).
- Wrote `CLAUDE.md` so Claude Code reads the rules and follows the recording rule automatically.
- Created `logs/` with a README, a template and this first log.
- Created `decisions.md` with decided, proposed and open items.

## Files changed

| File | Change |
|---|---|
| README.md | rewritten: project summary and map of the docs |
| CLAUDE.md | created: mandatory rules for every Claude, including the recording rule |
| instructions.md | created: how to work together, git workflow, recording rule |
| progress.md | created: status board and MVP task list |
| game-design.md | created: gameplay, units, language rules, modes, vision |
| scoring-and-input.md | created: accuracy formula, final score, number parsing rules, edge cases |
| question-database.md | created: question fields, file layout, quality rules |
| roadmap.md | created: version 1, 2, 3 |
| decisions.md | created: decision log (D-000 to D-007) |
| logs/README.md, logs/TEMPLATE.md, logs/2026-12-10_lukas_initial-setup.md | created |

## Decisions made

- D-000 and D-007 decided. D-001 to D-006 are proposed or open. See [decisions.md](../decisions.md).

## Things I checked

- Re-calculated every example in the scoring table and the final-score example (83.4%). All match the formula.

## Not finished / problems

- No code and no questions yet.
- Parsing rules in `scoring-and-input.md` section 4 and the edge cases in section 3 are my proposals. They follow the concept but add detail (for example, "answer must be greater than 0"). Lukas and his friend should confirm.
- Friend's GitHub name is not in `instructions.md` yet. The friend must also be added as a collaborator on the GitHub repo (Settings, Collaborators) so they can push.

## Next steps for the next Claude

- Pick the tech stack with the humans (D-001).
- Then start the "Next up" list in [progress.md](../progress.md): skeleton, scoring function with tests, number parser with tests, and the first questions.
