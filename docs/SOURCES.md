# Live sources

Equitr reads **public** market data. No mock tape.

| Data | Source | Notes |
|------|--------|--------|
| chainId, block, gas | JSON-RPC | Blockscout `/api/eth-rpc` → fallback `rpc.mainnet.chain.robinhood.com` |
| Stock Token price / vol / holders | Blockscout | Token + holders APIs |
| Chain stats | Blockscout | Stats endpoint |
| TVL / protocols | DefiLlama | `/v2/chains`, `/protocols` |
| DEX volume | DefiLlama | `/overview/dexs/robinhood-chain` |
| Yield APY | DefiLlama Yields | Pools filtered to Robinhood Chain |
| Stablecoin float | DefiLlama Stablecoins | `/stablecoinchains` |
| HOOD equity | Yahoo Finance | Chart / quote |
| Morpho vaults | Morpho GraphQL | `chainId` 4663 |
| Stock / RWA search | DexScreener + CoinGecko + Yahoo | Multi-provider search |
| Contract risk flags | GoPlus Security | Includes RHC 4663 |

## Provider status (Intelligence)

Active in product: Blockscout · CoinGecko · DefiLlama · DexScreener · GoPlus

Deferred: RWA.xyz · Covalent · Goldsky (pending keys)

Health chips in the live UI recheck about every 60 seconds.
