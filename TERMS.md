# x402 Swap service terms

Last updated: July 14, 2026

x402 Swap provides informational swap quotes, unsigned transaction construction, and transaction-status aggregation. Quotes are free. A successful unsigned transaction build costs `$0.01 USDC` through x402 exact payment. The fixed construction fee buys the returned unsigned transaction only; it does not buy or guarantee signing, broadcast, inclusion, execution, output amount, completion, or a refund.

Each quote includes a 10 basis point service fee in its net economics and identifies it as an `included service fee`. Provider fees, liquidity fees, slippage, and blockchain network costs are separate and may change before or during execution. The caller is responsible for reviewing the unsigned transaction and all fee information before signing.

x402 Swap does not custody assets, sign user transactions, broadcast on a user's behalf, or control third-party networks and providers. Screening, insufficient balances, missing allowances, expired routes, and construction failures do not settle the fixed construction payment. Once construction succeeds and the payment settles, later user cancellation or execution failure does not reverse the construction fee.

Tracking access is a capability retained for 30 days and bound to the first supported transaction hash/chain or deposit address submitted with that capability. Callers must protect tracking tokens and idempotency keys from unauthorized use.

Use is subject to applicable law and third-party provider terms. This software is provided without investment, legal, tax, or fiduciary advice.
