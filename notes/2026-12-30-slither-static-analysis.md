# Slither static analysis — first-pass audit notes

Date: 2026-12-30
Source studied: https://github.com/crytic/slither (Trail of Bits / Crytic)

Slither is a Python static-analysis framework for Solidity and Vyper. It
compiles the project (so dependencies and the build framework must work
first), lowers code to its SlithIR intermediate representation, and runs
around a hundred built-in detectors plus "printer" reports.

## How I would use it in an audit

1. Run it on the whole project, not a single file, so imports resolve:
   `slither .` from the project root (Hardhat/Foundry layout). A lone
   `.sol` file only works when it has no dependencies.
2. Triage by impact and confidence. Start with high-impact detectors
   such as `arbitrary-send-eth`, `controlled-delegatecall`,
   `unprotected-upgrade`, `suicidal`, and the `reentrancy-*` family,
   then work down to medium/low findings like `unchecked-transfer`,
   `tx-origin`, `weak-prng`, and `divide-before-multiply`.
3. Use printers before reading code line by line: `human-summary` for
   an overview, `entry-points` to list state-changing functions, and
   `vars-and-auth` to see which state variables each function writes
   and what authorization guards it.
4. Generate a Markdown checklist with `slither . --checklist` so every
   finding is either fixed, explained, or marked as a false positive.
5. Keep it in CI (GitHub code scanning / slither-action or a pre-commit
   hook) so new code is checked, not just the audited snapshot.

## Caveats

- Static analysis finds patterns, not business-logic bugs: a clean
  Slither run says nothing about whether prices, accounting, or access
  roles match the intended design. Pair it with manual review and
  invariant/fuzz testing.
- Findings need context. For example, `reentrancy-benign` or
  `timestamp` may be acceptable in a given design, while a
  medium-confidence `unchecked-lowlevel` call that moves funds is not.
- Requires Python 3.10+; install via `uv tool install slither-analyzer`
  (recommended upstream) or pip, and keep `solc` versions managed
  (e.g. with solc-select) when not using a build framework.

## Takeaway

Slither is a fast, low-false-positive first pass that maps the attack
surface (entry points, authorization, external calls) before deep
manual review — not a substitute for it.
