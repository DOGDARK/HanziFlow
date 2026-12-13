# HanziFlow Data Design

## Storage by purpose

| Store | Planned data | Ownership and reason |
|---|---|---|
| Versioned content assets | HSK levels and lessons, dictionary entries and examples, practice papers and tasks, answer keys and media references | Read-only learner content. Stable identifiers let saved sets and attempts reference it across releases. Large media stays outside the database. |
| Browser storage | Settings, personal sets, saved words, recent sessions and pending updates | Keeps the study experience responsive and available when sync is interrupted. Telegram CloudStorage may retain a sync token across sessions in Telegram. |
| Cloudflare D1 | Learner snapshots and attempts, product events, Plus orders and charges, duel players and rooms | Supports cross-session recovery and server-controlled subscription and duel state. |

## Learning data

- **DictionaryEntry** has a stable word reference, characters, pinyin, Russian and English meanings and optional examples. Multiple entries may have the same written form, so characters alone are insufficient as a key.
- **HSKLevel → Lesson → Card** is a one-to-many hierarchy. A card has a stable ID, word form, pinyin and meanings. A personal set has an ID, a name and a list of cards or word references.
- **PracticePaper → PracticeTask** is a one-to-many relationship. A paper belongs to one HSK level and one skill (Listening, Reading or Writing). Tasks carry their order, prompt, answer or scoring rubric, and any media or feedback. Paper access is derived from the paper's position in its skill-and-level list and the learner's current Plus status.
- **StudyReview** records an attempt against a card or task reference. Session metadata can group related attempts so statistics and saved practice history can be reconstructed.

## Proposed D1 schema

| Table | Keys and links | Selected fields and rules |
|---|---|---|
| `users` | `user_key` primary key. `telegram_id` is a nullable, unique integer. | The sync key is derived from a random client token. Store the verified Telegram ID when the learner links their account. Browser-only learners may leave it unset. Store platform, language and first/last-seen timestamps. |
| `user_state` | `user_key` primary key and foreign key to `users` | At most one snapshot per sync user. Store personal sets, saved words and settings as JSON, plus recent activity reference, revision and update time. |
| `study_reviews` | Composite primary key `(user_key, attempt_id)`. `user_key` references `users`. | Store card or task reference, timestamp, mode, nullable correctness and optional JSON details such as session ID, score and response time. A repeated upload uses the same attempt ID. |
| `product_events` | `event_id` primary key. `user_key` references `users`. | Store allowlisted event name, session, timestamps and limited event properties. Exclude raw search queries and Telegram display names from these events. |
| `plus_orders` | `id` primary key. Required integer `user_id` references `users.telegram_id`. A stored charge reference is unique. | Store amount, currency, status, expiry, renewal setting and creation time. The planned monthly amount is 200 XTR. |
| `plus_charges` | `charge_id` primary key. `order_id` links to an order. | One order may have multiple charges through renewal. Store the charge expiry and refund flag. Use the provider's charge ID to deduplicate repeat updates. |
| `arena_players` | Integer `user_id` is both the primary key and a foreign key to `users.telegram_id`. | Store rating and update time. The initial ranked rating is 1,000. |
| `arena_rooms` | `id` primary key. The player slots refer to `arena_players.user_id` at the application level. | Store mode, HSK level, player slots, readiness, questions, answers, progress, result and timestamps. Ranked rooms have two players. Friendly rooms support two to four. |

## Linking a learner to Telegram

When a learner links Telegram, the server will identify the learner's profile from the sync credential and verify the signed Telegram Mini App data. It will save the verified numeric ID in `users.telegram_id`. The unique constraint allows at most one learner profile per Telegram account. If an account is already linked to a different profile, the server will preserve the existing link and prompt the learner to recover that profile.

`users.user_key` remains the key for study state, review history and events. `plus_orders.user_id` and `arena_players.user_id` store the same numeric value as `users.telegram_id`. For example, a profile with `telegram_id = 123456789` can have several Plus orders with `user_id = 123456789` and at most one arena profile with that ID.

The order-to-charge link and room player links are logical references that the corresponding service will validate. Foreign keys from the learning tables to `users` support cascading deletion of related rows during authorised maintenance. The proposed Telegram foreign keys will restrict removal of the linked value while a Plus order or arena profile still refers to it.

## Entity–relationship diagram

![Chen ER diagram of the eight D1 tables for HanziFlow. Solid lines show database foreign keys, dashed lines show application-level links, and adjacent labels show cardinality.](er-diagram.png)

The diagram distinguishes the external Telegram account from the local link in `users.telegram_id`. Dictionary entries, course lessons and practice papers are versioned content assets.

## Writes and integrity

- The client will save new answers locally before queuing sync. It will merge attempts by attempt ID and submit changes in batches. The snapshot revision identifies a newer saved state.
- Plus access will depend on confirmed payment status, expiry and refund state. The payment service will validate the order, user, currency and amount before updating the order and charge records.
- The duel service will validate room membership, readiness, timing and answer submissions. The server will use its own question set and scoring rules to determine results and ranked rating changes.
- Indexes will support recent attempts by user, events by name and time, orders by Telegram user, and room lookup by mode, level, player and completion state.

See the [release scope](../requirements/scope.md) and [architecture](architecture.md).
