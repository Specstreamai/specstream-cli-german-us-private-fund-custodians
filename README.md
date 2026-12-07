# German US Private Fund Custodians CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **German US Private Fund Custodian v2 Directory** (127,120 total rows across German localized US private fund custodian and auditor lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=de-private-fund-investor-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "German US Private Fund Custodians"
```

## Sample Schema

Columns: `fund_name`, `sec_fund_id`, `strategy`, `adviser`, `adviser_city`, `adviser_state`, `domicile`, `gav_fmt`, `min_inv_fmt`, `auditor`, `administrator`, `source`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/de-private-fund-investor-v2-lists/venture-capital-pb-no-prime-broker
* Browse the complete family catalog: https://specstream.ai/data/de-private-fund-investor-v2-lists
* Pricing comparison (Private Fund Custodian Data Preqin Alternative 2026): https://specstream.ai/private-fund-custodian-data-preqin-alternative-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
