# Spec V1.2 — Signal-to-position for Robinhood Chain

Every headline maps to live leaves on Chain ID `4663` — Stock Tokens, DEX venues, lending pools, and trust scores via Live Asset Intelligence.

**Status**

| Live | Next |
|------|------|
| JSON-RPC · Blockscout tokens · DefiLlama · Yahoo HOOD · Asset Intelligence | Wallet execution |

## 00 · Thesis

Narratives are roots; markets are leaves. Equitr scores a user signal against **canonical Stock Token contracts** and **live protocol state** on Robinhood Chain, then returns ranked leaves with verify-links. Live Asset Intelligence adds trust, risk, liquidity, and holder context for a selected tokenized stock or RWA.

## 01 · Live sources

See [SOURCES.md](SOURCES.md).

## 02 · Chain facts

| Fact | Value |
|------|--------|
| Network | Robinhood Chain |
| Chain ID | `4663` |
| Gas token | ETH |
| Stack | Arbitrum Orbit |
| Network token | **None** — corporate exposure proxy is Nasdaq **HOOD** |

Live pulse includes block height, gas, DeFi TVL, and DEX 24h volume.

## 03 · API surface

See [API.md](API.md).

## 04 · Matching model

See [DISCOVERY.md](DISCOVERY.md).

## 05 · Live Asset Intelligence

See [INTELLIGENCE.md](INTELLIGENCE.md).

## 06 · Compliance & honesty

See [COMPLIANCE.md](COMPLIANCE.md).

---

Live app: [https://www.equitr.xyz](https://www.equitr.xyz)
