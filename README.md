# AntiSnipeRamp

AntiSnipeRamp is a Uniswap v4 hook that opens a new pool at a high swap fee which decays linearly to a normal fee over a set window, so snipers in the first seconds pay liquidity providers instead of the deployer. It is unaudited.

- **Site:** https://anti-snipe-ramp.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/AntiSnipeRampHook.sol`](src/hooks/AntiSnipeRampHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
| --- | --- |
| Callbacks | `afterInitialize`, `beforeSwap` (2 of 14, address mask `0x1080`) |
| Fee | Dynamic LP fee, so the pool must be created with `LPFeeLibrary.DYNAMIC_FEE_FLAG` |
| Fee curve | `startFee - (startFee - endFee) * min(elapsed, rampSeconds) / rampSeconds`, where `elapsed` is seconds since the pool was initialized. Flat at `endFee` once the ramp is over |
| Size cap | While the ramp runs, a swap whose `amountSpecified` (absolute value, in units of the specified currency) exceeds `maxSwapDuringRamp` reverts with `SwapTooLargeDuringRamp`. Zero disables it. It applies to exact-output swaps too |
| Where value goes | The fee is an LP fee, paid to in-range liquidity. The hook has no payable function and takes no balance delta, so it holds no funds and nobody receives the premium but LPs |
| Pools served | Any number of pools, each with its own `startFee`, `endFee`, `rampSeconds` and `maxSwapDuringRamp` |
| Admin | None. No owner, no pause, no upgrade path. Anyone may call `configure` for a pool that is not initialized yet |
| Constructor | `AntiSnipeRampHook(IPoolManager poolManager)` |

## How it works

The first block of a new pool is the most valuable block it will ever have. A bot that buys in it and sells later takes the launch premium, and everyone who arrives through the front door pays for it. A whitelist is a promise rather than a mechanism, and a bonding curve that hands the premium to the deployer moves the extraction rather than removing it.

This hook makes the first block expensive to trade in and lets that expense decay:

```
fee(t) = startFee - (startFee - endFee) * min(t, rampSeconds) / rampSeconds
```

A swap in the first second pays about `startFee`, which can be set high enough that the trade is not worth making. A buyer twenty minutes into a one-hour ramp has shed about a third of the gap between `startFee` and `endFee`. After `rampSeconds` every swap pays `endFee`. The premium goes to the people who supplied the liquidity.

The optional size cap covers the case where the fee alone is not enough. It is a size cap, not an identity check, and deliberately not per address: a hook sees the router that called the `PoolManager`, not the person behind it, so a per-address limit only limits routers and a fresh key defeats it. Capping size applies equally to everyone, the deployer included.

`quoteFee(poolId)` returns the fee right now, `feeAfter(poolId, seconds)` returns it at any point on the curve, and `isRamping(poolId)` says whether the ramp is still running. Each swap emits `RampPriced(id, elapsedSeconds, fee)`.

The ramp clock starts when the pool is initialized, not when liquidity is first added. Add liquidity in the same transaction as `initialize`, or the first seconds of the ramp may pass with nothing to trade against.

## Prior art

Liquidity bootstrapping pools ramp the price down and were built for price discovery; several launchpad hooks charge a launch fee and route it to a creator or a treasury. Ramping the fee down while directing the proceeds to liquidity is a different mechanism with a different beneficiary, and it composes with any curve rather than replacing it.

## Where it does not help

The size cap is per swap, not per address: a hook sees the router that called the PoolManager, not the person behind it, so a determined buyer can split across transactions. The cap raises the cost of sniping rather than preventing it, and the fee ramp is what does the real work.

## Using it

Deploy the hook with the chain's v4 `PoolManager` as its only constructor argument (see [Deploy](#deploy); the address needs the `0x1080` bits, so the deploy script mines a CREATE2 salt). Uniswap v4 removed `hookData` from `initialize`, so per-pool parameters arrive out of band: call `configure` for a pool key whose pool does not exist yet, then initialize. Once the pool exists its parameters can no longer change.

```solidity
hook.configure(
    key,
    AntiSnipeRampHook.Config({
        startFee: 500_000,          // 50% in the opening second
        endFee: 3_000,              // 0.30% once the ramp is over
        rampSeconds: 3_600,         // one hour
        maxSwapDuringRamp: 1e18     // largest single swap while ramping, 0 = no cap
    })
);

poolManager.initialize(key, startingSqrtPriceX96);
```

