# HanziFlow requirements traceability matrix

Each row links a release requirement to its origin, the use cases it affects and a specific part of the design. The IDs match the [software requirements specification](srs.md) and the [use-case specifications](../analysis/use-case-specifications.md). The last column describes the expected behaviour at acceptance.

## Functional requirements

| SRS ID | Need or source | Use case | Design reference | Expected behaviour |
|---|---|---|---|---|
| FR-01 | [Beginner profile][beginner] · look up an unfamiliar word from the information the learner remembers | [UC-05](../analysis/use-case-spec-UC-05.md) | [BP-01][process] · word lookup | Characters, pinyin and a supported translation each lead to the relevant entry. |
| FR-02 | [Beginner profile][beginner] · recognise the right meaning before saving a word | [UC-05](../analysis/use-case-spec-UC-05.md) | [Learning data][learning] · DictionaryEntry | The entry shows its meaning and pronunciation, with examples and linked entries where available. |
| FR-03 | [Scope][scope] · study one lesson, several lessons or a personal selection | [UC-07](../analysis/use-case-spec-UC-07.md), [UC-01](../analysis/use-case-spec-UC-01.md) | [Learning data][learning] · sets and word references | A learner can select HSK lessons, create or rename a personal set and see when it is empty. |
| FR-04 | [Beginner profile][beginner] · keep a word found in the dictionary | [UC-08](../analysis/use-case-spec-UC-08.md), [UC-07](../analysis/use-case-spec-UC-07.md) | [BP-01][process] · save to a personal set | Saving puts the word in the chosen set. Closing the prompt leaves the set as it was. |
| FR-05 | [Scope][scope] · practise the same vocabulary in six ways | [UC-01](../analysis/use-case-spec-UC-01.md) | [BP-01][process] · choose set and practice mode | A populated set supports Flashcards, Learn, Test, Mixed, Match and Brush. An empty set cannot start a session. |
| FR-06 | [Exam candidate profile][exam] · choose a paper by skill and level | [UC-02](../analysis/use-case-spec-UC-02.md), [UC-04](../analysis/use-case-spec-UC-04.md) | [BP-01][process] · choose a paper and check access | Listening, Reading and Writing have separate paper lists. A locked paper shows the Plus offer. |
| FR-07 | [Exam candidate profile][exam] · finish a paper across short sessions | [UC-02](../analysis/use-case-spec-UC-02.md) | [BP-01][process] · answer or pause, then save progress | Returning to a paper opens the next unanswered task and retains earlier answers. |
| FR-08 | [Exam candidate profile][exam] · understand a mistake | [UC-09](../analysis/use-case-spec-UC-09.md), [UC-02](../analysis/use-case-spec-UC-02.md) | [BP-01][process] · answer feedback | A learner can replay listening material and review the available transcript, reading explanation or writing feedback. Scores are labelled as practice results. |
| FR-09 | [Scope][scope] · decide what to practise next | [UC-03](../analysis/use-case-spec-UC-03.md) | [Learning data][learning] · study state and attempt history | A recorded session contributes to the applicable progress measures. A new profile shows an empty history. |
| FR-10 | [Architecture][arch] · preserve work during interrupted sync | [UC-01](../analysis/use-case-spec-UC-01.md), [UC-02](../analysis/use-case-spec-UC-02.md), [UC-03](../analysis/use-case-spec-UC-03.md) | [Data design][data] · attempt IDs and queued writes | An offline attempt survives reconnection and is counted once even if uploaded twice. |
| FR-11 | [Scope][scope] · connect Telegram purchases and duels to the correct learner | [UC-04](../analysis/use-case-spec-UC-04.md), [UC-06](../analysis/use-case-spec-UC-06.md) | [Account linking][linking] · sync credential and signed Telegram identity | Valid credentials link the account. A conflicting link preserves the existing profile. |
| FR-12 | [Scope][scope] · free study and a paid extension for exam practice | [UC-01](../analysis/use-case-spec-UC-01.md), [UC-02](../analysis/use-case-spec-UC-02.md), [UC-03](../analysis/use-case-spec-UC-03.md), [UC-04](../analysis/use-case-spec-UC-04.md), [UC-05](../analysis/use-case-spec-UC-05.md), [UC-06](../analysis/use-case-spec-UC-06.md) | [BP-01][process] · free-paper and Plus paths | With five papers in a skill-and-level list, the first three open for free. Plus unlocks the other two. |
| FR-13 | [Scope][scope] · transparent pricing and verified checkout | [UC-04](../analysis/use-case-spec-UC-04.md) | [BP-01][process] · Stars checkout and payment outcome | The offer states 200 Stars per 30 days and renewal terms. Access starts after a matching confirmed payment. |
| FR-14 | [Use-case specifications][ucs] · manage an existing subscription | [UC-04](../analysis/use-case-spec-UC-04.md) | [Data design][data] · orders, charges and entitlement | Cancellation preserves the paid period. Renewal extends it once per charge. A refund removes the corresponding entitlement. |
| FR-15 | [Scope][scope] · competitive vocabulary practice | [UC-06](../analysis/use-case-spec-UC-06.md) | [Architecture][arch] · server-controlled duel | Ranked play pairs two learners at the chosen HSK level for 30 questions at the selected pace. The server records the result. |
| FR-16 | [Use-case specifications][ucs] · invite classmates to a friendly duel | [UC-10](../analysis/use-case-spec-UC-10.md), [UC-06](../analysis/use-case-spec-UC-06.md) | [Data design][data] · arena rooms and players | A shared code admits two to four players within room capacity. Friendly results leave ranked ratings unchanged. |

