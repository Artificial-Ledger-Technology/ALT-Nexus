# Phase 1: Core Bridge Contracts — Code Review & Kanban Tasks

> **Timeline**: Weeks 3–8  
> **Priority**: Critical — core bridge functionality  
> **Tech Stack**: Rust, CosmWasm 2.0, Solidity 0.8.24+, Foundry  
> **Dependencies**: Phase 0 (complete)

---

## Overview

This phase implements the smart contracts that power every cross-chain token transfer. Tasks are ordered by dependency — shared types first, then Cosmos contracts, then EVM contracts, then integration tests.

---

## Task Breakdown

---

### P1-CORE-001: Define Shared Types & Interfaces

**Title**: Create `alt-nexus-types` Rust Package with Bridge Message Types

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 4 |
| Dependencies | Phase 0 complete |
| Labels | `contracts`, `rust`, `types`, `phase-1` |

**Description**:  
Define all shared message types, packet structures, error types, and constants used across CosmWasm contracts. This package is the dependency for all other contract crates.

**Acceptance Criteria**:
- [ ] `BridgePacket` struct with version, packet type, chain IDs, sender, recipient, token, amount, nonce
- [ ] `PacketType` enum: `LockAndMint`, `BurnAndUnlock`, `GuardianAttestation`, `ConfigUpdate`
- [ ] `AssetInfo` enum: native denom or CW20 contract address
- [ ] `ChainId` type with validation
- [ ] `DepositStatus` enum: `Pending`, `Completed`, `Refunded`, `Failed`
- [ ] `ContractError` enum with all bridge-specific error variants
- [ ] Serde serialization/deserialization for all types
- [ ] JSON schema generation via `cosmwasm-schema`
- [ ] Complete documentation on all public types

**Files**:
```
contracts/cosmwasm/packages/alt-nexus-types/src/lib.rs
contracts/cosmwasm/packages/alt-nexus-types/src/packet.rs
contracts/cosmwasm/packages/alt-nexus-types/src/asset.rs
contracts/cosmwasm/packages/alt-nexus-types/src/error.rs
contracts/cosmwasm/packages/alt-nexus-types/src/chain.rs
contracts/cosmwasm/packages/alt-nexus-types/src/config.rs
```

---

### P1-CORE-002: Implement bridge-core Contract — Initialization & Config

**Title**: Create Bridge Core Contract with Instantiate and Config Management

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 6 |
| Dependencies | P1-CORE-001 |
| Labels | `contracts`, `cosmwasm`, `bridge-core`, `phase-1` |

**Description**:  
Implement the `bridge-core` CosmWasm contract with `instantiate`, `execute` (config updates, pause/unpause), and `query` handlers. This is the foundation for all bridge operations.

**Acceptance Criteria**:
- [ ] `InstantiateMsg` sets admin, guardian_contract, token_factory, rate_limiter addresses
- [ ] `Config` state stored and queryable
- [ ] `UpdateConfig` execute message with admin-only access control
- [ ] `Pause` / `Unpause` execute messages with multi-sig check
- [ ] `QueryConfig` returns current configuration
- [ ] All state stored via `cw-storage-plus` `Item` and `Map`
- [ ] Unit tests for instantiation, config update, and pause/unpause
- [ ] Contract compiles to WASM and passes `cosmwasm-check`

**Files**:
```
contracts/cosmwasm/bridge-core/src/contract.rs
contracts/cosmwasm/bridge-core/src/msg.rs
contracts/cosmwasm/bridge-core/src/state.rs
contracts/cosmwasm/bridge-core/src/error.rs
contracts/cosmwasm/bridge-core/src/lib.rs
```

---

### P1-CORE-003: Implement bridge-core — Lock & Unlock Operations

**Title**: Add Lock Tokens and Unlock Tokens Operations to Bridge Core

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 10 |
| Dependencies | P1-CORE-002 |
| Labels | `contracts`, `cosmwasm`, `bridge-core`, `phase-1` |

