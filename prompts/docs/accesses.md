# src/docs/accesses.mdx

Document accesses and plan variants from @https://github.com/Mesub-io/backend,
branch otp-v1 (openapi/v1.json: Accesses, offer-variants, plan offers;
src/offers/offer-variants.ts, src/offers/plan-offers.service.ts,
src/offers/slug-namespace.ts) and the spec, sections 4.1 bis, 4.4 and 9 bis.
One slug for plans and offers, the ladder by period and its prefilled prices,
all or none, the cap on Free, stops_with_plans, a subscriber and a buyer.
The lifetime holder refused a subscription comes from the spec (#765, #771):
check it once merged.

Updated for docs #149: merges, aliases and taking a plan out from the
backend's accesses.service (gives_slug, buyers_hold_slug) and the skills'
mesub-mcp/references/offers-and-accesses.md. Slugs derived from a name,
suffixed when taken; nobody sets one. Grouping is done in the dashboard's
Accesses page; an agent tool for it (backend #798) is not merged, not named.
