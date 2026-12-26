# lean-sui

Sui programs written in Lean 4 and proved in Lean 4: the Sui counterpart of [Lean-Client](https://github.com/Lean-Client).

| Repo | What it is | State |
|---|---|---|
| [lean-sui-kit](https://github.com/Aethel369/lean-sui-kit) | `lsk` CLI, the PTB model (`Kit/`), bytecode-subset refinement (`Spec/`), project templates | v0.1.0 — published, proofs for `counter::add` |
| [lean-sui-proofs](https://github.com/Aethel369/lean-sui-proofs) | Proof market on Sui: `proofs::bounty` (shared `Bounty` with `Balance<SUI>` reward, `create`/`submit`/`accept`/`refund`) | v0.1.0 — Move package, 10 Move tests, Lean wrapper (`rewardCoin_ok`) |
| [lean-sui-amm](https://github.com/Aethel369/lean-sui-amm) | AMM on Sui: `amm::pool` constant-product pool with `LpShare`, swaps, add/remove liquidity | v0.1.0 — Move package, 10 Move tests, `swapOut` bounds proved |
| [lean-sui-launch](https://github.com/Aethel369/lean-sui-launch) | Presale on Sui: `launch::presale` goal, per-wallet cap, closing time, claim / refund | v0.1.0 — Move package, 11 Move tests, accounting model proved |
| lean-sui-client | Sui objects and checkpoints verified in Lean (`verify-object` on [tidedata/leansui](https://github.com/tidedata/leansui) or a fork) | planned |

The Solana side of each name: `lean-solana-kit`, `lean-proofs`, `lean-amm`, `lean-launch`, `lean-Solana-client`.

See [ROADMAP.md](ROADMAP.md) for what each one needs and in what order.
