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
