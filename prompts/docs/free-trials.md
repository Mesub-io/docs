# src/docs/free-trials.mdx

Document free trials, from one example: 10 USDC every 30 days, 7 days of
trial, charges on days 7, 37 and 67.
From @https://github.com/Mesub-io/backend (openapi/v1.json,
src/plans/trial-length.ts, src/subscriptions/checkout/trial.ts,
src/subscriptions/unsettled.ts, src/subscriptions/lifecycle/leave.service.ts,
src/pull/calendar.ts, src/pull/trial-lost.ts, src/webhooks/webhook-events.ts),
@https://github.com/Mesub-io/node-sdk 0.3.0 (src/webhooks.ts, src/errors.ts,
src/testing.ts), @https://github.com/Mesub-io/react-sdk 0.2.0
(src/trial.ts, whose sentences are quoted as they are) and
@https://github.com/Mesub-io/frontend (lib/teams/copy.ts, for the button names).
The package versions come first: with an older one nobody can subscribe.
Never write that nothing is charged after a cancellation: the plan's owner can
still pull once on Solana until the period ends. Mesub charges nothing.

One trial per customer (decided 2026-12-24): the plan's own trial is given once
to a wallet, and once to an `external_id` on whichever wallet. A length the
merchant asks for with `trial_days` is always given.

Not published before free trials are open to everybody.
