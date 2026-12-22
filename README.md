# B2B Lead Generator

A Node.js Apify Actor that searches the web for businesses using supplied search terms and a location, then writes structured research records to an Apify Dataset.

[Live Apify Actor](https://apify.com/opility/b2b-leads-scraper-1-5-1k-leads-emails-phones) · [Opility](https://opility.com/) · [Naveen Sharma](https://naveensharma.net/)

## What it currently does

- Builds DuckDuckGo HTML search queries from each supplied business search term and location.
- Parses search-result titles, snippets, destination URLs, and phone-like text where present.
- Deduplicates results by destination URL.
- When `extractEmails` is enabled, requests each result URL and extracts email-like strings and links to LinkedIn, Facebook, X/Twitter, and Instagram.
- Writes records to the default Apify Dataset.

**Important limitations:** this implementation does not use Google Maps, does not identify or verify decision-makers, and does not validate phone numbers, email ownership, or deliverability. It makes one optional request to each result URL; it does not crawl a full website. Search results and extracted fields may be incomplete or inaccurate. Review records and applicable site terms before use.

## Quick start

Use the [Apify Store listing](https://apify.com/opility/b2b-leads-scraper-1-5-1k-leads-emails-phones) to run the hosted Actor. Current pricing and billing terms are maintained on that listing and may change.

For local development:

```bash
npm install
npm test
```

The test script currently runs a JavaScript syntax check on `src/main.js`; it is not an end-to-end scrape test.

Example input:

```json
{
  "searchTerms": ["Dental Practices", "IT Services"],
  "location": "Austin, TX",
  "maxResults": 100,
  "extractEmails": true,
  "proxyConfiguration": {
    "useApifyProxy": true
  }
}
```

## Output

Each record can include the search-result title, search term, requested location, snippet, destination URL, a phone-like value parsed from the snippet, extracted email-like strings, supported social links, and a timestamp. A phone-like value is not verified, and an extracted email is not validated for ownership or deliverability.

## Technology

Apify SDK · Crawlee `CheerioCrawler` · Node.js · JavaScript ES modules · Cheerio · `got-scraping`

## Documentation

- [Architecture and crawling strategy](docs/ARCHITECTURE.md)
- [Input and output reference](docs/API-REFERENCE.md)
- [Setup and Apify deployment](docs/SETUP.md)
- [Business category examples](docs/CATEGORIES.md)
- [Performance measurement guidance](docs/PERFORMANCE.md)
- [Use cases](examples/use-cases.md)
- [Synthetic input and output examples](examples/)

## Responsible use

Use only where permitted by applicable law, source-site terms, and platform policies. Publicly visible business contact information is not consent to unsolicited marketing. Apply appropriate review, suppression, and opt-out processes before outreach.

## License

The package metadata declares ISC. No `LICENSE` file is currently present in this repository; the license status should be reviewed before redistribution.