**Description**:  
Implement the core `lock_tokens` and `unlock_tokens` functions. `lock_tokens` accepts native tokens or CW20 tokens and creates a locked deposit record. `unlock_tokens` verifies guardian attestations and releases locked tokens.

**Acceptance Criteria**:
- [ ] `LockTokens` execute message accepts native tokens (via `info.funds`) and CW20 (via `Receive` hook)
- [ ] Lock operation creates a `LockedDeposit` record with unique nonce
- [ ] Lock operation emits events: `token_locked`, `bridge_transfer_initiated`
- [ ] Lock operation checks rate limiter before proceeding
- [ ] `UnlockTokens` execute message verifies guardian attestation before releasing
- [ ] Unlock operation checks nonce hasn't been processed (replay protection)
- [ ] Unlock operation updates deposit status to `Completed`
- [ ] Both operations respect circuit breaker (pause state)
- [ ] Unit tests for lock, unlock, duplicate nonce rejection, paused state, rate limit exceeded
- [ ] Fuzz tests for lock amount boundaries

**Files**:
```
contracts/cosmwasm/bridge-core/src/execute/lock.rs
contracts/cosmwasm/bridge-core/src/execute/unlock.rs
contracts/cosmwasm/bridge-core/src/execute/mod.rs
```

---

### P1-CORE-004: Implement bridge-core — IBC Handlers

**Title**: Add IBC Channel and Packet Handlers to Bridge Core

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 12 |
| Dependencies | P1-CORE-003 |
| Labels | `contracts`, `cosmwasm`, `ibc`, `bridge-core`, `phase-1` |

**Description**:  
Implement the IBC entry points for the bridge-core contract: channel open/close, packet receive, packet acknowledgment, and packet timeout. This enables native IBC transfers between Cosmos chains.

**Acceptance Criteria**:
- [ ] `ibc_channel_open` validates channel version and ordering
- [ ] `ibc_channel_close` handles graceful channel closure
- [ ] `ibc_packet_receive` deserializes `BridgePacket` and processes `LockAndMint` / `BurnAndUnlock`
- [ ] `ibc_packet_ack` updates deposit status on successful delivery
- [ ] `ibc_packet_timeout` refunds locked tokens to the sender
- [ ] All IBC handlers emit appropriate events for relayer tracking
- [ ] Packet version validation (reject unknown versions)
- [ ] Unit tests for all IBC handler paths (success, error, timeout)
- [ ] Integration tests with `cw-multi-test` IBC testing utilities

**Files**:
```
contracts/cosmwasm/bridge-core/src/ibc.rs
contracts/cosmwasm/bridge-core/src/ibc/channel.rs
contracts/cosmwasm/bridge-core/src/ibc/packet.rs
```

---

### P1-CORE-005: Implement token-factory Contract

**Title**: Create Token Factory Contract for Wrapped Token Management

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 8 |
| Dependencies | P1-CORE-001 |
| Labels | `contracts`, `cosmwasm`, `token-factory`, `phase-1` |

**Description**:  
Implement the CosmWasm contract that manages wrapped token creation, minting, and burning. Only the bridge-core contract can mint/burn.

**Acceptance Criteria**:
- [ ] `RegisterToken` creates a new wrapped token denomination
- [ ] Token metadata stored (original chain, original address, decimals)
- [ ] `Mint` creates wrapped tokens — only callable by bridge-core
- [ ] `Burn` destroys wrapped tokens — callable by public (initiates withdrawal)
- [ ] Burn operation sends message to bridge-core to initiate cross-chain unlock
- [ ] `QueryTokenInfo` returns metadata for any registered wrapped token
- [ ] `QueryAllTokens` returns list of all registered wrapped tokens
- [ ] Access control: only admin can register, only bridge-core can mint
- [ ] Unit tests for register, mint, burn, unauthorized access
- [ ] Token denomination follows convention: `alt-nexus/{chain_id}/{address}`

