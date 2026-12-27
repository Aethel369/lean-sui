# lean-sui

Sui programs written in Lean 4 and proved in Lean 4: the Sui counterpart of [Lean-Client](https://github.com/Lean-Client).

| Repo | What it is | State |
|---|---|---|
| [lean-sui-kit](https://github.com/Aethel369/lean-sui-kit) | `lsk` CLI, the PTB model (`Kit/`), bytecode-subset refinement (`Spec/`), project templates | v0.2.0 — `lsk devnet`; `Spec` with sub/mul/lt/branches/abort; proofs for `counter::add`, `counter::sub`, a guard |
| [lean-sui-proofs](https://github.com/Aethel369/lean-sui-proofs) | Proof market on Sui: `proofs::bounty` (shared `Bounty` with `Balance<SUI>` reward, `create`/`submit`/`accept`/`refund`) | v0.1.0 — 10 Move tests, `rewardCoin_ok`, `accept` refinement at model level; **testnet**: package `0xbad6ba71…`, create/submit/accept OK (see `DEPLOY.md`) |
| [lean-sui-amm](https://github.com/Aethel369/lean-sui-amm) | AMM on Sui: `amm::pool` constant-product pool with `LpShare`, swaps, add/remove liquidity | v0.1.0 — 10 Move tests, `swapOut` bounds proved; **testnet**: package `0x37763956…`, create_pool/swap OK |
| [lean-sui-launch](https://github.com/Aethel369/lean-sui-launch) | Presale on Sui: `launch::presale` goal, per-wallet cap, closing time, claim / refund | v0.1.0 — 11 Move tests, accounting model proved; **testnet**: package `0x608398e6…`, create/contribute/finalize/claim OK |
| [lean-sui-perps](https://github.com/Aethel369/lean-sui-perps) | Perps on Sui: `perps::market` (oracle-priced peer-to-pool: LP pool, margin, funding, liquidation, insurance) | v0.1.0 — 15 Move tests, 9 Lean theorems on the formulas; **testnet**: package `0x6b70f0f2…`, feed/market/LP/open/close OK |
| lean-sui-client | Sui objects and checkpoints verified in Lean (`verify-object` on [tidedata/leansui](https://github.com/tidedata/leansui) or a fork) | planned |

The Solana side of each name: `lean-solana-kit`, `lean-proofs`, `lean-amm`, `lean-launch`, `lean-Solana-client`.

Every repo with a devnet run has a `DEVNET.md` with the devnet package id and the digest of every transaction.
See [ROADMAP.md](ROADMAP.md) for what each one needs and in what order.
