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

DECISION PENDING, one trial per customer: today the plan's trial is once per
wallet, so a second wallet gets a second trial, with the same external_id and
after a stop too. If it becomes once per external_id, change "Who gets it",
the table and the text of "Set the trial of one customer", and the "another
wallet" line of "Stop a customer in their trial" (10 USDC, day 35). Remove
"One trial per person", which does it by hand, and its links. In
src/docs/quickstart.mdx, change the free trial line of "How Mesub recognizes a
customer".

To check at release: which @mesub/node sends trial_days, to use in place of
fetch. Not published before free trials are open to everybody.
