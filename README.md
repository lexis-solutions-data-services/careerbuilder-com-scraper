# Careerbuilder Scraper

![banner](https://i.imgur.com/krb7Ryh.png)

👋 Welcome to the Careerbuilder Scraper! This actor extracts job listings and details from CareerBuilder (`careerbuilder.com`). Use it to gather information about openings, companies, locations, and application attributes for labor market research and competitor analysis.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-fbdXzcbnKgK0QNSDg-9Zrrm4aDye-Gemini_Generated_Image_dvqkxkdvqkxkdvqk.png" alt="Careerbuilder.com Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/careerbuilder-com-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.5` |
| **Last Update** | Nov 30, 2025 |

---



The scraper collects job data from listing and detail pages. It supports starting from direct `startUrls` or building a search URL from parameters such as `query`, `location`, `posted`, `radius`, `workType`, `jobType`, `salary`, and `sort`.

## Use Cases

- **Labor market research**: Analyze job, region, and contract-type trends.
- **Competitive analysis**: Track openings for specific companies/industries.
- **Aggregators**: Collect and display jobs on your own platform.
- **Recruitment monitoring**: Track opportunities that match your filters.

## Input 📥

To use this actor, provide the following input fields:

- **startUrls** (array, optional): URLs to start with (listing/detail). Editor: `requestListSources`.
- **query** (string, optional): Search keyword.
- **maxItems** (integer, required): Maximum number of items to extract.
- **proxyConfiguration** (object, required): Apify proxy configuration. Must use `US` proxy. Defaults to Apify `RESIDENTIAL` group with country set to US.
- **debugMode** (boolean, optional): Enable detailed logs. Default: `false`.
- **location** (string, optional): Search location (e.g., `Austin, TX`).
- **posted** (string, optional): Posting age. Options: `1` (24 Hours), `3`, `7`, `30`, `30+` days.
- **radius** (string, optional): Search radius. Options: `5`, `10`, `30`, `50` (miles).
- **workType** (array[string], optional): Work arrangement. Options: `all`, `onsite`, `remote`, `hybrid`.
- **jobType** (array[string], optional): Job type. Options: `all`, `part-time`, `full-time`, `contractor`, `contract-to-hire`, `seasonal-temp`, `gig-work`.
- **salary** (string, optional): Salary threshold. Options: `any`, `20`, `40`, `60`, `80`, `100`, `120` (thousand USD+).
- **sort** (string, optional): Sort order. Options: `relevance_desc`, `date_desc`.
- **quickApply** (boolean, optional): Only jobs with Quick Apply.
- **supportsVeterans** (boolean, optional): Only jobs that support veterans.
  Note: You must provide either startUrls or query. At least one of them is required for the actor to run.

Minimal input example:

```json
{
  "query": "software engineer",
  "location": "Austin, TX",
  "maxItems": 50,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"],
    "apifyProxyCountry": "US"
  }
}
```

Example using `startUrls`:

```json
{
  "startUrls": [
    {
      "url": "https://www.careerbuilder.com/jobs?posted=&radius=30&cb_apply=false&keywords=Sales&location=Albany%2C+NY&pay=&emp=&cb_veterans=false&cb_workhome=all&sort=relevance_desc"
    }
  ],
  "maxItems": 10,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"],
    "apifyProxyCountry": "US"
  }
}
```

## Output 📤

The output is a dataset of product objects with the following fields:

```json
{
  "title": "Front Desk Sales Associate",
  "description": "<p>Earn Up To $25 Per Membership Sold + Your Base Hourly Rate.... ",
  "datePosted": "2025-09-10",
  "validThrough": "2025-10-09",
  "employmentType": "Full-Time",
  "hiringOrganization": "Massage Envy",
  "address": "Henderson, NV, US undefined",
  "addressLocality": "Henderson",
  "addressRegion": "NV",
  "addressCountry": "US",
  "identifier": "J3V31J5Y0671BGJ1830",
  "refNumber": "2851dd2b9634485a9d76a4b64167809a",
  "onet": "41-2031.00",
  "companyName": "Massage Envy",
  "experience": "Not Specified",
  "screener": "false",
  "jobCategory": "Other",
  "degreeRequired": "Not Specified",
  "adid": "A7B0L86XT95MGYTKP9Z",
  "caroteneCode": "41.1",
  "caroteneTitle": "Retail Sales Associate",
  "hasVideo": false,
  "hasStreetAddress": false,
  "hasAppSessionEmail": false,
  "jobThemeType": "default",
  "partnerIdTag": "PGM-Agency",
  "productId": "JCPGM2",
  "partnerId": "PGMPTNRJ",
  "isPgm": true,
  "applyOnline": false,
  "sharedApply": "false",
  "hasScreener": "false",
  "resumeCapture": false,
  "externalApply": "true",
  "skipResume": false,
  "emailRequired": "true",
  "contactCapture": "false"
}
```

## FAQ 💬

- **How many jobs can it extract?**
  Up to the number specified in `maxItems`. Pagination continues while results are available.

- **Do I need a proxy?**
  Yes. This actor requires a US-based proxy. If the proxy IP is not from the United States, the target website will block access. Defaults to Apify RESIDENTIAL group with country set to US.

- **What if the site changes?**
  If CareerBuilder changes its structure, the actor may need updates. Please open an issue or request an update.

## Need to scrape other job platforms?

Check out our other job scrapers on Apify:

- [Jobs.ch Scraper](https://apify.com/lexis-solutions/jobs-ch-scraper) - Extract job listings from Switzerland's leading job platform
- [Totaljobs Scraper](https://apify.com/lexis-solutions/totaljobs-scraper) - Extract job opportunities from Totaljobs UK
- [Reed.co.uk Scraper](https://apify.com/lexis-solutions/reed-co-uk-scraper) - Extract job listings from Reed UK
- [Jobup Scraper](https://apify.com/lexis-solutions/jobup-scraper) - Extract job listings from Jobup Switzerland
- [JobsDB Scraper](https://apify.com/lexis-solutions/jobsdb) - Extract job opportunities from JobsDB Asia
- [Dice.com Scraper](https://apify.com/lexis-solutions/dice-com-jobs-scraper) - Extract tech job listings from Dice.com
- [Arbetsförmedlingen Scraper](https://apify.com/lexis-solutions/arbetsformedlingen-se-scraper) - Extract job listings from Swedish employment agency

---

👀 Need help or a custom solution?

Lexis Solutions can help with custom data extraction projects. Contact us via email: `scraping@lexis.solutions` or on LinkedIn.
