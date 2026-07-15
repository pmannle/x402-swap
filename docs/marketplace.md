# Marketplace and Bazaar copy

## Short listing

Build executable unsigned cross-chain swap transactions for agents. Free quotes, `$0.01 USDC` per successful build, and free tracking. Quotes include a transparent 10 bps service fee.

Service URL: `https://x402swaps.com`

MCP endpoint: `https://x402swaps.com/mcp`

## Workflow

Call the free `get_swap_quote` tool first. Compare net output, minimum received, provider/network fees, included 10 bps service fee, timing, warnings, and expiry. Pass the selected opaque `routeHandle` to `build_swap_transaction` with source and destination addresses plus an idempotency key.

`build_swap_transaction` costs `$0.01 USDC` through x402 exact payment on Base or Solana. Authorization is verified before work and settled only if an unsigned transaction is constructed successfully. The returned transaction must be reviewed, signed, and broadcast externally. Use the returned token with free `track_swap` for up to 30 days.

## Disclosures

- Tool price: `$0.01 USDC` per successful unsigned transaction build.
- Included swap service fee: 10 bps, reflected in quote net output.
- Separate costs: provider fees, slippage, and blockchain network gas.
- The construction fee does not guarantee swap completion.
