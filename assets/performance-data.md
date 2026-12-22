# Performance data and measurement notes

No measured performance benchmark is published in this repository. Do not infer throughput, completion rate, contact coverage, or savings from the workflow design alone.

## Runtime behavior to account for

- `maxResults` is a requested maximum, not a guaranteed output count.
- Each search term produces three query variations, and the crawler request ceiling is three times `maxResults`.
- With `extractEmails: true`, the Actor may additionally request one result URL per lead, each with a 10-second request timeout.
- Search relevance, external-site availability, proxy behavior, and request latency affect actual runtime and completeness.

## How to publish a reproducible benchmark

Record the Apify run ID, date/time, input terms and location, requested maximum, returned item count, elapsed time, and record completeness counts. Preserve anonymized or permissioned run evidence alongside any future benchmark claim. Measure contact verification and deliverability separately because the Actor does not perform those checks.

Check the [Apify Store listing](https://apify.com/opility/b2b-leads-scraper-1-5-1k-leads-emails-phones) for current pricing and billing terms.
