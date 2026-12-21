---
license: cc-by-4.0
tags:
- jobs
- hiring
- tech
- careers
pretty_name: AI and Tech Hiring Sample (100 Open Roles)
configs:
- config_name: default
  data_files:
  - split: train
    path: ai-tech-hiring-jobs-sample.csv
---

# AI and Tech Hiring Sample (100 Open Roles)

100 open roles at AI and technology companies from public applicant tracking system job boards, with company, title, location, remote flag and posting link.

This is a free 100-row sample of the full dataset "ai-tech-hiring-pack" (1112 rows), collected on 2026-12-21 from Public Greenhouse, Lever and Ashby job board APIs. Rows are copied unchanged from the full dataset; nothing is synthetic.

## Files

- `ai-tech-hiring-jobs-sample.csv`: 100 rows, 9 columns, UTF-8
- `ai-tech-hiring-jobs-sample.json`: the same 100 rows as a JSON array

## Schema

| Column | Type |
|---|---|
| `company` | string |
| `provider` | string |
| `job_id` | string |
| `title` | string |
| `location` | string |
| `department` | string |
| `remote` | boolean |
| `updated_at` | string |
| `url` | string |

## Sample rows

| company | provider | job_id | title | location | department |
|---|---|---|---|---|---|
| Stripe | greenhouse | 8138044 | Account Executive, AI Sales | San Francisco, CA |  |
| Stripe | greenhouse | 8332467 | Account Executive, AI Sales | San Francisco, CA |  |
| Stripe | greenhouse | 8274927 | Account Executive, Amer Platform (Growth Velo... | Chicago, San Francisco, New York |  |
| Stripe | greenhouse | 8215824 | Account Executive - Bridge | SF, NYC, CHI, ATL, SEA |  |
| Stripe | greenhouse | 8077887 | Account Executive, Bridge | SF, NYC, SEA, CHI |  |

## Full dataset

- Full dataset (1112 rows, CSV and JSON, $29): https://public-data-tools-store.ibrahimates146.workers.dev/product/ai-tech-hiring-pack
- Free 5-row live preview: https://public-data-tools-store.ibrahimates146.workers.dev/api/preview/ai-tech-hiring-pack
- Complete 37-Dataset Vault (all 37 datasets, $99): https://public-data-tools-store.ibrahimates146.workers.dev/product/complete-datasets-vault
- Store: https://public-data-tools-store.ibrahimates146.workers.dev

## Privacy

The data describes public protocols, repositories, assets, vulnerabilities or job postings. It contains no personal contact details.

## License and attribution

The sample compilation is released under CC BY 4.0. Underlying facts come from the public source listed above; please credit that source when redistributing.
