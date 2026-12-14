# HanziFlow Behavior Models

These models describe two planned flows. The state machine covers answering, pausing and resuming an HSK paper. The sequence diagram covers a verified Plus purchase.

## State machine for an HSK practice paper

**Use cases.** UC-02 and UC-09. **Requirements.** FR-06–08 and FR-10.

![State machine showing a paper in progress, paused, completed and under review](practice-paper-state.svg)

[Editable state diagram](../../models/practice-paper-state.drawio)

| From | Event, condition and action | To |
|---|---|---|
| Initial | Open an available paper. A free paper or active Plus satisfies access. | In progress |
| In progress | Submit an answer with tasks remaining. Save the answer and advance. | In progress |
| In progress | Pause. Retain the saved answers and current position. | Paused |
| Paused | Resume. Open the first unanswered task with prior answers retained. | In progress |
| In progress | Submit the final answer. Save it and show the practice result. | Completed |
| Completed | Open available feedback. | Reviewing feedback |
| Completed or Reviewing feedback | Exit the result or review screen. | End of this interaction |

The application checks access before this state machine starts. For a locked paper the learner can choose a free paper or use the Plus flow. The reading, writing and listening screens show the feedback available for each task. Listening audio can be replayed. A sync failure leaves the local attempt available and queues it for later delivery. Leaving the interaction retains the stored study history.

[UC-02 Take an HSK Practice Exam](use-case-spec-UC-02.md) · [UC-09 Review Answers and Explanations](use-case-spec-UC-09.md)

## Sequence diagram for verified Plus checkout

**Use case.** UC-04. **Requirements.** FR-11–14 and DR-04.

![Sequence diagram showing verified Plus checkout across the learner, Mini App, Plus service, Telegram and D1](plus-checkout-sequence.svg)

[Editable sequence diagram](../../models/plus-checkout-sequence.drawio)

1. The linked learner selects Subscribe after seeing the offer and renewal terms. The Mini App requests checkout.
2. The Plus service resolves the verified Telegram account and stores a pending order. If linking is required, the learner completes verified account linking before checkout.
3. The service requests an invoice for **200 XTR per 30 days**. The Mini App opens Telegram’s payment sheet.
4. Telegram sends the payment notification. The service validates the notification and matches the account, order, currency and amount.
5. The service records the charge once and updates the expiry. The Mini App refreshes access from the service. A cancelled, pending or invalid payment leaves access unchanged.
6. A confirmed renewal extends access once per distinct charge. Cancellation of future renewal preserves the paid period. A confirmed refund removes the refunded entitlement.

[UC-04 Manage a Plus Subscription](use-case-spec-UC-04.md) · [Business process and payment branch](business-process.md) · [Architecture](../design/architecture.md)
