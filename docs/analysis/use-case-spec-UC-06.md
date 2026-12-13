# UC-06 · Play a Word Duel

[All use cases](use-case-specifications.md)

**Actor.** Learner, Telegram Platform for player identity

**Entry condition.** The learner opens Duels inside Telegram with a verified account linked to their HanziFlow profile and chooses a mode.

## Main flow

1. In ranked mode, the learner selects an HSK level and a pace. The app matches two players.
2. The server provides 30 vocabulary questions and enforces the chosen pace of 7 or 3 seconds per word.
3. The server scores the submitted answers and updates the ranked Elo ratings.

## Alternative flow

For a friendly duel, a learner creates or joins a room using its code. Two to four players can play. The host can copy and share the room code through [UC-10](use-case-spec-UC-10.md).