**Files**:
```
contracts/cosmwasm/token-factory/src/contract.rs
contracts/cosmwasm/token-factory/src/msg.rs
contracts/cosmwasm/token-factory/src/state.rs
contracts/cosmwasm/token-factory/src/error.rs
contracts/cosmwasm/token-factory/src/lib.rs
```

---

### P1-CORE-006: Implement guardian Contract

**Title**: Create Guardian Set Management Contract

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 10 |
| Dependencies | P1-CORE-001 |
| Labels | `contracts`, `cosmwasm`, `guardian`, `security`, `phase-1` |

**Description**:  
Implement the CosmWasm contract managing the guardian/validator set that attests to cross-chain events for non-IBC chains (EVM bridges). Implements threshold signature verification.

**Acceptance Criteria**:
- [ ] `InstantiateMsg` sets initial guardian set with addresses and stakes
- [ ] `SubmitAttestation` allows guardians to submit signed attestations for cross-chain events
- [ ] Attestations tracked per event hash — quorum counting
- [ ] `VerifyAttestation` checks if quorum (e.g., 2/3 + 1) is reached
- [ ] `UpdateGuardianSet` rotates guardian set — governance-only, timelocked
- [ ] `SlashGuardian` penalizes a misbehaving guardian — governance-only
- [ ] Guardian set index incremented on each rotation
- [ ] Stale attestations from old guardian sets rejected
- [ ] Unit tests for submit, verify, quorum, rotation, slash
- [ ] Fuzz tests for signature verification edge cases

**Files**:
```
contracts/cosmwasm/guardian/src/contract.rs
contracts/cosmwasm/guardian/src/msg.rs
contracts/cosmwasm/guardian/src/state.rs
contracts/cosmwasm/guardian/src/error.rs
contracts/cosmwasm/guardian/src/lib.rs
```

---

### P1-CORE-007: Implement rate-limiter Contract

**Title**: Create Rate Limiting Contract with Sliding Window Algorithm

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 6 |
| Dependencies | P1-CORE-001 |
| Labels | `contracts`, `cosmwasm`, `rate-limiter`, `security`, `phase-1` |

**Description**:  
Implement a sliding window rate limiter that enforces per-token, per-chain volume caps. The bridge-core contract calls this before processing any transfer.

**Acceptance Criteria**:
- [ ] `CheckRateLimit` verifies a transfer against current rolling window usage
- [ ] Sliding window algorithm: 24-hour rolling window with configurable duration
- [ ] Per-token limits: each token has its own volume cap
- [ ] Per-chain limits: each destination chain has its own cap
- [ ] Global cap: total bridge volume across all tokens and chains
- [ ] `UpdateLimits` modifiable by governance — timelocked
- [ ] `QueryUsage` returns current usage vs. limits for any token/chain
- [ ] `ResetUsage` emergency override — multi-sig only
- [ ] Unit tests for normal flow, exceed limit, window rotation, boundary cases
- [ ] Fuzz tests for rapid sequential transfers at boundary

**Files**:
```
contracts/cosmwasm/rate-limiter/src/contract.rs
contracts/cosmwasm/rate-limiter/src/msg.rs
contracts/cosmwasm/rate-limiter/src/state.rs
contracts/cosmwasm/rate-limiter/src/error.rs
contracts/cosmwasm/rate-limiter/src/lib.rs
contracts/cosmwasm/rate-limiter/src/window.rs
```

---

### P1-CORE-008: Implement BridgeVault.sol

**Title**: Create EVM Bridge Vault Contract for Token Locking/Unlocking

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 10 |
| Dependencies | P1-CORE-001 |
| Labels | `contracts`, `solidity`, `evm`, `phase-1` |

**Description**:  
Implement the core Solidity contract that locks user tokens on the source EVM chain and releases them upon verified cross-chain withdrawal.

