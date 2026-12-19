# Isolated quality assurance

This public repository is a test harness only. Application source, history, assets and commercial documentation stay in the original private repository. Do not commit source code, credentials, customer data, build artifacts or private logs here.

## Manual consolidated acceptance

All source-bearing workflows use manual dispatch and require the exact reviewed 40-character private application commit SHA. Default SHA is the most recent recorded implementation checkpoint; replace it with the final reviewed candidate when running acceptance. No workflow deploys to Vercel or modifies the source repository. The main private repository retains its normal CI.

Use the existing configured read-only source access. The primary workflow uses `CUSTOM_PLATFORM_READ_TOKEN`; specialized workflows retain their existing `QA_SOURCE_TOKEN` and `QA_SOURCE_REPOSITORY` configuration. Do not add a broad token or production credentials. Checkout has persist-credentials disabled.

Run **Private Custom Platform QA** for lint, formatting, types, API contracts, build, unit/offline/smoke tests, isolated database acceptance, dependency audit and secret scan. Run **Isolated application QA** for the additional Chromium storefront fixture and sanitized diagnostics. Run **Isolated scanner acceptance**, **Hosted private Storage denial**, and **Verify new storage acceptance scripts** against the same exact candidate where applicable. Runner readiness is separate and does not establish application correctness.

A successful historical run does not verify newer source. Record exact tested SHA, stage results and hosted acceptance separately. Finish Phase 1 before enabling external payment or commercial services. Automatic Vercel builds remain paused during development; consolidated protected staging deployment follows passing acceptance.
