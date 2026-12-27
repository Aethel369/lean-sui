# Roadmap

Mapping of [Lean-Client](https://github.com/Lean-Client)'s repositories to their Sui counterparts and what each
needs before it is deployable.

## 1. lean-sui-kit (v0.1.0)

`lsk new|build|test|prove`; PTB model with typed objects, `SplitCoins`/`MergeCoins`/`TransferObjects`/one `MoveCall`
form proved; `counter::add` refined against `Spec.exec`; the compiled `.mv` checked against the literal program with
leansui's decoder; axioms limited to `propext`, `Classical.choice`, `Quot.sound`.

Still open before protocols on top of it are proven end to end:

- Move coverage: `sub`, `mul`, `div`, `mod`, comparisons, `brTrue`/`brFalse`/`branch`, `pack`/`unpack`, `call`,
  `vec*`, generics (`Coin<T>`), abort codes; each one a rule of `Spec.exec` plus a `Spec/Decode` mapping.
- PTB coverage: `Publish`, `Upgrade`, `MakeMoveVec`, multi-object/multi-return `MoveCall`, type arguments,
  chained results, `pure` with BCS bytes.
- Objects: `UID`, `TxContext`, `share_object`/`freeze_object`, `Receiving`, events, object versions after commit.
- Execution evidence: the devnet runs of proofs/amm/launch were made by hand (`DEVNET.md`); wiring the same run into
  `lsk test`, comparing with `Spec.exec`, gas as a hypothesis, and `lsk verify` driving leansui's `verify-object`
  are open.
- Packaging: CI (`build`, `lsk test`, `lsk prove`), prebuilt `lskTool`.

## 2. lean-sui-proofs (v0.1.0)

`proofs::bounty` — shared `Bounty` with a `Balance<SUI>` reward, owner, statement, deadline, submissions;
`create`, `submit`, `accept`, `refund`. 10 Move unit tests pass. Devnet run: publish, create, submit, accept.
Lean: `rewardCoin_ok` for the `SplitCoins` of the reward. Open: modelling `Balance<SUI>` inside the shared object,
the `MoveCall` legs (`coin::take` and the opcode coverage above), `Spec` refinement of `accept`, a browser page and
a checker server.

## 3. lean-sui-amm (v0.1.0)

`amm::pool`: `Pool<A, B>` with `Balance<A>`/`Balance<B>`, fee in bps, `LpShare<A, B>` owned objects, `create_pool`,
`add_liquidity`, `remove_liquidity`, `swap_a_for_b`, `swap_b_for_a`, pure `amount_out`. 10 Move unit tests pass.
Devnet run on `Pool<SUI, SUI>` (the only coin type a fresh wallet has): publish, create_pool, add_liquidity, swap.
Lean: `swapOut`, `swapOut_lt` (output below the reserve) and `swapOut_preserves_product` (constant product never
decreases). Open: liquidity/LP theorems, a second coin type on devnet, generics coverage in `Spec`.

## 4. lean-sui-launch (v0.1.0)

`launch::presale`: goal, per-wallet cap, closing time, `contribute`, `finalize`, `claim`, `refund` (returns the
coin). 11 Move unit tests pass. Devnet run: publish, create, contribute, finalize (SUCCEEDED), claim. Lean: the
accounting model (`contrib : Address → Nat`, `total`) with `contribute_ok`, `refund_ok`, `contribute_then_refund`,
`contribute_refund_of_fresh_wallet`. Open: the token leg of a launch, `Spec` refinement of the Move code.

## 5. lean-sui-client (not started)

Sui verification in Lean: `verify-object` on top of [tidedata/leansui](https://github.com/tidedata/leansui)
(MIT, Sui node, Move VM and WASM verifier in pure Lean 4, already pinned by the kit). Upstream work: build the
client (`make`, leanc) and make `verify-object` reachable from the kit and from a WASM build.

## Devnet notes

Devnet is ephemeral: publish with `sui client test-publish --build-env testnet Move` (chain id `1125f2ed` at the
time of the runs); `sui client publish` refuses an environment that is not declared in `Move.toml`, and
`[environments]` is ignored while `[addresses]` is present. A fresh wallet gets its 10 SUI from the faucet as an
address balance, so coins are made by splitting `gas` in a PTB. Package publishes cost ~1.03 SUI of gas.

## Order

1. lean-sui-kit hardening (opcode and PTB coverage, `lsk test` against devnet).
2. Finish lean-sui-proofs (shared-object balance model, `accept` refinement).
3. lean-sui-amm and lean-sui-launch on the extended `Spec`; second coin type on devnet.
4. lean-sui-client on leansui.
