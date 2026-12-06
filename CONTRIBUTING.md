## Contributing to LabDiv Pricing Benchmarks

We welcome pull requests that keep our open pricing datasets accurate and aligned with public vendor list rates.

### Submission Rules

1. **Public Sources Only:** Every pricing addition or update must include a direct URL to the vendor's official public pricing page or documentation.
2. **Native Billing Units:** Keep the vendor's exact billing unit (such as `tasks`, `operations`, `tokens`, `GB`, or `server_capacity`) without rounding or hidden assumptions.
3. **Base Currency:** Record all standard list rates in `USD` unless a vendor publishes pricing exclusively in another currency.
4. **Clean JSON Schema:** Validate that `data/pricing.json` remains valid JSON and follows the existing key naming structure before submitting.

### How to Submit

1. Fork the `LabDiv/pricing-benchmarks` repository.
2. Update the relevant tier in `data/pricing.json` and log the change in `CHANGELOG.md`.
3. Open a Pull Request describing the vendor change and attach the official pricing URL.
