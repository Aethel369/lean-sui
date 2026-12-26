# Roadmap

Mapping of [Lean-Client](https://github.com/Lean-Client)'s repositories to their Sui counterparts and what each
needs before it is deployable.

## 1. lean-sui-kit (done, v0.1.0)

`lsk new|build|test|prove`; PTB model with typed objects, `SplitCoins`/`MergeCoins`/`TransferObjects`/one `MoveCall`
form proved; `counter::add` refined against `Spec.exec`; the compiled `.mv` checked against the literal program with
leansui's decoder; axioms limited to `propext`, `Classical.choice`, `Quot.sound`.

Before protocols on top of it are proven end to end:

- Move coverage: `sub`, `mul`, `div`, `mod`, comparisons, `brTrue`/`brFalse`/`branch`, `pack`/`unpack`, `call`,
  `vec*`, generics (`Coin<T>`), abort codes; each one a rule of `Spec.exec` plus a `Spec/Decode` mapping.
- PTB coverage: `Publish`, `Upgrade`, `MakeMoveVec`, multi-object/multi-return `MoveCall`, type arguments,
  chained results, `pure` with BCS bytes.
- Objects: `UID`, `TxContext`, `share_object`/`freeze_object`, `Receiving`, events, object versions after commit.
- Execution evidence: `lsk test` running the same block on testnet with `sui client ptb --dry-run` and comparing
  with `Spec.exec`; gas as a hypothesis; `lsk verify` driving leansui's `verify-object` for real.
- Packaging: git dependency in the templates, CI (`build`, `lsk test`, `lsk prove`), prebuilt `lskTool`.

## 2. lean-sui-proofs — proof market (v0.1.0: Move + tests, Lean wrapper partial)

A Sui Move package and its Lean wrapper, mirroring `Lean-Client/lean-proofs`:

- Move: `proofs::bounty` — a shared `Bounty` object holding a `Balance<SUI>` reward, an owner, a statement hash,
  a deadline and a list of submissions; `create`, `submit`, `accept` (owner pays the author), `refund`.
- Move unit tests (`sui move test`) for: paying on accept, only the owner accepts, double accept refused, refund
  after deadline, submission after deadline refused.
- Lean (`Program.lean`): done for the `SplitCoins` of the reward (`Program.rewardCoin_ok`: the new coin holds the
  reward, the gas coin keeps the rest, supply of every coin type unchanged). Pending: modelling `Balance<SUI>`
  inside the shared object and the `MoveCall` legs (`kit::splitCoin` + `coin::take` opcodes).
- Then: `Spec` refinement of `accept` (needs the opcode coverage above), a browser page and a checker server.

## 3. lean-sui-amm

Pool of two coin types, swap, LP supply, fee. Needs integer math lemmas over `u64`/`u128`
(`Kit.mulDiv64` already proved) and the generics coverage in `Spec`.

## 4. lean-sui-launch

Presale with fixed terms: cap per wallet, closing time, refunds, finalize. Reuses `Kit` coins and the
`balance`/`clock` semantics of `sui::balance`, `sui::clock`.

## 5. lean-sui-client

Sui verification in Lean: `verify-object` on top of [tidedata/leansui](https://github.com/tidedata/leansui)
(MIT, Sui node, Move VM and WASM verifier in pure Lean 4, already pinned by the kit). Upstream work: make
`verify-object` reachable from the kit and from a WASM build.

## Order

1. lean-sui-kit hardening (testnet evidence, PTB and opcode coverage).
2. lean-sui-proofs as the first complete protocol (Move + tests + Lean wrapper).
3. lean-sui-amm, lean-sui-launch on the extended `Spec`.
4. lean-sui-client on leansui.
