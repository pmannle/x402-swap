# Threat model

This document describes the public implementation's primary trust boundaries and expected controls. It is not a security audit.

## Assets and trust boundaries

The service protects SwapKit route identifiers, route reservations, idempotency records, x402 payment authorizations and receipts, unsigned transaction payloads, tracking capabilities, provider credentials, and receiving-wallet configuration.

Untrusted callers cross the REST or MCP boundary. SwapKit, the x402 facilitator, Cloudflare storage, and supported blockchains are external trust boundaries. The caller's wallet and signing environment remain outside the service: x402 Swap constructs transactions but never holds keys, signs, or broadcasts swaps.

## Primary threats and controls

| Threat | Control |
| --- | --- |
| Quote scraping or resource exhaustion | Short caching, anonymous rate limits, WAF controls, bounded schemas, and short quote expiry |
| Upstream route disclosure or tampering | Opaque handles; encrypted upstream identifiers; server-side route validation |
| Route replay or concurrent construction | Atomic D1 reservation and unique constraints binding route, idempotency key, and payment hash |
| Payment charged for failed construction | Verify without settlement; settle only after successful construction; release reservation on known failure |
| Double settlement or retry charging | Persistent build result, settlement state machine, unique payment entitlement, and cached idempotent response |
| Altered-route idempotency replay | Stored request fingerprint must match route and build inputs |
| Unknown settlement outcome | Durable `settling` state and manual/on-chain reconciliation; never blind resettlement |
| Tracking-token theft or enumeration | High-entropy capability, hashed lookup, 30-day expiry, and first-target binding |
| Sensitive log leakage | Redaction of signatures, addresses, payloads, credentials, and upstream route IDs |
| Transaction substitution | Route/input binding and caller review of the returned unsigned transaction before external signing |
| Compromised provider or facilitator | Treat responses as untrusted, validate schemas and network/payment parameters, monitor reconciliation |
| Secret or deployment-config disclosure | Cloudflare Secrets, ignored local environment files, placeholder public resource IDs, and repository scanning |

## Important residual risks

- A quote can become stale or economically unfavorable before signing or execution.
- A provider, bridge, chain, token, RPC, or facilitator can fail or be compromised.
- The service cannot prevent a caller from signing an unsafe transaction without reviewing it.
- Screening and validation can produce false positives or miss novel abuse.
- A successful construction payment does not guarantee broadcast, confirmation, execution, output, or refund.
- Operational controls such as WAF rules, alerting thresholds, and reconciliation procedures are deployment-specific and are not fully represented in this repository.

## Security invariants

Changes should preserve these properties:

1. Free operations never require or settle x402 payment.
2. A failed build never settles the fixed construction payment.
3. A successful build settles at most once and can be retrieved idempotently.
4. Payment authorization cannot purchase a different route or altered build.
5. Route identifiers and tracking capabilities are not exposed in plaintext storage or logs.
6. Signing and broadcasting always remain explicit caller actions.
