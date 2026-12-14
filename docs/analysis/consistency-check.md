# HanziFlow Model Consistency Check

This review compares the proposed requirements and design documents. The verdicts cover the scenarios and rules listed in each row.

| Check | Evidence compared | Result |
|---|---|---|
| 1. Use cases and business process | [UC-02](use-case-spec-UC-02.md), [UC-04](use-case-spec-UC-04.md), [UC-05](use-case-spec-UC-05.md), [UC-08](use-case-spec-UC-08.md) and [BP-01](business-process.md) | Consistent for the inspected paths. Saving a word is optional. A learner can use a free paper or enter Plus checkout when a paper is locked. The process saves every answer. |
| 2. Use cases and sequence diagram | [UC-04](use-case-spec-UC-04.md) and the [Plus sequence](behavior-models.md#sequence-diagram-for-verified-plus-checkout) | Consistent for checkout. Both require a verified link and a confirmed payment before granting Plus. The sequence makes the order and amount checks explicit. |
| 3. Domain and design classes | [Domain concepts](domain-model.md) and [design classes](../design/class-diagram.md) | Consistent for the mapped concepts. The learner owns study attempts. In the design, `LearnerProfile` and `StudyRepository` carry the profile and persistence responsibilities. Plus orders and charges map to `PlusService` and `PlusRepository`. |
| 4. Agreement across diagrams | [BP-01 process diagram](business-process.md#process-diagram), [Plus sequence](behavior-models.md#sequence-diagram-for-verified-plus-checkout) and [ER diagram](../design/data-design.md#entityrelationship-diagram) | Consistent for identity and payment. The process checks the Telegram link, the sequence uses the linked account when opening the order, and the ER design associates orders with `users.telegram_id` and charges with orders. |
| 5. Requirements and models | [SRS](../requirements/srs.md), [traceability matrix](../requirements/traceability-matrix.md), [paper state model](behavior-models.md#state-machine-for-an-hsk-practice-paper) and [architecture](../design/architecture.md) | Consistent for the inspected rules. FR-07 maps to saving and resuming at the first unanswered task. FR-12 maps to the free-paper or Plus access decision. FR-13–14 map to confirmed payment, renewal and refund handling. FR-15–16 map to server-controlled ranked play and friendly rooms for two to four players. |

## Model review outcome

The five checks found no contradictions in the scenarios and rules reviewed.

## Audience research issue resolved

[GitHub issue #1](https://github.com/DOGDARK/HanziFlow/issues/1) identified a gap in the supporting audience research. The materials included HSK participation figures for Central Asia and omitted a separate figure for Russia.

The team added the Russia figure to the [audience analysis](potential-user-analysis.md#russia-and-central-asia) and slide 2. Both now report 29,917 HSK candidates in Russia in 2025, sixth worldwide. The Central Asian figure remains listed separately for 2024.
