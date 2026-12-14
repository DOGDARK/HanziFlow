# HanziFlow Design Class Diagram

The diagram shows planned client models, server services, gateways and repositories. It describes responsibilities and dependencies for the proposed architecture. Method names are design signatures.

![Design class diagram showing the client and service classes used for vocabulary, exam practice, sync, Plus and duels](class-diagram.svg)

[Editable diagrams.net source](../../models/class-diagram.drawio)

| Class | Responsibility |
|---|---|
| `DictionaryViewModel` | Handle search and word entry actions. Pass selected vocabulary to the study flow when it is saved. |
| `StudyController` | Start vocabulary practice, capture an answer and resume a saved paper. Use the content and local persistence interfaces. |
| `LearningContent` | Read versioned dictionary entries, lessons and papers through stable references. |
| `LocalStudyStore` | Maintain local state and queue attempts. A network failure should leave saved answers usable. |
| `StudySyncService` | Reconcile the snapshot and upsert attempts using their stable identifiers. |
| `LearnerProfile` | Carry the internal study key and the optional verified Telegram ID. |
| `TelegramAccountService` | Validate signed Telegram data, preserve an existing link if there is a conflict and resolve the linked ID for protected features. |
| `TelegramGateway` | Verify platform data, request an invoice and validate a payment update through Telegram’s interfaces. |
| `StudyRepository` | Persist learner snapshots and study attempts in D1. |
| `PlusService` | Create orders, validate and record charges, and resolve current access using payment status, expiry and refund state. |
| `PlusRepository` | Persist orders and charges in D1 and deduplicate by provider charge ID. |
| `DuelService` | Match by HSK level, enforce room membership and deadlines, score answers and update ranked ratings only for ranked results. |

## Implementation constraints

- The browser stores an answer before background sync. The server writes a study attempt at most once for the pair `(user_key, attempt_id)`.
- The link from orders and players uses the confirmed numeric Telegram ID. The internal study key remains the identifier for study history.
- The Plus service resolves entitlements on the server. An invoice or pending payment leaves access unchanged until the service receives a matching confirmed charge.
- The class diagram focuses on behaviour and service boundaries. The [ER diagram](data-design.md#entityrelationship-diagram) documents the tables and storage relationships, including those for events and duel rooms.

[Architecture](architecture.md) · [Domain model](../analysis/domain-model.md) · [Data design](data-design.md)
