# Security policy

## Supported versions

x402 Swap is currently pre-release software. Security fixes are applied to the default branch; no released version is yet covered by a long-term support policy.

## Reporting a vulnerability

Do not disclose vulnerabilities in public issues, discussions, pull requests, or social media. Use GitHub's **Report a vulnerability** flow under the repository's Security tab so the report is handled privately. Include affected endpoints, impact, reproduction steps, and any suggested mitigation. Remove private keys, seed phrases, API credentials, payment signatures, wallet addresses, and real transaction payloads from the report.

If private vulnerability reporting is unavailable, contact the repository owner through their GitHub profile and request a private reporting channel. Do not send exploit details until that channel is established.

We will acknowledge a complete report as soon as practical, investigate it, and coordinate disclosure after a fix is available. Please avoid accessing other users' data, moving funds, degrading the service, or testing against production when a local reproduction is possible.

## Scope priorities

High-priority reports include unauthorized payment settlement, double settlement, payment or route replay, route-handle disclosure, transaction substitution, tracking-token bypass, secret exposure, and any path that could cause a user to sign a transaction materially different from the quoted route.

This policy does not authorize testing that violates law or third-party provider terms.
