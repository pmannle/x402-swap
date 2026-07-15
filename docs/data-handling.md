# Data handling

x402 Swap is designed to minimize retained data while preserving safe retries, payment reconciliation, and tracking.

## Retention by workflow

- Identical quote requests may be cached briefly. Opaque route sessions expire before the upstream route lifetime.
- Build inputs, the constructed unsigned transaction, idempotency state, tracking capability, and payment receipt are retained to prevent double charging and support retries.
- Tracking access and its first bound transaction hash or deposit address are retained for up to 30 days, then scheduled for deletion.
- Payment reconciliation records may need to be retained longer when a facilitator settlement outcome is unknown or when required for legal, accounting, or security purposes.

## Logs and analytics

Application logs are designed to omit payment signatures, wallet addresses, transaction payloads, API credentials, tracking tokens, and upstream route identifiers. Aggregate analytics use request method, path, status, and a request ID for operational monitoring.

## Caller responsibilities

Tracking tokens and idempotency keys are bearer-like capabilities and should be protected. Never send private keys or seed phrases to x402 Swap. The service does not need them and does not sign transactions.

Deployment-specific infrastructure providers and underlying swap/payment providers process data under their own terms. Do not use the service if those dependencies or this retention model are unacceptable for the intended transaction.
