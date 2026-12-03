# NEXORA — Product wedge decision (2026-12-03)

## Decision

For the first sellable release, position NEXORA as a **multilingual, shareable mini-store and product-page tool for independent sellers and jastipers**, with structured buyer inquiries. Do not position the first release as a full global multi-vendor marketplace or payment processor.

This is a product-scope decision based on the public technical scan already recorded in [Competitive Review — 2026-11-21](./COMPETITIVE-REVIEW-2026-11-21.md). It is not evidence of customer demand or willingness to pay.

## Why this is the lower-risk first product

| Publicly documented alternative | Existing strength documented in its public README | NEXORA implication |
|---|---|---|
| Spree | Broad headless commerce, marketplace/seller functions, localized market configuration | Do not compete feature-for-feature with a mature commerce engine |
| Mercur | Open-source multi-vendor layer, vendor onboarding/catalogs/commissions/payout integrations | Avoid building commissions and payouts before there is a validated need |
| Bagisto | General commerce foundation and multi-vendor capability | Generic catalog/storefront features alone are not differentiation |
| JastipKita | Jastip-specific landed-cost, traveler trust and order workflow concepts; project describes itself as pre-launch/mock | Jastip fields and trust disclosures matter, but NEXORA should not promise escrow or traveler verification yet |
| NitipCuy | Trip/carry workflow concepts; project describes simulated discovery and work in progress | Route, trip window, capacity and item status are useful structured fields, not a reason to launch complex logistics immediately |
| Titip.in | Its public README claims a live jastip/preloved product and API; not independently tested in this review | Treat the local category as contested; do not claim an empty market |

## Initial target workflow

1. Seller creates an account and one store.
2. Seller creates one shareable product page with a preview before saving.
3. Seller chooses Indonesian, English, Korean or Japanese for the page content; UI language and page-content language must remain distinct.
4. Buyer opens the public page and sends an inquiry through a seller-configured, verified contact destination.
5. Seller handles availability, shipping, payment and fulfillment directly until NEXORA has a compliant server-side order and payment workflow.

For jastip listings, add optional structured fields before adding checkout: origin country/city, purchase window or deadline, estimated arrival range, quantity/slot availability, item price, service fee, shipping estimate, currency, and cancellation/refund terms. Mark estimates clearly; do not imply guaranteed delivery.

## Release boundaries

### Include in the first release
- Account and store onboarding with server-side ownership checks.
- One product page per Free account and two successful post-creation edits, enforced by database RPCs.
- Preview-before-save; preview/cancel/failure must not consume an edit.
- Public page reads that expose only published content from an active store.
- Four initial interface locales: Indonesian, English, Korean and Japanese. Require native review before claiming production-quality translations.
- HTTPS-only external image/contact URLs, with hostname validation and no embedded URL credentials.
- Accessible mobile layout and real-device Safari/Chrome checks.
- Clear demo/production labels and privacy/contact disclosures.

### Defer until separately validated and safely implemented
- NEXORA-held funds, wallets, escrow or manual redistribution of customer money.
- Automated seller payouts, commissions and cross-border settlement.
- International tax, duties, shipping-rate automation and delivery guarantees.
- AI translation or paid third-party APIs.
- Large multi-vendor catalog, advanced promotions, affiliate systems and native mobile apps.

Payment can be added only after checking provider onboarding eligibility for the business country, marketplace permission, KYC, settlement, supported buyer countries/currencies, fees, refunds/disputes and signed webhooks. Show only payment methods actually enabled for the relevant seller and country. ShopeePay remains excluded by the product decision already recorded in the checkout specification.

## Facts, hypotheses and unknowns

### Facts verified from repository-linked public project documentation (review date 2026-11-21)
- Spree, Mercur and Bagisto document broad commerce or multi-vendor functionality.
- JastipKita and NitipCuy document jastip-specific workflows but their reviewed READMEs describe pre-launch/in-progress or simulated states.
- Titip.in's README claims a live service; the service was not independently tested.
- NEXORA's current repository README describes the marketplace and ShopPage as demos, says the ShopPage has no account/cloud save, and says the storefront has no server-side orders or payments.

### Hypotheses to test without requiring the owner to conduct interviews
- Some independent sellers may value a fast shareable page more than a full marketplace onboarding process.
- Structured jastip disclosures may reduce repeated buyer questions and misunderstandings.
- A strict Free tier may create an upgrade path, but could also deter sellers; conversion cannot be assumed.
- Four well-reviewed locales may be more useful than a long list of machine-translated languages.

### Not established
- Search demand, market size, conversion, willingness to pay, competitor traffic, competitor pricing at checkout, or customer preference.
- Legal eligibility to operate marketplace payments in every target country.
- Reliability or production suitability of any free hosting/database tier.

## Next engineering gates

1. Finish and validate the open ShopPage URL-hardening pull request; do not merge until its own CI run passes.
2. Reconcile Supabase migration history before applying 004, 005 and 006 in order.
3. Connect ShopPage preview/save to authenticated server-side RPCs.
4. Add a safe store activation/moderation path and verify seller-to-seller isolation.
5. Deploy to a free HTTPS host only after owner authorization; configure Supabase Site URL/redirect allowlist to the actual deployed URL.
6. Run two-account database tests, then real Android and iPhone Safari tests.
7. Keep checkout disabled until server-side orders and a compliant payment-provider flow pass the release gates in [Order & Checkout MVP](./ORDER-CHECKOUT-MVP.md).

## Zero-upfront-cost guardrail

No paid domain, hosting, API, license, ads or subscription is authorized. Free tiers may have quotas, suspension/sleep, bandwidth, storage, email or commercial-use restrictions; re-check their current terms before launch. Any upgrade must be funded from business revenue and explicitly approved by the owner.
