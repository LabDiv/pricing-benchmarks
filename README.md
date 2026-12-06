## LabDiv: Open Pricing Benchmarks (MIT)

Structured, machine-readable pricing datasets (`JSON`) and historical metering diffs powering the client-side utilities at [labdiv.com](https://labdiv.com).

- **Live Lab and Utilities:** [https://labdiv.com](https://labdiv.com)
- **Raw Dataset Endpoint:** `data/pricing.json`
- **License:** MIT (Open data and transparent unit-economics formulas)

### Repository Structure

- `data/pricing.json`: Public list pricing tiers across automation, AI inference, GPU compute, cloud egress, and SaaS stacks.
- `CHANGELOG.md`: Ledger of vendor pricing updates and metering model changes.
- `CONTRIBUTING.md`: Guidelines for submitting pricing updates and pull requests.
- `LICENSE`: MIT License.

### Covered Domains

- **01. Workflow Automation:** Action-step, operation, and self-hosted compute tiers across Zapier, Make.com, and n8n.
- **02. LLM Inference and Tokens:** Input and output token rates, context caching discounts, and batch API tiers.
- **03. Dedicated GPU Compute:** Hourly and reserved VRAM pricing for self-hosted open-weights models.
- **04. Cloud Egress and Storage:** Outbound bandwidth tiers vs. zero-egress storage networks.
- **05. SaaS Seat Licensing:** Per-user pricing brackets vs. self-hosted infrastructure baselines.

### Methodology Standards

1. **Public List Pricing Only:** Enterprise custom quotes are excluded unless publicly listed on official vendor pricing pages.
2. **Unit Normalization:** Platforms meter on different primitives such as tasks, operations, tokens, or compute capacity. Every dataset preserves the native billing unit alongside official source URLs.
3. **Transparent Diffs:** Every vendor price adjustment, tier limit change, or metering update is recorded in `CHANGELOG.md` with a direct reference link.

### Contributing

Spotted a pricing update or tier change? Read `CONTRIBUTING.md` and open a Pull Request with a direct link to the vendor's official pricing page.
