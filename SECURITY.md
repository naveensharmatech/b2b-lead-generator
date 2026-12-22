# Security Policy

## Scope

The current `main` branch is the maintained source for this project. The Apify
Actor's availability and supported runtime are governed by the published Actor
configuration and Apify platform; this repository does not promise an uptime or
response-time SLA.

## Reporting a vulnerability

Please report suspected vulnerabilities privately through the contact route at
https://opility.com/ or https://naveensharma.net/. Include the affected file or
component, impact, and reproducible steps. Do not open a public issue for an
unfixed security vulnerability.

Never include API keys, tokens, passwords, customer data, or personal
information in a report.

## Secrets and data handling

- Never commit real credentials, `.env` files, private keys, or customer lead
  exports.
- Use Apify platform secret/environment settings for real credentials.
- Keep example configuration values synthetic and clearly labelled.
- Collect and process only publicly available business information that is
  appropriate for the intended purpose; users are responsible for applicable
  privacy, marketing, and data-protection requirements.
- If a credential is committed, treat it as compromised and rotate it at the
  provider before removing it from source history.
