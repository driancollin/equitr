<div align="center">

<img src="public/equitr-logo-hd.png" alt="Equitr" width="88" />

# EQUITR — Signal to Stock Token

**Live market discovery and asset intelligence for [Robinhood Chain](https://docs.robinhood.com/chain/) — headlines and tickers mapped to Stock Tokens, DEX venues, yields, and trust scores.**

**Website:** [www.equitr.xyz](https://www.equitr.xyz)

[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Robinhood Chain](https://img.shields.io/badge/Chain%20ID-4663-C1F806)](https://docs.robinhood.com/chain/)
[![Live](https://img.shields.io/badge/live-equitr.xyz-C1F806)](https://www.equitr.xyz)

</div>

---

> **Live app:** [https://www.equitr.xyz](https://www.equitr.xyz) · Spec V1.2 · live adapters + intelligence

Equitr is a Capacitr-style **signal → position** product for Robinhood Chain (Chain ID `4663`). Narratives are roots; markets are leaves. A headline, ticker, or thesis is scored against **canonical Stock Token contracts** and **live protocol state**, then returned as ranked leaves with verify-links.

It reads **live** public market context — Blockscout, DefiLlama, DexScreener, CoinGecko, GoPlus, Morpho, and Yahoo Finance where relevant — and surfaces ranked markets plus trust analytics. Nothing is mocked tape.

> **Disclaimer** — Stock Tokens are not available to U.S. persons. Marks and scores are analytics from public APIs. Nothing here is investment advice. Building on Robinhood Chain.

## Why Equitr

| | Problem | Equitr |
|---|---------|--------|
| **01** | Signals stay offchain — headlines move markets, but RHC positions live in explorers and dashboards | Absorb the signal and resolve it against live chain state |
| **02** | Raw tape is noisy — RPC dumps and scattered APIs hide trust, liquidity, and risk | One structured read across adapters |
| **03** | Context is fragmented | Live adapters + trust scores → ranked, verifiable market context |

## How it works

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

### Market Discovery

Drop a signal — ticker or thesis (`NVDA`, Morpho yield, Arcus perps, `HOOD`…). Queries hit live Robinhood Chain data and return scored matches: Stock Tokens, DEX venues, lending pools, and related leaves, each with source verify URLs.

**Matching model**

1. Tokenize the query; score against canonical symbol/name lists
2. Boost category keywords (lend, perp, dex, predict, bridge)
3. Attach live price / TVL / APY from the same request’s network bundle
4. Return verify URLs — Blockscout token pages, DefiLlama protocol pages, Yahoo

Relevance scores are heuristic ranking aids. Economic figures on each card always come from the live adapters below.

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

## Robinhood Chain

| Fact | Value |
|------|--------|
| Network | Robinhood Chain |
| Chain ID | `4663` |
| Gas token | ETH |
| Stack | Arbitrum Orbit |
| Network token | **None** — corporate exposure proxy is Nasdaq **HOOD** |

Live pulse on Home / Spec includes block height, gas, DeFi TVL, and DEX 24h volume from the adapters above.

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

## Compliance & honesty

- Stock Tokens are not available in the United States or to U.S. persons.
- Stock Tokens typically do not confer ownership rights in the underlying issuer.
- Robinhood Chain has no network token; HOOD is listed equity, not an L2 gas token.
- Yield cards show DefiLlama pool APY — not marketing copy unless that rate is what the live pool returns.
- Intelligence scores are analytics heuristics from public APIs — not credit ratings or investment recommendations.
- Building on Robinhood Chain — an independent product for onchain market discovery.

Not financial advice. Re-verify every number on the linked source before acting.

---

## About this repository

This repository is the **public product brief** for Equitr (overview, surfaces, sources, compliance). The live application source is **not** published here.

**Open the app:** [www.equitr.xyz](https://www.equitr.xyz)
