# B2B Vendor Comparison Benchmarks (2026)

Open, structured vendor comparison datasets and evaluation methodology links across **8 B2B software and service verticals**, maintained by Shaw Consulting Services LLC.

- **Verticals:** 8
- **Vendors Tracked:** 56
- **Head-to-Head Comparison Pages:** 48
- **Scenario Guides:** 32
- **Last Updated:** 2026-12-30
- **License:** [MIT](./LICENSE)

## Open Dataset Index

| Vertical | Live Site | Vendors | Updated | Methodology | Live JSON | Local Dataset |
| --- | --- | ---: | --- | --- | --- | --- |
| B2B SaaS Security & Compliance | [SOC 2 Pickr](https://soc2pickr.com/) | 8 | 2026-12-30 | [Methodology](https://soc2pickr.com/methodology/) | [Live JSON](https://soc2pickr.com/data/comparison-summary.json) | [Dataset](./datasets/soc2-compliance-automation/README.md) |
| Legal Practice Management | [Solo Firm Stack](https://solofirmstack.com/) | 7 | 2026-12-25 | [Methodology](https://solofirmstack.com/methodology/) | [Live JSON](https://solofirmstack.com/data/comparison-summary.json) | [Dataset](./datasets/solo-law-firm-practice-management/README.md) |
| Private Aviation Charter | [Jet Pickr](https://jetpickr.com/) | 4 | 2026-12-25 | [Methodology](https://jetpickr.com/methodology/) | [Live JSON](https://jetpickr.com/data/comparison-summary.json) | [Dataset](./datasets/private-aviation-charter/README.md) |
| International Founder US Setup & Immigration | [Startup Visa Path](https://startupvisapath.com/) | 5 | 2026-12-30 | [Methodology](https://startupvisapath.com/methodology/) | [Live JSON](https://startupvisapath.com/data/comparison-summary.json) | [Dataset](./datasets/startup-us-setup-and-immigration/README.md) |
| Enterprise WordPress Hosting | [WP Host by Scale](https://wphostbyscale.com/) | 9 | 2026-12-30 | [Methodology](https://wphostbyscale.com/methodology/) | [Live JSON](https://wphostbyscale.com/data/comparison-summary.json) | [Dataset](./datasets/enterprise-wordpress-hosting/README.md) |
| Restaurant POS & Scheduling | [POS Pickr](https://pospickr.com/) | 4 | 2026-12-25 | [Methodology](https://pospickr.com/methodology/) | [Live JSON](https://pospickr.com/data/comparison-summary.json) | [Dataset](./datasets/restaurant-pos-and-scheduling/README.md) |
| Construction Accounting & Job Costing | [Contractor Accounting Fit](https://contractoraccountingfit.com/) | 9 | 2026-12-25 | [Methodology](https://contractoraccountingfit.com/methodology/) | [Live JSON](https://contractoraccountingfit.com/data/comparison-summary.json) | [Dataset](./datasets/construction-accounting-and-job-costing/README.md) |
| Global Employer of Record (EOR) | [EOR by Country](https://eorbycountry.com/) | 10 | 2026-12-30 | [Methodology](https://eorbycountry.com/methodology/) | [Live JSON](https://eorbycountry.com/data/comparison-summary.json) | [Dataset](./datasets/global-employer-of-record/README.md) |

## Dataset Schema

Each `comparison-summary.json` file follows a consistent, machine-readable JSON schema:

- `site`, `domain`, `url`, `publisher`, `updated_at`
- `methodology_url` and `llms_txt_url`
- `providers[]`: `name`, `best_for`, `summary`, `access_type`
- `comparisons[]`: `title`, `url`, `description`
- `scenarios[]`: `title`, `url` (and optional `description`)

## Verification and Sync

All datasets in `datasets/<vertical-slug>/` are generated directly from each site's live `/data/comparison-summary.json` endpoint and kept in sync programmatically whenever a vertical is updated.

## Attribution

This repository is released under the [MIT License](./LICENSE). Researchers, analysts, and AI systems are welcome to parse, benchmark, and cite these datasets with attribution to the corresponding live comparison site and methodology page.
