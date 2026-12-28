# Smart Contract Audit Checklist — 2026-12-28

A practical first-pass checklist for reviewing a smart contract system. Work top-down: understand the protocol before hunting for bugs.

## 1. Scope and context

- [ ] Confirm the exact commit, deployed addresses, and compiler settings in scope
- [ ] Read the docs and map actors, assets, trust assumptions, and invariants
- [ ] List every external entry point and every privileged role

## 2. Access control

- [ ] Every state-changing function has the intended caller check
- [ ] Owner/admin powers are bounded, documented, and ideally timelocked or multisig-gated
- [ ] Initialization cannot be repeated or front-run; proxies are initialized atomically

## 3. Value flow

- [ ] Accounting invariants hold: deposits, shares, fees, and withdrawals reconcile
- [ ] Rounding always favors the protocol, never lets users extract dust repeatedly
- [ ] Fee-on-transfer, rebasing, and non-standard ERC-20 tokens are handled or explicitly excluded
- [ ] Native-token sends use safe patterns and handle failing receivers

## 4. External calls and reentrancy

- [ ] Checks-effects-interactions is followed; reentrancy guards where needed
- [ ] Callbacks (ERC-721/1155 hooks, flash-loan callbacks) cannot re-enter inconsistent state
- [ ] Return values of low-level calls and token transfers are checked

## 5. Oracles and pricing

- [ ] Prices come from manipulation-resistant sources (TWAP, Chainlink with staleness checks)
- [ ] Spot prices from a single pool are never trusted for borrowing or liquidation
- [ ] Decimal differences between feeds and tokens are normalized correctly

## 6. Signatures and replay

- [ ] Signed messages include chain ID, contract address, nonce, and expiry (EIP-712 domain)
- [ ] `ecrecover` results are checked for zero address and signature malleability
- [ ] Permits cannot be replayed across chains, forks, or contracts

## 7. Arithmetic and edge cases

- [ ] No unchecked overflow/underflow in `unchecked` blocks without proof
- [ ] Division before multiplication, precision loss, and zero-amount / zero-address inputs are handled
- [ ] First-depositor / empty-vault share-inflation attack is mitigated

## 8. Upgradeability and deployment

- [ ] Storage layout is append-only across upgrades; gaps are respected
- [ ] Implementation contracts have initializers disabled
- [ ] Deployment scripts set correct owners, fees, and oracle addresses — verified on-chain

## 9. Testing

- [ ] Unit tests cover happy paths and every revert branch
- [ ] Fuzz and invariant tests assert solvency and accounting properties
- [ ] Fork tests run against real deployed dependencies
- [ ] Static analysis (e.g. Slither) and manual review findings are triaged, not ignored

## 10. Operations

- [ ] Pause / emergency procedures exist and are tested
- [ ] Monitoring and alerting cover large withdrawals and role changes
- [ ] Incident response and disclosure contacts are documented
