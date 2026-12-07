# src/docs/offers.mdx

Document one-time offers from @https://github.com/Mesub-io/backend, branch
otp-v1 (openapi/v1.json: Offers; src/offers/offers.service.ts,
src/offers/dto/server-offer.dto.ts, src/common/error-codes.ts) and the spec
specs/2026-12-05-otp-v1-solana.md, sections 4.1, 4.4 and 9 bis.
Lifetime or a pass, create with access or new_access, amounts in base units,
where the money goes, edit and archive, statuses, gate with hasAccess, the
codes. A pass bought again extends from its end: from the spec, check it
against the checkout code (#765, #766) once merged.

Updated for docs #149: `mint` beside `token`, new_access by name only, and
the error codes of POST /v1/offers as the spec lists them now.
