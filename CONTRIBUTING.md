# Contributing to LabDiv Pricing Benchmarks

Thank you for helping keep cloud and automation unit economics transparent and accurate.

## How to Submit a Pricing Update

1. Fork this repository and edit `data/pricing.json`.
2. Update the `verified_at_utc` timestamp to the current UTC time (`ISO-8601`).
3. Add a concise entry under `CHANGELOG.md` explaining what changed.
4. Open a Pull Request including:
   - Direct URL to the vendor's official pricing page.
   - A brief note on whether the change affects monthly, annual, or overage billing.

## Verification Rules

- **Valid JSON only:** Ensure no trailing commas or syntax errors.
- **No promotional coupons:** Record standard public list prices only.
- **Independent review:** All changes to `main` require maintainer approval before merge.
