<div align="center">

<img src="assets/equitr-logo-hd.png" alt="Equitr" width="88" />

# EQUITR — Signal to Stock Token

**Live market discovery and asset intelligence for [Robinhood Chain](https://docs.robinhood.com/chain/) — headlines and tickers mapped to Stock Tokens, DEX venues, yields, and trust scores.**

[![Website](https://img.shields.io/badge/live-www.equitr.xyz-C1F806)](https://www.equitr.xyz)
[![Chain](https://img.shields.io/badge/Chain%20ID-4663-C1F806)](https://docs.robinhood.com/chain/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Spec](https://img.shields.io/badge/spec-V1.2-111111)](docs/SPEC.md)
[![License](https://img.shields.io/badge/license-Proprietary-red.svg)](LICENSE)

</div>

---

> **Live product:** [https://www.equitr.xyz](https://www.equitr.xyz)

Equitr is a Capacitr-style **signal → position** product for Robinhood Chain (Chain ID `4663`). Narratives are roots; markets are leaves. A headline, ticker, or thesis is scored against **canonical Stock Token contracts** and **live protocol state**, then returned as ranked leaves with verify-links.

It reads **live** public market context — Blockscout, DefiLlama, DexScreener, CoinGecko, GoPlus, Morpho, and Yahoo Finance where relevant — and surfaces ranked markets plus trust analytics. Nothing is mocked tape.

> **Disclaimer** — Stock Tokens are not available to U.S. persons. Marks and scores are analytics from public APIs. Nothing here is investment advice. Building on Robinhood Chain.

> **About this repo** — Public product brief, architecture notes, and brand assets. The live web application source is **not** published here (see [NOTICE](NOTICE)).

<p align="center">
  <img src="assets/equitr-home.png" alt="Equitr home" width="900" />
</p>

## Why Equitr

| | Problem | Equitr |
|---|---------|--------|
| **01 · Fragmentation** | Signals stay offchain — headlines move markets, but RHC positions live in explorers and dashboards | Absorb the signal and resolve it against live chain state |
| **02 · Bottleneck** | Raw tape is noisy — RPC dumps and scattered APIs hide trust, liquidity, and risk | One structured read across adapters |
| **03 · Solution** | Context is fragmented | Live adapters + trust scores → ranked, verifiable market context |

## How it works

```mermaid
flowchart LR
    S[Signal / ticker / thesis] --> A[Absorb]
    A --> R[Read chain adapters]
    R --> M[Match & score]
    M --> D[Discovery leaves]
    M --> I[Intelligence dossier]
    D --> V[Verify links]
    I --> V
    R --> P[(Blockscout · DefiLlama · DexScreener · CoinGecko · GoPlus · Yahoo · Morpho)]
```

1. **Absorb signals** — Take a headline, ticker, or thesis. Equitr resolves it against live Robinhood Chain state.
2. **Read the chain** — JSON-RPC, Blockscout Stock Token quotes, DefiLlama TVL/DEX/yields, Yahoo HOOD — live at request time.
3. **Score & discharge** — Rank Stock Tokens, DEX venues, perps, and yield pools that actually match the query.

## Product surfaces

| Surface | Path | Role |
|---------|------|------|
| **Home** | `/` | Landing + live network pulse (TVL, DEX 24h, Stock Token mcap, block) + Stock Token tape |
| **Discovery** | `/discovery` | Query → ranked live market matches with verify-links |
| **Intelligence** | `/intelligence` | Find a stock → trust / risk / liquidity dossier |
| **Spec** | `/spec` | Sources, chain facts, matching model, compliance |

<p align="center">
  <img src="assets/equitr-discovery.png" alt="Equitr Discovery" width="900" />
</p>

### Market Discovery

Drop a signal — ticker or thesis (`NVDA`, Morpho yield, Arcus perps, `HOOD`…). Queries hit live Robinhood Chain data and return scored matches: Stock Tokens, DEX venues, lending pools, and related leaves, each with source verify URLs.

**Matching model**

1. Tokenize the query; score against canonical symbol/name lists
2. Boost category keywords (lend, perp, dex, predict, bridge)
3. Attach live price / TVL / APY from the same request’s network bundle
4. Return verify URLs — Blockscout token pages, DefiLlama protocol pages, Yahoo

Relevance scores are heuristic ranking aids. Economic figures on each card always come from the live adapters.

Full write-up: [docs/DISCOVERY.md](docs/DISCOVERY.md)

### Live Asset Intelligence

Surface: `/intelligence`. Equitr is a **trust and analytics** layer for tokenized stocks and RWAs — not a marketplace and not trade execution.

Users **Find** a ticker (e.g. `AAPL`, `NVDA`, `TSLA`, `MSFT`, `GOOGL`, `SPY`, `USDG`). Results are ranked with Robinhood Chain Stock Tokens first, then DexScreener / CoinGecko / Yahoo equity references. Opening a hit builds a live dossier:

| Layer | What you get |
|-------|----------------|
| **Scores (0–100)** | Trust · Risk · Liquidity · Institutional · Transparency · Yield |
| **Market tape** | Price, 24h volume, market cap, liquidity, APY, TVL when providers return them |
| **Issuer context** | Issuer / custodian labels, audit status, reserve transparency |
| **Top holders** | Blockscout holder tape (or GoPlus holders when available) |
| **AI summary** | Short structured read of the live score bundle + alerts |
| **Monitoring** | Live / degraded status, concentration and GoPlus flags |

Tracked assets stay empty until the user searches and opens a result — nothing is pre-seeded.

**Active providers:** Blockscout (RHC), CoinGecko, DefiLlama, DexScreener, GoPlus Security. Provider health rechecks about every 60 seconds. RWA.xyz / Covalent / Goldsky remain deferred until API keys are wired.

<p align="center">
  <img src="assets/equitr-intelligence.png" alt="Equitr Intelligence" width="900" />
</p>

Full write-up: [docs/INTELLIGENCE.md](docs/INTELLIGENCE.md)

## Architecture (product)

```
Product brief (this repo)
  README / docs / assets     — public overview & brand
Live product (proprietary)
  Home · Discovery · Intelligence · Spec
  Live adapters              — public market data reads
  Matching + score models    — heuristic ranking & trust scores
```

```mermaid
flowchart TB
    subgraph UI[Product surfaces]
      H[Home]
      D[Discovery]
      I[Intelligence]
      S[Spec]
    end
    subgraph Adapters[Live adapters]
      BS[Blockscout / JSON-RPC]
      DL[DefiLlama]
      DX[DexScreener]
      CG[CoinGecko]
      GP[GoPlus]
      YH[Yahoo]
      MO[Morpho]
    end
    H --> BS
    H --> DL
    D --> BS
    D --> DL
    D --> YH
    I --> BS
    I --> DX
    I --> CG
    I --> GP
    I --> DL
    S --> BS
    S --> DL
```

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [docs/SPEC.md](docs/SPEC.md) · [docs/SOURCES.md](docs/SOURCES.md) · [docs/API.md](docs/API.md)

## Robinhood Chain

| Fact | Value |
|------|--------|
| Network | Robinhood Chain |
| Chain ID | `4663` |
| Gas token | ETH |
| Stack | Arbitrum Orbit |
| Network token | **None** — corporate exposure proxy is Nasdaq **HOOD** |

## Live sources

| Data | Source |
|------|--------|
| chainId, block, gas | JSON-RPC (Blockscout eth-rpc → fallback Robinhood RPC) |
| Stock Token price / vol / holders | Blockscout token + holders APIs |
| Chain stats | Blockscout stats |
| TVL / protocols | DefiLlama chains + protocols |
| DEX volume | DefiLlama DEX overview (`robinhood-chain`) |
| Yield APY | DefiLlama Yields (pools filtered to RHC) |
| Stablecoin float | DefiLlama Stablecoins |
| HOOD equity | Yahoo Finance |
| Morpho vaults | Morpho GraphQL (chainId 4663) |
| Stock / RWA search | DexScreener + CoinGecko + Yahoo |
| Contract risk flags | GoPlus Security (incl. RHC 4663) |

## Stack

React · TypeScript · Vite · React Router · live adapters for Robinhood Chain public data.

## Status

| Live now | Next |
|----------|------|
| JSON-RPC · Blockscout tokens · DefiLlama · Yahoo HOOD · Asset Intelligence | Wallet execution |

## Documentation

| Doc | Contents |
|-----|----------|
| [docs/SPEC.md](docs/SPEC.md) | Spec V1.2 — thesis through compliance |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Product architecture overview |
| [docs/DISCOVERY.md](docs/DISCOVERY.md) | Matching model & Discovery surface |
| [docs/INTELLIGENCE.md](docs/INTELLIGENCE.md) | Trust dossier & score layers |
| [docs/SOURCES.md](docs/SOURCES.md) | Live data providers |
| [docs/API.md](docs/API.md) | Public API surface (reference) |
| [docs/COMPLIANCE.md](docs/COMPLIANCE.md) | Compliance & honesty notes |

## Contributing

Ideas, doc fixes, and provider notes are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). The live application source is not open for PRs in this repository.

## Security

Please review [SECURITY.md](SECURITY.md) before reporting issues.

## License

[Proprietary](LICENSE) © Equitr. Documentation and brand assets in this repository may be viewed publicly; the live application source is not licensed for redistribution or cloning.

---

**Open the app:** [www.equitr.xyz](https://www.equitr.xyz)
