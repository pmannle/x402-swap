# Contributing to x402 Swap contracts

This public repository accepts corrections and improvements to the integration contracts, examples, disclosures, and security documentation. The hosted service implementation is maintained privately.

Changes should keep REST, MCP, OpenAPI, x402 discovery, `llms.txt`, terms, and marketplace copy consistent. Explain the compatibility and security impact of any contract change. Validate JSON files with `jq empty spec/*.json` and review the OpenAPI document with a 3.1-compatible validator.

Do not submit provider credentials, private keys, seed phrases, payment signatures, customer addresses, transaction payloads, production resource identifiers, exploit details, or private operational controls. Report vulnerabilities privately by following [SECURITY.md](SECURITY.md).

By submitting a contribution, you agree that it is licensed under Apache-2.0 and that you have the right to submit it.
