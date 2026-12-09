# NEXORA Migration 006 URL Validation — 2026-12-09

## Change

Both authenticated RPCs in migration 006 (`create_my_product_page` and `update_my_product_page`) now apply the same server-side URL pattern to optional image and order/contact destinations.

The accepted MVP syntax is:
- HTTPS only.
- A non-empty DNS-style hostname with labels containing letters, digits, and internal hyphens.
- An optional numeric port containing 1–5 digits.
- An optional path, query, or fragment without whitespace.
- No embedded username/password credentials (the existing separate authority check remains).

IPv6 literal URLs are intentionally not supported in this MVP. Add support only after dedicated parser and database tests.

## Regression matrix to run

| Input | Expected |
|---|---|
| `https://example.com/item` | Accept |
| `https://shop.example.co.id:8443/item` | Accept |
| `https:///path` | Reject |
| `https://?query` | Reject |
| `http://example.com/item` | Reject |
| `https://user:pass@example.com/item` | Reject |
| `https://bad host.example/item` | Reject |
| `https://-bad.example/item` | Reject |
| `https://example.com:abc/item` | Reject |
| `https://[2001:db8::1]/item` | Reject (unsupported in MVP) |

## Verification boundary

- Source inspection confirms exactly one create RPC and one update RPC remain in the 376-line migration.
- Both image URL validators and both order/contact URL validators use the stricter pattern.
- This is a source-level check only. No SQL was executed against Supabase in this run.
- Do not apply migration 006 until migrations 001–005 have been checked against the live Supabase migration history and the URL cases above have been exercised against a disposable/test database.
