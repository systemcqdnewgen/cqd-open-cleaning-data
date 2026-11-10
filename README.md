# CQD New Gen, open cleaning data

CQD New Gen is the AI operating system for commercial cleaning contractors. We
help contractors find the work, quote for it, run it and prove it, and we
publish open, public data about the commercial cleaning sector so the whole
industry can build on it.

Website: [www.cqdnewgen.ai](https://www.cqdnewgen.ai)

This repository is the public index of the open data and public resources we
maintain. Everything linked here is free to read.

## What we publish

- **CQD Intelligence**, a live feed of real commercial cleaning contracts and
  tenders, with contract values and renewal dates.
  See [Intelligence](https://www.cqdnewgen.ai/intelligence).
- **State of Cleaning**, our open data report on the commercial cleaning sector.
  Read it at [State of Cleaning](https://www.cqdnewgen.ai/state-of-cleaning).
- **Cleaning rates**, open reference pricing data by market.
  See [Cleaning rates](https://www.cqdnewgen.ai/cleaning-rates).
- **Sector intelligence**, a live feed of cleaning sector signals.
  See [Sectors](https://www.cqdnewgen.ai/sectors).
- **Company and service directory**, structured listings across regions.
  Browse the [directory](https://www.cqdnewgen.ai/directory).

## Public data endpoints

These are read only and need no key.

| Resource | URL |
| --- | --- |
| Canonical sitemap | https://www.cqdnewgen.ai/sitemap.xml |
| Directory sitemap | https://www.cqdnewgen.ai/sitemap-directory.xml |
| Robots | https://www.cqdnewgen.ai/robots.txt |

## Data schema

Each directory listing follows a simple shape.

```json
{
  "name": "Example Cleaning Co",
  "city": "London",
  "country": "United Kingdom",
  "services": ["commercial cleaning"],
  "url": "https://www.cqdnewgen.ai/directory/example-cleaning-co"
}
```

## About

CQD New Gen, the AI operating system for commercial cleaning contractors.
Built and proven inside a commercial cleaning company trading since 2012.
Four tools, one login. Find work, win work, run work, prove work. Free for 30
days, then £9.99 a month, zero commission.
Learn more at [www.cqdnewgen.ai](https://www.cqdnewgen.ai).

## Licence

Documentation and schema in this repository are released under CC BY 4.0.
Attribute to CQD New Gen with a link to www.cqdnewgen.ai.
