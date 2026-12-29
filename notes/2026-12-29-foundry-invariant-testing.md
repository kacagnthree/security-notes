# Foundry Invariant Testing — 2026-12-29

Invariant testing is for properties that must hold after *any* sequence of calls, not just one carefully chosen scenario. Forge generates random call sequences against a target contract (or a handler wrapping it) and re-checks every `invariant_*` function as the sequence runs. That makes it a good fit for accounting bugs that only appear after interleaved deposits, withdrawals, swaps, liquidations, or admin actions.

## When to reach for it

- Vaults, lending markets, AMMs, and staking systems where solvency or conservation of assets is the core promise.
- State machines where a bad transition needs several steps (e.g. deposit, borrow, price move, partial repay, liquidate).
- Rounding and fee logic, where dust-level leaks compound over many calls.
- Access-control properties that should survive arbitrary callers trying arbitrary entry points.

Plain fuzz tests still matter for single-call input handling; invariant campaigns add the dimension of *history*.

## Shape of a campaign

1. **Target a handler, not the raw contract.** A handler constrains inputs to realistic ranges and picks actors from a fixed set, so most generated calls are meaningful instead of reverting immediately.
2. **Bound, don't assume.** Prefer `bound(amount, 1, balance)` over `vm.assume(amount <= balance)`: bounding keeps the run exploring, while heavy assumptions throw most inputs away.
3. **Track ghost variables.** Keep handler-side sums (total deposited, total withdrawn, total minted/burned) that the contract itself does not store, then assert on-chain state reconciles with the ghosts.
4. **Write invariants as plain assertions.** Solvency (`balance >= liabilities`), conservation (inputs equal outputs plus fees), monotonicity (a share price or index never decreases), bounds, and state consistency between related variables are the usual families.
5. **Use `afterInvariant()` for end-of-run checks.** Aggregate equalities that are only expected once a run finishes belong there; properties that must hold at every step belong in `invariant_*` functions.

## Commands and configuration

```bash
forge test --match-contract VaultInvariantTest
forge test --match-test invariant_Solvency -vvvv   # verbose trace of a failing sequence
```

```toml
# foundry.toml
[invariant]
runs = 256          # independent sequences
depth = 100         # calls per sequence
fail_on_revert = false
```

For time-sensitive logic (vesting, TWAP windows, liquidation grace periods), `max_time_delay` and `max_block_delay` let Forge fuzz the gap between calls as well as the calls themselves. Raising `depth` finds longer attack sequences but slows feedback, so tune runs/depth to the property rather than copying defaults blindly.

## Pitfalls and false positives

- **Vacuous campaigns:** if handlers almost always revert or early-return, the invariant "passes" without exercising anything. Log per-function call counts (a `callSummary` pattern) and check every handler function is actually being hit.
- **Ghost drift:** a ghost that is updated on a call that later reverts, or that ignores fees/rounding the contract applies, produces failures that are handler bugs, not protocol bugs. Update ghosts only after the real call succeeds, and mirror fee/rounding rules exactly.
- **Too-strong invariants:** asserting exact equality where the design allows a bounded loss (e.g. rounding dust, accrued-but-unclaimed fees) creates noise. State the tolerated bound explicitly instead of weakening the check to nothing.
- **Single-actor blindness:** one caller cannot surface bugs that need a victim and an attacker, or a depositor racing a liquidator. Use several funded actors and switch senders in the handler.
- **Missing entry points:** `targetContract` / `targetSelector` decide what Forge may call. Forgetting a public function (or an oracle setter the protocol trusts) leaves a whole class of sequences unexplored; excluding a function should be a deliberate, documented choice.
- **Unrealistic environment:** fixed timestamps, fixed prices, and always-succeeding external calls hide time- and oracle-dependent failures. Fuzz price/time where the protocol reads them.

## Triaging a failure

Forge prints the (shrunk) call sequence that broke the invariant. Replay it as a deterministic test first, then decide whether the bug is in the protocol, the handler's constraints, or the invariant statement itself — all three happen. Keep the shrunk sequence as a regression test after fixing.

## Sources

- Foundry docs, "Invariant Testing" guide: https://www.getfoundry.sh/guides/invariant-testing