## Data and quality requirements

| SRS ID | Rule or quality objective | Use cases affected | Design reference | Expected behaviour |
|---|---|---|---|---|
| DR-01 | [Data design][data] · give study records a stable owner | [UC-01](../analysis/use-case-spec-UC-01.md), [UC-02](../analysis/use-case-spec-UC-02.md), [UC-03](../analysis/use-case-spec-UC-03.md) | Learner profile and learning tables | Study state, review history and events refer to the profile by `users.user_key`. |
| DR-02 | [Scope][scope] · support study before a learner links Telegram | [UC-04](../analysis/use-case-spec-UC-04.md), [UC-06](../analysis/use-case-spec-UC-06.md) | [Account linking][linking] · unique optional Telegram ID | An unlinked learner can study. After linking, order and arena-player `user_id` values reference `users.telegram_id`. |
| DR-03 | [Learning data][learning] · identify content separately from attempts | [UC-01](../analysis/use-case-spec-UC-01.md), [UC-02](../analysis/use-case-spec-UC-02.md), [UC-03](../analysis/use-case-spec-UC-03.md), [UC-09](../analysis/use-case-spec-UC-09.md) | Content references and attempt records | Two attempts at one task share its content reference and retain distinct attempt IDs. |
| DR-04 | [Architecture][arch] · enforce access and fair play on the server | [UC-04](../analysis/use-case-spec-UC-04.md), [UC-06](../analysis/use-case-spec-UC-06.md), [UC-10](../analysis/use-case-spec-UC-10.md) | Plus and duel services | A client action alone cannot grant paid access, admit an ineligible player or set a ranked result. |
| NFR-01 | [Scope][scope] · Russian- and English-speaking mobile learners | All learner-facing cases | [UI prototype][ui] · phone layout and navigation | Core sections fit a phone screen and their interface labels follow the chosen language. |
| NFR-02 | [SRS][quality] · accessible navigation and feedback | All learner-facing cases | [UI prototype][ui] · controls and feedback | A learner can navigate by keyboard, see focus and distinguish outcomes through text. |
| NFR-03 | [Architecture][arch] · recover from temporary service failures | [UC-01](../analysis/use-case-spec-UC-01.md), [UC-02](../analysis/use-case-spec-UC-02.md), [UC-03](../analysis/use-case-spec-UC-03.md), [UC-04](../analysis/use-case-spec-UC-04.md), [UC-06](../analysis/use-case-spec-UC-06.md) | [Architecture][arch] · degraded operation | Local work survives a sync interruption. Unavailable online actions show a status or retry path. |
| NFR-04 | [SRS][quality] · keep study responsive as content loads | [UC-05](../analysis/use-case-spec-UC-05.md), [UC-02](../analysis/use-case-spec-UC-02.md), [UC-09](../analysis/use-case-spec-UC-09.md) | [Data design][data] · content assets; [architecture][arch] · unavailable media | Opening the app does not load all paper audio. A missing recording allows retry or navigation away. |
| NFR-05 | [SRS][quality] · protect credentials, payments and learner privacy | [UC-04](../analysis/use-case-spec-UC-04.md), [UC-06](../analysis/use-case-spec-UC-06.md); product events across study cases | [Architecture][arch] · server credentials; [data design][data] · events | Invalid signed data cannot change a link or payment. Client assets exclude secrets; event records exclude raw searches and Telegram display names. |

[scope]: scope.md
[ucs]: ../analysis/use-case-specifications.md
[exam]: ../personas/persona-01-hsk-candidate.md
[beginner]: ../personas/persona-02-vocabulary-beginner.md
[process]: ../analysis/business-process.md
[learning]: ../design/data-design.md#learning-data
[data]: ../design/data-design.md
[linking]: ../design/data-design.md#linking-a-learner-to-telegram
[arch]: ../design/architecture.md
[ui]: ../design/ui/index.html
[quality]: srs.md#5-quality-requirements
