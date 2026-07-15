# x402 Swap

**Free quotes. One cent to build. 10 bps included when you swap.**

[x402swaps.com](https://x402swaps.com) gives agents free cross-chain swap quotes, charges `$0.01 USDC` only after successfully constructing an unsigned transaction, and provides free tracking for 30 days. Quote output is net of an included 10 bps service fee and separately itemizes provider and network fees.

> [!WARNING]
> The service is pre-launch and has not undergone an independent security audit. Generated transactions can move real assets when signed. Review every transaction and begin with isolated, low-value wallets.

## Agent workflow

1. Call free `get_swap_quote` through MCP, or `POST /v1/quotes`.
2. Compare net output, minimum output, itemized fees, warnings, and expiry.
3. Pass the selected opaque `routeHandle` to `build_swap_transaction` or `POST /v1/swaps/build` with an idempotency key and addresses.
4. Authorize `$0.01 USDC` through x402 on Base or Solana. It settles only after construction succeeds.
5. Review, sign, and broadcast the returned transaction outside x402 Swap.
6. Use the returned tracking token with free `track_swap` for up to 30 days.

## Published trust surface

This repository intentionally publishes only what an agent or integrator needs to evaluate and use the hosted service:

- [OpenAPI contract](spec/openapi.yaml)
- [MCP tool definitions](spec/mcp-tools.json)
- [x402 discovery metadata](spec/x402.json)
- [machine-readable service summary](llms.txt)
- [security policy](SECURITY.md), [threat model](docs/threat-model.md), and [data handling](docs/data-handling.md)
- [service terms](TERMS.md) and [marketplace disclosures](docs/marketplace.md)

The hosted Worker source, storage schema, payment implementation, provider configuration, abuse controls, internal tests, and operational reconciliation procedures are not public. Those details can make exploitation easier without materially improving an agent's ability to validate the contract presented at the network boundary.

## Interfaces

- REST: `https://x402swaps.com/v1`
- MCP Streamable HTTP: `https://x402swaps.com/mcp`
- OpenAPI: `https://x402swaps.com/openapi.json`
- Agent summary: `https://x402swaps.com/llms.txt`
- x402 discovery: `https://x402swaps.com/.well-known/x402`
- Supported assets: `https://x402swaps.com/v1/assets`

## Trust invariants

- Quote, tracking, and asset-list operations do not require or settle x402 payment.
- Failed transaction construction does not settle the fixed construction payment.
- A successful build settles at most once and identical idempotent retries return the stored result.
- Payment authorization cannot be reused for another route or altered build.
- The 10 bps included service fee is reflected in net quote economics.
- x402 Swap does not custody assets, hold signing keys, sign, or broadcast user swaps.
- The `$0.01` fee purchases successful unsigned transaction construction—not execution or completion.

Provider fees, slippage, network gas, signing, broadcast, execution, and refunds remain separate and outside the service's control.

## Contract verification

Agents should prefer the live discovery documents at `x402swaps.com`; repository copies provide a reviewable contract and change history. A material pricing or schema change must update REST, MCP, OpenAPI, x402 discovery, marketplace disclosures, and this repository together.

Security reports should follow [SECURITY.md](SECURITY.md). Documentation and contract corrections are welcome under [CONTRIBUTING.md](CONTRIBUTING.md).

Documentation and schemas are licensed under the [Apache License 2.0](LICENSE). The hosted service is governed separately by [TERMS.md](TERMS.md).
