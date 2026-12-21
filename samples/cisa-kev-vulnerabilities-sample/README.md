---
license: cc-by-4.0
tags:
- security
- cve
- cisa-kev
- vulnerabilities
pretty_name: CISA Known Exploited Vulnerabilities Sample (100 Most Recent)
configs:
- config_name: default
  data_files:
  - split: train
    path: cisa-kev-vulnerabilities-sample.csv
---

# CISA Known Exploited Vulnerabilities Sample (100 Most Recent)

The 100 most recently added entries in the CISA Known Exploited Vulnerabilities catalog, with CVE ID, vendor, product, ransomware flag, CWE and remediation due date.

This is a free 100-row sample of the full dataset "cve-recent-critical-vulnerabilities-pack" (400 rows), collected on 2026-12-21 from CISA Known Exploited Vulnerabilities catalog (cisa.gov). Rows are copied unchanged from the full dataset; nothing is synthetic.

## Files

- `cisa-kev-vulnerabilities-sample.csv`: 100 rows, 11 columns, UTF-8
- `cisa-kev-vulnerabilities-sample.json`: the same 100 rows as a JSON array

## Schema

| Column | Type |
|---|---|
| `rank` | integer |
| `cve_id` | string |
| `vendor_project` | string |
| `product` | string |
| `vulnerability_name` | string |
| `date_added` | string |
| `due_date` | string |
| `known_ransomware_use` | string |
| `cwes` | string |
| `required_action` | string |
| `short_description` | string |

## Sample rows

| rank | cve_id | vendor_project | product | vulnerability_name | date_added |
|---|---|---|---|---|---|
| 1 | CVE-2026-152070 | Acronis | Acronis Backup | Acronis Backup Improper Authorization Vulnera... | 2026-12-18 |
| 2 | CVE-2026-152079 | Acronis | Acronis Backup | Acronis Backup OS Command Injection Vulnerabi... | 2026-12-18 |
| 3 | CVE-2026-146888 | Mitel | MiCollab | Mitel MiCollab OS Command Injection Vulnerabi... | 2026-12-18 |
| 4 | CVE-2026-146879 | Mitel | MiCollab | Mitel MiCollab Use of Hard-coded Credentials ... | 2026-12-18 |
| 5 | CVE-2026-146868 | Mitel | MiCollab and MiVoice | Mitel MiCollab and MiVoice Unrestricted Uploa... | 2026-12-18 |

## Full dataset

- Full dataset (400 rows, CSV and JSON, $59): https://public-data-tools-store.ibrahimates146.workers.dev/product/cve-recent-critical-vulnerabilities-pack
- Free 5-row live preview: https://public-data-tools-store.ibrahimates146.workers.dev/api/preview/cve-recent-critical-vulnerabilities-pack
- Complete 37-Dataset Vault (all 37 datasets, $99): https://public-data-tools-store.ibrahimates146.workers.dev/product/complete-datasets-vault
- Store: https://public-data-tools-store.ibrahimates146.workers.dev

## Privacy

The data describes public protocols, repositories, assets, vulnerabilities or job postings. It contains no personal contact details.

## License and attribution

The sample compilation is released under CC BY 4.0. Underlying facts come from the public source listed above; please credit that source when redistributing.
