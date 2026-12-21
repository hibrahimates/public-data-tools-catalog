---
license: cc-by-4.0
tags:
- defi
- tvl
- crypto
- finance
pretty_name: DeFi Protocols TVL Sample (Top 100)
configs:
- config_name: default
  data_files:
  - split: train
    path: defi-protocols-tvl-sample.csv
---

# DeFi Protocols TVL Sample (Top 100)

Top 100 DeFi protocols ranked by total value locked (TVL), with category, chain coverage, audit count and links.

This is a free 100-row sample of the full dataset "defi-protocols-tvl-yields-pack" (550 rows), collected on 2026-12-21 from DeFiLlama public API (api.llama.fi). Rows are copied unchanged from the full dataset; nothing is synthetic.

## Files

- `defi-protocols-tvl-sample.csv`: 100 rows, 15 columns, UTF-8
- `defi-protocols-tvl-sample.json`: the same 100 rows as a JSON array

## Schema

| Column | Type |
|---|---|
| `rank` | integer |
| `name` | string |
| `slug` | string |
| `symbol` | string |
| `category` | string |
| `tvl_usd` | number |
| `change_1d_pct` | number |
| `change_7d_pct` | number |
| `mcap_usd` | number |
| `chain_count` | integer |
| `chains` | string |
| `audits` | integer |
| `url` | string |
| `twitter` | string |
| `github` | string |

## Sample rows

| rank | name | slug | symbol | category | tvl_usd |
|---|---|---|---|---|---|
| 1 | Lido Liquid Staking | lido-liquid-staking | LDO | Liquid Staking | 14946314256.27 |
| 2 | Aave V3 | aave-v3 | AAVE | Lending | 12636360458.77 |
| 3 | Morpho Blue | morpho-blue | MORPHO | Lending | 8619847397.91 |
| 4 | SSV Network | ssv-network | SSV | Staking Pool | 8274325151.27 |
| 5 | LayerZero V2 | layerzero-v2 | ZRO | Bridge | 7039383330.76 |

## Full dataset

- Full dataset (550 rows, CSV and JSON, $49): https://public-data-tools-store.ibrahimates146.workers.dev/product/defi-protocols-tvl-yields-pack
- Free 5-row live preview: https://public-data-tools-store.ibrahimates146.workers.dev/api/preview/defi-protocols-tvl-yields-pack
- Complete 37-Dataset Vault (all 37 datasets, $99): https://public-data-tools-store.ibrahimates146.workers.dev/product/complete-datasets-vault
- Store: https://public-data-tools-store.ibrahimates146.workers.dev

## Privacy

The data describes public protocols, repositories, assets, vulnerabilities or job postings. It contains no personal contact details.

## License and attribution

The sample compilation is released under CC BY 4.0. Underlying facts come from the public source listed above; please credit that source when redistributing.
