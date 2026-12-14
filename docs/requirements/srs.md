# HanziFlow Software Requirements Specification

**Status:** Proposed release requirements.

## 1. Purpose and scope

HanziFlow will help Russian- and English-speaking learners build Chinese vocabulary and prepare for HSK levels 1–5 in short study sessions. The planned experience connects dictionary lookup, vocabulary sets, practice, HSK papers and progress review. The Telegram Mini App is the main entry point. Basic study features will also be available in a browser with an unlinked learner profile.

The [release scope](scope.md) defines the release boundaries. Official HSK certification and scores, a dedicated idiom curriculum, speaking assessment, advertising, a content-review back office and self-service data export or deletion are outside this release.

The planned audience includes exam candidates, beginners, independent learners and classes. [PER-01](../personas/persona-01-hsk-candidate.md) and [PER-02](../personas/persona-02-vocabulary-beginner.md) describe two groups in that audience. The requirements are based on the release scope and use-case model.

## 2. Actors and external interfaces

| Actor or interface | Role |
|---|---|
| Learner | Looks up and saves words, studies, completes practice tasks, views progress and can choose to use duels or Plus. |
| Telegram Platform | Supplies signed Mini App account data and operates the Stars payment flow. A verified link is required for live duels and Stars purchases. |
| Local storage and sync service | Save progress on the device and reconcile outstanding study changes with a D1-backed profile when a connection is available. |
| Versioned learning content | Supplies dictionary entries, examples, lesson data, practice tasks, answers and media by stable references. |

## 3. Functional requirements

### Dictionary, sets and vocabulary practice

| ID | Requirement | Acceptance check |
|---|---|---|
| FR-01 | The learner shall search for entries using Chinese characters, pinyin or Russian or English translations. | A known word can be found through each applicable input type. An unmatched query shows an empty-results state and can be edited. |
| FR-02 | The app shall show the chosen entry's characters, pronunciation or pinyin, meaning in the selected interface language and any available examples. | Entry details show the fields available for that word. An example link opens its entry when that entry is available. |
| FR-03 | The learner shall browse built-in HSK 1–5 vocabulary by level and lesson, and create, rename and update personal sets. | The learner can select one or several lessons, or a full level, and create and edit a personal set. A set without words cannot start practice. |
| FR-04 | The learner shall save an open dictionary entry to a selected personal set, with the option to create a set before saving. | The saved word appears in the destination set. Dismissing the save action leaves the set unchanged. |
| FR-05 | The learner shall practise a nonempty selection in Flashcards, Learn, Test, Mixed, Match or Brush. | All six modes can launch from a populated selection. Flashcards uses self-assessment, Learn allows retries, and Brush provides handwriting practice without presenting it as official scoring. |

### HSK preparation and progress

| ID | Requirement | Acceptance check |
|---|---|---|
| FR-06 | The learner shall select an HSK level and open an accessible paper in a separate Listening, Reading or Writing section. The app shall display which papers require Plus before opening them. | A learner can open an available paper in each skill section and sees a Plus offer when selecting a locked paper. A locked paper remains closed until access is confirmed. |
| FR-07 | The app shall save progress after each HSK answer and allow the learner to resume a paused paper from the saved position. | After answering part of a paper and leaving it, the learner can resume at the next unanswered task with prior answers retained. |
| FR-08 | The app shall provide feedback according to the skill and available task content. Listening allows replay and can show transcript, pinyin and translation after an answer. Reading can show the answer explanation. Writing can show a correction, example or practice assessment. | Each skill shows the applicable feedback for a representative task. Scores and estimated assessments are labelled as practice results. |
| FR-09 | The learner shall view saved activity in the profile, including accuracy, study time, daily activity and HSK vocabulary progress where data supports them. The profile shall show streaks and achievements when applicable. | A new profile shows an empty state. A saved practice attempt is reflected in the relevant statistics. Unanswered or self-assessed items are handled according to the mode. |
| FR-10 | The client shall save study changes locally, queue them when sync is unavailable, and use stable attempt IDs to avoid counting the same attempt twice. | An attempt made during a sync interruption remains available locally. After reconnection it can sync, and repeated delivery of the same attempt ID leaves one recorded attempt. |

### Telegram, Plus and duels

