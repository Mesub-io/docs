# src/docs/accesses.mdx

Document accesses and plan variants from @https://github.com/Mesub-io/backend,
branch otp-v1 (openapi/v1.json: Accesses, offer-variants, plan offers;
src/offers/offer-variants.ts, src/offers/plan-offers.service.ts,
src/offers/slug-namespace.ts) and the spec, sections 4.1 bis, 4.4 and 9 bis.
One slug for plans and offers, the ladder by period and its prefilled prices,
all or none, the cap on Free, stops_with_plans, a subscriber and a buyer.
The lifetime holder refused a subscription comes from the spec (#765, #771):
check it once merged.