**Acceptance Criteria**:
- [ ] `deposit()` locks ERC-20 tokens and emits `TokenDeposited` event
- [ ] `deposit()` supports native ETH deposits (wrapped internally)
- [ ] `withdraw()` releases locked tokens upon guardian-verified proof
- [ ] Nonce-based replay protection (each withdrawal has a unique nonce)
- [ ] EIP-712 domain separator for chain-specific signature verification
- [ ] ReentrancyGuard on all state-mutating functions
- [ ] Pausable: `pause()` / `unpause()` by multi-sig admin
- [ ] `emergencyWithdraw()` timelocked (72h) for admin recovery
- [ ] Events: `TokenDeposited`, `TokenWithdrawn`, `BridgePaused`, `BridgeUnpaused`
- [ ] Unit tests: deposit, withdraw, replay, reentrancy, pause, access control
- [ ] Fuzz tests: deposit/withdraw amounts, edge cases
- [ ] Gas < 200K for deposit, < 250K for withdraw

**Files**:
```
contracts/evm/src/BridgeVault.sol
contracts/evm/test/BridgeVault.t.sol
```

---

### P1-CORE-009: Implement TokenFactory.sol & BridgeToken.sol

**Title**: Create EVM Token Factory for Wrapped Token Deployment and Minting

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 8 |
| Dependencies | P1-CORE-008 |
| Labels | `contracts`, `solidity`, `evm`, `phase-1` |

**Description**:  
Implement the Solidity `TokenFactory` that deploys new wrapped ERC-20 tokens and the `BridgeToken` template contract. Only the bridge vault can trigger minting.

**Acceptance Criteria**:
- [ ] `TokenFactory.deployWrappedToken()` deploys a new `BridgeToken` using CREATE2 (deterministic address)
- [ ] `TokenFactory.mint()` mints wrapped tokens — only callable by BridgeVault
- [ ] `TokenFactory.burn()` burns wrapped tokens — callable by token holder
- [ ] `BridgeToken` extends `ERC20Burnable` + `ERC20Permit` (EIP-2612)
- [ ] `BridgeToken` stores original chain ID and source token address
- [ ] Token registry mapping: `sourceChainId + sourceTokenAddress → wrappedTokenAddress`
- [ ] Events: `WrappedTokenDeployed`, `TokensMinted`, `TokensBurned`
- [ ] Unit tests: deploy, mint, burn, access control, deterministic address
- [ ] Gas < 150K for mint, < 100K for burn

**Files**:
```
contracts/evm/src/TokenFactory.sol
contracts/evm/src/BridgeToken.sol
contracts/evm/test/TokenFactory.t.sol
```

---

### P1-CORE-010: Implement Guardian.sol & RateLimiter.sol

**Title**: Create EVM Guardian Verification and Rate Limiting Contracts

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 8 |
| Dependencies | P1-CORE-008 |
| Labels | `contracts`, `solidity`, `evm`, `security`, `phase-1` |

**Description**:  
Implement the Solidity contracts for on-chain guardian signature verification and EVM-side rate limiting.

**Acceptance Criteria**:
- [ ] `Guardian.verifyAttestation()` verifies t-of-n threshold signatures using ECDSA recovery
- [ ] Guardian set stored on-chain with addresses and index
- [ ] `Guardian.updateGuardianSet()` governance-only, timelocked rotation
- [ ] `Guardian.revokeGuardian()` emergency removal
- [ ] `RateLimiter` library with sliding window implementation
- [ ] Per-token, per-chain volume caps matching the CosmWasm implementation
- [ ] Events: `GuardianSetUpdated`, `RateLimitExceeded`
- [ ] Unit tests: verify, threshold, rotation, revocation, rate limiting
- [ ] Fuzz tests: signature verification with various counts and orderings

**Files**:
```
contracts/evm/src/Guardian.sol
contracts/evm/src/libraries/RateLimiter.sol
contracts/evm/test/Guardian.t.sol
contracts/evm/test/RateLimiter.t.sol
```

---

### P1-CORE-011: Cross-Contract Integration Tests

