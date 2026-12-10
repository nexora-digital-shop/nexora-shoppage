# NEXORA — ShopPage external URL validation hardening

Date: 2026-12-02

## Change proposed

The browser-only ShopPage builder now accepts external image and order/contact links only when the parsed URL:

- Uses HTTPS.
- Has a non-empty hostname.
- Does not embed a username or password in the URL.

This avoids turning a user-facing product link into a credential-bearing URL such as `https://seller:secret@example.com/path`. HTTPS remains necessary but does not establish that a destination is trustworthy.

## Regression coverage

The static checker requires the stricter URL guard. The Playwright browser test checks that:

- HTTP image and order/contact links are rejected.
- HTTPS URLs containing embedded credentials are rejected.
- Ordinary HTTPS image and order/contact links are accepted.

## Scope and limitations

This change hardens only the static ShopPage prototype and its local browser tests. The builder is not connected to Supabase, product data is not saved to a server, and no public deployment or live order flow is created by this change. Database-side URL validation and public rendering still require live integration tests after migration 006 is safely applied.

## Verification status

The changes are proposed on branch `hardening/https-url-credentials`. GitHub Actions must pass before merging. No production database or customer data is used.
