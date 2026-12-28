# security-notes

Smart contract security research notes, audit checklists, and learning resources.

This repository collects practical notes from studying and reviewing smart contracts: common vulnerability classes, audit methodology, testing techniques, and lessons from public post-mortems. It is a learning journal, not a substitute for a professional audit.

## Topics

- Access control and privilege management
- Reentrancy, oracle manipulation, and price-feed risks
- Integer arithmetic, rounding, and precision loss
- Upgradeability, proxies, and initialization
- Signature replay, MEV, and front-running
- Testing: unit, fuzz, invariant, and fork tests

## Notes

- [2026-12-28 — Audit Checklist](notes/2026-12-28-audit-checklist.md)

## Disclaimer

Notes are for education and research. Always verify findings against the exact deployed bytecode and get independent review before handling user funds.