The pool's `fee` field must be `LPFeeLibrary.DYNAMIC_FEE_FLAG`. The hook rejects a pool initialized without it.

`configure` is not locked by the first call, only by initialization: until the pool exists, anyone can call it again and overwrite the terms. Configure and initialize in the same transaction, from a script or a multicall, so nobody can slip in between. `configure` reverts with `InvalidConfig` if `rampSeconds` is zero or `endFee` is above `startFee`.

### Parameters

| Parameter | Type | Units |
| --- | --- | --- |
| `startFee` | `uint24` | hundredths of a bip (`500000` = 50%) |
| `endFee` | `uint24` | hundredths of a bip (`3000` = 0.30%), at most `startFee` |
| `rampSeconds` | `uint32` | seconds, non-zero |
| `maxSwapDuringRamp` | `uint128` | units of the specified currency's smallest denomination, `0` disables the cap |

## FAQ

### What is AntiSnipeRamp?

A Uniswap v4 hook for token launches. The pool starts at a punitive fee and the fee falls linearly to a normal one over a window you choose.

### How does a fee ramp stop sniping?

It makes the first trades expensive instead of impossible. A bot that buys in the opening seconds pays up to `startFee` on the swap, and that money goes to liquidity providers. If `startFee` is high enough the snipe is not worth making.

### Who receives the extra fee?

The pool's liquidity providers. The hook returns an LP fee override and never receives tokens, and the contract has no address that can collect anything.

### What does the size cap do, and can it be dodged?

While the ramp runs, any single swap larger than `maxSwapDuringRamp` reverts. It is per swap, not per person, so a buyer can split a purchase across transactions; each piece still pays the ramp fee. Treat it as a speed bump.

### When does the ramp start?

At pool initialization. The hook records `block.timestamp` in `afterInitialize`. If liquidity arrives later, the ramp has already started running.

### Can the parameters be changed after launch?

No. Once the pool is initialized they are fixed. Before that, anyone can call `configure` for the pool key and the last call wins, so configure and initialize in one transaction.

### Does it work with any token or only new launches?

It works for any pool created with the dynamic-fee flag and this hook. The ramp always counts from that pool's own initialization, so it suits new pools.

### Which chains does it work on?

Any chain with a Uniswap v4 `PoolManager`. [`src/libraries/Chains.sol`](src/libraries/Chains.sol) lists the `PoolManager` for 18 chains and the deploy script picks it from `block.chainid`. The `deterministic` addresses in [`hook.json`](hook.json) are mined CREATE2 results with no code at them: nothing here is deployed.

### Is it audited?

No third party has reviewed it. It is built on OpenZeppelin's `BaseOverrideFee` and tested against a real `PoolManager` with unit and fuzz tests, which is not an audit.

## What it reverts with

| Error | Meaning |
| --- | --- |
| `FeeTooLarge(uint24)` | A fee was configured above the protocol maximum of 100%. |
| `InvalidConfig()` | `rampSeconds` was zero, or `endFee` was above `startFee`, which would ramp the fee upward. |
| `NotDynamicFee()` | The hook was attempted to be initialized with a non-dynamic fee. |
| `PoolAlreadyInitialized()` | The pool already exists, so its configuration is final. |
| `PoolNotConfigured()` | The pool was initialized without a configuration for this hook. |
| `SwapTooLargeDuringRamp(uint256,uint128)` | The swap is larger than the pool allows while its launch ramp is running. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 2 of the fourteen:

- `afterInitialize`
- `beforeSwap`

Mask: `0x1080`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # AntiSnipeRamp
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # launch, anti-snipe, dynamic-fee, no-admin
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/anti-snipe-ramp
cd anti-snipe-ramp
forge build
forge test
```

Foundry 1.7 or newer, Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage).

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs a funded deployer on the target chain: `PRIVATE_KEY` in the environment, or `--account` / `--ledger`. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** Built on OpenZeppelin's hook bases and tested against a real `PoolManager`. No third party has reviewed this code. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

<!-- three.ws:growth -->
## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/anti-snipe-ramp` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/anti-snipe-ramp/issues) or [start a discussion](https://github.com/nirholas/anti-snipe-ramp/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
