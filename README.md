# clone-lin-maker-end-thaw

Experimental **LIN** clone of MakerDAO `End` global-settlement math
(`thaw` debt / `pack` bag / `cash` bag-cap; uint64-scale WAD'=1e6 RAY'=1e9).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [makerdao/dss](https://github.com/makerdao/dss) `fa4f6630afb0624d04a003e920b0d71a00331d98`
  - `src/end.sol` sha256 `40eca7c82e6794a4dabfa9b6ae41f177dd3c0bafacefc14f060b88f52667adef` blob `14e17b195c82bf0266db7bb78252b7b689f8b42f`
  - License AGPL-3.0-or-later. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_maker_end_thaw.lin`](src/lin_maker_end_thaw.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/maker_end_thaw_c11.c`](test/oracles/maker_end_thaw_c11.c)
- **Transpilable kernel:** [`test/oracles/maker_end_thaw_kernel.c`](test/oracles/maker_end_thaw_kernel.c)
- **Proofs (lin-open only):** `examples/maker_end_thaw/` and `make maker-end-thaw-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256. Not a production End replacement.

Named goldens (uint64-scale):

| id | inputs | result |
|---|---|---|
| wait ready | when=1000 wait=3600 now=5000 | **1** |
| wait early | now=2000 | **0** |
| thaw debt | sys_debt=1e17 cure=0 | **1e17** |
| thaw while live | live=1 | **0** |
| thaw surplus | vow_dai=1 | **0** |
| thaw after cure | cure=2e16 | **8e16** |
| pack 100 DAI | wad=100e6 | bag **100e6**, rad **1e17** |
| cash full bag | bag=100e6 out=0 wad=100e6 | **1** |
| cash over bag | out=50e6 wad=60e6 | **0** |
| cash gems | wad=100e6 fix=500000 | **50000** |

`live` / `debt_prev` / `vow_dai` / `when` / `wait` / `now` / `sys_debt` / `cure` / `bag` / `out` / `fix` are arguments
(Solidity uses `block.timestamp`, `vat.dai`/`vat.debt` SLOADs, `cure.tell`, `vat.move` and `vat.flux`).
`7e18+3e18` fail-closes while naive i64 wraps. Distinct from End cage/skim/flow.

## Reproduce proofs (in lin-open)

```
make maker-end-thaw-proof
```

## Not claimed

Uint256 / mainnet WAD=1e18 / RAY=1e27 / actual `vat.dai`, `cure.tell`, `vat.move` or `vat.flux`.
LIN replacing Maker, Sky, or the EVM. TVL or dollar savings. zk soundness.
Hidden Vat / Cure SLOADs.
