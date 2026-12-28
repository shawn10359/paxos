# Transit (Terminal) — Audit Engine Protocol Docs

Commit audited: `paxoslabs/transit-smart-contracts` branch `nick/fixes-sherlock` at `350d586162af433571a0089d86f6a635c8a6b8b1`. Every statement below describes that commit.

---

## 1. Protocol Overview

### 1.1 Summary

Transit is the onchain settlement layer of Terminal, a cross-chain exchange for tokens that live on many EVM chains. It uses a hub-and-spoke design. One hub chain holds a single ledger, the `Depot`, and all settlement logic, the "conductors". Every chain, the hub included, has a `Turnstile` (the user entry point) and a `VAULT` (an address outside the protocol that holds the real tokens and gives the Turnstile an unlimited allowance). Tokens never move between chains; only messages do, over Chainlink CCIP. The design is chain-agnostic: any EVM chain can be added as a spoke by deploying a Turnstile, a VAULT and an adapter and peering it with the hub. The chains for this deployment are listed in 3.1.

**Deposits.** A deposit pulls tokens from the user into that chain's VAULT, then sends a message to the hub, where `HubWarehouseConductor.receiveDeposit` credits the Depot.

**Withdrawals.** A withdrawal debits the Depot on the hub, then sends a message to the chain where the asset lives, whose Turnstile pays the tokens out of its VAULT.

**Trading.** Trading happens only on the hub ledger. A permissioned off-chain solver collects EIP-712-signed (or onchain pre-approved) limit orders, runs a batch auction off-chain, and settles each batch atomically through `SpotSwapConductor.settle` or `DelayedSettlementSwapConductor.settle`. Each settle checks every order's signature, limit price, expiry, fill and cancellation state, and that each asset's debits equal its credits. Then it advances the settlement epoch.

**Requests and epochs.** User actions that move ledger funds out (withdrawals, account-to-account transfers, delayed-settlement repayments) are either "facilitated" by the solver with the user's signature, which executes immediately, or "requested" onchain. A requested action reserves the funds and becomes executable by anyone one epoch later. If the solver stops settling, anyone can advance the epoch after 24 hours, so users can always exit without the backend, as long as the Depot and the Turnstiles involved are not paused.

The design draws on known models:

- **CoW Protocol GPv2Settlement.** Batch settlement of signed orders by a trusted solver, with `preApprove` in place of ERC-1271, like GPv2's `setPreSignature`.
- **ERC-2771.** The Turnstile appends the true sender to calldata.
- **Hub/spoke cross-chain apps.** A single ledger on a root chain.

### 1.2 Key Design Changes / Novel Mechanisms

- **One ledger, custody split from it.** Balances live only in the hub `Depot`, keyed by `(bytes28 accountId, bytes28 assetId)`. Real tokens stay in each chain's `VAULT`. The Depot never holds tokens, and the Turnstile only moves VAULT tokens when it executes a Withdrawal message.
- **Accounts and assets are (chainId, address) pairs.** Both are `bytes28 = uint224(chainId) << 160 | uint160(addr)` (`TransitAddressLib`). The same token on two chains is two assets, and the same address on two chains is two accounts.
- **The epoch request/reservation system.** `RequestConductor` delays user outflows by one settlement epoch, so a user cannot pull funds out from under a batch the solver is building. It covers withdrawals, transfers and delayed-settlement repayments (2.5). A facilitated owner skips the delay, because the solver is trusted to coordinate with its own batches.
- **Credits before debits in one zero-sum batch.** `SpotSwapConductor.settle` builds one `Depot.transferAmong` call. All buy mints come first, then all sell burns, then fee mints. The Depot checks free balance only on debits and checks zero-sum per asset at the end.
- **Fees only from surplus.** Solver fees are mints to `SURPLUS_RECIPIENT_ACCOUNT_ID`. Because the batch must be zero-sum, they can only come from the gap between what users were filled at and their limit prices.
- **Delayed settlement with 1% collateral.** In `DelayedSettlementSwapConductor`, a "collateralized" order posts `divUp(amount, 100)` at settlement and owes the rest. Its owner must request repayment within its `settlementPeriod` (at most 1 day), or repay through the facilitated path before then. If the leg is not repaid, the collateral goes to `PENALTY_RECIPIENT_ACCOUNT_ID` and the counterparty is refunded.
- **The sender travels as a calldata suffix.** When the Turnstile calls a conductor, it appends `bytes28 accountId ++ bytes4 flags`. The `Conductor` base contract reads this suffix only when `msg.sender == TURNSTILE`.
- **Generic messages are gated by a whitelist.** A user can make the hub Turnstile call any whitelisted `(target, selector)`, from the hub or from a spoke. The Turnstile refuses targets on which the VAULT has approved it and selectors mapped to the TURNSTILE role, both when whitelisting and at execution. `setRoutable` also refuses the ERC-20 `transferFrom` selector.
- **Replay protection by message hash and salts, not nonces.** `messageStatus[digestMessage(sourceChainId, actionType, body)]` is recorded on both the sending and the executing Turnstile. Each message's salt is the EIP-712 hash of its originating action, so it is bound to the sending Turnstile. `dependsOn` lets one action require that another message hash has already been recorded on the same Turnstile.

### 1.3 Actors

Users differ along two independent axes: where their account lives, and whether they rely on the backend.

**Where the account lives** (`ownerChainId` of the `(chainId, address)` account; see 1.2)

- **Hub-account user** (`ownerChainId` = the hub chain). Acts on the hub directly or through SOLVER facilitation.
  - Only hub accounts get the facilitated instant path: a withdrawal, transfer or order cancellation in the current epoch, with no request.
  - EOA users are expected to use hub accounts, because this is simplest. They can deposit from any chain into their hub account (`DepositAction.toChainId` = the hub chain).
- **Spoke-account user** (`ownerChainId` = any spoke chain). Typically a contract that lives on a spoke.
  - Every hub action it takes is a Generic message from its own chain's Turnstile, delivered over CCIP. This covers requests (including `requestRepay`), cancellations, `preApprove` and order cancellations. It pays a bridge fee and waits for CCIP delivery.
  - It cannot call hub contracts directly: there, `msg.sender` resolves to the hub account `(hub chainId, address)`, which is a different account.
  - It never gets the facilitated instant path, because the facilitated flag does not cross chains. Its withdrawals, transfers and repayments always go request → effective → execute.

**How the user acts**

- **EOA user (signature paths).**
  - Signs `Order`s and `DelayedSettlementOrder`s off-chain.
  - Signs Turnstile actions (`DepositAction`, `WithdrawalAction`, `GenericAction`) for SOLVER to submit with `facilitate`, including gasless deposits with an optional EIP-2612 permit.
  - Goal: trade between assets, possibly on different chains, at or better than their limit price, and deposit and withdraw on any supported chain.
- **Smart-contract user (signatureless paths only).**
  - A contract cannot produce an ECDSA signature, and there is no ERC-1271. So it can never use `facilitate`, and it can never submit a signed order.
  - It must use the onchain paths:
    - `approve` + `Turnstile.dispatch` to deposit;
    - `preApprove(order)` instead of signing an order;
    - `requestWithdrawal` / `requestTransfer`, then execution once effective;
    - `requestOrderCancellation`;
    - `cancelWithdrawal` / `cancelTransfer`;
    - `requestRepay`, then `executeRepay` once effective.
  - If it lives on a spoke, it is also a spoke-account user.
- **Trustless-execution user** (an EOA or a contract). Chooses to rely only on what the contracts guarantee, not on the backend.
  - It uses the same onchain paths as a smart-contract user and accepts the one-epoch delay on requests and onchain cancellations.
  - It can always exit without the backend while nothing is paused: request, then `advanceEpoch` (permissionless after 24h), then anyone executes.
  - It still depends on SOLVER to include its orders in a batch, because inclusion is not guaranteed onchain (4.1).

**Other actors**

- **Solver / facilitator (SOLVER role).** The Terminal backend, on every chain. It builds and settles batches, relays signed user actions with `Turnstile.facilitate`, and pays gas and bridge fees. Goal: earn surplus fees and facilitation fees.
- **Keeper / anyone (untrusted).** Can:
  - call `Depot.advanceEpoch` after 24h;
  - execute anyone's effective request through `Turnstile.dispatch` (withdrawal), `UserConductor.executeTransfer` or `DelayedSettlementSwapConductor.executeRepay`;
  - call `DelayedSettlementSwapConductor.resolveExpired` on expired escrows;
  - manually execute stuck CCIP messages.
- **Predicate (FREEZE_MANAGER).** Compliance partner that freezes and unfreezes addresses in the hub `AddressFreezeList`. A freeze applies to the address under every chainId and is enforced on the hub ledger only.
- **Protocol admin (ADMIN).** A multisig with a 48h execution delay. Configuration, module swaps and recovery.
- **Pauser (PAUSER).** A dedicated ops EOA on every chain, not the multisig, with no delay, so the Turnstiles and the Depot can be paused immediately in an incident. It can only pause.
- **Fast admin (FAST_ADMIN).** The protocol admin multisig, on every chain, with no execution delay. It unpauses, blocks messages, suspends a chain's messaging and changes peer gas limits immediately, so incident response does not wait out the 48h ADMIN delay. Pausing is deliberately easy (one EOA), while unpausing needs the multisig's higher level of trust.

Privileges and trust for every role are in 4.1.

### 1.4 Core User Flows

"Hub" means the hub chain, where the Depot and conductors live. "Spoke" means any other chain with a Turnstile.

Most flows can be completed in two ways (see the actor axes in 1.3):

- **Onchain request path.** Works with no backend and is open to smart contracts and spoke-owned accounts.
- **Offchain API path.** The user signs and SOLVER submits with `facilitate`. This path is open to EOAs with hub-owned accounts, except deposits, which are facilitated on the chain the tokens come from.

Spoke-initiated versions add a CCIP hop to the hub; hub-initiated versions execute in the same transaction.

1. **Deposit from a spoke.** Entry point `Turnstile.dispatch([Deposit])` by the user, or `Turnstile.facilitate([Deposit], [sig])` by SOLVER, on the spoke.
   - Path: spoke `Turnstile._dispatchDeposit` (optional EIP-2612 permit, then `safeTransferFrom(owner → VAULT)`) → spoke `CCIPMessagingAdapter.send` → CCIP → hub `CCIPMessagingAdapter._ccipReceive` → hub `Turnstile.handleReceivedMessage` → `HubWarehouseConductor.receiveDeposit` → `Depot.mint`.
   - Asynchronous.
2. **Deposit on the hub.** Same entry points on the hub Turnstile. The message executes locally in the same transaction. Synchronous.
3. **Facilitated withdrawal, hub-owned account.** Entry point `Turnstile.facilitate([Withdrawal], [sig])` on the hub (SOLVER).
   - Path: `Turnstile._dispatchWithdraw` → `HubWarehouseConductor.executeWithdrawal` (`_consume` with no prior request, then `Depot.burn`).
   - If the asset is on the hub, the Turnstile releases from the hub VAULT in the same transaction.
   - Otherwise: hub adapter → CCIP → spoke adapter → spoke `Turnstile._executeMessageLocally` → `safeTransferFrom(VAULT → to)`. The release is asynchronous.
4. **Requested withdrawal (the escape hatch; required for spoke-owned accounts).**
   1. The owner calls `HubWarehouseConductor.requestWithdrawal(action)`. On the hub this is a direct call or a Generic dispatch. From a spoke it is `Turnstile.dispatch([Generic → requestWithdrawal])`, delivered over CCIP. This calls `Depot.reserve` and becomes effective at `settlementEpoch + 1`.
   2. After the epoch advances (any `settle`, or anyone after 24h), anyone calls hub `Turnstile.dispatch([Withdrawal])`, which runs the same path as flow 3.
5. **Transfer between ledger accounts.**
   - Facilitated: hub `Turnstile.facilitate([Generic → UserConductor.executeTransfer])`, which executes immediately for a hub-owned account.
   - Requested: `UserConductor.requestTransfer`, then, once effective, anyone calls `executeTransfer`, which calls `Depot.transferFrom`.
   - Synchronous on the hub. A spoke-owned account's request arrives over CCIP.
