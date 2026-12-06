# UK Financial Services Companies House 2026

Structured zero PII sample of UK private limited financial intermediation companies from Companies House, including company numbers, regions, SIC classifications, accounts types, and official UK registry URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **28,154 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (28,154 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/uk-companies-house-lists/uk-financial-intermediation-not-elsewhere-classifie-private-limited-company
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/uk-companies-house-lists/uk-financial-intermediation-not-elsewhere-classifie-private-limited-company.md
* **Browse all slices in this family:** https://specstream.ai/data/uk-companies-house-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "cloud" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `company_number` | Verified field from SpecStream |
| `name` | Verified field from SpecStream |
| `status` | Verified field from SpecStream |
| `company_type` | Verified field from SpecStream |
| `region` | Verified field from SpecStream |
| `post_town` | Verified field from SpecStream |
| `inc_year` | Verified field from SpecStream |
| `sic_code` | Verified field from SpecStream |
| `sic_label` | Verified field from SpecStream |
| `accounts_type` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
