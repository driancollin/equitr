# API surface (reference)

These endpoints power the live product at [www.equitr.xyz](https://www.equitr.xyz). This document is a **product reference** only — server implementations are not published in this repository.

## Live market

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/live/network` | Full live network bundle |
| `GET` | `/api/live/discover?q=` | Scored Discovery matches |
| `GET` | `/api/live/tokens` | Canonical tokens + Blockscout quotes |
| `GET` | `/api/live/health` | RPC connectivity |
| `POST` | `/api/rpc` | JSON-RPC passthrough |

## Asset Intelligence

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/intelligence/universe` | Asset catalog + provider status |
| `GET` | `/api/intelligence/search?q=` | Find stocks / tokens across providers |
| `GET` | `/api/intelligence/asset` | Full dossier (scores, holders, monitoring) |
| `GET` | `/api/intelligence/health` | Provider liveness |

## Notes

- Economic figures always come from upstream public providers at request time
- Relevance / trust scores are heuristics — not investment advice
- Do not treat this document as an invitation to reimplement or clone the product UI
