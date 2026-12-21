---
license: cc-by-4.0
tags:
- stablecoins
- crypto
- defi
- finance
pretty_name: Stablecoin Supply and Chain Distribution Sample (Top 100)
configs:
- config_name: default
  data_files:
  - split: train
    path: stablecoins-supply-sample.csv
---

# Stablecoin Supply and Chain Distribution Sample (Top 100)

Top 100 stablecoins by circulating supply, with peg type, peg mechanism, price, 1/7/30 day supply changes and main chains.

This is a free 100-row sample of the full dataset "stablecoins-market-supply-chains-pack" (350 rows), collected on 2026-12-21 from DeFiLlama Stablecoins public API (stablecoins.llama.fi). Rows are copied unchanged from the full dataset; nothing is synthetic.

## Files

- `stablecoins-supply-sample.csv`: 100 rows, 17 columns, UTF-8
- `stablecoins-supply-sample.json`: the same 100 rows as a JSON array

## Schema

| Column | Type |
|---|---|
| `rank` | integer |
| `id` | integer |
| `name` | string |
| `symbol` | string |
| `peg_type` | string |
| `peg_mechanism` | string |
| `price_usd` | number |
| `circulating_usd` | number |
| `prev_day_usd` | number |
| `prev_week_usd` | number |
| `prev_month_usd` | number |
| `change_1d_pct` | number |
| `change_7d_pct` | number |
| `change_30d_pct` | number |
| `chain_count` | integer |
| `top_chains` | string |
| `gecko_id` | string |

## Sample rows

| rank | id | name | symbol | peg_type | peg_mechanism |
|---|---|---|---|---|---|
| 1 | 1 | Tether | USDT | peggedUSD | fiat-backed |
| 2 | 2 | USD Coin | USDC | peggedUSD | fiat-backed |
| 3 | 146 | Ethena USDe | USDe | peggedUSD | crypto-backed |
| 4 | 209 | Sky Dollar | USDS | peggedUSD | crypto-backed |
| 5 | 5 | Dai | DAI | peggedUSD | crypto-backed |

## Full dataset

- Full dataset (350 rows, CSV and JSON, $39): https://public-data-tools-store.ibrahimates146.workers.dev/product/stablecoins-market-supply-chains-pack
- Free 5-row live preview: https://public-data-tools-store.ibrahimates146.workers.dev/api/preview/stablecoins-market-supply-chains-pack
- Complete 37-Dataset Vault (all 37 datasets, $99): https://public-data-tools-store.ibrahimates146.workers.dev/product/complete-datasets-vault
- Store: https://public-data-tools-store.ibrahimates146.workers.dev

## Privacy

The data describes public protocols, repositories, assets, vulnerabilities or job postings. It contains no personal contact details.

## License and attribution

The sample compilation is released under CC BY 4.0. Underlying facts come from the public source listed above; please credit that source when redistributing.
