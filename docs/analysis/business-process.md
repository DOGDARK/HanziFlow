# HanziFlow Business Process Model

## BP-01 Study vocabulary and practise for HSK

HanziFlow will help a learner move from dictionary lookup to vocabulary practice and, optionally, an HSK practice paper. The process begins when the learner looks up a word. It ends when the learner reviews their progress. Telegram participates when the learner chooses to buy Plus.

### Process diagram

![HanziFlow business process diagram with Learner, HanziFlow and Telegram swimlanes](./business-process.png)

[Editable diagram for diagrams.net](../../models/business-process.drawio)

## Main flow

1. **Look up a word.** The learner searches by Chinese characters, pinyin or translation. HanziFlow shows the entry and any available examples. The learner can save the word to a personal set or continue without saving.
2. **Practise vocabulary.** The learner chooses a built-in HSK set or a nonempty personal set and selects a practice mode. HanziFlow records the learner's responses or self-assessments as appropriate for the mode.
3. **Choose an HSK practice paper.** The learner may finish the session after vocabulary practice. To continue, they select an HSK level and a Listening, Reading or Writing paper. HanziFlow opens a free paper or a Plus paper covered by an active subscription.
4. **Complete or pause the paper.** The learner works through the tasks for the selected skill. HanziFlow saves progress after each answer and shows the available feedback. A completed paper shows a practice result. If the learner pauses, they can resume from saved progress.
5. **Review progress.** The learner opens the profile or statistics screen to review their saved study activity and any available results.

## Alternative flows

| Condition | Handling |
|---|---|
| The search returns no matches | The learner can revise the query or continue to the sets screen. |
| A paper requires Plus | HanziFlow offers the paper list and the Plus purchase flow. The learner can return to the list and choose a free paper. |
| The learner chooses Plus | HanziFlow verifies the Telegram identity and checks its link to the current learner profile. If the account is unlinked, the learner can link it before checkout. The server validates Telegram's signed data and records the verified ID in `users.telegram_id`. The order uses that ID as `plus_orders.user_id`. |
| Account linking cannot be completed | HanziFlow returns the learner to the paper list. A Telegram account already linked to a different profile retains its existing link. |
| The learner confirms payment | Telegram processes the payment and sends the result. HanziFlow grants access only after the server verifies the notification against the pending order, account, currency and amount. The selected paper can then open. |
| Payment fails, is cancelled or is still pending | Plus access does not change. The learner can return to the paper list, choose a free paper or retry checkout when appropriate. |
| Cloud sync is unavailable | The client retains locally saved attempts and queues synchronisation for when the connection returns. Payment and live access confirmation require a server response. |

## Related use cases

| Process step | Use cases |
|---|---|
| Dictionary lookup and optional saving | [UC-05](use-case-spec-UC-05.md) Search the Dictionary, [UC-08](use-case-spec-UC-08.md) Save a Word to a Set |
| Set selection and vocabulary practice | [UC-07](use-case-spec-UC-07.md) Manage Vocabulary Sets, [UC-01](use-case-spec-UC-01.md) Practice Vocabulary |
| Paper selection, practice and feedback | [UC-02](use-case-spec-UC-02.md) Take an HSK Practice Exam, [UC-09](use-case-spec-UC-09.md) Review Answers and Explanations |
| Plus checkout | [UC-04](use-case-spec-UC-04.md) Manage a Plus Subscription |
| Progress review | [UC-03](use-case-spec-UC-03.md) Track Learning Progress |

The [release scope](../requirements/scope.md), [use-case specifications](use-case-specifications.md) and [architecture design](../design/architecture.md) define the planned behaviour behind the process.
