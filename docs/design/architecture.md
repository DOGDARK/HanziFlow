# HanziFlow Architecture Design

## Proposed structure

HanziFlow will use a React and TypeScript client, built with Vite and served as static assets through Cloudflare Pages. Cloudflare Pages Functions will handle synchronisation, subscription processing and live duels. Cloudflare D1 will store remote state. Telegram will provide the Mini App entry point, signed identity data and Stars payments.

| Component | Responsibility |
|---|---|
| Browser or Telegram Mini App client | Render the dictionary, sets, practice, progress, duels and Plus. Read versioned content and keep study state locally. |
| Static content | Serve HSK lessons, dictionary indexes, paper tasks and media. Load large assets when the corresponding feature needs them. |
| Sync and event functions | Restore and save learner snapshots and attempts using a pseudonymous sync identity. Accept allowlisted product events separately from study records. |
| Account linking function | Validate the learner's sync credential and Telegram's signed Mini App data. Store the verified Telegram ID on the existing learner profile. Resolve Plus and duel identity through the stored link. |
| Plus function | Require a linked Telegram account for purchases and account actions. Create the pending order and invoice, validate Telegram payment updates and resolve access from confirmed records. |
| Duel function | Require a linked Telegram account for live play. Manage room creation, matchmaking, player membership, timing, scoring and ranked ratings. |
| D1 | Persist learning state, event records, payment records and duel state. |

## Main interaction paths

1. **Study and resume.** Load the static interface and local learner state. On each answer, save the attempt locally. When the cloud is reachable, merge the remote state with the local snapshot and upload pending changes. Attempt IDs identify repeated uploads.
2. **Link Telegram.** Identify the learner's profile from the sync credential. Verify Telegram's signed data and store the numeric ID in `users.telegram_id`. If another profile already holds that ID, preserve the original link and prompt the learner to recover the linked profile.
3. **Subscribe to Plus.** Resolve the learner's linked Telegram ID and save it as `plus_orders.user_id`. Open the native payment flow from the order. Confirm that the payment update matches the expected user, amount and currency, then record the charge and expiry. Cancelling renewal preserves the remaining paid period. A confirmed refund removes the refunded access.
4. **Play a duel.** Resolve the linked Telegram ID as `arena_players.user_id`, then match the player or join an existing room by code. Use server deadlines and answers to score the round. Ranked results update Elo on the server.

## Choices and trade-offs

| Choice | Reason | Cost accepted |
|---|---|---|
| Telegram Mini App with browser access to basic study | Reduces install friction and gives the app a native payments entry point. | Payments, verified identity and live duels depend on Telegram. Platform rules and outages can affect these flows. |
| Static client plus serverless APIs | Most study screens can load without an application server serving each page. The team can operate a small deployment. | Media still needs network bandwidth. Serverless quotas and database limits constrain high write traffic and concurrent duels. |
| Local-first study with background sync | Learners can keep working when a sync request fails and see immediate progress after answering. | Cross-device state is eventually consistent. Merge rules, retry handling and attempt deduplication add complexity. Browser storage may be cleared or unavailable. |
| SQL tables for durable records and JSON for flexible state | Payment and attempt keys support targeted lookups. JSON accommodates different task and session details. | Queries over nested state are harder to index and verify. Data validation and versioning will need to be handled in the service. |
| Server-controlled Plus and duels | Access and ranked results have a single authoritative source. | Both flows require a live connection. State checks add round trips, and concurrent updates need careful handling. |

## Degraded operation

| Condition | Planned behaviour |
|---|---|
| Sync or D1 is temporarily unavailable | Continue using the local learning state. Retain unsent changes and retry with backoff. Show that progress is pending sync when applicable. |
| A dictionary chunk, image or audio file is unavailable | Keep available content usable and offer a retry for the missing asset. A listening task that needs unavailable audio remains incomplete. |
| Telegram or payment confirmation is unavailable | Keep the free study experience available. Show a pending or unavailable payment state and wait for confirmation before granting access. |
| Matchmaking or live duel service is unavailable | End the waiting state with a retry option. Learners can return to individual practice. Ranked results and Elo require server confirmation. |

The server will keep bot credentials and payment webhook secrets outside the client bundle. The sync credential identifies the learner profile. The verified Telegram identity authorises Telegram-specific actions and is linked to that profile in D1. See the [data design](data-design.md) and [release scope](../requirements/scope.md).
