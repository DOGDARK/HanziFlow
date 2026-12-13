# HanziFlow Release Scope

## Purpose and audience

HanziFlow will be a mobile-first Telegram Mini App for Russian- and English-speaking learners of Chinese. It will connect dictionary lookup, vocabulary practice and HSK 1–5 preparation so learners can study in short sessions and pick up where they left off. The intended audience includes HSK candidates, beginners, independent learners and classes.

## Included in the proposed release

| Area | Planned capability | Use cases |
|---|---|---|
| Dictionary and sets | Search by Chinese characters, pinyin or translation. Open entries, save words to personal sets and select built-in HSK lessons or levels. | [UC-05](../analysis/use-case-spec-UC-05.md), [UC-07](../analysis/use-case-spec-UC-07.md), [UC-08](../analysis/use-case-spec-UC-08.md) |
| Vocabulary practice | Offer Flashcards, Learn, Test, Mixed, Match and Brush. Save progress and let learners retry missed words where the mode supports it. | [UC-01](../analysis/use-case-spec-UC-01.md) |
| HSK preparation | Provide separate Listening, Reading and Writing practice papers by level. Allow learners to resume a paper and review available explanations, transcripts or corrections. Label results as practice estimates. | [UC-02](../analysis/use-case-spec-UC-02.md), [UC-09](../analysis/use-case-spec-UC-09.md) |
| Progress | Show study activity, accuracy, study time, vocabulary progress, streaks and achievements when the learner has enough activity. | [UC-03](../analysis/use-case-spec-UC-03.md) |
| Duels | Support ranked two-player rounds and friendly rooms for two to four players. Provide a copyable room code for invitations. | [UC-06](../analysis/use-case-spec-UC-06.md), [UC-10](../analysis/use-case-spec-UC-10.md) |
| Plus | Keep the dictionary, vocabulary practice, statistics and duels free. Make the first half of each paper list free, rounding up for an odd number of papers. Offer all papers through Plus at 200 Telegram Stars per 30 days. | [UC-04](../analysis/use-case-spec-UC-04.md) |

Basic study features will be available in a browser with an unlinked learner profile. To use live duels or Stars payments, a learner must link a verified Telegram account to that profile. The first rollout will be a limited pilot. The pilot start date remains open.

## Exclusions and reasons

| Exclusion | Reason |
|---|---|
| Official HSK examination, certification and official scores | HanziFlow will provide practice and feedback. Official assessment and certification remain with exam providers. |
| Dedicated idiom (成语) lessons and speaking assessment | The first release prioritises vocabulary and the three planned exam practice sections. A standalone idiom curriculum and speaking assessment would require separate content and validation. |
| Advertising, sponsorship and affiliate features | These would need separate policy, safeguarding and consent decisions before inclusion. |
| Self-service data export, deletion and analytics consent controls | These controls need their own requirements and acceptance criteria. They remain outside the scope of this release. |
| In-app content error reporting and editorial back office | Reporting, review and resolution require a workflow with clear editorial responsibilities. |

## Related design documents

The [use-case specification](../analysis/use-case-specifications.md) defines the planned user flows. The [data design](../design/data-design.md) and [architecture](../design/architecture.md) define how the proposed system will support them. The [HTML prototype](../design/ui/index.html) shows how learners navigate the app and practise ten words with flashcards.
