# UC-04 · Manage a Plus Subscription

[All use cases](use-case-specifications.md)

**Actor.** Learner, Telegram Platform

**Entry condition.** The learner opens Plus inside Telegram with a verified account linked to their HanziFlow profile and can pay with Stars.

## Main flow

1. The app shows the price of 200 Telegram Stars per 30 days, renewal terms and cancellation options.
2. The learner chooses Subscribe. Telegram opens its payment sheet and the learner confirms the purchase.
3. After Telegram confirms payment, HanziFlow grants access to all HSK practice papers for the paid period.

## Alternative flow

A failed or abandoned purchase leaves access unchanged. A confirmed renewal extends access. Cancelling renewal keeps access until the paid period ends. A confirmed refund removes the refunded access.
