# question-database.md — questions

## 1. Goal

MVP: **at least 50 questions**. The database grows over time.

## 2. Categories

Landmarks, Geography, Animals, Human body, Science, Space, Sports, Entertainment, Everyday life, Technology. (History may be added later.)

Aim for a balanced mix. Do not put two questions about the same fact in one game.

## 3. Required fields for every question

| Field | Meaning |
|---|---|
| `id` | Unique ID, for example `LAN-001`, `ANI-014` (3-letter category code + number) |
| `question` | Simple English, B1 or easier |
| `answer` | Correct number (greater than 0) |
| `unit` | Clear unit text shown by the game |
| `category` | One of the categories above |
| `source` | Name and link of a reliable source |
| `reference_date` | Date the answer was checked. Required when the answer can change |
| `added_by` | Who added it (human name) |

## 4. File layout (proposed)

One file per category so two people never edit the same file:

```
questions/
  landmarks.json
  geography.json
  animals.json
  human-body.json
  science.json
  space.json
  sports.json
  entertainment.json
  everyday-life.json
  technology.json
```

Example entry:

```json
{
  "id": "LAN-001",
  "question": "How tall is the Eiffel Tower?",
  "answer": 330,
  "unit": "Metres (m)",
  "category": "Landmarks",
  "source": "https://www.toureiffel.paris/en",
  "reference_date": "2026-12-10",
  "added_by": "lukas"
}
```

The exact format is not final. See D-002 in [decisions.md](decisions.md).

## 5. Quality rules

1. Check every answer in a reliable source (official site, encyclopedia, scientific body). Write the source down.
2. Say exactly what is measured. Example: "How tall is the Eiffel Tower?" is unclear because of the antenna. Write "How tall is the Eiffel Tower, with its antenna?" or choose another fact.
3. Avoid answers that change often or that sources disagree on. If you must use one, add `reference_date`.
4. Avoid answers of 0 or negative numbers.
5. Avoid answers so large or small that a guess is nearly impossible without a hint.
6. Use B1 English. Read the question aloud: could a teenager with basic English understand it?
7. The unit must make the expected size obvious (for example `Tonnes` for a whale, not `kg`, if the number would be huge).
8. A second person (or a Claude with web search) should double-check new questions before merge. Record the check in the log.

## 6. Question selection (practice mode)

- Pick 5 questions per game from the pool.
- Shuffle. No repeats until the whole pool has been used. Then reshuffle.
- Try to avoid two questions of the same category in the same game when the pool is big enough.

## 7. Progress counter

Questions written so far: **0 / 50**. Update this line when you add questions.
