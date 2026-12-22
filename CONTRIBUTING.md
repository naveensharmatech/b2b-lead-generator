# Contributing

Thanks for taking an interest in the B2B Lead Generator.

## Project scope

This repository contains the source for the Apify Actor linked from the README.
Keep documentation, input examples, and output examples aligned with the
implementation. Label synthetic examples as synthetic; do not publish real
lead records or personal data.

## Local setup

- Use Node.js 20 or the runtime required by the current Apify Actor metadata.
- Install dependencies with `npm ci` when a lockfile is present.
- Copy only documented variable names into a local environment file; never
  commit real credentials.

## Validation

The current `npm test` script runs `node --check src/main.js`. This is a
syntax check, not a behavioural test suite. Do not describe it as full
functional coverage. When changing behaviour, add focused tests for the
affected path and document any test that requires the Apify runtime or network.

Before opening a pull request:

1. Run `npm test`.
2. Run the Actor against synthetic input in a safe test run when the change
   affects scraping or output behaviour.
3. Check failure handling, empty results, and duplicate records where relevant.
4. Update README input/output examples and setup notes.
5. Confirm no secrets or personal data were added.

## Pull requests

Use a focused branch and a clear title. Include:
- Why the change is needed.
- What files or behaviour changed.
- Commands and test results.
- External checks that remain unverified.

Do not change licensing or claim production guarantees without owner approval
and supporting evidence.
