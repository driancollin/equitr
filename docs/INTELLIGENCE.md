# Live Asset Intelligence

**Live path:** [https://www.equitr.xyz/intelligence](https://www.equitr.xyz/intelligence)

Equitr is a **trust and analytics** layer for tokenized stocks and RWAs — not a marketplace and not trade execution.

## Flow

1. **Find** a ticker (e.g. `AAPL`, `NVDA`, `TSLA`, `MSFT`, `GOOGL`, `SPY`, `USDG`)
2. Results ranked with Robinhood Chain Stock Tokens first, then DexScreener / CoinGecko / Yahoo hits
3. Opening a hit builds a live dossier
4. Tracked list stays empty until the user opens a result — nothing is pre-seeded

## Dossier layers

| Layer | Contents |
|-------|----------|
| Scores (0–100) | Trust · Risk · Liquidity · Institutional · Transparency · Yield |
| Market tape | Price, 24h volume, market cap, liquidity, APY, TVL when available |
| Issuer context | Issuer / custodian labels, audit status, reserve transparency |
| Top holders | Blockscout holder tape (or GoPlus holders when available) |
| AI summary | Short structured read of the live score bundle + alerts |
| Monitoring | Live / degraded status, concentration and GoPlus flags |

## Active providers

Blockscout (RHC) · CoinGecko · DefiLlama · DexScreener · GoPlus Security

Provider chips recheck about every 60 seconds in the live UI.

**Deferred:** RWA.xyz / Covalent / Goldsky until API keys are wired.

## Score semantics

- Scores are analytics heuristics from public APIs
- They are **not** credit ratings or investment recommendations
- Risk is interpreted inversely (lower risk score is better in the UI tone model)
