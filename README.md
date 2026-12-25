# CQD New Gen, open cleaning data

CQD New Gen is an AI tool suite and consultancy for commercial cleaning
contractors. We help contractors quote the work, run it, prove every clean and
run the office, and we publish open, public data about the commercial cleaning
sector so the whole industry can build on it.

Website: [www.cqdnewgen.ai](https://www.cqdnewgen.ai)

This repository is the public index of the open data and public resources we
maintain. Everything linked here is free to read.

## What we publish

- **State of Cleaning**, our open data report on the commercial cleaning sector.
  Read it at [State of Cleaning](https://www.cqdnewgen.ai/state-of-cleaning).
- **Cleaning rates**, open reference pricing data by market.
  See [Cleaning rates](https://www.cqdnewgen.ai/cleaning-rates).
- **Company and service directory**, structured listings across regions.
  Browse the [directory](https://www.cqdnewgen.ai/directory).
- **Free tools**, including a RAMS and COSHH generator and an invoice generator
  for cleaning contractors. See [the tools](https://www.cqdnewgen.ai/free-tools).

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

CQD New Gen, an AI tool suite and consultancy for commercial cleaning
contractors. Built and proven inside a commercial cleaning company trading since
2012. Quote the work, run it, prove every clean and run the office, in one login.
Pricing is £9.99 a month for every tool, cancel any time, or £1.99 to rent a
single tool for 24 hours. Two tools are free to use with no card. No free trial.
Learn more at [www.cqdnewgen.ai](https://www.cqdnewgen.ai).

## Licence

Documentation and schema in this repository are released under CC BY 4.0.
Attribute to CQD New Gen with a link to www.cqdnewgen.ai.
