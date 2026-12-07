# src/docs/checkout.mdx

Document checkout links from the spec, sections 4.2, 4.3, 5.1, 6.5, 7 and
9 bis, and @https://github.com/Mesub-io/backend, branch otp-v1
(src/purchases/purchases.service.ts for openFor and cancel, the purchase
cancel codes) and the purchase object of #770 (openapi/v1.json, Purchase).
The route POST /v1/offers/:id/checkouts, its body, its answer's `url`, and the
purchase routes GET /v1/purchases and POST /v1/purchases/:id/cancel were
written before the backend shipped them (#765, #766): check them once merged,
then link the reference pages.
Express, Next.js and NestJS tabs for the link. The network fee: 0.01 of a
stable token, the network fee in SOL for a SOL purchase. No Mesub fee.

Updated for docs #149 (backend #759): success_url and cancel_url from the
backend's return-url check (https, or http on a loopback host, 2,048
characters, no credentials). The network fee per token from checkouts.service
(0.01 of a listed stablecoin, a cent's worth of another quoted token, SOL
otherwise). /v1 has no route to cancel a purchase: the cancel section was
removed. GET /v1/purchases and /v1/purchases/:id from backend #800, branch
800-otp-v1-purchases, not merged when written; no @mesub/node method yet.