| ID | Requirement | Acceptance check |
|---|---|---|
| FR-11 | To use live duels or Stars checkout, the learner shall link a verified Telegram account to the HanziFlow profile. The server shall validate the sync credential and signed Telegram data before storing the numeric ID. | A valid pair links the profile. Invalid data fails. Attempting to link an ID already assigned to another profile preserves the original link and offers profile recovery. |
| FR-12 | Dictionary, vocabulary practice, progress and duels shall be free to use. For each skill-and-level paper list, the first half, rounded up, shall be available without Plus. Active Plus shall unlock the remaining papers. | With five papers, three open on the free tier and two require Plus. A confirmed active Plus subscription grants access to all five. Live duels still require the account link in FR-11. |
| FR-13 | The Plus screen shall show the price of 200 Telegram Stars per 30 days, renewal terms and cancellation options. Checkout shall open through Telegram. The server shall grant access only after a confirmed payment matches the pending order, account, currency and amount. | The price and renewal terms appear before checkout. Cancelling checkout or receiving an invalid notification leaves access unchanged. A valid confirmed charge grants access for the paid period. |
| FR-14 | The learner shall be able to cancel future renewal and retain access for the remaining paid period. Confirmed renewal shall extend access. A confirmed refund shall remove entitlement associated with the refunded charge. | Cancelling renewal preserves the expiry already paid for. A renewal updates access. Duplicate notifications for a charge do not grant the period twice. A refund is reflected in the entitlement. |
| FR-15 | The learner shall open ranked or friendly word duels. Ranked play shall match two learners in the selected HSK level, use 30 questions and offer paces of 7 or 3 seconds per word. The server shall calculate the result and update the ranked ratings. | Two eligible learners can enter a ranked round. The server enforces the question timing and updates the rating after the result is final. |
| FR-16 | Friendly duels shall support rooms for two to four players. The host shall be able to copy the room code, and invited learners shall be able to join using the code while the room has capacity. | A copied code reaches the intended room when entered. An invalid or full room does not admit an additional player. Friendly play does not change ranked ratings. |

## 4. Data and business rules

| ID | Rule |
|---|---|
| DR-01 | \`users.user_key\` is the primary key for the learner profile and anchors study state, review history and event references. It is derived from a random client credential. |
| DR-02 | \`users.telegram_id\` is a nullable, unique numeric Telegram ID. Unlinked profiles can use basic browser study features. The verified value is referenced by \`plus_orders.user_id\` and \`arena_players.user_id\`. IDs from Telegram are never used as interview participant IDs. |
| DR-03 | A card or practice task has a stable content reference. Each saved attempt carries its own ID, timestamps and mode, plus applicable answer details or scoring. |
| DR-04 | The server determines Plus entitlement from confirmed charge records, the paid period and refund state. The server determines duel membership, accepted answers, deadlines and ranked results. |

The [data design](../design/data-design.md) defines storage, keys and relationships. The [architecture](../design/architecture.md) describes the account-linking and offline recovery flows.

## 5. Quality requirements

| ID | Requirement | Acceptance check |
|---|---|---|
| NFR-01 | The app shall provide Russian and English interface options and support phone-sized layouts. | On a phone-sized viewport, the learner can reach dictionary, sets, practice and profile. Switching language updates navigation, feedback labels and relevant error messages. |
| NFR-02 | Core navigation and actions shall be keyboard operable. Focus shall be visible and feedback shall include text. | Using a keyboard, navigate the main sections, start a practice session, answer and return. Verify that success and failure can be distinguished without relying on colour alone. |
| NFR-03 | Temporary network or sync failures shall preserve local study records when browser storage remains available. The app shall show an actionable retry or unavailable state for failed content loads, checkout or live matchmaking. | Interrupt connectivity during study, then restore it. Local work remains visible, queued attempts eventually sync, and unavailable media or online actions produce a clear status. |
| NFR-04 | Dictionary data and media shall load on demand. A missing or slow audio resource shall not stop the learner from navigating elsewhere. | Open the home and sets screens without requesting all paper audio. Simulate an unavailable listening asset and verify that the learner can retry or leave the task. |
| NFR-05 | Credential and payment checks shall run server-side. The client shall not contain bot or webhook secrets. Product events shall use an allowlist and exclude raw search queries and Telegram display names. | Review the browser package and sample event payloads. Invalid Telegram data and unauthorised payment notifications fail without changing account links or Plus access. |
