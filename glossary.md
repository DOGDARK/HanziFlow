# HanziFlow Glossary

This glossary defines the terms used in the requirements, models and design documents for the proposed HanziFlow release.

## Learning and HSK preparation

| Term | Meaning in HanziFlow |
|---|---|
| **HSK** | Chinese proficiency examination. HanziFlow plans practice for levels 1–5. Official exams and certification are outside the release. |
| **Pinyin** | Romanisation of Mandarin pronunciation. Learners can use it to search the dictionary. |
| **Dictionary entry** | A searchable record with a stable reference, Chinese characters, pronunciation or pinyin, a meaning and examples where available. |
| **Vocabulary card** | A vocabulary item from an HSK lesson. It has a stable content reference for practice. |
| **Personal set** | A named collection of vocabulary items selected by a learner. A set can be empty, but practice requires at least one item. |
| **Practice mode** | A way to practise the selected vocabulary. The six modes are Flashcards, Learn, Test, Mixed, Match and Brush. |
| **Practice paper** | An ordered set of mock exam tasks for one HSK level and one skill: Listening, Reading or Writing. |
| **Practice task** | An individual question or exercise within a paper, with an answer or scoring rule and any available media or feedback. |
| **Study attempt** | One answer or self-assessment recorded against a vocabulary item or practice task. A repeated upload of the same attempt keeps the same `attempt_id`. |
| **Practice result** | The outcome of a study activity or paper. Exam scores are labelled as practice estimates. |
| **Saved progress** | The answers and study state already recorded for a learner. A paused practice paper resumes at the first unanswered task. |

## Access, accounts and payments

| Term | Meaning in HanziFlow |
|---|---|
| **Telegram Mini App** | The primary way to open HanziFlow inside Telegram. Basic study can also be offered in a browser. |
| **Learner profile** | The record that owns the learner’s study state and attempt history. Its internal identifier is `users.user_key`. |
| **Verified Telegram link** | An optional link from a learner profile to a Telegram account, stored in `users.telegram_id` after server verification. It is required for Stars checkout and live duels. |
| **`user_id` in orders and player records** | The verified numeric Telegram ID referenced by `plus_orders.user_id` and `arena_players.user_id`. Study history uses `user_key`. |
| **Free paper allowance** | The first half of each HSK level and skill’s paper list, rounded up. For example, three of five papers are free. |
| **HanziFlow Plus** | The proposed subscription that unlocks the remaining HSK practice papers for 200 Telegram Stars per 30 days. |
| **Telegram Stars (XTR)** | The payment unit used for Plus checkout inside Telegram. |
| **Plus order** | A record of a requested Plus purchase. An order can remain pending or have one or more confirmed charges, including renewals. |
| **Plus charge** | A payment recorded after confirmation. Its provider charge ID prevents duplicate notifications from granting access twice. |
| **Plus entitlement** | The server’s decision on paid access based on confirmed charges, their validity periods and refund status. Cancelling future renewal keeps the paid period. |

## Duels and system behaviour

| Term | Meaning in HanziFlow |
|---|---|
| **Ranked duel** | A timed vocabulary match for two learners at the selected HSK level. The server scores it and updates the players’ Elo ratings. |
| **Friendly duel** | A vocabulary game for two to four players who join using a room code. It leaves ranked ratings unchanged. |
| **Room code** | A shareable identifier that lets invited players find and join a friendly room with available capacity. |
| **Elo** | A rating used to track results in ranked duels. |
| **Local saving** | Writing study changes to device storage before sending them to the server. |
| **Synchronisation** | Reconciling device and server study state and uploading queued attempts when the connection is available. |
| **Versioned content** | Dictionary, vocabulary and exam resources with stable references that study records can use across releases. |

## Requirements and models

| Term | Meaning in HanziFlow |
|---|---|
| **Actor** | A role outside the system that interacts with it. The learner and Telegram are actors in the use case model. |
| **Use case (UC)** | A user goal and its main and alternative flows, such as taking a practice paper or managing Plus. |
| **Business process** | How activities and decisions are coordinated across the learner, HanziFlow and Telegram during a study session. |
| **Domain model** | The concepts and relationships in the problem area, such as learner profiles, practice papers and study attempts. |
| **Design class diagram** | The planned software classes, their responsibilities and dependencies. |
| **Entity–relationship diagram (ER diagram)** | The data entities and their relationships, including the profile keys used for study, orders and duels. |
| **Multiplicity** | The number of instances that may take part at one end of a relationship. For example, `0..1` means optional and at most one. |
| **Acceptance criterion** | An observable result used to check a requirement, such as reopening a paper at question five after four answers are saved. |
| **Traceability** | The links from a requirement to its source, use case, design reference and expected behaviour. |

[Requirements](requirements/srs.md) · [Use cases](analysis/use-case-specifications.md) · [Domain model](analysis/domain-model.md) · [Architecture](design/architecture.md) · [Data design](design/data-design.md)
