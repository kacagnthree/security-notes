# ERC-4626 Inflation (Donation) Attack — Audit Notes

Date: 2027-01-01
Topic: tokenized vault share-price manipulation

## How the attack works

An ERC-4626 vault prices shares from total assets and total share supply:

- deposit: `shares = assets * totalSupply / totalAssets` (rounded down)
- redeem: `assets = shares * totalAssets / totalSupply` (rounded down)

Rounding in the vault's favour is correct in isolation, but dangerous when
one share is worth a huge amount. In a fresh/empty vault an attacker can:

1. Deposit 1 wei and receive the first (only) share.
2. Donate assets by transferring tokens directly to the vault — no `deposit()`
   call, so no new shares are minted, but `totalAssets()` (if it reads
   `balanceOf(address(this))`) jumps. One share now backs the whole balance.
3. A victim deposits an amount smaller than the inflated share price; the
   share calculation rounds down, possibly to 0 shares, while the vault
   keeps the victim's assets.
4. The attacker redeems the single share and takes everything, including
   the victim's deposit.

Partial versions also work: the victim gets some shares but fewer than fair,
and the rounding loss accrues to the attacker. The donation only needs to be
comparable to the targeted deposit, not huge in absolute terms.

## When a vault is exposed

- Total supply can be tiny: at deployment, or after everyone withdraws.
- Share price can rise without minting shares (direct transfers counted in
  `totalAssets()`).
- No minimum-deposit / zero-share protection, and depositors have no
  slippage check (ERC-4626 itself has no min-shares parameter).

## Defences that hold

1. **Virtual shares/assets offset** (OpenZeppelin approach): convert with
   `assets * (totalSupply + 10**decimalsOffset) / (totalAssets + 1)`.
   Donations partly accrue to virtual shares nobody owns, so inflating the
   price costs the attacker more than the rounding loss they can extract.
   A larger offset multiplies the attack cost.
2. **Dead shares**: mint a small amount of shares to an uncontrollable
   address on first deposit (like Uniswap V2 minimum liquidity), so supply
   can never be 1.
3. **Internal accounting**: track total assets in storage updated only by
   deposit/withdraw/yield logic instead of reading the token balance, so
   direct transfers do not move the share price. Watch for yield/airdrop
   tokens then being stranded — needs a sweep/accrual path.
4. **Cheap guards**: revert when a deposit would mint 0 shares, enforce a
   minimum first deposit / seed the vault at deployment, and use a router
   with min-shares-out for user deposits.

## Audit checklist

- [ ] How is `totalAssets()` computed — balance or internal accounting?
- [ ] Is there a virtual offset or dead shares? What offset value, and is
      the attack cost >> max extractable rounding loss?
- [ ] Can supply return to near-zero after full withdrawal, re-arming it?
- [ ] Rounding direction on deposit/mint/withdraw/redeem all vault-favouring?
- [ ] Zero-share deposit reverts? First-deposit seeding enforced?
- [ ] Fee-on-transfer / rebasing asset: does balance-based accounting break?
- [ ] Test: 1 wei first deposit + large donation + victim deposit; assert
      victim shares > 0 and loss bounded to < 1 share value.

## References

- OpenZeppelin, "A Novel Defense Against ERC4626 Inflation Attacks":
  https://www.openzeppelin.com/news/a-novel-defense-against-erc4626-inflation-attacks
- EIP-4626 Tokenized Vault Standard: https://eips.ethereum.org/EIPS/eip-4626
