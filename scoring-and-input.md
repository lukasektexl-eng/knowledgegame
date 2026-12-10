# scoring-and-input.md — scoring and number input

This file is the source of truth for scoring and number parsing. Code and tests must match it exactly.

## 1. Accuracy per question

Repo uses percentage accuracy, not points.

```
Accuracy = max(0, 100 − (|Guess − Answer| / Answer × 100))
```

- Minimum 0%, maximum 100%.
- Over- and under-estimating are treated the same, by relative difference.
- The answer must be greater than 0 (see edge cases).

### Examples (correct answer = 100)

| Guess | Accuracy |
|---|---|
| 100 | 100% |
| 99 | 99% |
| 95 | 95% |
| 90 | 90% |
| 75 | 75% |
| 49 | 49% |
| 150 | 50% |
| 200 | 0% |
| 300 | 0% |

## 2. Final score

Every question has equal weight. The final score is the arithmetic mean of the five accuracies.

| Question | Accuracy |
|---|---|
| 1 | 95% |
| 2 | 87% |
| 3 | 72% |
| 4 | 63% |
| 5 | 100% |
| **Final** | **83.4%** |

`(95 + 87 + 72 + 63 + 100) / 5 = 83.4`

No bonus points. No time bonus.

## 3. Edge cases (proposed, confirm in decisions.md)

- **Answer = 0 or negative:** do not use such questions (division by zero). Reword the question instead (for example ask for a positive quantity).
- **Rounding:** compute with full precision, show accuracy rounded to 1 decimal place. See D-003.
- **Empty or invalid input:** the Submit button stays disabled and a short message explains what to type.
- **Very large guesses:** accuracy is simply 0%. No crash.

## 4. Flexible number input

Players can type numbers in many formats. The game must understand them.

| Input | Meaning |
|---|---|
| 14400 | 14,400 |
| 14 400 | 14,400 |
| 14,400 | 14,400 |
| 14.400 | 14,400 **or** 14.4 (ambiguous) |
| 14.5 | 14.5 |
| 14,5 | 14.5 |
| 1 000 000 | 1,000,000 |
| 14.4k | 14,400 |
| 2.5m | 2,500,000 |

Shortcuts: `k` = thousand, `m` = million, `b` = billion. Decimals must work.

### Ambiguous input

If an input has two valid meanings (for example `14.400` or `14,400`), the game shows both and lets the player pick the intended number **before** submitting. Never guess silently.

Parsing rules to implement and test (proposed):

1. Trim spaces at the ends. Remove inner spaces used as thousands separators (`14 400`).
2. If the input ends with `k`, `m` or `b` (any case), multiply by 1,000 / 1,000,000 / 1,000,000,000.
3. If the number has both `.` and `,`, the last one is the decimal separator, the other is a thousands separator.
4. If the number has a single separator followed by exactly 3 digits (`14.400`, `14,400`), it is ambiguous: offer both readings.
5. If the number has a single separator followed by 1, 2 or 4+ digits (`14.5`, `14,5`, `3.14159`), treat it as a decimal.
6. If a separator appears more than once and always before groups of 3 digits (`1,000,000`), treat it as a thousands separator.
7. Anything else is invalid.

Every row of the table in section 4 must be a unit test.
