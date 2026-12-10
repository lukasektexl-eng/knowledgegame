# game-design.md — Repo game design

## 1. Overview

Repo is a free, browser-based numerical estimation game. Players get questions about real-world facts and must guess the number as closely as possible.

Topics: geography, animals, science, space, human body, sports, history, technology, buildings and landmarks, everyday life, entertainment.

The game should be:

- Easy to understand
- Quick to play
- Challenging but accessible
- Suitable for people with B1 English or lower
- Fun to replay and share with friends

## 2. Core gameplay

Each game has **five questions**. For every question:

1. The player sees the question.
2. The required unit is clearly shown.
3. The player enters a number.
4. The player submits.
5. The correct answer is revealed.
6. The game shows the accuracy in percent.
7. The player continues to the next question.

After five questions the game shows the final score. Each question can be answered only once per game.

Scoring details: [scoring-and-input.md](scoring-and-input.md).

## 3. Units

Every question has a clearly defined unit, and the **game provides the unit**. The player only types the number.

| Question | Unit |
|---|---|
| How tall is Big Ben's tower? | Metres (m) |
| How far is the Moon from Earth? | Kilometres (km) |
| How much does a blue whale weigh? | Tonnes |
| How fast can a cheetah run? | Kilometres per hour (km/h) |
| How long does a human normally live? | Years |
| How many bones are in an adult human body? | Bones |
| How hot is the Sun's surface? | Degrees Celsius (°C) |
| How long is a marathon? | Kilometres (km) |

For international players, support metric and imperial units where it makes sense. (Details to decide: D-005 in [decisions.md](decisions.md).)

## 4. Language rules for questions

Target level: B1 or easier.

- Short sentences
- Common English words
- Simple grammar
- No unnecessary technical terms
- Understandable without extra explanation
- Always give the unit
- The challenge is guessing the number, not understanding English

Good: "How tall is the Eiffel Tower?"
Bad: "What is the approximate architectural elevation of the Eiffel Tower above ground level?"

## 5. Game modes

### Practice mode (MVP)

Unlimited replay. Five questions per game, shuffled. No question repeats until the player has seen the whole pool. Then the pool is shuffled again.

### Daily game (version 2)

- Five new questions every day
- Same five questions for all players on the same day
- Questions do not change during the day
- One consistent daily reset time
- Lets players compare scores, share results without spoilers, and build a streak

## 6. Statistics (version 2)

Track: final score, accuracy per question, personal best, average accuracy over all games, games played, perfect guesses, questions answered, daily streak.

## 7. Sharing (version 2)

Results must be easy to share and must **not reveal answers**.

```
REPO #042

Final accuracy: 83.4%

🟩 95%
🟨 87%
🟨 72%
🟧 63%
🟩 100%

Can you beat me?
```

Colour thresholds for the squares are not decided yet (D-006 in [decisions.md](decisions.md)).

## 8. Multiplayer and competition (future)

- Friend challenges and challenge links (no account needed)
- Global leaderboards, daily rankings, weekly competitions
- Country rankings, personal records
- Everyone in the same challenge gets identical questions

## 9. Monetization (future, never in the way of gameplay)

- Non-intrusive ads
- Sponsored daily questions
- Brand partnerships
- Optional premium features, extra question packs

The basic game stays free. Monetization must never interfere with core gameplay.

## 10. Main principles

- Easy to understand
- Interesting and varied questions
- Guessing should be challenging
- Units always provided
- Scoring is transparent
- Every question has a reliable answer
- Equal chances for all players
- English is never the main difficulty
- A game takes only a few minutes
- The daily experience encourages players to return

## 11. Vision

Repo aims to be a simple but addictive daily browser game. It combines general knowledge, intuition and numerical estimation. Players do not need to be experts. They only need to make their best guess.
