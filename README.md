# LabDiv — Open Pricing Benchmarks

Machine-readable, auditable pricing datasets powering the zero-dependency TCO calculators at **[labdiv.com](https://labdiv.com)**.

- **Live TCO Calculator (#001):** https://labdiv.com/tools/automation-tco
- **Raw JSON Endpoint:** `data/pricing.json`
- **License:** MIT (open data and verifiable math)

## Repository Structure

- `data/pricing.json` — Verified SaaS, automation, and VPS pricing tiers
- `CHANGELOG.md` — Timestamped log of vendor price & tier changes
- `CONTRIBUTING.md` — Verification rules for submitting pricing updates
- `LICENSE` — MIT License

## Methodology & Verification Standards

1. **Public List Pricing Only:** Enterprise custom quotes are excluded unless publicly published.
2. **Unit Normalization:** Platforms bill on incompatible units (Zapier `tasks`, Make `operations`, self-hosted `compute capacity`). Every dataset preserves the vendor's native billing unit alongside official source URLs.
3. **Zero Silent Edits:** Every vendor price increase, tier compression, or hidden limit change is recorded in `CHANGELOG.md` with its verification timestamp (`verified_at_utc`).

## Contributing

Spot a pricing update or silent tier change? Read `CONTRIBUTING.md` and open a Pull Request with a direct link to the vendor's official pricing page.
