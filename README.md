<div align="center">

<img src="assets/equitr-logo-hd.png" alt="Equitr" width="88" />

# EQUITR — Signal to Stock Token

**Live market discovery and asset intelligence for [Robinhood Chain](https://docs.robinhood.com/chain/) — headlines and tickers mapped to Stock Tokens, DEX venues, yields, and trust scores.**

[![Website](https://img.shields.io/static/v1?label=live&message=equitr.xyz&color=C1F806)](https://www.equitr.xyz)
[![Chain](https://img.shields.io/static/v1?label=Chain%20ID&message=4663&color=C1F806)](https://docs.robinhood.com/chain/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Spec](https://img.shields.io/static/v1?label=spec&message=V1.2&color=111111)](docs/SPEC.md)
[![License](https://img.shields.io/badge/license-Proprietary-red.svg)](LICENSE)

</div>

---

Equitr is a Capacitr-style **signal → position** product for Robinhood Chain (Chain ID `4663`). Narratives are roots; markets are leaves. A headline, ticker, or thesis is scored against canonical Stock Token contracts and live protocol state, then returned as ranked leaves with verify-links.

Live public adapters only — Blockscout, DefiLlama, DexScreener, CoinGecko, GoPlus, Morpho, Yahoo Finance. No mock tape.

> **Live app:** [https://www.equitr.xyz](https://www.equitr.xyz)

> **Disclaimer** — Stock Tokens are not available to U.S. persons. Marks and scores are analytics from public APIs. Nothing here is investment advice. Building on Robinhood Chain.

## Why Equitr

| | Problem | Equitr |
|---|---------|--------|
| **01** | Signals stay offchain | Resolve headlines against live RHC state |
| **02** | Raw tape is noisy | One structured read across adapters |
| **03** | Context is fragmented | Ranked markets + trust scores + verify links |

## How it works

```mermaid
flowchart LR
    S[Signal] --> A[Absorb]
    A --> R[Read adapters]
    R --> M[Match & score]
    M --> D[Discovery]
    M --> I[Intelligence]
    D --> V[Verify links]
    I --> V
```

1. **Absorb** — headline, ticker, or thesis  
2. **Read** — JSON-RPC, Blockscout, DefiLlama, Yahoo HOOD at request time  
3. **Score** — ranked Stock Tokens, DEX venues, perps, and yield pools  

## Product surfaces

| Surface | Path | Role |
|---------|------|------|
| Home | `/` | Network pulse + Stock Token tape |
| Discovery | `/discovery` | Signal → ranked live matches |
| Intelligence | `/intelligence` | Ticker → trust / risk / liquidity dossier |
| Spec | `/spec` | Sources, chain facts, compliance |

### Discovery

Drop a signal (`NVDA`, Morpho yield, Arcus perps, `HOOD`…). Matching:

1. Score against canonical symbol/name lists  
2. Boost category keywords (lend, perp, dex, predict, bridge)  
3. Attach live price / TVL / APY from the network bundle  
4. Return verify URLs (Blockscout, DefiLlama, Yahoo)  

→ [docs/DISCOVERY.md](docs/DISCOVERY.md)

### Intelligence

Trust & analytics for tokenized stocks / RWAs — not a marketplace, not execution. Find a ticker → open a dossier:

| Layer | Contents |
|-------|----------|
| Scores (0–100) | Trust · Risk · Liquidity · Institutional · Transparency · Yield |
| Market tape | Price, volume, mcap, liquidity, APY, TVL |
| Context | Issuer / custodians, holders, GoPlus flags, monitoring |

Providers: Blockscout · CoinGecko · DefiLlama · DexScreener · GoPlus  

→ [docs/INTELLIGENCE.md](docs/INTELLIGENCE.md)

## Architecture

```mermaid
flowchart TB
    subgraph Surfaces
      H[Home]
      D[Discovery]
      I[Intelligence]
      S[Spec]
    end
    subgraph Adapters
      BS[Blockscout / RPC]
      DL[DefiLlama]
      DX[DexScreener]
      CG[CoinGecko]
      GP[GoPlus]
      YH[Yahoo]
    end
    H --> BS & DL
    D --> BS & DL & YH
    I --> BS & DX & CG & GP & DL
    S --> BS & DL
```

This repo = public brief (`README` · `docs` · logo). The live app source is proprietary — see [NOTICE](NOTICE).

→ [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [docs/SPEC.md](docs/SPEC.md) · [docs/API.md](docs/API.md)

## Robinhood Chain

| Fact | Value |
|------|--------|
| Network | Robinhood Chain |
| Chain ID | `4663` |
| Gas | ETH |
| Stack | Arbitrum Orbit |
| Network token | None — proxy exposure is Nasdaq **HOOD** |

## Live sources

| Data | Source |
|------|--------|
| Block / gas / chainId | JSON-RPC |
| Stock Token quotes & holders | Blockscout |
| TVL · DEX · yields · stables | DefiLlama |
| HOOD equity | Yahoo Finance |
| Morpho vaults | Morpho GraphQL (4663) |
| Search | DexScreener · CoinGecko · Yahoo |
| Risk flags | GoPlus |

→ [docs/SOURCES.md](docs/SOURCES.md)

## Status

| Live | Next |
|------|------|
| RPC · Blockscout · DefiLlama · Yahoo HOOD · Intelligence | Wallet execution |

## Docs

| | |
|--|--|
| [SPEC](docs/SPEC.md) | Thesis → compliance (V1.2) |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | Product overview |
| [DISCOVERY](docs/DISCOVERY.md) | Matching model |
| [INTELLIGENCE](docs/INTELLIGENCE.md) | Dossier & scores |
| [SOURCES](docs/SOURCES.md) | Providers |
| [API](docs/API.md) | Endpoint reference |
| [COMPLIANCE](docs/COMPLIANCE.md) | Honesty notes |

## License

[Proprietary](LICENSE) © Equitr — docs and brand assets only. Application source is not published and may not be cloned.

See also [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)

---

**Open the app → [www.equitr.xyz](https://www.equitr.xyz)**
