## Pricing and Metering Changelog

All notable vendor tier updates, unit-metering changes, and dataset additions are documented in this ledger.

### Workflow Automation (`automation/`)

- **Zapier (`#c8a41e`):** Documented monthly flex billing spread (+50.0% over annual rates) across Professional 750 to 2M task tiers, plus retry-driven bracket jumps between 500K (`$2,233.50/mo`) and 1M (`$3,733.50/mo`).
- **Make.com (`#b309f2`):** Standardized per-module operation metering (`all steps per run` including triggers and routers) across Core 10K to Pro 2M tiers.
- **Self-Hosted n8n (`#77d1b4`):** Added 4-tier Linux VPS compute capacity baselines (`2 vCPU` at `$6.00/mo` up to `16 vCPU` at `$48.00/mo`) plus `$4.00/mo` off-host snapshot overhead.

### LLM Inference & Cloud Infrastructure (`llm-inference/`, `cloud-egress/`)

- **Prompt Caching & Context Metering (`#4f91d8`):** Added cache-read discount brackets (`75%` to `90%` input token reductions) for multi-turn agent loops.
- **Object Storage Egress (`#e07a3f`):** Benchmarked AWS S3 outbound data transfer tiers (`$0.09/GB` first 10 TB) against zero-egress object storage providers (`$0.00/GB`).
