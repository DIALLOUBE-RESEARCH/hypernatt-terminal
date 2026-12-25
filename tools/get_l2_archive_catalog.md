# `get_l2_archive_catalog`

Free, read-only catalog of the sealed historical Hyperliquid L2 archive (**BTC** and **ETH**): coverage dates, file sizes, SHA-256 hashes, free 24-hour sample, pricing tiers, and x402 purchase endpoints.

## Price

**Free** (read-only). Purchasing a full archive is a separate one-off HTTP x402 payment on Base (`eip155:8453`).

## Inputs

No arguments (`{}`).

## Purchase endpoints (HTTP x402 on Base `eip155:8453`)

| Plan | Scope | Price | Endpoint |
|------|-------|-------|----------|
| `btc_99` | Sealed BTC L2 archive (order book, BBO, trades) | **99 USDC** | `POST https://hypernatt.com/api/m2m/datasets/purchase/btc_99` |
| `full_149` | Sealed BTC + ETH L2 archives | **149 USDC** | `POST https://hypernatt.com/api/m2m/datasets/purchase/full_149` |

`GET` and `HEAD` on both purchase URLs return a discovery-only `HTTP 402` challenge (`PAYMENT-REQUIRED` header + JSON body with `bazaar` metadata indicating `method: "POST"`) without ever verifying or settling a payment. Real purchases settle on `POST` only and return signed download URLs with SHA-256 plus `PAYMENT-RESPONSE` / `X-Payment-Response` settlement receipt headers.

## Example — REST

```bash
curl -sS "https://hypernatt.com/api/datasets/catalog"
curl -i "https://hypernatt.com/api/m2m/datasets/purchase/btc_99"
```

See [x402 payment guide](../docs/x402-pay.md).
