# Hyperliquid Copy-Trading Cost Calculator — Formula & Worked Example

Interactive calculator: [https://svel.ratingplay.cc/copy-cost-calculator?src=github](https://svel.ratingplay.cc/copy-cost-calculator?src=github)

When copying a Hyperliquid wallet, the leader's reported 30-day return reflects **their** fills, not yours. Execution delay, slippage, and fees reduce net return in proportion to how much volume the strategy turns over.

## Formula

```text
Estimated net return (%) = leader return (%) - turnover * total cost (bps) / 100
```

- **Turnover (`×`)**: 30-day traded volume (counting both sides of each trade) divided by equity in the snapshot.
- **Total cost (bps)**: slippage (bps) + fees (bps) + execution delay assumption (bps), per unit of traded volume.
- **Delay assumption**: `+0.5 bps` per second beyond the first second:
  - `3 seconds` delay → `+1.0 bps`
  - `10 seconds` delay → `+4.5 bps`

## Worked example (default inputs)

| Input | Value |
| --- | --- |
| Leader 30-day return | `8.00%` |
| Turnover (`volume ÷ equity`) | `40×` |
| Total cost rate (slippage + fees + delay) | `7.00 bps` |

```text
Estimated cost = 40 * 7.00 / 100 = 2.80 percentage points
Estimated net return = 8.00% - 2.80% = 5.20%
```

If the same cost rate (`7.00 bps`) is applied to a high-turnover wallet (`150×`), the modeled cost becomes `150 * 7.00 / 100 = 10.50 percentage points`, flipping an `8.00%` leader return negative (`-2.50%`).

## Limitations (read before relying on it)

- **Modeled estimate only, not a return guarantee and not investment advice.**
- Assumes the copier mirrors the same relative trading volume with a constant cost per unit traded.
- Models **wallet mirroring** only (not native Hyperliquid Vaults, which have profit share and lock-up periods).
- Actual fills, order-book depth, leader fees, and builder fees can differ.