**Title**: End-to-End Integration Tests for Full Bridge Flows

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 12 |
| Dependencies | P1-CORE-002 through P1-CORE-010 |
| Labels | `testing`, `integration`, `phase-1` |

**Description**:  
Write comprehensive integration tests that validate the full bridge flow across multiple contracts. Uses `cw-multi-test` for CosmWasm and multi-contract Forge tests for EVM.

**Acceptance Criteria**:
- [ ] **CosmWasm Integration**: Full lock → mint flow across bridge-core + token-factory + rate-limiter + guardian
- [ ] **CosmWasm Integration**: Full burn → unlock flow
- [ ] **CosmWasm Integration**: IBC packet receive → mint flow
- [ ] **CosmWasm Integration**: IBC packet timeout → refund flow
- [ ] **CosmWasm Integration**: Rate limit exceeded → rejection flow
- [ ] **CosmWasm Integration**: Guardian quorum not met → rejection flow
- [ ] **EVM Integration**: Deposit → vault balance increased → event emitted
- [ ] **EVM Integration**: Withdraw with valid guardian signatures → tokens released
- [ ] **EVM Integration**: Withdraw with insufficient signatures → reverted
- [ ] **EVM Integration**: Rate limit exceeded → reverted
- [ ] **Invariant Test**: Total locked == Total wrapped supply (both sides)
- [ ] All integration tests pass in CI

**Files**:
```
contracts/cosmwasm/bridge-core/tests/integration.rs
contracts/evm/test/Integration.t.sol
contracts/evm/test/invariants/BridgeInvariant.t.sol
```

---

### P1-CORE-012: Documentation & Gas Optimization Report

**Title**: NatSpec/Rustdoc Documentation and Gas Optimization Review

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 4 |
| Dependencies | P1-CORE-002 through P1-CORE-010 |
| Labels | `documentation`, `gas-optimization`, `phase-1` |

**Description**:  
Ensure all public functions have complete NatSpec (Solidity) and Rustdoc (Rust) documentation. Generate a gas report for EVM contracts and optimize any operations exceeding targets.

**Acceptance Criteria**:
- [ ] All public Solidity functions have `@notice`, `@param`, `@return` NatSpec
- [ ] All public Rust functions have `///` documentation with examples
- [ ] `forge test --gas-report` generated and reviewed
- [ ] No single operation exceeds gas targets (deposit: 200K, withdraw: 250K, mint: 150K)
- [ ] Gas optimization applied where needed (calldata optimization, storage packing)
- [ ] Architecture Decision Records (ADRs) written for key design choices

**Files**:
```
docs/gas-report.md
docs/adr/ADR-001-lock-mint-mechanism.md
docs/adr/ADR-002-guardian-threshold.md
docs/adr/ADR-003-rate-limiting-algorithm.md
```

---

## Summary

| Task ID | Title | Priority | Est. Hours | Status |
|---------|-------|----------|-----------|--------|
| P1-CORE-001 | Shared Types & Interfaces | P0 | 4 | To Do |
| P1-CORE-002 | bridge-core Init & Config | P0 | 6 | To Do |
| P1-CORE-003 | bridge-core Lock & Unlock | P0 | 10 | To Do |
| P1-CORE-004 | bridge-core IBC Handlers | P0 | 12 | To Do |
| P1-CORE-005 | token-factory Contract | P0 | 8 | To Do |
| P1-CORE-006 | guardian Contract | P0 | 10 | To Do |
| P1-CORE-007 | rate-limiter Contract | P0 | 6 | To Do |
| P1-CORE-008 | BridgeVault.sol | P0 | 10 | To Do |
| P1-CORE-009 | TokenFactory.sol & BridgeToken.sol | P0 | 8 | To Do |
| P1-CORE-010 | Guardian.sol & RateLimiter.sol | P0 | 8 | To Do |
| P1-CORE-011 | Integration Tests | P0 | 12 | To Do |
| P1-CORE-012 | Documentation & Gas Report | P1 | 4 | To Do |
| **Total** | | | **98** | |
