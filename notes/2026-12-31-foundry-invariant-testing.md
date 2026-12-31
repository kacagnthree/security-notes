# Foundry Invariant Testing — Stateful Fuzzing After Static Analysis

Date: 2026-12-31

Yesterday I noted Slither for static analysis. Static tools flag suspicious
patterns, but they cannot prove a protocol keeps its accounting promises
across long, weird sequences of calls. That is what invariant (stateful
fuzz) testing in Foundry is for: define properties that must ALWAYS hold,
then let the fuzzer hammer the contracts with random call sequences trying
to break them.

## Core idea

- An invariant is a property true after every single call, e.g.
  "total shares * pricePerShare <= vault token balance" or
  "sum of user balances == totalSupply".
- Foundry runs random sequences of calls to targeted contracts, checking
  every `invariant_*` function after each call. A failure gives a shrunk,
  reproducible call sequence — close to a ready-made PoC.

## Minimal setup

```solidity
// test/Invariant.t.sol
import {Test} from "forge-std/Test.sol";
import {Vault} from "../src/Vault.sol";
import {Handler} from "./Handler.sol";

contract InvariantTest is Test {
    Vault vault;
    Handler handler;

    function setUp() public {
        vault = new Vault();
        handler = new Handler(vault);
        targetContract(address(handler));
    }

    function invariant_solvency() public view {
        assertGe(vault.totalAssets(), vault.totalLiabilities());
    }
}
```

## Handler pattern (the important part)

Calling the vault directly with fully random arguments mostly produces
reverts, wasting runs. A handler contract wraps each action with bounded,
realistic inputs and tracks ghost variables:

- Bound amounts with `bound(x, 1, max)` instead of raw uint256 fuzz values.
- Track ghost state, e.g. `ghost_deposited` and `ghost_withdrawn`, so the
  invariant can compare contract state against an independent ledger:
  `vault.balance == ghost_deposited - ghost_withdrawn`.
- Use multiple actors (`vm.prank` with a small actor set) — many bugs need
  at least two users interacting, e.g. first-depositor share inflation.
- Exclude admin-only functions from targets unless testing admin abuse.

## Configuration

In foundry.toml:

```toml
[invariant]
runs = 256
depth = 64
fail_on_revert = false
```

- `runs` = number of sequences, `depth` = calls per sequence. Raise both
  for a serious audit pass; keep them modest for CI.
- `fail_on_revert = false` lets the fuzzer explore past expected reverts.
  Flip it on only when every handler call is designed never to revert.

## Invariants worth writing first

1. Solvency: assets held >= liabilities owed, always.
2. Conservation: tokens only enter/leave via deposit/withdraw paths.
3. Share accounting: no user can withdraw more than they deposited plus
   legitimately accrued yield.
4. Access control: privileged state (owner, fees, pause) never changes
   unless the caller is the owner.
5. Monotonicity where promised: e.g. an exchange rate that should only
   increase never decreases.

## Workflow alongside Slither

1. Slither first — cheap, catches reentrancy patterns, unprotected
   functions, dangerous delegatecall, etc.
2. Turn every "this should never happen" from reading the code into an
   invariant.
3. Run invariant tests with high runs/depth locally; shrink failures into
   a unit test that reproduces the bug deterministically.
4. A shrunk failing sequence is strong evidence in a bug report: exact
   calls, exact state break, no hand-waving.

## Pitfalls

- Vacuous invariants: if the handler can never reach interesting states,
  green tests mean nothing. Log call counts per handler function to check
  coverage of actions.
- Ghost variables must mirror the spec, not the implementation — copying
  the contract's own math into the ghost just tests the code against
  itself.
- Time-dependent logic needs `vm.warp` in the handler, otherwise
  interest/vesting paths are never exercised.

Takeaway: static analysis finds suspicious code; invariant testing finds
broken promises. For vaults and lending markets, solvency + conservation
invariants are the highest-value first tests.
