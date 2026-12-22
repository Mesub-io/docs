# src/docs/free-trials.mdx

Document free trials, from one example: 10 USDC every 30 days, 7 days of
trial, charges on days 7, 37 and 67.
From @https://github.com/Mesub-io/backend (src/plans/trial-length.ts,
src/subscriptions/checkout/trial.ts, src/subscriptions/unsettled.ts,
src/subscriptions/lifecycle/leave.service.ts and merchant-stop.service.ts,
src/pull/calendar.ts, src/pull/trial-lost.ts, src/webhooks/webhook-events.ts),
@https://github.com/Mesub-io/node-sdk 0.3.0 (src/webhooks.ts, src/errors.ts,
src/testing.ts) and @https://github.com/Mesub-io/react-sdk 0.2.0
(src/trial.ts, whose sentences are quoted as they are).
The package versions come first: with an older one nobody can subscribe.
Never write that nothing is charged after a cancellation: the plan's owner can
still pull once on Solana until the period ends. Mesub charges nothing.

Written before the backend served trials. To check when it does: where the
dashboard sets the trial and stops a subscription, and that
`POST /v1/subscriptions` takes `trial_days` and `reopen`.
Not published before then.
