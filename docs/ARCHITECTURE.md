# Architecture

Equitr is a **signal → position context** product for Robinhood Chain. This document describes the product architecture at a high level. Implementation details of the live web application are proprietary and are not published in this repository.

## Surfaces

| Surface | Job |
|---------|-----|
| Home | Brand + live network pulse + Stock Token tape |
| Discovery | Signal in → ranked live market leaves out |
| Intelligence | Ticker search → trust / risk / liquidity dossier |
| Spec | Sources, chain facts, compliance |

## Pipeline

```mermaid
flowchart LR
    Q[User signal] --> T[Tokenize / normalize]
    T --> C[Canonical Stock Token match]
    T --> K[Category keyword boost]
    C --> B[Live network bundle]
    K --> B
    B --> Rank[Heuristic rank]
    Rank --> Out[Cards + verify URLs]
```

## Adapter layer

Adapters read **public** market data at request time:

- JSON-RPC / Blockscout — chain head, gas, token quotes, holders, stats
- DefiLlama — TVL, DEX volume, yields, stablecoin float
- DexScreener / CoinGecko / Yahoo — search & equity references
- GoPlus — contract risk flags
- Morpho GraphQL — vaults on chain `4663`

Provider health for Intelligence rechecks on roughly a 60s cadence in the live product.

## Scoring

- **Discovery relevance** — heuristic ranking aid; economic fields always come from live adapters
- **Intelligence scores (0–100)** — Trust, Risk, Liquidity, Institutional, Transparency, Yield — analytics heuristics, not credit ratings

## What is not in this repo

- Frontend source (React / Vite / CSS)
- Serverless / API implementation
- Deploy configuration
- Private keys, tokens, or env files

Those power [www.equitr.xyz](https://www.equitr.xyz) and remain proprietary.
