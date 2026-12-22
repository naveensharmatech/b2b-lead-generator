<p align="center"><img src="docs/assets/banner.svg" alt="B2B Lead Generator" width="100%"></p>

<h1 align="center">B2B Lead Generator</h1>

> Live on Apify as [opility/b2b-leads-scraper](https://apify.com/opility/b2b-leads-scraper-1-5-1k-leads-emails-phones). Pricing and usage figures below are as published on the Actor page; verify current terms there.

[🎯 Quick Facts](#section-1) · [📋 What It Does](#section-2) · [🏢 Supported Business Categories](#section-3) · [📥 Input Configuration](#section-4)

### 🗺️ Visual overview

A visual guide to the project and the documentation below.

```mermaid
flowchart LR
  A["Category and location"] --> B["Discover businesses"]
  B --> C["Extract public contacts"]
  C --> D["Deduplicate"]
  D --> E["Structured lead output"]
  classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554
  classDef process fill:#FFF0DB,stroke:#FF6B35,color:#431407
  classDef output fill:#DCFCE7,stroke:#16A34A,color:#14532D
  class A input
  class B,C,D process
  class E output
```

---


[![Apify Actor](https://img.shields.io/badge/Apify-Actor-orange?style=for-the-badge&logo=apify)](https://apify.com/opility/b2b-leads-scraper-1-5-1k-leads-emails-phones)
[![Status](https://img.shields.io/badge/Status-Live%20%26%20Production-brightgreen?style=for-the-badge)](https://apify.com/opility/b2b-leads-scraper-1-5-1k-leads-emails-phones)
[![Node.js](https://img.shields.io/badge/Node.js-v20-green?style=for-the-badge&logo=node.js)](https://nodejs.org)

**B2B lead extraction Actor: publicly listed business contacts, phone numbers, and social profiles in structured output. See the Actor page for current pricing and terms.**

---

<a id="section-1"></a>

## 🎯 Quick Facts

- 💰 **Price:** see the [Actor page](https://apify.com/opility/b2b-leads-scraper-1-5-1k-leads-emails-phones) for current pricing (figures previously shown here conflicted and were removed pending confirmation)
- 📧 **Deep Email Extraction:** info@, contact@, sales@, owner@ addresses
- 🌐 **Web Scraping:** Google Maps + business directories
- 📱 **Social Profiles:** LinkedIn, Facebook, Instagram, Twitter
- 🧹 **Deduplication:** Automatic duplicate filtering
- ✅ **Automation:** scheduled or on-demand Actor runs

---

<a id="section-2"></a>

## 📋 What It Does

✅ **Multi-Category Scraping** — Target specific business types  
✅ **Geographic Filtering** — City, state, or country targeting  
✅ **Email Discovery** — Extract publicly listed business emails (e.g. info@, contact@, sales@) from websites  
✅ **Social Link Extraction** — LinkedIn, Facebook, Instagram profiles  
✅ **Duplicate Removal** — Clean, deduplicated lead lists  
✅ **Structured Export** — JSON, CSV, Excel, XML formats  
✅ **Proxy Support** — Apify proxies included for reliability  

---

<a id="section-3"></a>

## 🏢 Supported Business Categories

Home Care Agencies • Medical Clinics • Dental Practices • IT Consultants • Legal Services • Real Estate • Accounting • Marketing Agencies • Plumbing • HVAC • Electricians • Construction • Fitness Studios • Beauty Salons • Restaurants • E-commerce

---

<a id="section-4"></a>

## 📥 Input Configuration

```json
{
  "searchTerms": [
    "Home Care Agencies",
    "Medical Clinics",
    "Dental Practice"
  ],
  "location": "New York, NY",
  "maxResults": 100,
  "extractEmails": true,
  "proxyConfiguration": {
    "useApifyProxy": true
  }
}
```

---

## 📤 Output Example

*Synthetic example data, shown to illustrate the output shape — not real leads.*

```json
{
  "title": "CareGivers Home Health Agency",
  "category": "Home Care Agencies",
  "location": "New York, NY",
  "website": "https://www.caregiversexample.com",
  "phone": "(212) 555-0199",
  "email": "contact@caregiversexample.com",
  "allEmails": [
    "contact@caregiversexample.com",
    "info@caregiversexample.com"
  ],
  "socialLinks": {
    "linkedin": "https://www.linkedin.com/company/caregivers",
    "facebook": "https://www.facebook.com/caregiversny",
    "instagram": "https://instagram.com/caregiversny"
  },
  "scrapedAt": "2026-10-03T12:00:00.000Z"
}
```

---

## 📊 Performance

Performance and usage figures are not published here until they can be evidenced; see the Actor page for current terms.

---

## 💼 Built by Naveen Sharma

**AI Automation & Integration Engineer | SaaS Implementation Specialist**

- Apify Actor author (this and the Shopify Store Lead Extractor)
- AI automation, SaaS implementation, and QA background — see [naveensharma.net](https://naveensharma.net/)

**Open to:** suitable full-time AI automation / integration / SaaS implementation roles, and related projects

---

## 🔗 Live Service

**[Run on Apify Store](https://apify.com/opility/b2b-leads-scraper-1-5-1k-leads-emails-phones)**

---

## ⚖️ Responsible use

Use extracted data only where you have a lawful basis, respect the source
sites' terms and robots directives, and honour opt-outs. Publicly listed
business contact details are not consent to spam.

---

## 📄 License

ISC License
