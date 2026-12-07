# NEXORA Migration Inventory Audit — 2026-12-07

## Scope
Read-only inspection of the GitHub default branch directory `supabase/migrations/` on 2026-12-07. This report inventories repository files only. It does not inspect the live Supabase migration ledger and does not prove that any migration has been applied.

## Files found on `main`

| Version | File | Blob SHA | Size (bytes) |
|---|---|---|---:|
| 001 | `202611100001_initial_marketplace.sql` | `be4fd92975905522124cb1de066cdc891e78e382` | 13,142 |
| 002 | `202611100002_auth_and_store_onboarding.sql` | `6281c5a9eb05d3a4fc6fbe974be348c67ec10913` | 2,950 |
| 003 | `202611100003_store_write_hardening.sql` | `c25ecca918fc18eac50599da6aac5013f44cf502` | 1,382 |
| 004 | `202611120004_store_onboarding_validation.sql` | `6f99426e3a4a4f1e9fff167bbed479e028e3edaa` | 2,389 |
| 005 | `202611200005_secure_definer_search_path.sql` | `bf717ffaadfef85d91540ed69d18f870085ae282` | 3,206 |
| 006 | `202611280006_free_product_page_quota.sql` | `d82974d96126c666cfd776a623b645fdf21ecb68` | 13,587 |

The directory listing returned six SQL files, numbered consecutively 001–006.

## Verification boundaries and blockers

1. Repository presence is not proof of execution. The live Supabase migration history has not been queried in this audit.
2. Migration 006 explicitly says it is committed for review and is not applied. It also warns that migrations 001–005 must be checked in live history first.
3. GitHub Issue #2 remains open. It records that migration 006's SQL URL pattern does not fully enforce a non-empty HTTPS authority/hostname, unlike the browser URL parser. Do not apply migration 006 until that discrepancy is resolved and regression-tested.
4. Migration 006 documents an account-deletion blocker: `stores.owner_user_id` uses `ON DELETE RESTRICT`. An account deletion and retention workflow is still needed before production launch.
5. A successful CI run validates the repository's configured checks; it is not a live Supabase integration test.

## Related verification

- Pull Request #1 head commit: `55e436191c4656af62c4de062bfe888c5600934e`.
- GitHub Actions run #47 for that pull-request commit completed successfully: https://github.com/nexora-digital-shop/nexora-shoppage/actions/runs/46892623131
- PR #1 remains open and in draft; it has not been merged: https://github.com/nexora-digital-shop/nexora-shoppage/pull/1
- Issue #2 remains open: https://github.com/nexora-digital-shop/nexora-shoppage/issues/2

## Next safe step

With the account owner authorized in Supabase, inspect the live migration ledger and compare it with versions 001–005 before considering any application of migration 006. First resolve Issue #2 and design/test account deletion and retention. No production migration was run as part of this audit.
