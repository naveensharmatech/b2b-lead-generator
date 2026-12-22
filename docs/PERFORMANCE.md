# Performance and optimization

## Measurement status

This repository does not publish a verified throughput benchmark or guaranteed completion rate. `maxResults` is an upper bound; actual output depends on search coverage, source-site availability, request failures, and the selected inputs. Check the [Apify Store listing](https://apify.com/opility/b2b-leads-scraper-1-5-1k-leads-emails-phones) for current pricing and billing terms rather than relying on figures copied into project documentation.

## Operational factors

Run time and result volume depend on:

- Number and length of search terms, location specificity, and `maxResults`.
- Search-provider response times, result availability, and rate limiting.
- Whether optional website extraction is enabled; the current implementation may request one result URL per unique result.
- Website response times, 10-second per-request timeout, proxy behavior, and transient failures.

The implementation derives search pages from the desired maximum, uses three query variations per term, and sets `maxRequestsPerCrawl` to `maxResults × 3`. These are configuration bounds, not a throughput guarantee.

## Optimization guidance

- Start with a small `maxResults` and a few precise terms to inspect result relevance.
- Use focused searches and run separate locations to make quality easier to evaluate.
- Disable `extractEmails` when only business discovery is needed; this avoids additional website requests.
- Increase run size gradually, monitor completion and data quality, and use proxy settings according to your Apify account and source-site terms.
- Normalize, deduplicate, and manually validate records in your downstream system before outreach.

## Benchmarking responsibly

For a reproducible benchmark, retain the Actor run ID, input, run start/end times, dataset item count, and counts of records containing websites, phone-like strings, and email-like strings. Record the measurement window and query/location mix. Report completeness and verified deliverability separately; the Actor itself does not validate phone numbers or email deliverability.
