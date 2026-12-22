# src/docs/stop-a-customer.mdx

Document stopping one customer and letting them back, from one example: 10
USDC every 30 days, paid on day 0, stopped on day 8, no free trial.
From @https://github.com/Mesub-io/backend (openapi/v1.json: the stop and
reopen routes, StoppedSubscription, no_charge_until, the subscription.stopped
webhook; src/subscriptions/lifecycle/merchant-stop.service.ts,
src/subscriptions/checkout/merchant-block.ts and return.ts, which says what a
return pays) and @https://github.com/Mesub-io/frontend
(lib/teams/copy.ts, whose button names are quoted as they are).
The first message to the reader: give an external_id, or a stop keeps out one
wallet and not the person.
Never promise that nobody can charge after a stop: the plan's owner still can
on Solana until the customer cancels.

To do when the spec with both routes is copied here: link the stop and reopen
reference pages. To check at release: that @mesub/react 0.2.1 is the version
that reads no_charge_until, and whether @mesub/node has a method for each of
the two routes, to use in place of fetch.