6. **Cancel a withdrawal or transfer request.** The owner calls `HubWarehouseConductor.cancelWithdrawal` or `UserConductor.cancelTransfer` once the request is effective: directly or through a Generic on the hub, or through a Generic from a spoke over CCIP. `_consume` releases the reservation without moving funds.
7. **Place an order.** The user signs an `Order` or `DelayedSettlementOrder` (EIP-712, that conductor's domain) and sends it to the backend off-chain. Contracts instead call `preApprove(order)`: directly on the hub, through a hub Generic, or through a spoke Generic over CCIP. A facilitated Generic `preApprove` is possible for hub-owned accounts only.
8. **Cancel an order.** `SwapConductor.requestOrderCancellation(orderHash)`, called from the order owner's account (the cancellation is keyed by the sender account): directly, through a Generic, or facilitated (hub-owned accounts only). It takes effect at `settlementEpoch + 1`, or at the current epoch if facilitated. The epoch is read when the call executes on the hub, so a cancellation sent from a spoke counts from its CCIP delivery. Off-chain cancellations sent to the backend are honored by the backend only.
9. **Spot settlement.** `SpotSwapConductor.settle(epoch, OrderFill[], Fee[])` (SOLVER) → `Depot.transferAmong` → `Depot.advanceEpoch`. Synchronous and atomic.
10. **Delayed settlement.**
    - `DelayedSettlementSwapConductor.settle(epoch, orders, signatures, PairedFill[])` (SOLVER) escrows each leg into the conductor's own Depot account through `Depot.transferAmong`, then calls `advanceEpoch`. Pairs whose legs both owe nothing (no collateralized side) are released in the same call.
    - Then the collateralized leg's owner calls `requestRepay(escrowIds, sides)` before `escrowDeadline` (directly, through a hub Generic, or through a spoke Generic over CCIP). This reserves the debt from `settlementEpoch + 1`.
    - Once the request is effective, anyone calls `executeRepay(escrowIds, sides)`, which moves the debt into escrow. A facilitated hub-owned owner can instead call `executeRepay` with no request, before the deadline. When the last outstanding debt is repaid, `_release` pays both receivers and the fees, or refunds both legs if either owner is frozen by then.
    - After the deadline, anyone calls `resolveExpired(escrowIds)`. It first settles effective repay requests, then releases the escrow if both legs are paid, or unwinds it otherwise.
    - Asynchronous; a repay request must be made by `escrowDeadline`, and it is settled once it is effective (6.1).
11. **Facilitation fee.** The solver charges for facilitating, and enforcement is off-chain: SOLVER does not submit a user's action unless the user also signed the fee. The contracts do not require a fee.
    - Deposits: the fee is part of the signed `DepositAction` (`facilitationFee`, `feeReceiverChainId`, `feeReceiver`). `receiveDeposit` mints `amount − facilitationFee` to the recipient and the fee to `feeReceiverAccountId`. It is built into the deposit because a separate fee message from a spoke could reach the hub before the deposit.
    - Other actions (hub-owned accounts): the user signs a second Generic `UserConductor.executeTransfer` to the fee receiver, with `dependsOn` set to the message hash of their main action. `dependsOn` protects the user: the fee action reverts `DependencyNotExecuted` unless the main action has already executed on that Turnstile. So the fee can only be collected in the same or a later `facilitate` call, placed after the main action. A partially fillable withdrawal cannot be depended on, because its message hash includes the executed amount.

### 1.5 Scope Notes

- Everything under `test/` and `lib/` is out of scope as code under review. A vulnerability in a `lib/` dependency (OpenZeppelin AccessManager/AccessManaged/Pausable, Solady ECDSA/EIP712/SafeTransferLib/FixedPointMathLib/SafeCastLib, Chainlink CCIP `CCIPReceiver`/`Client`/`ExtraArgsCodec`/`FinalityCodec`, Predicate `IFreezable`) is in scope only where it causes an impact in an in-scope contract.
- The `VAULT` contracts themselves are out of scope. Each is an address outside the protocol (a Safe, an MPC wallet or a contract); see 3.3.
- The deploy scripts (`script/Deploy.s.sol`, `script/FinalizeHub.s.sol`, `script/base/TransitDeployLib.sol`) are in scope. They set the production roles, routes and whitelists described in 4.1 and 4.2. The configs under `deploy/config/` hold placeholder values and are out of scope; 4.2 gives the production values. `test/integration/SharedSetup.sol` deploys through `TransitDeployLib` and is not itself in scope.

---

## 2. Detailed Breakdown by Component

Components are ordered from the core accounting outward.

### 2.1 Depot (`src/depot/Depot.sol`, hub only)

**Purpose**

The ledger, and the only store of user balances.

- `balanceOf[accountId][assetId]`.
- `reservation[accountId][assetId]` = `{uint112 effective, uint112 pending, uint32 pendingEpoch}`.
- `settlementEpoch` (starts at 1) and `lastEpochAdvancedAt`.
- `addressFreezeList`.

It holds no tokens and has no user-facing functions. Every write is a primitive restricted to the CONDUCTOR role: `transferFrom`, `transferAmong`, `mint`, `burn`, `reserve`, `release`. All of them are `whenNotPaused`. The other functions don't follow that pattern:

- `forceTransferFrom` (ADMIN) bypasses every check, including pause, freeze and reservations.
- `advanceEpoch` is CONDUCTOR-restricted for the first 24h after the last advance and open to anyone after that.
- `pause` is PAUSER; `unpause` is FAST_ADMIN.
- `setAddressFreezeList` is ADMIN.

The Depot cannot be redeployed: every conductor points at it immutably.

**Mechanics & math**

- **IDs.** `bytes28(0)` is the mint/burn sentinel. `TransitAddressLib.isValid` requires both a non-zero chainId and a non-zero address.
- `_transfer(from, to, asset, amount)` has no checks; `from == 0` mints and `to == 0` burns. It emits `Transfer(operator = msg.sender, from, to, asset, amount)`.
- `freeBalanceOf = zeroFloorSub(balanceOf, reserved)`, where `reserved = effective + (pendingEpoch <= settlementEpoch ? pending : 0)`. Every debit (`transferFrom`, `burn`, the debit side of `transferAmong`) requires a non-frozen `from` and `freeBalanceOf(from) >= amount`. Credits have no freeze check.
- **Reservations, lazily rolled.**
  - `reserve` first rolls `pending` into `effective` if its epoch has arrived. It then adds to `pending` and sets `pendingEpoch = settlementEpoch + 1`. A single pending bucket is enough, because anything left pending always shares that epoch.
  - `release` rolls first, then subtracts from `effective`, and reverts `ReleaseExceedsReserved` if `effective < amount`.
  - The total reserved per (account, asset) is capped at `uint112` (SafeCast).
  - `reserve` does not check balance. 6.1 (**Over-reservation**) states the intended behavior that follows and its limit.
- `transferAmong(TransferDelta[])` processes deltas in array order.
  - Each delta must not be `{from 0, to 0}` (`EmptyDelta`), must have `amount != 0` (`ZeroAmount`) and a valid asset (`InvalidAsset`).
  - A debit checks validity, freeze and free balance *at that point in the array*.
  - A credit checks validity.
  - Running debits and credits are summed per asset, and at the end each asset must have debits == credits (`NotZeroSum`).
- `advanceEpoch`: `if (block.timestamp < lastEpochAdvancedAt + 24 hours) _checkCanCall(...)`, then `++settlementEpoch`, set `lastEpochAdvancedAt = block.timestamp`, and emit `EpochAdvanced`.

**Invariant (custody backing).** Assets are chain-specific, and the only net mint is `receiveDeposit`, which mints exactly what a Turnstile pulled into that chain's VAULT (spot and delayed settlement are zero-sum per asset). So for every `(chainId X, token t)`:

Σ Depot balances of asset (X, t) ≤ t.balanceOf(VAULT on X) − (withdrawals burned on the hub but not yet released on X) + (deposits pulled on X but not yet credited on the hub).

The only exceptions are ADMIN `forceTransferFrom` and VAULT actions taken outside the protocol.

**Expected inputs & caller responsibilities**

- Only conductors call the primitives. Conductors are in scope and must pass valid IDs and enforce user authorization before calling.

**Edge cases & intentional behavior** (decisions live in 6.1)

- A Depot pause does not stop `forceTransferFrom` or `advanceEpoch`.
- A frozen account can receive credits.

### 2.2 Request system: RequestConductor and UserConductor (`src/conductor/RequestConductor.sol`, `src/conductor/UserConductor.sol`, hub)

**Purpose**

`RequestConductor` (abstract) implements one-epoch-delayed user outflows. It is inherited by `UserConductor` (ledger transfers between accounts), `HubWarehouseConductor` (withdrawals, 2.3) and `DelayedSettlementSwapConductor` (repayments, 2.5). It extends the abstract `Conductor` base (2.6), which holds the immutable `DEPOT` and `TURNSTILE` shared by every conductor.

- State: `requestEffectiveAtEpoch[ownerAccountId][requestId]`, one mapping per conductor. The value is `0` for no request, `EXECUTED = type(uint256).max` once consumed, and otherwise the epoch at which the request becomes effective.
- Withdrawal and transfer request IDs are `keccak256(abi.encode(TYPEHASH, struct))`. This is a raw struct hash, not an EIP-712 digest. Repay request IDs are `repayRequestId(escrowId, side) = keccak256(abi.encode(escrowId, side))`.

**Mechanics**

- `_request(owner, id, asset, amount)`
  - Requires `_senderAccountId() == owner` (`NotOwner`) and no prior entry (`RequestReplay`).
  - Calls `Depot.reserve(amount)` and stores `settlementEpoch + 1`.
  - Emits `Requested`.
- `_consume(owner, id, asset, amount)` calls `_requireEffective`, then:
  - reverts `RequestReplay` if the id is already `EXECUTED`;
  - sets it to `EXECUTED`;
  - calls `Depot.release(amount)` only if a request existed;
  - emits `Consumed`.
- `_requireEffective` **passes in exactly two cases:**
  1. No request exists, the call is facilitated, and the sender is the owner. This is the facilitated instant path.
  2. `settlementEpoch >= effectiveAtEpoch`.

  An already-executed id also passes, and `_consume` then reverts `RequestReplay`.

  Anyone may execute an effective request.
- `_cancel` requires the sender to be the owner and a request to exist, then consumes it (releasing the reservation and moving nothing) and emits `Consumed` then `RequestCancelled`. It reverts `NotOwner` for a non-owner, and `NotEffective` if no request exists or the request is not yet effective (through `_consume`). `DelayedSettlementSwapConductor` exposes no cancel for repay requests.
- `_executableAmount = min(requested, freeBalanceOf)`, and `0` if `!partiallyFillable && free < requested`. Execution consumes and releases first, then computes this amount, so the request's own reservation counts as free.
- `UserConductor.executeTransfer(TransferRequest)`: consume. Then:
  - if `block.timestamp > deadline`: emit `RequestExpired` and move nothing;
  - else if `(toChainId, to)` is not a valid account: emit `RequestVoided`;
  - else call `Depot.transferFrom(owner, to, executableAmount)` and emit `TransferExecuted`.

  When `executableAmount` is 0, `Depot.transferFrom` is called with 0 and succeeds, unless the owner is frozen or the Depot is paused.
- `TransferRequest` = `{ownerChainId, owner, toChainId, to, assetChainId, asset, amount, deadline, partiallyFillable, salt}`.
- `UserConductor` is not AccessManaged and has no restricted functions.

**Invariant (free balance is stable within an epoch).** Within an epoch, an account's `freeBalanceOf` can decrease only through actions SOLVER submits (a `settle`, or a facilitated action) or through ADMIN `forceTransferFrom`. Every other debit executes or resolves an effective request, and debits at most what that request's reservation already took out of free balance. A new request counts against free balance only from the next epoch. SOLVER relies on this to build batches, and to collect facilitation fees (1.4 flow 11), against free balances it reads during the epoch. A user-initiated path that breaks it is in scope.

**Expected inputs & caller responsibilities**

- The `salt` distinguishes two otherwise identical requests. Reusing an identical struct reverts `RequestReplay`.

**Edge cases & intentional behavior** (see 6.1 Request system)

- A request in epoch E becomes effective at E+1. Until then the reservation is `pending`, and `freeBalanceOf` does not subtract it.
- Expired or voided requests are still consumed and their reservation released.

**Areas of concern**

- Whether any path lets a reservation become permanently unreleasable for a hub-owned account.
- Interaction between over-reservation and `_executableAmount`.

**Appendix A.7 (queues)**

- Requests are not ordered; each is keyed independently.
- Processing: anyone, once effective. A facilitated owner may execute immediately.
- No repricing: amounts are fixed, but the executed amount depends on free balance at execution.
- Cancellation: the owner can cancel a withdrawal or transfer request once it is effective. Repay requests cannot be cancelled (6.1).

### 2.3 HubWarehouseConductor (`src/conductor/HubWarehouseConductor.sol`, hub)

**Purpose**

The bridge between custody and the ledger.

- `receiveDeposit` (TURNSTILE role) mints credit for a deposit the hub Turnstile has received.
- `executeWithdrawal` (TURNSTILE role) consumes a withdrawal request and burns ledger balance. It returns the burned amount, which the Turnstile then releases on the asset's chain.
- `requestWithdrawal` and `cancelWithdrawal` are owner-facing.

**Mechanics**

- `receiveDeposit(sourceChainId, asset, amount, fromAccountId, toAccountId, facilitationFee, feeReceiverAccountId)`
  - `assetId = (sourceChainId, asset)`.
  - If `fromAccountId` is frozen: mint the whole amount to `fromAccountId`, with no fee.
  - Otherwise: mint `amount − facilitationFee` to `toAccountId`; if `facilitationFee != 0`, mint it to `feeReceiverAccountId` and emit `FacilitationFeePaid`.
  - `fee <= amount` and receiver validity were checked on the source Turnstile.
- `executeWithdrawal(WithdrawalAction)`
  - Requires `action.conductor == address(this)` (`WrongConductor`).
  - Consumes `withdrawalRequestId(action)` for owner account `(ownerChainId, owner)`.
  - If `block.timestamp > deadline`: emit `RequestExpired` and return 0.
  - If `to == address(0)`: emit `RequestVoided` and return 0.
  - Otherwise burn `executableAmount`, emit `WithdrawalExecuted(requestId, amount)`, and return the amount (possibly 0).
- `WithdrawalAction` = `{ownerChainId, owner, to, assetChainId, asset, amount, deadline, partiallyFillable, conductor, dependsOn, salt}`. The `conductor` field binds the request to this deployment.

**Expected inputs & caller responsibilities**

- `assetChainId` is the chain the tokens are released on, and `to` is the recipient there. A withdrawal whose `to` cannot receive the token, or whose destination chain has no configured peer, is the caller's responsibility. With no peer, the whole dispatch reverts atomically and nothing is burned.

**Edge cases & intentional behavior** — see 6.1 HubWarehouseConductor.

### 2.4 Spot swaps: SwapConductor and SpotSwapConductor (`src/conductor/SwapConductor.sol`, `src/conductor/SpotSwapConductor.sol`, hub)

**Purpose**

`SwapConductor` (abstract, shared with 2.5) holds:

- `filledAmount[orderHash]` (in sell-token units);
- `cancelledFrom[accountId][orderHash]`;
- `preApproved[orderHash]`;
- `requestOrderCancellation`, `_verifySignature` and `_recordFill`;
- immutable `SURPLUS_RECIPIENT_ACCOUNT_ID`.

`SpotSwapConductor` settles batches of spot orders atomically in the Depot. EIP-712 domain: `("Transit SpotSwapConductor", "1", chainid, address(this))`.

**Order** = `{ownerChainId, owner, sellTokenChainId, sellToken, buyTokenChainId, buyToken, sellAmount, buyAmount, receiverChainId, receiver, expiresAt, partiallyFillable, salt}`, typehash in `src/helpers/Typehashes.sol`.

**Mechanics & math —** `settle(epoch, OrderFill[] {order, signature, fill{sellFilled, buyFilled}}, Fee[] {assetId, amount})`**, SOLVER only**

1. `epoch != Depot.settlementEpoch()` → `BadEpoch`.
2. Per fill, in order:
   1. `order.expiresAt <= Depot.lastEpochAdvancedAt()` → `Expired`.
   2. `!partiallyFillable && sellFilled != sellAmount` → `NotPartiallyFillable`.
   3. Signature check:
      - An empty signature requires `preApproved[hash]` (`NotPreApproved`).
      - Otherwise `ECDSA.recoverCalldata(hash, sig) == order.owner`, else `BadSignature`. A malformed or unrecoverable signature reverts earlier with Solady's `InvalidSignature()`.
      - Only ECDSA is accepted; there is no ERC-1271.
   4. `filledAmount + sellFilled > sellAmount` → `Overfill`.
   5. `cancelledFrom[ownerAccount][hash] != 0 && epoch >= cancelledFrom` → `Cancelled`.
   6. Limit price: `buyFilled >= fullMulDivUp(sellFilled, buyAmount, sellAmount)`, else `LimitPrice`. Rounding is in the user's favor, on every partial fill.
   7. Deltas:
      - `deltas[i]` = mint `buyFilled` of `(buyTokenChainId, buyToken)` to `(receiverChainId, receiver)`;
      - `deltas[n+i]` = burn `sellFilled` of `(sellTokenChainId, sellToken)` from the owner account.
3. `deltas[2n+j]` = mint `fee.amount` of `fee.assetId` to `SURPLUS_RECIPIENT_ACCOUNT_ID`.
4. `Depot.transferAmong(deltas)` (2.1), then `Depot.advanceEpoch()`.

**What protects users ("dual mandate").** Each user is filled at or above their signed limit. Per asset, mints (buys plus fees) must equal burns (sells). Together these mean no account can be credited value that does not come from another account's signed sell, and fees can only come from surplus.

`requestOrderCancellation(orderHash)`

- Keyed by `_senderAccountId()`; anyone can call it, but it only affects their own account's entry.
- Effective at `settlementEpoch + 1`, or at `settlementEpoch` if facilitated.
- An existing earlier-or-equal cancellation is kept and the call returns silently.
- There is no un-cancel.

`preApprove(order)` requires `_senderAccountId() == (order.ownerChainId, order.owner)`. It sets `preApproved[hash] = true` permanently and emits `PreApproved(owner, hash, order)`.

**Expected inputs & caller responsibilities**

- The solver chooses the fills, the order of fills, and the fees. Zero fills, zero fees, frozen debit accounts, insufficient balances or bad receivers make the whole `settle` revert. That only costs the solver its transaction.

**Edge cases & intentional behavior** — see 6.1 Spot swaps.

**Areas of concern**

- Rounding across many partial fills of one order.
- Whether any combination of fills and fees can credit an account more than its signed limits allow, or break per-asset zero-sum.
- Whether the signature and hash binding for orders is complete (domain, typehash, every field).

**Appendix A.3 (pricing).** There is no AMM and no onchain price. Prices are only users' signed limits; execution quality is up to the solver (see 4.1).

### 2.5 DelayedSettlementSwapConductor (`src/conductor/DelayedSettlementSwapConductor.sol`, hub)

**Purpose**

Pairwise swaps where one or both sides may be "collateralized": they post 1% at settlement and pay the rest later.

- It inherits `SwapConductor` (2.4) and `RequestConductor` (2.2). Repayments go through the request system, like withdrawals and transfers.
- Escrows sit in the conductor's own Depot account, `(hub chainId, address(this))`.
- EIP-712 domain: `("Transit DelayedSettlementSwapConductor", "1", chainid, address(this))`.
- `DelayedSettlementOrder` = the `Order` fields plus `bool collateralized, uint256 settlementPeriod`, placed before `salt`.
- **Constants:** `FILL_RATIO = 100`, `MAX_SETTLEMENT_PERIOD = 1 days`.
- **Immutable:** `PENALTY_RECIPIENT_ACCOUNT_ID`.

**Mechanics & math —** `settle(epoch, orders[], signatures[], PairedFill[] {orderIndexes[2], amounts[2], fees[2]})`**, SOLVER only**

1. `BadEpoch` if the epoch is not current; `LengthMismatch` if `orders.length != signatures.length`.
2. Per order: `Expired` (same rule as Spot) and the signature or pre-approval check.
3. Per pair, `BadPair(index)` if:
   - both indexes are the same order;
   - the tokens don't mirror (`first.sell == second.buy` and `first.buy == second.sell`, both chainId and address);
   - either amount is 0;
   - either receiver is not a valid account.
4. Settlement period:
   - If neither side is collateralized, the period is 0.
   - Otherwise it is the collateralized side's `settlementPeriod`, which must be `<= MAX_SETTLEMENT_PERIOD` and `<=` the other side's `settlementPeriod`. Two collateralized sides must have equal periods. A violation is `BadPair`.
   - `escrowDeadline = block.timestamp + period`.
5. Per leg (side s):
   - Limit check: `amounts[1−s] − fees[1−s] >= fullMulDivUp(amounts[s], buyAmount, sellAmount)`, else `LimitPrice`. A side's limit is checked against what it will receive after the counterparty leg's fee.
   - `collateral = collateralized ? divUp(amount, 100) : 0`; `debt = collateralized ? amount − collateral : 0`. A collateralized leg with `debt == 0` (an amount of 1) reverts `ZeroDebt`. A fee larger than its leg's amount reverts with an arithmetic panic, not `LimitPrice`.
   - The leg is stored as `{accountId, receiverAccountId, assetId (= sell token), amount, debt, collateral, fee}`.
   - Delta: move `collateral` (if collateralized) or the full `amount` from the owner to the escrow account.
6. Fill accounting per order across all pairs in the batch: `NotPartiallyFillable` if a non-partial order's total `sellFilled != sellAmount`; then `_recordFill` (`Overfill`, `Cancelled`). The buy amount recorded and emitted in `Filled` is net of the counterparty legs' fees, and `FeeApplied(orderHash, ownerAccountId, fee)` is emitted per order.
7. `Depot.transferAmong` (debits only into the escrow account). Pairs whose legs both have `debt == 0` are `_release`d immediately. Then `advanceEpoch`.

`requestRepay(escrowIds[], sides[])`, leg owner

- `LengthMismatch` if the arrays differ in length. Each `(escrowId, side)` is processed in order, and any failure reverts the whole call.
- Per leg: requires `block.timestamp <= escrowDeadline` (else `SettlementPeriodOver`; this also covers closed and nonexistent escrows, whose deadline is 0) and `debt != 0` (`NothingOwed`). A `side` above 1 reverts with an out-of-bounds panic.
- Then `_request(leg.accountId, repayRequestId(escrowId, side), leg.assetId, debt)` (2.2): the sender must be the leg owner (`NotOwner`), a second request for the same leg reverts `RequestReplay`, and the full debt is reserved from `settlementEpoch + 1`. Balance is not checked.
- Routable through a Generic message, so spoke owners can request over CCIP.

`executeRepay(escrowIds[], sides[])`, anyone

- `LengthMismatch` if the arrays differ in length.
- Per leg:
  - A leg with `debt == 0` (already repaid, never collateralized, or a closed or nonexistent escrow) is skipped without reverting, so a batch survives another caller executing one of its legs first.
  - With no request for the leg and `block.timestamp > escrowDeadline`: `SettlementPeriodOver`.
  - `_consume` (2.2): an effective request is consumed and its reservation released. With no request, only a facilitated call from the leg owner passes; anyone else reverts `NotEffective`. A request that is not yet effective reverts `NotEffective`.
  - `_repayLeg` sets `debt = 0` and moves it with `Depot.transferFrom(owner → escrow)`, so free balance and freeze checks apply. Emits `Repaid`.
  - If the counterparty's debt is also 0, calls `_release`.
- An effective request can be executed after `escrowDeadline`; the deadline applies only to the facilitated path with no request.

`_release(escrowId)`

- Deletes the escrow.
- If either leg owner is frozen, it refunds both legs to their owners (each `amount`) and emits `Refunded`.
- Otherwise, for each leg it sends `amount − fee` to the *counterparty's* receiver and `fee` to `SURPLUS_RECIPIENT_ACCOUNT_ID`, then emits `Released`.

`resolveExpired(escrowIds[])`, anyone:

- Closed or nonexistent IDs (`deadline == 0`) are skipped.
- An ID whose deadline has not passed reverts `SettlementPeriodActive`.
- An escrow where either leg has a repay request that is not yet effective (`settlementEpoch < effectiveAtEpoch`) is skipped, with nothing changed. It can be resolved from that epoch on.
- Otherwise, for each leg with a pending effective request: the request is consumed and its reservation released. Then, if the owner is not frozen and `freeBalanceOf(owner, asset) >= debt`, the leg is repaid as in `executeRepay`. If not, the leg stays unpaid. The freeze and balance checks keep a failing repay from reverting the call, so the reservation is always released.
- If both legs now have `debt == 0`, the escrow is `_release`d (`Released`, or `Refunded` if either owner is frozen).
- Otherwise the escrow is deleted and unwound (`Reclaimed`): each leg with `debt == 0` gets its `amount` back, and a leg with unpaid debt sends its `collateral` to `PENALTY_RECIPIENT_ACCOUNT_ID`.
- No fees are charged on an unwind.
- Every repay request on an escrow is consumed before the escrow is deleted, so no repay reservation outlives its escrow.

**Expected inputs & caller responsibilities**

- A collateralized-order signer commits to requesting repayment of `amount − collateral` by the deadline, and to holding that amount as free hub balance when the request is executed or resolved. Funding that balance (deposit latency, CCIP latency for spoke-owned accounts) is their responsibility; see 6.1.

**Edge cases & intentional behavior** — see 6.1 Delayed settlement and 6.2.

**Areas of concern**

- Escrow accounting across release, unwind and freeze.
- Fee and limit interaction in `_escrowLeg`.
- Whether any path leaves a repay reservation unreleased, or lets a repay request be executed or resolved twice.
- Ordering between `executeRepay` and `resolveExpired` on the same escrow after its deadline.

### 2.6 Turnstile and Conductor (`src/turnstile/Turnstile.sol`, `src/conductor/Conductor.sol`)

**Purpose**

One `Turnstile` on every chain, with immutable `VAULT`. It is the single user entry point and the only code that moves VAULT tokens.

- `dispatch(Action[])`: anyone, payable.
- `facilitate(Action[], bytes[] sigs)`: SOLVER, payable. The actor of each action is the ECDSA signer of that action's EIP-712 hash (domain `("Transit Turnstile", "1")`) instead of `msg.sender`.
- `handleReceivedMessage(chainId, payload)`: MESSAGING_ADAPTER.
- **Admin, all ADMIN:** `setMessagingAdapter`, `setHubWarehouseConductor` (hub only), `setRoutable`, `setAssetWhitelisted`.
- **FAST_ADMIN (no delay):** `blockMessage`, `unpause`.
- **Pause:** `pause` (PAUSER) and `unpause` (FAST_ADMIN).

`Action` = `{ActionType actionType (Deposit|Withdrawal|Generic), bytes data, uint256 bridgeFee, uint64 messageGas, bool noExecutionAddress}`. `Σ bridgeFee` must equal `msg.value` (`BridgeFeeMismatch`). `bridgeFee`, `messageGas` and `noExecutionAddress` are chosen by `msg.sender` and are not part of any signed action hash. `noExecutionAddress` applies only to cross-chain messages (2.7).

**Mechanics**

- **Deposit (**`DepositAction`**)**
  - Requires `ownerChainId == block.chainid` and actor == `owner` (`NotOwner`); `dependsOn` already recorded; `block.timestamp <= deadline`; a valid `to` account; `amount > 0`; `facilitationFee <= amount`; a valid fee receiver if the fee is non-zero; and `assetWhitelisted[asset]`.
  - Optional permit: if `permit.deadline != 0`, the Turnstile `try`s the permit; if it fails, it requires the existing allowance to be enough.
  - Then `safeTransferFrom(owner → VAULT)` and emit `Deposit`.
  - Message: `DepositMessage{asset, amount, fromAccountId = (this chain, owner), toAccountId, facilitationFee, feeReceiverAccountId, salt = hashDepositAction(action)}`, sent to the hub.
- **Withdrawal (**`WithdrawalAction`**), hub only** (`hubWarehouseConductor` is unset on spokes, so this reverts `NoHandler` there)
  - Checks `dependsOn`.
  - The actor is `(hub, signer or msg.sender)`.
  - Calls `HubWarehouseConductor.executeWithdrawal` with the sender suffix.
  - If the returned amount is 0, no message is sent and the action's `bridgeFee` is refunded to `msg.sender`.
  - Otherwise: `WithdrawalMessage{asset, amount = executed amount, to, salt = hashWithdrawalAction(action)}` to `assetChainId`.
- **Generic (**`GenericAction{ownerChainId, owner, target, data, deadline, dependsOn, salt}`**)**
  - Requires `ownerChainId == block.chainid` and actor == `owner`, then checks `dependsOn`, then `block.timestamp <= deadline` (`Expired`). The dispatch-time deadline check means an already-expired action reverts on the source chain before any bridge fee is paid.
  - Message: `GenericMessage{sender, target, data, deadline, salt = hashGenericAction(action)}`, sent to the hub. From the hub it executes locally.
  - On execution (on the hub): `block.timestamp <= deadline` (`Expired`) and `_isRoutable(target, selector)`. Then `target.call(data ++ (sourceChainId, sender) ++ flags)`.
- `_handleMessage`
  - `hash = keccak256(abi.encode(sourceChainId, actionType, body))`.
  - Reverts `MessageIsBlocked` or `MessageReplay` if the status is already set; otherwise marks it `Executed`.
  - Same-chain: requires `bridgeFee == 0` (`NoBridgeFee`) and executes locally.
  - Cross-chain: forwards `bridgeFee`, `messageGas` and `noExecutionAddress` to `MessagingAdapter.send`.
  - The sending Turnstile records the hash as `Executed` when it *sends*; the receiving Turnstile records it when it executes. So `dependsOn` proves "sent from or executed on this Turnstile", not "executed on the destination".
- `_executeMessageLocally` is `whenNotPaused`. A failing target call bubbles its revert, so a cross-chain delivery reverts as a whole and stays retryable at CCIP.
- **Facilitated flag.** It is set only for hub-local Generic calls and `executeWithdrawal` submitted through `facilitate` on the hub. Deposits never carry it, and it never crosses chains, so a spoke `facilitate` is only a gas relay.
- **Routing guard** `_isRoutable`, checked both in `setRoutable` and at execution: the `(target, selector)` must be whitelisted, the selector must not be mapped to `Roles.TURNSTILE`, and the target must report no non-zero `allowance(VAULT, this)`. `setRoutable` also refuses `IERC20.transferFrom.selector`.
- `blockMessage(hash)` (FAST_ADMIN) sets the status to `Blocked`. It reverts `MessageReplay` if the message has already executed, and emits `MessageBlocked(hash)`.
- `Conductor` (abstract base of every conductor; holds immutable `DEPOT` and `TURNSTILE`)
  - `_senderAccountId()` is `(block.chainid, msg.sender)` unless `msg.sender == TURNSTILE`; then it is the 28-byte account from the last 32 bytes of calldata.
  - `_facilitated()` is true only when the Turnstile set `FACILITATED_FLAG`.

**Expected inputs & caller responsibilities**

- `bridgeFee`, `messageGas` and `noExecutionAddress` are chosen by the caller (`quote(actions)` gives fees for the chosen `noExecutionAddress`). See 6.1 for overpayment, gas and manual execution.
- Identical actions need distinct salts, or the second reverts `MessageReplay`.

**Edge cases & intentional behavior** — see 6.1 Turnstile.

**Areas of concern**

- Whether any whitelisted route, combined with the suffix, lets a user act as another account.
- Whether a Generic call can reach VAULT funds or a user's token allowance to the Turnstile.
- Message-hash collisions across action types and chains.
- Atomicity of batches mixing actions.

**Appendix A.8 (batching entry point)**

- Custody: the Turnstile holds no balances between transactions. It holds user allowances (for deposits) and the VAULT allowance.
- `msg.value` must equal the sum of `bridgeFee`; a zero-amount withdrawal refunds its share to `msg.sender`.
- Arbitrary calls are limited to whitelisted routes.

### 2.7 Messaging: MessagingAdapter and CCIPMessagingAdapter (`src/messaging/*.sol`)

**Purpose**

Moves Turnstile payloads between chains.

- `MessagingAdapter` (bridge-agnostic) holds `peers[chainId] = {peer, remoteId, messageGasLimit, minimumMessageGas, allowMessagesFrom, allowMessagesTo}` and `chainIdForRemoteId`.
- `send(chainId, gasLimit, noExecutionAddress, payload)` can only be called by `LOCAL_TURNSTILE`. It checks that the peer is set, that `allowMessagesTo` is on, and that `minimumMessageGas <= gasLimit <= messageGasLimit` (also when `noExecutionAddress` is true). `quote` takes the same arguments.
- `_receive` checks `peer == sender` (`UnauthorizedPeer`) and `allowMessagesFrom`, emits `MessageReceived`, and calls `Turnstile.handleReceivedMessage`.
- `CCIPMessagingAdapter`:
  - `remoteId` is the CCIP chain selector.
  - Fees are paid in native gas.
  - `extraArgs` are GenericExtraArgsV3 with a `uint32` gas limit and `requestedFinality[chainId]` (default `0x00000000`, full finality). When `noExecutionAddress` is true, `executor` is set to `Client.NO_EXECUTION_ADDRESS`: CCIP verifies the message but does not execute it, the fee covers verification only, and the message waits until anyone manually executes it on the destination OffRamp (with their own gas limit override). Otherwise the default executor is used.
  - Its receiver config returns `ALLOWED_FINALITY`, which accepts every finality mode (full, safe, or any block depth from 1). Finality is chosen on the sending side only.
  - `setRequestedFinality` is ADMIN. `setAllowMessagesFromChain`, `setAllowMessagesToChain` and `setPeerGasLimit` are FAST_ADMIN.
- The adapter keeps a `receive()` and an ADMIN `withdrawETH`.

**Appendix A.5 (cross-chain)**

- **Provider.** Chainlink CCIP is trusted for authenticity and delivery (3.3). Messages are unordered. Replay protection is the Turnstile's `messageStatus`.
- **Trusted senders.** One peer adapter per chain, set by ADMIN. The source chainId the Turnstile receives comes from the adapter's mapping, not from the payload, so a spoke cannot spoof another chain's accounts.
- **Failed messages.** Every failed execution reverts the whole CCIP delivery. The message stays at CCIP, where anyone can manually execute it once the cause is cleared. The source chain's state does not change: the deposit is already in the VAULT, or the hub burn has already happened. FAST_ADMIN `blockMessage` permanently kills a message that must never execute.
- **Expiry.** Generic actions carry `deadline`, checked at dispatch on the source and again at execution on the destination. Deposit actions check `deadline` at dispatch only; deposit messages have no expiry at the destination. Withdrawal messages have no expiry.
- **Gas and execution.** The caller chooses `messageGas` within the peer's bounds and pays the CCIP fee in `msg.value`. The caller also chooses `noExecutionAddress`; a message sent with it set is executed only manually.
- **Hub-local actions.** These skip the adapter entirely.
- **Suspending a chain.** `setAllowMessagesFromChain` / `setAllowMessagesToChain` (FAST_ADMIN, immediate), or pausing that chain's Turnstile. `setAllowMessagesToChain` on the source stops new sends only. `setAllowMessagesFromChain` on the destination, or pausing the destination Turnstile, makes in-flight messages revert at delivery, and they stay at CCIP until resumed.
- **Re-orgs.** Sends wait for the sending chain's configured finality (15 blocks in production); see 4.2 and 4.3.

### 2.8 AddressFreezeList and helpers (`src/AddressFreezeList.sol`, `src/helpers/*.sol`)

**Purpose**

- `AddressFreezeList` implements Predicate's `IFreezable`.
  - `freeze`, `freezeAccounts`, `unfreeze` and `unfreezeAccounts` are FREEZE_MANAGER-restricted. `FREEZE_MANAGER_ROLE()` returns role 6.
  - `isFrozen(bytes28)` ignores the chainId: freezes are keyed by address.
  - The Depot checks it on every debit except ADMIN `forceTransferFrom`. `HubWarehouseConductor.receiveDeposit`, `DelayedSettlementSwapConductor._release` and `DelayedSettlementSwapConductor._resolveRepayRequest` also check it.
- `TransitAddressLib` holds the ID encoding (1.2).
- `Roles` holds the role IDs (4.1).
- `Typehashes` holds the EIP-712 type strings for `DepositAction` (with nested `Permit`), `WithdrawalAction`, `GenericAction`, `TransferRequest`, `Order` and `DelayedSettlementOrder`.
- Two role IDs are hardcoded: `Roles.TURNSTILE` (in `Turnstile._isTurnstileOnly`) and `Roles.FREEZE_MANAGER`.

---

## 3. Deployment Environment

### 3.1 Supported Chains

| Chain | chainId | Role | Mempool |
|---|---|---|---|
| Ethereum | 1 | Hub: Depot, all conductors, AddressFreezeList, Turnstile, VAULT, CCIPMessagingAdapter | Public |
| Arbitrum One | 42161 | Spoke: Turnstile, VAULT, CCIPMessagingAdapter | Sequencer-ordered (private) |
| Robinhood Chain | 4663 | Spoke: Turnstile, VAULT, CCIPMessagingAdapter | Sequencer-ordered (private) |

The contracts are chain-agnostic, and further spokes are intended on other EVM chains that support the `osaka` EVM version, have a CCIP lane to the hub, and follow standard Ethereum semantics for `block.timestamp`, `CREATE`/`CREATE2` and ERC-20 transfers. Chain-specific findings are in scope for the three chains above. A finding that holds on any chain meeting these requirements is also in scope.

- Each chain has its own OpenZeppelin `AccessManager`.
- The contracts are compiled with solc 0.8.37, `evm_version = osaka`, optimizer 200 runs.
- `block.timestamp` is the only time source (no `block.number`).

### 3.2 Tokens

- Only tokens that ADMIN allow-lists per chain with `Turnstile.setAssetWhitelisted` can be deposited. The list is:
  - Ethereum: USDC, USDT, USDG.
  - Arbitrum One: USDC, USDT, USDG.
  - Robinhood Chain: USDG.
- Decimals are between 6 and 18. EIP-2612 `permit` is optional and used only when `permit.deadline != 0`. Tokens without permit are supported through `approve`.
- **Supported non-standard behaviors:**
  - **Issuer blocklists**, where `transfer`/`transferFrom` reverts when the sender or recipient is blocklisted by the token issuer (USDC, USDT and USDG style).
  - **Issuer pause**, where all transfers revert while the token is paused.

  For both, the consequences are fixed in 6.1, "Turnstile — blocklisted or paused token".
- **Not supported:** missing or false return values beyond what Solady `SafeTransferLib` handles, fee-on-transfer (including USDT if its fee parameter is ever set above 0), rebasing, ERC-777 or other transfer hooks, and issuer actions that seize or burn the VAULT's or the Turnstile's balance. Findings that depend on these are out of scope.

USDC, USDT and USDG are supported on the chains listed above, including their issuer blocklists and issuer pause. A user must not lose ledger balance or tokens because one of these behaviors is not handled as 6.1 describes under "Blocklisted or paused token". A report that shows this is a true finding.

### 3.3 External Integrations & Dependencies

- **Chainlink CCIP** carries every cross-chain message (Router, OnRamp/OffRamp). It is trusted for authenticity, integrity and eventual delivery.
  - It is not trusted for timing. Delivery can be delayed (finality, lane congestion, outages); 4.3 sets the consequences.
  - A failed delivery stays manually executable by anyone.
  - The CCIP router keeps all of `msg.value` on send.
- **VAULT (one per chain).** An address outside the protocol that holds deposited tokens and has approved its Turnstile for `type(uint256).max`. It may be a wallet (a Safe or an MPC wallet) or a smart-contract vault system. Such a system could, for example, put idle balances to work in external protocols, or rebalance custody between chains, and recall the tokens before they are needed. Whatever its implementation, it is fully trusted: to keep that approval, to have the tokens available when the Turnstile pulls a withdrawal release, and not to move tokens out except through the Turnstile, its own trusted custody operations, or an ADMIN-approved recovery. In the configuration described in 4.2, the Turnstile reaches the VAULT only through the token's `transferFrom(VAULT, …)` and never calls the VAULT itself.
- **Predicate.** Holds FREEZE_MANAGER on `AddressFreezeList`; see 4.1.
- **Token issuers** (allow-listed stablecoins). Trusted not to blocklist or seize the VAULT or Turnstile addresses. Blocklisting of user addresses is covered in 3.2 and 6.1.

### 3.4 Off-Chain Readers of Events & View Functions

The Terminal backend reads only the values listed below to decide which orders and actions to submit, and to show users their state. A wrong value can make the backend submit transactions that revert, delay or skip a user's order or action, or display an incorrect balance or status. It cannot cause a fill or transfer outside what the contracts enforce.

- `SpotSwapConductor.PreApproved` **/** `DelayedSettlementSwapConductor.PreApproved` `(ownerAccountId, orderHash, order)`. The backend includes pre-approved orders from this event's `order` payload.
- `hashOrder` (both swap conductors), `Turnstile.hashDepositAction`, `hashWithdrawalAction`, `hashGenericAction` and `digestMessage`. These give what users sign and the message hashes `dependsOn` refers to.
- `Depot.freeBalanceOf`, `settlementEpoch` and `lastEpochAdvancedAt`. The backend uses these to build batches.
- `Turnstile.quote`. Sets the bridge fee paid with each action.

No other event or view function is relied on.

The Terminal backend depends on each value listed above. A user must not have an order or action reverted, delayed or skipped, or be shown an incorrect balance or status, because one of these values is wrong. A report that shows this is a true finding.

No Turnstile event reports a message's execution by its hash. A released withdrawal emits `WithdrawalReleased(to, asset, amount)`, which does not include the message hash; executed Deposit and Generic messages emit no Turnstile event on the destination. The backend polls `messageStatus`; this is intended.

---

## 4. Roles, Permissions & Trust Model

### 4.1 Privileged Roles

Roles are OpenZeppelin AccessManager role IDs (`src/helpers/Roles.sol`), one AccessManager per chain. Restricted functions that are not mapped default to ADMIN.

- **ADMIN (0) — Fully trusted.** A multisig with a 48h execution delay. It can call every unmapped function: configuration, `Depot.forceTransferFrom`, `setRoutable`, `setPeer`, `setRequestedFinality`, `setAddressFreezeList`, and role grants. The deployer wires everything, then grants ADMIN to the multisig with the delay and renounces its own: each spoke at the end of its `Deploy`, the hub in `FinalizeHub` after peering the hub to every spoke.
- **PAUSER (1) — Partially trusted.** An ops EOA on every chain. It can call `Turnstile.pause` and `Depot.pause` at any time. It must not be able to unpause, move funds, or change configuration. A pause stops users' deposits, withdrawals, transfers and trades until FAST_ADMIN acts; this is intended (see 4.3).
- **FAST_ADMIN (7) — Fully trusted.** The protocol admin multisig, granted on every chain with no execution delay. Calls `Turnstile.unpause`, `Depot.unpause`, `Turnstile.blockMessage`, and the adapter's `setAllowMessagesFromChain`, `setAllowMessagesToChain` and `setPeerGasLimit`. Unpausing is restricted to the multisig on purpose: pausing is easy and unpausing requires the highest level of trust. These calls take effect without the 48h window, so a wrongly blocked message or wrongly suspended chain is not preceded by any notice to users. This is intended: ADMIN and FAST_ADMIN are the same multisig.
- **MESSAGING_ADAPTER (2) — Fully trusted.** The local `CCIPMessagingAdapter` contract (in scope). Calls `Turnstile.handleReceivedMessage`.
- **CONDUCTOR (4) — Fully trusted.** The four conductor contracts (in scope). They call the Depot primitives and `advanceEpoch`.
- **TURNSTILE (5) — Fully trusted.** The hub Turnstile contract. Calls `HubWarehouseConductor.receiveDeposit` and `executeWithdrawal`.
- **SOLVER (3) — Partially trusted.** The Terminal backend key, on every chain.
  - **Calls:** `Turnstile.facilitate` (every chain), `SpotSwapConductor.settle`, `DelayedSettlementSwapConductor.settle`.
  - **Not trusted for liveness.** SOLVER may go offline, stop settling or facilitating, or ignore any user's orders and actions at any time. Every user must still be able to exit without SOLVER: request a withdrawal or transfer, then once the epoch advances (anyone can call `advanceEpoch` 24 hours after the last advance), have anyone execute it. A finding showing that a user who is not frozen, with the protocol unpaused, cannot exit this way is in scope.
  - **Expected duties, and the consequence if SOLVER does not fulfill them** (each consequence below is intended):
    - *Include orders and signed actions* (including acting on `PreApproved` events). If it does not, the user's order is not filled or their facilitated action is not executed. The user can still exit through the request path.
    - *Choose fill amounts, prices at or above each limit, and fees from surplus.* The contracts bound these (see "must not" below). Within those bounds, a user receives exactly their limit or better, and gets no guaranteed share of price improvement.
    - *Honor cancellations sent to the API.* If it does not, an order the user cancelled only off-chain can still be filled at or above its limit until an onchain `requestOrderCancellation` takes effect. The loss is that user's unwanted trade, at their own signed terms.
    - *Not facilitate an instant withdrawal, transfer or repayment that pulls funds a batch it is settling relies on.* If it does, its own `settle` reverts (`InsufficientBalance`), and settlement is delayed until it rebuilds the batch.
    - *Simulate, gas and isolate the user actions it submits.* Any user can make their own action revert, or use more gas than SOLVER simulated, between simulation and inclusion: for example by moving tokens or allowance, by a failing or gas-heavy `permit`, or by setting EIP-7702 code on the owner address. Such an action reverts or makes expensive the `facilitate` or `settle` call that contains it. SOLVER bears that gas and bridge cost and the delay to the other actions in that call, and is responsible for excluding such actions and users.
    - *Submit* `settle` *with the current epoch and serialize Spot and Delayed settles.* If it does not, the settle reverts `BadEpoch`, delaying only that batch.
    - *Set* `bridgeFee`*,* `messageGas` *and* `noExecutionAddress` *for actions it submits.* SOLVER pays the bridge fee and loses any overpayment. Too little `messageGas`, or `noExecutionAddress` set, leaves the message at CCIP until someone manually executes it, delaying only that action.
  - **Must not be able to:**
    - fill an order without the owner's signature or pre-approval;
    - fill below the limit price, past `filledAmount`, in an epoch at or after an effective onchain cancellation, or after expiry (as defined in 2.4);
    - credit any account an amount not matched by a signed debit of the same asset in the same batch;
    - debit an account other than through that account's own signed order, signed action, or effective request;
    - charge fees beyond surplus;
    - stop a user from exiting through the request path (flow 4).
- **FREEZE_MANAGER (6) — Partially trusted.** Predicate's freeze manager, granted on the hub only. It can freeze and unfreeze any address, which applies under every chainId on the hub ledger. A frozen address cannot debit any of its ledger accounts, including withdrawals, transfers, sells and repayments, until it is unfrozen; this is intended. It must not be able to move funds. It is trusted never to freeze a protocol contract's address or a protocol-controlled account, such as `DelayedSettlementSwapConductor`, whose Depot account holds every escrow, or the surplus and penalty recipients. A finding that requires FREEZE_MANAGER to freeze one of these is out of scope.
- **SURPLUS_RECIPIENT_ACCOUNT_ID / PENALTY_RECIPIENT_ACCOUNT_ID.** Immutable ledger accounts fixed at conductor deployment, controlled by the protocol. Not roles.
- **Users, keepers, anyone — Untrusted.**
- **Upgrade authority.** No contract is a proxy, and no code is upgradeable in place. ADMIN (multisig, 48h delay) can swap modules:
  - deploy new conductors, map their roles, and grant CONDUCTOR;
  - point the hub Turnstile at a new `HubWarehouseConductor`;
  - change the MessagingAdapter and peers;
  - change the `AddressFreezeList`;
  - redeploy Turnstiles, which also requires redeploying the conductors that reference them.

  The `Depot` is permanent. Ledger balances stranded by a swap can be moved by ADMIN with `forceTransferFrom`. Tokens are held by VAULTs outside the protocol.

A report may assume that SOLVER, PAUSER or FREEZE_MANAGER is malicious or compromised. Each role keeps these limits even then:

- **SOLVER — partially trusted.** Must not be able to fill an order without the owner's signature or pre-approval, in a way that makes the order's owner lose funds.
- **SOLVER — partially trusted.** Must not be able to fill an order below its limit price, past its `filledAmount`, after its expiry, or in an epoch at or after an effective onchain cancellation, in a way that makes the order's owner lose funds.
- **SOLVER — partially trusted.** Must not be able to credit any account an amount not matched by a signed debit of the same asset in the same batch, or charge fees beyond surplus, in a way that makes users lose funds.
- **SOLVER — partially trusted.** Must not be able to debit an account other than through that account's own signed order, signed action or effective request, in a way that makes the account's owner lose funds.
- **SOLVER — partially trusted.** Must not be able to stop a user who is not frozen, with the protocol unpaused, from exiting through the request path (flow 4), in a way that leaves the user unable to withdraw their funds.
- **PAUSER — partially trusted.** Must not be able to unpause, move funds or change configuration, in a way that makes users lose funds.
- **FREEZE_MANAGER — partially trusted.** Must not be able to move funds, in a way that makes users lose funds.
- **FREEZE_MANAGER — partially trusted.** A malicious or compromised FREEZE_MANAGER can freeze any address and block its withdrawals, transfers, sells and repayments. The role can be revoked and the key rotated, and service resumes without lasting damage. The affected users bear the delay. This is intended, and it is not a Medium or higher finding.

### 4.2 Configurable Parameters & Valid Ranges

- **AccessManager ADMIN execution delay.** Set by `grantRole(ADMIN, multisig, delay)`. Production value: 48h.
- `MessagingAdapter.setPeer(chainId, peer, remoteId, messageGasLimit, minimumMessageGas, allowFrom, allowTo)` (ADMIN)
  - `peer` is the peer adapter's address as `bytes32`, and `remoteId` is that chain's CCIP selector.
  - `messageGasLimit`: valid range 1 to `type(uint32).max`. Larger values are accepted but have no effect: a send whose `messageGas` exceeds `type(uint32).max` reverts at `SafeCastLib.toUint32`. Production values are the CCIP lane maxima for the destination chain: 15,000,000 for messages to Ethereum and to Arbitrum One, 8,000,000 for messages to Robinhood Chain. Generic messages call arbitrary whitelisted targets, so the cap is set high. The caller chooses `messageGas` per action and pays the CCIP fee for the gas it requests.
  - `minimumMessageGas` must be ≤ `messageGasLimit`. Production value: 0. A caller who sends too little `messageGas` delays only their own message, which can be manually executed at CCIP with more gas (6.1).
  - One peer per chain, for hub↔spoke pairs only. Spokes do not peer with each other. The contracts do not check that each message type travels in its expected direction (for example, that Withdrawal messages come only from the hub) or that peers are one-to-one; they rely on this configuration. A finding that requires any other peer configuration is out of scope.
- `MessagingAdapter.setPeerGasLimit(chainId, messageGasLimit)` (FAST_ADMIN). Valid range: `minimumMessageGas` to `type(uint32).max`; the function itself only rejects 0. Production values as for `setPeer`.
- `CCIPMessagingAdapter.setRequestedFinality(chainId, finality)` (ADMIN). Valid values: `0x00000000` (full finality), `0x00010000` (safe/FCR) or a block depth `0x00000001`–`0x0000FFFF`, each only if the CCIP lane allows it. Production value: a block depth of 15 (`0x0000000F`) on every lane, in both directions. The deploy scripts set it before handing off ADMIN, from each sending chain's `finality` config (`"full"`, `"safe"` or `"blocks"` with `finality_blocks`): each spoke for messages to the hub, and `FinalizeHub` on the hub for messages to each spoke.
- `Turnstile.setAssetWhitelisted` (ADMIN, per chain). Each chain's Turnstile whitelists only that chain's own token contracts:
  - Ethereum (hub): USDC, USDT, USDG.
  - Arbitrum One: USDC, USDT, USDG.
  - Robinhood Chain: USDG.
- `Turnstile.setRoutable(target, selectors, allowed)` (ADMIN, hub). Production routes:
  - `HubWarehouseConductor.requestWithdrawal` and `cancelWithdrawal`;
  - `UserConductor.requestTransfer`, `executeTransfer` and `cancelTransfer`;
  - `SpotSwapConductor.preApprove` and `requestOrderCancellation`;
  - `DelayedSettlementSwapConductor.preApprove`, `requestOrderCancellation`, `requestRepay`, `executeRepay` and `resolveExpired`.

  No TURNSTILE-mapped selector, no `transferFrom` selector, and no target on which the VAULT has approved the Turnstile can be routed (enforced). ADMIN never routes any other token contract and never routes a VAULT as a Generic target (configuration).
- `Turnstile.setHubWarehouseConductor` (ADMIN, hub only) and `setMessagingAdapter` (ADMIN). Must point at the deployed contracts.
- **VAULT as a call target.** ADMIN never configures any VAULT address as a `setRoutable` target, as `hubWarehouseConductor` or as `messagingAdapter`. A finding that requires any VAULT to be configured as a Turnstile call target is out of scope.
- `Depot.setAddressFreezeList` (ADMIN). Must point at a contract with code.
- **Constants:**
  - permissionless `advanceEpoch` after 24 hours;
  - `FILL_RATIO = 100` (1% collateral);
  - `MAX_SETTLEMENT_PERIOD = 1 days`;
  - reservations are capped at `uint112` and `pendingEpoch` is a `uint32`.
- **User-chosen per order:** `settlementPeriod` in [0, 1 day] (`BadPair` above that).

### 4.3 Off-Chain Components & Operational Assumptions

- **Terminal backend (SOLVER).**
  - Expected operation (not a trust assumption; see 4.1): runs the batch auction about every 2 minutes, calls `settle` with the current epoch, serializes Spot and Delayed settles, relays facilitated actions and honors off-chain cancellations.
  - If it is offline: users cannot trade or use facilitated actions. A withdrawal or transfer request becomes executable by anyone once `advanceEpoch` is called, at most 24 hours after the last advance. Spoke-owned accounts also wait for CCIP delivery. This is intended.
- **Epoch advance race.** A permissionless `advanceEpoch` landing before a pending `settle` makes that settle revert `BadEpoch`, and the solver rebuilds the batch; this is intended.
- **CCIP liveness.** If CCIP is delayed, down, or refuses sends, deposits are not credited, cross-chain withdrawals are not released, and spoke-owned accounts' Generic actions (requests, including repay requests, pre-approvals and cancellations) are not delivered until it recovers. CCIP refusing sends covers its fee cap during destination gas spikes (sends with `noExecutionAddress` avoid the execution fee), and a lane that stops accepting the configured `requestedFinality`, which stays blocked until ADMIN reconfigures it after the 48h delay. The user bears the delay, including a missed repayment deadline (6.1 Delayed settlement); this is intended. Tokens are not lost: deposits sit in the source VAULT, and burned withdrawals are released when the message is delivered or manually executed.
- **Re-orgs.** Messages are sent after the block depth set in 4.2 (15 blocks). A source-chain re-org within that depth cannot affect messages, because CCIP sends only after it. A re-org deeper than the configured depth is out of scope: it could deliver a message whose source transaction no longer exists, for example crediting a deposit on the hub whose tokens never reached the source VAULT, a loss to the protocol. The depth is a block count, not full finality, chosen on purpose for speed. On a sequencer-ordered spoke, 15 blocks is a few seconds of sequencer confirmations. The sequencers of the chains in 3.1 are trusted not to re-org or drop transactions they have included. A finding that the configured depth is shorter than a chain's full finality, or that requires a sequencer to re-org or drop included transactions, is out of scope.
- **Sequencer downtime on a sequencer-ordered spoke.** Deposits, releases and spoke-originated actions on that chain are delayed until the sequencer resumes. The user bears the delay; this is intended. A missed repayment deadline caused by this is covered in 6.1, Delayed settlement.
- **Manual CCIP execution.** Anyone may manually execute a failed message once its cause is cleared, and any message sent with `noExecutionAddress`. Ops does so after an unpause or other fix.
- **Pauses.** The pauser EOA pauses in an incident; the admin multisig unpauses (FAST_ADMIN). For the delayed-settlement interaction, see 6.2. Each Turnstile pause and the Depot pause are independent. A Turnstile pause stops user entry through that Turnstile, including spoke-originated order cancellations and repay requests. Settles keep running unless the Depot is paused. During a Turnstile-only pause, an owner whose cancellation cannot be delivered can still be filled at or above their signed limit; that owner bears this, and it is intended. Ops pauses the Turnstiles and the Depot together in an incident.

---

## 5. Previous Audits

- **Pashov audit** of an earlier version of this codebase. Fixes for these informational findings were merged before the Sherlock audit, and this commit includes them:
  - I-01 (`7a0d716`): `CCIPMessagingAdapter` accepts every CCIP finality mode on receipt, so finality is chosen on the sending side only; see 2.7.
  - I-02 (`7643692`): an escrow refunded because a leg owner is frozen emits `Refunded` instead of `Reclaimed`; see 2.5.
  - I-05 (`842ecaf`): deposit and generic message salts are the EIP-712 hash of the originating action, which binds them to the sending Turnstile; see 1.2 and 2.6.
  - I-06 (`b55506f`): `Filled` reports the buy amount net of fees, and `FeeApplied` reports the fee; see 2.5.
  - I-07 (`3612bc7`): a collateralized leg with zero debt reverts `ZeroDebt`; see 2.5.

- **Sherlock collaborative audit** (December 9–15, 2026) of branch `nick/main` at `f2994306200f7fde2fbc9462a7349e849d057eea`. Report uploaded as `2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf`. It has 15 findings: 0 High, 2 Medium and 13 Low/Info. 6 are resolved and 9 are acknowledged.

  The report describes the code at `f299430`. Since then, `DelayedSettlementSwapConductor.repay` was replaced by `requestRepay` / `executeRepay`, `reclaim` was renamed `resolveExpired` and now settles effective repay requests first, and `ConductorGatedByTurnstile` was renamed `Conductor`.

  **Resolved.** This commit includes the fixes:
  - M-1 (#30): repayments moved onto the request system (`requestRepay` / `executeRepay`), replacing `repay`, so an owner can no longer lower their free balance immediately by repaying without SOLVER; see 2.2 and 2.5. `executeTransfer` still executes for 0 instead of reverting when free balance is short, which is intended; see 6.1 Request system.
  - M-2 (#38): `Action.noExecutionAddress` allows sending a message without paid CCIP execution; see 2.7.
  - L-3 (#33): Generic actions check `deadline` at dispatch on the source chain; see 2.6.
  - L-5 (#35): `Turnstile.quote` encodes the action's `owner`, not `msg.sender`, in the quoted message.
  - L-6 (#36): the `IDepot.advanceEpoch` comment no longer says that ADMIN can advance the epoch. The role mapping is unchanged: only CONDUCTOR can call it in the first 24 hours after an advance; see 2.1.
  - L-12 (#45): `requestRepay` and `executeRepay` take arrays of legs, so a spoke owner can repay several matches with one message. The number of matches per order is not capped; see 2.5.

  **Acknowledged, not fixed.** The behavior is still present at this commit and is covered in the section given:
  - L-1 (#31): freezing `DelayedSettlementSwapConductor` locks its escrows; see FREEZE_MANAGER in 4.1.
  - L-2 (#32): the gas forwarded to `permit` is not capped, so a depositor with EIP-7702 code can waste SOLVER's gas; see SOLVER's duties in 4.1.
  - L-4 (#34): collateral rounds up per fill; see 6.1 Delayed settlement.
  - L-7 (#37): a 15-block finality on the spokes is shorter than full finality; see Re-orgs in 4.3.
  - L-8 (#39): a delayed-settlement order with `partiallyFillable = false` can end up partly swapped; see 6.1 Delayed settlement.
  - L-9 (#41): changing `requestedFinality` takes 48 hours, even if a lane rejects every send; see CCIP liveness in 4.3.
  - L-10 (#42): collateral is forfeited even when a freeze caused the missed repayment; see 6.1 Delayed settlement.
  - L-11 (#44): a Turnstile pause blocks order cancellations from spokes but not fills; see Pauses in 4.3.
  - L-13 (#46): Withdrawal messages have no source check and `setPeer` has no one-to-one check; see `setPeer` in 4.2.

  The known issue "`repay` debits immediately and can revert a batch the solver is building" from that commit's documentation is fixed by #30 and is no longer known.

---

## 6. Intended Behavior & Known Issues

### 6.1 Intended Behavior

**Depot**

- **Over-reservation.** `Depot.reserve` does not check balance, so an account's reservations (from any mix of withdrawal, transfer and repay requests) can exceed its balance. Effective requests are then funded in whatever order executors call them. Withdrawal and transfer requests executed later receive less or 0 (non-partial requests receive 0), and those requests are still consumed. An underfunded repay request makes `executeRepay` revert, and `resolveExpired` then consumes it and leaves the leg unpaid (6.1 Delayed settlement). Only the over-reserving account's own requests are affected, and no funds move to any account the owner did not sign for. This is intended.
- **Debits only.** `Depot.transferAmong` checks free balance only on debits, in array order. Every caller that orders credits before debits lets an account spend, in the same batch, what that batch credits to it. This is intended.
- **ADMIN override.** `Depot.forceTransferFrom` (ADMIN) moves any balance regardless of pause, freeze, reservation or account validity. Any account can lose ledger balance this way, which is ADMIN's trusted recovery and compliance power. This is intended.
- **Pause leaves time running.** A Depot pause does not stop `advanceEpoch`. Requests become effective and epochs advance during a pause, which harms no one by itself. This is intended. (The delayed-settlement interaction is in 6.2.)

**Request system (RequestConductor, UserConductor, HubWarehouseConductor)**

- **Requests don't protect funds within their own epoch.** A withdrawal, transfer or repayment requested in epoch E reserves its amount only from epoch E+1. The settle that closes epoch E can still spend those funds to fill the owner's own signed orders. The request then executes for less or 0 (for a repay request, `executeRepay` reverts and the leg is left unpaid at resolution unless the owner adds balance), and the owner keeps the trade proceeds at or above their limits. This is intended.
- **Anyone can execute.** Anyone may execute any effective withdrawal, transfer or repay request, at any time, in any order. The owner loses the ability to choose which of their effective requests is funded first (see over-reservation). This is intended.
- **Expired and voided requests are consumed.** Executing an effective request whose `deadline` has passed, or whose recipient is zero (`to == address(0)` for withdrawals; a `(toChainId, to)` with a zero chainId or zero address for transfers), consumes it, releases its reservation, and moves no funds. The owner's request is spent without effect. This is intended.
- **A transfer can execute for 0 without reverting.** `UserConductor.executeTransfer` consumes the request and moves 0 when the owner's free balance is 0, or is short of a non-partially-fillable amount. It does not revert, so that a user who lowers their balance by front-running cannot make the whole `facilitate` call revert and deny service to the other actions in it. This includes a facilitation fee transfer (1.4 flow 11): the main action can execute while the fee transfer moves 0, and SOLVER then bears the bridge fee, the gas and the uncollected fee. This is intended.
- **A reservation can take effect just before a facilitated action.** A withdrawal, transfer or repay request made in epoch E lowers the owner's free balance from epoch E+1. If the epoch advances between SOLVER's balance check and its `facilitate` call, a fee transfer in that call can move less than the signed fee, or 0. SOLVER controls this timing: its own settles advance the epoch, and anyone else can advance it only 24 hours after the last advance. SOLVER is responsible for checking pending reservations and ordering its calls around epoch advances, and bears any uncollected fee and bridge cost. This is intended.
- **Cancel only once effective.** `cancelWithdrawal` and `cancelTransfer` work only once the request is effective (one epoch after the request). The owner's funds stay reserved until then. This is intended.
- **Facilitated owners skip the delay.** A facilitated owner (a hub-owned account signing through SOLVER) can execute a withdrawal, transfer or repayment with no prior request, in the current epoch; a repayment only until `escrowDeadline`. Spoke-owned accounts never get this path. This is intended.
- **Wrong destination is the user's loss.** A withdrawal or transfer to a `to` or `(toChainId, to)` that the owner does not control on that chain, or that cannot hold or receive the token, loses only the owner's own funds. This is intended.

**Spot swaps (SwapConductor, SpotSwapConductor)**

- **Expiry is epoch-based.** An order is expired only when `expiresAt <= lastEpochAdvancedAt`, so it can still be filled after its wall-clock expiry until the next epoch advance. The owner can be filled in the settle that closes the epoch in which `expiresAt` passed, always at or above their limit price. This is intended. It keeps every order SOLVER reads during an epoch fillable in that epoch's batch. A wall-clock expiry check would let orders expire under a batch already being built, which is the property 2.2's invariant protects for balances.
- **Onchain cancellations take effect next epoch.** An onchain `requestOrderCancellation` that is not facilitated takes effect at `settlementEpoch + 1`. The order can still be filled at or above its limit in the current epoch's settle. Cancellations cannot be undone, and an earlier pending cancellation is kept. This is intended.
- **Pre-approval is permanent.** `preApprove` cannot be revoked; the owner stops a pre-approved order with `requestOrderCancellation`. This is intended.
- **Fee surplus goes to the protocol.** Surplus between users' limits and the batch's clearing outcome can be taken as fees by SOLVER, up to the full surplus. Users receive exactly their limit-or-better amounts and no share of price improvement is guaranteed. This is intended.
- **No ERC-1271.** Smart-contract owners must use `preApprove`. A contract that cannot make the `preApprove` call (directly or through a Generic message) cannot trade. This is intended.
- **One bad fill reverts the batch.** A single bad fill reverts the whole `settle`: a zero amount, a frozen owner, insufficient free balance, a bad receiver account, or a `NotZeroSum` batch. In delayed settlement every entry in `orders` is recorded, so a non-partially-fillable order with no fill also reverts `NotPartiallyFillable`. Only the solver's transaction fails. This is intended. It does not cover a user-initiated path that breaks the free-balance invariant in 2.2, which is in scope.

**Delayed settlement**

- **Penalty goes to the protocol.** A collateralized leg that is still unpaid when `resolveExpired` unwinds its escrow forfeits its collateral (`divUp(amount, 100)`) to `PENALTY_RECIPIENT_ACCOUNT_ID`. The counterparty receives its own escrowed amount back and no share of the penalty. This is intended.
- **Repayment risk is the signer's own.** A collateralized-order owner whose leg is unpaid at resolution loses their own collateral. This covers: no repay request made by `escrowDeadline` (and no facilitated repayment before it); insufficient free balance or their own freeze when the request is executed or resolved; other reservations; CCIP or sequencer delays for spoke-owned accounts; and deposits not yet credited. A collateralized order signed with `settlementPeriod = 0` can have its repay request made only in the settle block. This is intended.
- **A repay request extends the deadline by up to one epoch.** A repay request made by `escrowDeadline` becomes effective only at the next epoch. Until then `resolveExpired` skips the escrow, and once it is effective the request can still be executed by `executeRepay` or settled by `resolveExpired`, after the deadline. `requestRepay` does not check balance. So the collateralized owner can request just before the deadline and decide whether to fund the repayment until the first epoch after the deadline, which starts at most 24 hours after the previous epoch advance (anyone can call `advanceEpoch` then). Whenever `settlementPeriod` is shorter than the time between epochs, every non-facilitated repayment is settled after the deadline in this way. The non-collateralized counterparty's funds stay escrowed for that extra time, and it bears the price movement over it; neither party is filled outside its signed limits and the counterparty is refunded in full if the leg is not repaid. This is intended.
- **Repay requests cannot be cancelled.** A repay request's debt stays reserved until `executeRepay` or `resolveExpired` consumes it. The requester's own funds are locked until then; anyone can call `resolveExpired` from the first epoch after `escrowDeadline`, and it always consumes the request, even for a frozen or underfunded owner. This is intended.
- **Counterparty funds locked until resolution.** A non-collateralized counterparty's funds stay escrowed until `_release` or an unwind by `resolveExpired`: up to `settlementPeriod` (at most 1 day), plus the repay-request extension above, and then until someone calls `resolveExpired`. This is intended.
- `resolveExpired` **can complete the swap.** When `resolveExpired` repays the remaining legs from effective repay requests, it releases the escrow (paying both receivers and the fees) instead of unwinding it. Both parties receive their swap as if the requests had been executed with `executeRepay`. This is intended.
- **Freeze at release unwinds the swap.** If either leg owner is frozen when an escrow is released, `_release` refunds both legs to their owners and nobody is penalized. Both parties' swap is undone. This is intended.
- `filledAmount` **is not restored.** It stays unchanged after an unwind by `resolveExpired` or a freeze refund, so the unwound portion of the owner's order cannot be filled again. The `Filled` and `FeeApplied` events emitted at settle are not reversed. This is intended.
- **No fees on an unwind.** An unwind by `resolveExpired` charges no fees. This is intended.
- **A collateralized fill of 1 reverts.** Its collateral rounds up to the whole amount, leaving no debt, so `settle` reverts `ZeroDebt` and SOLVER must fill that order differently. This is intended.
- **Collateral rounds up per fill.** `divUp(amount, 100)` is applied to each pair separately, so an order split across n pairs can need up to n − 1 token units more collateral than 1% of its total. A settle that relies on exactly 1% reverts `InsufficientBalance`; only SOLVER's transaction fails, and SOLVER and the frontend account for the buffer. This is intended.
- `partiallyFillable` **constrains matching, not settlement.** It is checked at `settle` against the order's total across all its pairs in the batch. Each pair's escrow then resolves on its own, so an order matched against several counterparties can end up partly swapped when some escrows are released and others unwound. The owner receives the swap at or above their limit for the released portion and gets the rest back. This is intended.
- **Repayment does not depend on the counterparty's freeze status.** A collateralized owner must repay even if their counterparty is frozen. Freezes can be lifted before the escrow is released, and the freeze refund in `_release` applies only once both legs are paid. An owner who does not repay forfeits their collateral at resolution, even if a release would have refunded both legs. That loss is the non-repaying owner's own; this is intended.

**Turnstile and messaging**

- **Blocklisted or paused token (3.2).**
  - A deposit from a blocklisted owner, or while the token is paused, reverts the whole `dispatch`/`facilitate` call it is in. In a SOLVER batch that is every action in the batch, until SOLVER resubmits without it. No funds move.
  - A withdrawal whose release on the destination chain reverts (recipient blocklisted, token paused, or that chain's Turnstile paused) has already burned the owner's hub balance. The message stays at CCIP until the cause is cleared and anyone executes it manually. For a hub-chain asset the release runs in the same transaction, so the whole withdrawal reverts and nothing is burned or consumed.
  - If the cause is never cleared, the owner's funds stay unreleased until the admin multisig re-credits them (ADMIN `forceTransferFrom` from the zero account, together with FAST_ADMIN `blockMessage`).
  - The loss of timing is the owner's alone. This is intended.
- **Same for any failed delivery.** Every cross-chain message whose execution reverts stays at CCIP for manual execution. Nothing is recorded on the destination and nothing is undone on the source. This applies to Deposit, Withdrawal and Generic messages: a paused Depot or Turnstile, a Generic `deadline` that passes in transit, a failing target call, or a frozen account. A Generic message past its `deadline` can never execute; it carries no funds, so its sender loses only that action and its bridge fee. This is intended.
- **Messages sent with** `noExecutionAddress` **are executed only manually.** CCIP verifies such a message but does not execute it; it waits until anyone manually executes it on the destination, paying that execution's gas. Whoever submits the action chooses this flag: the owner in `dispatch`, SOLVER in `facilitate`, and any executor of someone else's effective withdrawal request. The consequence is a delay of that one message until someone executes it, borne by the action's owner; no funds are lost, and a Generic message whose `deadline` passes while it waits is covered by the item above. This is intended.
- `blockMessage` **is permanent.** It is FAST_ADMIN and takes effect immediately, without the 48h ADMIN delay. It has no undo and acts only on the Turnstile it is called on. It can be called on hashes that have not been sent yet. A wrongly blocked message is lost to its user unless ADMIN compensates them with `forceTransferFrom`. This is intended (ADMIN and FAST_ADMIN are trusted).
- **Zero-amount withdrawals refund to the caller.** A withdrawal that executes for 0 sends no message and refunds that action's `bridgeFee` to `msg.sender`, which in a `facilitate` call is SOLVER. The request is still consumed. This is intended.
- **Overpaid bridge fees are lost.** The CCIP router keeps all of `msg.value`. The payer loses any amount above the quote. This is intended.
- **Low** `messageGas` **is the payer's problem.** A `messageGas` too low for destination execution makes the delivery revert at CCIP. It is recoverable by manual execution with more gas. Only the sender's action is delayed. This is intended.
- `dependsOn` **is local.** `dependsOn` checks only the `messageStatus` of the Turnstile where the dependent action is dispatched. For a cross-chain parent it proves the parent was *sent*, not executed on the destination. An action whose `dependsOn` is a hash that never becomes `Executed` there can never be dispatched; only that signer's action is lost. `dependsOn` is not intended for withdrawal requests: a withdrawal request whose `dependsOn` never becomes satisfiable keeps its reservation until the owner calls `cancelWithdrawal`. This is intended.
- `dependsOn` **is satisfied by any recorded hash.** A parent that moved nothing, or one the owner submitted themselves instead of SOLVER, still lets SOLVER collect a fee action that depends on it. The loss is at most that user's signed fee, which they agreed to pay. This is intended.
- **Short Generic calldata.** A Generic call whose `data` is shorter than the target function's ABI lets the appended 32-byte sender suffix fill the missing trailing argument. The caller could have passed that value explicitly, and `_senderAccountId()` still reads the real suffix. No other account is affected. This is intended.
- **Facilitation is local.** The facilitated flag applies only to actions executed on the chain where `facilitate` is called. A spoke `facilitate` is a gas relay, and its Generic messages arrive on the hub as unfacilitated. This is intended.
- **Swapped contracts kill old signatures.** Signatures and pre-approvals die when a contract is swapped: every EIP-712 domain includes `verifyingContract`, and `WithdrawalAction.conductor` must equal the executing `HubWarehouseConductor`. Users must re-sign after a swap. Their old orders and withdrawal actions can no longer execute. Because message salts are action hashes in the sending Turnstile's domain, a replacement Turnstile's messages never collide with its predecessor's at the destination. This is intended.
- **Signed actions cannot be cancelled onchain.** A signed `DepositAction`, `WithdrawalAction` or `GenericAction` stays executable until its `deadline` or until it executes; no contract function invalidates the signature. The signer's protection is the `deadline` they sign, plus whatever the action itself depends on (for example, revoking the token allowance a deposit needs, or cancelling an effective onchain request so it is consumed). A signer whose action SOLVER submits before its deadline is bound by the terms they signed; this is intended.
- **Deposit** `to` **is the user's choice.** A deposit's `toChainId`/`to` can name any account. Depositing to an account the depositor does not control loses only the depositor's funds. This is intended.

**AddressFreezeList**

- **Freezes cover every chain.** A freeze is keyed by address and applies to that address's ledger accounts under every chainId. Spoke Turnstiles do not check it. A contract at the same address on another chain, possibly controlled by someone else, is frozen too, and its owner cannot move its ledger funds until it is unfrozen. This is intended.
- **Frozen addresses can still receive.** Their ledger balance cannot leave except through ADMIN `forceTransferFrom`. This is intended.
- **A frozen owner's request cannot be executed.** `executeTransfer`, `executeWithdrawal` and `executeRepay` revert at the Depot freeze check, so the reservation stays. The owner can still cancel a withdrawal or transfer request, because `release` has no freeze check. A frozen owner's repay request is consumed by `resolveExpired` after the deadline, leaving the leg unpaid. This is intended.
- **The executor of a withdrawal request picks its gas and execution mode.** Anyone executing an effective withdrawal chooses `messageGas`, `bridgeFee` and `noExecutionAddress` within the peer's bounds. Too little gas, or `noExecutionAddress` set, only delays that release until someone executes it manually at CCIP. The owner bears that delay and loses no funds. This is intended.
- **Frozen depositor.** If a deposit's sender is frozen when the message reaches the hub, `receiveDeposit` mints the full amount to the sender's own account instead of `to`, and pays no facilitation fee. The intended recipient and the fee receiver receive nothing. This is intended.

### 6.2 Known Issues (will not be fixed)

**Delayed settlement — a pause spanning an escrow deadline forfeits collateral**

- **Root cause.** `escrowDeadline` is wall-clock time, and `Depot.advanceEpoch` and time both keep running during a pause.
  - While the Depot is paused, `requestRepay` reverts (`Depot.reserve` is `whenNotPaused`), and so do `executeRepay` and `resolveExpired` (`Depot.release` and `Depot.transferFrom` are `whenNotPaused`).
  - While the hub Turnstile is paused, or the owner's spoke Turnstile is paused, a spoke-owned account cannot deliver `requestRepay` through a Generic message.
  - If the pause lasts past `escrowDeadline` and the owner has no repay request by then, `requestRepay` reverts `SettlementPeriodOver` after unpause, as does a facilitated `executeRepay` with no request. `resolveExpired` then sends the collateralized leg's collateral to `PENALTY_RECIPIENT_ACCOUNT_ID`. A repay request made before the pause is still executed or settled after unpause, so it is not affected.
- **Reach.** Every open escrow with a collateralized leg that has no repay request and whose deadline falls inside a pause of the Depot, of the hub Turnstile (spoke-owned owners), or of the owner's spoke Turnstile.
- **Consequence.** The collateralized owner loses up to their collateral, 1% of the leg amount (`divUp(amount, 100)`) per escrow. The counterparty is refunded in full. No other user or the protocol loses funds.
- Known; will not be fixed.

---

## 7. Build, Test & PoC Setup

**Build**

```
forge build
```

**Run the test suite**

```
forge test
```

At this commit: 670 tests in 19 suites. Without `ETH_RPC`, 667 pass and the 3 fork tests skip. There are no tests for the deploy scripts. The suite includes unit tests (`test/unit/`), integration tests (`test/integration/`), an invariant test (`test/invariant/ReservationInvariant.t.sol`) and two fork test files.

**Fork tests / environment variables.** `test/fork/CCIPFinality.t.sol` and `test/fork/CCIPManualExecution.t.sol` fork Ethereum mainnet; both skip when `ETH_RPC` is unset. `CCIPManualExecution` manually executes a message sent with `noExecutionAddress` through the live Ethereum OffRamp. RPC aliases in `foundry.toml`: `eth`, `rh`, `arb`, read from the env vars `ETH_RPC`, `RH_RPC`, `ARB_RPC` (set in `.env`).

**Integer overflow.** Solidity 0.8 checked arithmetic. The one `unchecked` block is `++settlementEpoch`.

**Where to put a PoC.** Use `test/integration/PoC.t.sol` and inherit `SharedSetup`. It simulates all three chains in one EVM by switching `vm.chainId`:

- the hub (chainId 1) has the AccessManager, Depot, AddressFreezeList, Turnstile, CCIPMessagingAdapter, all four conductors, and USDC/USDG mocks;
- the spokes are Robinhood (4663) and Arbitrum (42161), each with its own AccessManager, Turnstile, adapter and USDG mock;
- every Turnstile shares one `VAULT` address, which has approved them;
- the CCIP router is mocked (fee 0, `ccipSend` returns 0);
- `setUp` deploys through `TransitDeployLib` in the same order as the scripts (hub, each spoke with its hand-off, then the hub's peering and hand-off), so roles and routes are wired as listed in 4.1 and 4.2;
- differences from production: every peer's `messageGasLimit` is 1,000,000; `requestedFinality` is 15 blocks as in production, but the mocked router ignores it;
- `_adminCall` schedules, warps 48h and executes as ADMIN_MULTISIG;
- logs are recorded from `setUp` (`vm.recordLogs()`).

```solidity
// SPDX-License-Identifier: BUSL-1.1
pragma solidity 0.8.37;

import { SharedSetup } from "test/integration/SharedSetup.sol";
import { ITurnstile } from "src/interfaces/ITurnstile.sol";

contract PoC is SharedSetup {
    function test_PoC() public {
        // Accounts and keys: (address alice, uint256 alicePk) = makeAddrAndKey("alice");
        // _deposit(user, chainId, token, toChainId, amount)  deposit on a chain (dispatch); call _relayMessages() after
        // _relayMessages()                                   deliver every MessageSent since the last call (drains the log buffer)
        // _receiveFromSpoke(spokeChainId, actionType, body)  deliver a crafted message from a spoke to the hub
        // _facilitate(chainId, actionType, data, signature)  SOLVER facilitate of one action
        // _dispatchOne(turnstile, actionType, data)          dispatch one action as the current prank
        // _advanceEpoch()                                    warp 24h and call depot.advanceEpoch()
        // _sign(privateKey, digest)                          65-byte r,s,v signature
        // _adminCall(accessManager, target, data)            schedule + wait 48h + execute as ADMIN
        // _account(chainId, addr), _hubAccount(addr), _asset(chainId), _balance(accountChainId, addr, assetChainId)
        // _token(chainId), _turnstile(chainId)               per-chain USDG mock (use usdc directly for hub USDC) and Turnstile
        // _deploySpokeTurnstile(chainId, token)              replacement spoke (AccessManager, Turnstile, adapter) over an existing
        //                                                    token; re-peer the hub with _adminCall(accessManager,
        //                                                    address(messagingAdapter), setPeer...) before relaying
        // Contracts: depot, turnstile, hubWarehouseConductor, userConductor, spotSwapConductor,
        //            delayedSettlementSwapConductor, addressFreezeList, messagingAdapter, spokeTurnstile[chainId], usdc, usdg
        // Actors: SOLVER_ADDRESS, PAUSER_ADDRESS, ADMIN_MULTISIG, PREDICATE_FREEZE_MANAGER, VAULT
    }
}
```

Run it with `forge test --mt test_PoC -vvvv`. Before calling hub contracts after a spoke step, set `vm.chainId(HUB_CHAIN_ID)`; `_relayMessages()` restores the caller's chainId. For order and escrow setup, see `test/integration/SpotSwapHappyPaths.t.sol` and `DelayedSettlementHappyPaths.t.sol`.
