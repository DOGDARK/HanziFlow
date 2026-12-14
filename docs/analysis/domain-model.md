# HanziFlow Domain Model

The model describes the concepts needed to study vocabulary, practise for HSK, use Plus and play word duels. It uses domain terms and business relationships. Storage keys and physical tables are defined in the [data design](../design/data-design.md).

![HanziFlow domain model, including learning content, study records and Telegram-linked activity](domain-model.svg)

[Editable diagrams.net source](../../models/domain-model.drawio)

Repeated labels show the same concept in separate rows to keep the relationships readable. `0..*` means zero or more, `1..*` means one or more, and `0..1` means optional and at most one.

| Concept | Meaning |
|---|---|
| Learner profile | Owns personal study activity. A learner can study in the browser with no Telegram account linked. |
| HSK level and lesson | Levels 1–5 organise vocabulary lessons and practice papers. A lesson supplies vocabulary cards. |
| Vocabulary card and dictionary entry | A course card describes a word in a lesson. A dictionary entry identifies a searchable word and records its writing, pronunciation, meaning and available examples. |
| Vocabulary item and personal set | A vocabulary item is a course card or a reference to a dictionary entry. A personal set groups items selected by the learner. An empty set can exist but cannot launch practice. |
| Practice paper and practice task | A paper belongs to one level and one skill (Listening, Reading or Writing). A paper contains ordered tasks with answers or scoring rules and available media or feedback. |
| Study item and study attempt | A study item is a vocabulary item or practice task. An attempt records one response or self-assessment for that item. Attempts can be grouped into a session. |
| Telegram account | A verified external identity. A linked account resolves to at most one learner profile. |
| Plus order and charge | The order captures the terms of a requested purchase. It can have zero or more confirmed charges, including renewals. A charge records the paid period and refund state. |
| Duel player and room | A player represents a linked Telegram account in duels. A room groups players and holds the round’s level, readiness and result. |

## Business rules

- A learner owns each personal set and study attempt. A learner can own several sets and record multiple attempts against the same content.
- A paper belongs to exactly one HSK level and one skill. The free allowance is the first half of each level-and-skill list, rounded up.
- A browser learner can study before linking Telegram. Plus and live duels require a verified account link.
- The room’s `0..4` association describes possible occupancy over its lifecycle. To play, a friendly room needs two to four players. Ranked play requires exactly two. Friendly results leave ranked ratings unchanged.
- The profile, content and attempt identities are distinct. A Plus order and duel player refer to the verified Telegram identity in the proposed data design.

[Release scope](../requirements/scope.md) · [Use cases](use-case-specifications.md) · [Data design](../design/data-design.md)
