# Market Discovery

**Live path:** [https://www.equitr.xyz/discovery](https://www.equitr.xyz/discovery)

Drop a signal — ticker or thesis. Equitr returns ranked live market matches for Robinhood Chain.

## Inputs

Examples:

- Tickers: `NVDA`, `AAPL`, `TSLA`, `HOOD`, `SPY`
- Theses: Morpho yield, Arcus perps, Uniswap DEX volume, network pulse

## Matching model

1. Tokenize the query; score against canonical symbol/name lists
2. Boost category keywords (`lend`, `perp`, `dex`, `predict`, `bridge`)
3. Attach live price / TVL / APY from the same request’s network bundle
4. Return verify URLs — Blockscout token pages, DefiLlama protocol pages, Yahoo

Relevance scores are heuristic ranking aids. Economic figures on each card are always from live adapters.

## Output shape (conceptual)

Each match typically includes:

- Label / category (Stock Token, DEX, yield, etc.)
- Live economic fields when available (price, TVL, APY, volume)
- Verify links back to the originating public source

## Honesty

All discovery figures are fetched live from public APIs at request time. Stock Tokens are not available in the US or to U.S. persons. Always re-check Blockscout / DefiLlama / Yahoo before acting.
