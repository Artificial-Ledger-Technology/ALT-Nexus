# Phase 1: Core Bridge Contracts

> **Timeline**: Weeks 3–8  
> **Priority**: Critical — all bridge functionality depends on this  
> **Status**: Not Started  
> **Dependencies**: Phase 0 (complete)

---

## Table of Contents

1. [Phase Objectives](#1-phase-objectives)
2. [Architecture: Bridge Contract System](#2-architecture-bridge-contract-system)
3. [CosmWasm Contracts (Rust)](#3-cosmwasm-contracts-rust)
4. [EVM Contracts (Solidity)](#4-evm-contracts-solidity)
5. [IBC Packet Protocol](#5-ibc-packet-protocol)
6. [Token Standards & Wrapping](#6-token-standards--wrapping)
7. [Security Mechanisms](#7-security-mechanisms)
8. [Testing Strategy](#8-testing-strategy)
9. [Deliverables Checklist](#9-deliverables-checklist)
10. [Exit Criteria](#10-exit-criteria)

---

## 1. Phase Objectives

Implement the core smart contract logic that powers the ALT-Nexus bridge. This is the most critical phase — every token transfer, lock, mint, burn, and unlock operation is defined here.

- **CosmWasm side**: Bridge core contract, token factory, guardian set manager, rate limiter
- **EVM side**: BridgeVault (lock/unlock), TokenFactory (mint/burn wrapped tokens), Guardian validator
- **Shared**: IBC packet encoding/decoding, message types, error handling

---

## 2. Architecture: Bridge Contract System

```
┌─────────────── Cosmos Side (CosmWasm) ──────────────────┐
│                                                          │
│  ┌──────────────┐    ┌──────────────┐    ┌───────────┐  │
│  │ bridge-core  │───►│ token-factory│    │ rate-     │  │
│  │              │    │              │    │ limiter   │  │
│  │ - lock()     │    │ - mint()     │    │           │  │
│  │ - unlock()   │    │ - burn()     │    │ - check() │  │
│  │ - ibc_recv() │    │ - register() │    │ - update()│  │
│  └──────┬───────┘    └──────────────┘    └───────────┘  │
│         │                                                │
│         │            ┌──────────────┐                    │
│         └───────────►│ guardian     │                    │
│                      │              │                    │
│         IBC Packets  │ - verify()   │                    │
│                      │ - rotate()   │                    │
│                      │ - slash()    │                    │
│                      └──────────────┘                    │
└──────────────────────────────────────────────────────────┘
                          │
                    IBC v2 / Guardian
                    Attestations
                          │
┌─────────────── EVM Side (Solidity) ──────────────────────┐
│                                                           │
│  ┌──────────────┐    ┌──────────────┐    ┌────────────┐  │
│  │ BridgeVault  │    │ TokenFactory │    │ Guardian   │  │
│  │              │    │              │    │            │  │
│  │ - deposit()  │    │ - mint()     │    │ - verify() │  │
│  │ - withdraw() │    │ - burn()     │    │ - update() │  │
│  │ - pause()    │    │ - register() │    │ - slash()  │  │
│  └──────────────┘    └──────────────┘    └────────────┘  │
│                                                           │
│  ┌──────────────┐    ┌──────────────┐                    │
│  │ RateLimiter  │    │ BridgeToken  │                    │
│  │ (library)    │    │ (ERC-20)     │                    │
│  └──────────────┘    └──────────────┘                    │
└───────────────────────────────────────────────────────────┘
```

---

## 3. CosmWasm Contracts (Rust)

### 3.1 bridge-core

The central contract that handles all cross-chain transfer operations.

**Key Functions**:

| Function | Description | Access |
|----------|-------------|--------|
| `lock_tokens()` | Lock native tokens for cross-chain transfer | Public |
| `unlock_tokens()` | Release locked tokens upon valid proof | Guardian-verified |
| `ibc_packet_receive()` | Handle incoming IBC packets from other Cosmos chains | IBC module |
| `ibc_packet_ack()` | Handle acknowledgments for sent packets | IBC module |
| `ibc_packet_timeout()` | Handle packet timeouts (refund locked tokens) | IBC module |
| `update_config()` | Update bridge configuration | Admin (timelocked) |
| `pause()` / `unpause()` | Emergency circuit breaker | Multi-sig admin |

**State**:
```rust
pub struct Config {
    pub admin: Addr,
    pub guardian_contract: Addr,
    pub token_factory: Addr,
    pub rate_limiter: Addr,
    pub paused: bool,
    pub nonce: u64,
}

pub struct LockedDeposit {
    pub sender: Addr,
    pub token: AssetInfo,
    pub amount: Uint128,
    pub destination_chain: ChainId,
    pub destination_address: String,
    pub nonce: u64,
    pub timestamp: u64,
    pub status: DepositStatus,
}
```

### 3.2 token-factory

Manages the creation and lifecycle of wrapped tokens on the Cosmos side.

**Key Functions**:

| Function | Description | Access |
|----------|-------------|--------|
| `register_token()` | Register a new wrapped token for a foreign chain asset | Admin |
| `mint()` | Mint wrapped tokens upon verified bridge deposit | Bridge-core only |
| `burn()` | Burn wrapped tokens to initiate cross-chain withdrawal | Public |
| `query_token_info()` | Query wrapped token metadata | Public |

### 3.3 guardian

Manages the validator/guardian set that attests to cross-chain events for non-IBC chains.

**Key Functions**:

| Function | Description | Access |
|----------|-------------|--------|
| `submit_attestation()` | Submit an attestation for a cross-chain event | Guardians |
| `verify_attestation()` | Verify that sufficient guardians have attested | Internal |
| `update_guardian_set()` | Rotate the guardian set (add/remove guardians) | Governance |
| `slash_guardian()` | Penalize a misbehaving guardian | Governance |
| `query_guardian_set()` | Query current guardian set and their stakes | Public |

### 3.4 rate-limiter

Enforces per-chain, per-token volume limits to prevent catastrophic bridge drains.

**Key Functions**:

| Function | Description | Access |
|----------|-------------|--------|
| `check_rate_limit()` | Verify a transfer doesn't exceed volume caps | Bridge-core |
| `update_limits()` | Update rate limit parameters | Governance |
| `query_usage()` | Query current usage against limits | Public |

**Rate Limiting Algorithm**:
- Sliding window (e.g., 24-hour rolling window)
- Per-token-per-chain caps
- Configurable via on-chain governance
- Emergency override by multi-sig

---

## 4. EVM Contracts (Solidity)

### 4.1 BridgeVault.sol

The primary EVM-side contract that holds locked tokens.

```solidity
// Core interface
interface IBridgeVault {
    function deposit(
        address token,
        uint256 amount,
        uint256 destinationChainId,
        bytes calldata destinationAddress
    ) external payable;

    function withdraw(
        address token,
        uint256 amount,
        address recipient,
        bytes calldata proof
    ) external;

    function pause() external;
    function unpause() external;
}
```

**Security Features**:
- ReentrancyGuard (OpenZeppelin)
- Pausable (emergency circuit breaker)
- Access control (multi-sig admin)
- Nonce-based replay protection
- Domain separator (EIP-712) for chain-specific signatures

### 4.2 TokenFactory.sol

Creates and manages wrapped ERC-20 tokens representing cross-chain assets.

```solidity
interface ITokenFactory {
    function deployWrappedToken(
        string calldata name,
        string calldata symbol,
        uint8 decimals,
        uint256 sourceChainId,
        bytes calldata sourceTokenAddress
    ) external returns (address);

    function mint(address wrappedToken, address to, uint256 amount) external;
    function burn(address wrappedToken, address from, uint256 amount) external;
}
```

### 4.3 Guardian.sol

On-chain guardian set verification for the EVM side.

```solidity
interface IGuardian {
    function verifyAttestation(
        bytes32 messageHash,
        bytes[] calldata signatures,
        uint256 quorumThreshold
    ) external view returns (bool);

    function updateGuardianSet(
        address[] calldata newGuardians,
        uint256 newQuorum
    ) external;
}
```

### 4.4 BridgeToken.sol

Minimal ERC-20 implementation for wrapped tokens.

```solidity
// Extends OpenZeppelin ERC20Burnable + ERC20Permit
// Only the TokenFactory can mint/burn
// Includes permit (EIP-2612) for gasless approvals
```

---

## 5. IBC Packet Protocol

### Packet Structure

```rust
#[derive(Serialize, Deserialize, Clone, Debug, PartialEq, JsonSchema)]
pub struct BridgePacket {
    pub version: u8,                    // Protocol version
    pub packet_type: PacketType,        // Lock, Unlock, Mint, Burn
    pub source_chain: ChainId,
    pub destination_chain: ChainId,
    pub sender: String,
    pub recipient: String,
    pub token: TokenInfo,
    pub amount: Uint128,
    pub nonce: u64,
    pub timestamp: u64,
    pub metadata: Option<Binary>,       // Extensible metadata
}

#[derive(Serialize, Deserialize, Clone, Debug, PartialEq, JsonSchema)]
pub enum PacketType {
    LockAndMint,
    BurnAndUnlock,
    GuardianAttestation,
    ConfigUpdate,
}
```

### Packet Flow

1. **LockAndMint**: Source chain locks tokens → packet sent → destination chain mints wrapped tokens
2. **BurnAndUnlock**: Source chain burns wrapped tokens → packet sent → destination chain unlocks original tokens
3. **Timeout/Failure**: If packet times out, locked tokens are refunded on the source chain

---

## 6. Token Standards & Wrapping

### Token Denomination Convention

```
alt-nexus/{source_chain_id}/{token_contract_address}
```

Examples:
- `alt-nexus/1/0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` (USDC from Ethereum)
- `alt-nexus/osmosis-1/uosmo` (OSMO from Osmosis)

### Token Metadata Registry

Each wrapped token stores:
- Original chain ID
- Original contract address (or denom for Cosmos native)
- Decimal precision mapping
- Bridge contract that controls minting

---

## 7. Security Mechanisms

### 7.1 Nonce & Replay Protection

- Every bridge operation increments a chain-specific nonce
- All messages include the nonce + chain ID in the signed payload
- Processed nonces are stored on-chain and rejected if replayed

### 7.2 Circuit Breaker

```rust
pub fn check_circuit_breaker(deps: Deps) -> Result<(), ContractError> {
    let config = CONFIG.load(deps.storage)?;
    if config.paused {
        return Err(ContractError::BridgePaused {});
    }
    Ok(())
}
```

### 7.3 Transfer Caps

- Per-transaction maximum
- Per-token 24-hour rolling volume cap
- Global bridge volume cap
- All configurable via governance

### 7.4 Invariant: Total Supply Conservation

**Critical Invariant**: For every token pair, the sum of locked tokens on the source chain MUST equal the total supply of wrapped tokens on the destination chain.

```
∀ token T:
  locked_amount(source_chain, T) == wrapped_total_supply(dest_chain, T)
```

This invariant is enforced by:
1. Atomic lock-then-mint / burn-then-unlock operations
2. IBC packet acknowledgments (mint only after lock is confirmed)
3. On-chain proof-of-reserves queries

---

## 8. Testing Strategy

### Unit Tests

| Contract | Test Suite | Coverage Target |
|----------|-----------|----------------|
| bridge-core | Lock, unlock, IBC receive, timeout, pause, config | >95% |
| token-factory | Register, mint, burn, query | >95% |
| guardian | Submit, verify, rotate, slash | >95% |
| rate-limiter | Check, update, sliding window | >95% |
| BridgeVault.sol | Deposit, withdraw, pause, access control | >95% |
| TokenFactory.sol | Deploy, mint, burn | >95% |
| Guardian.sol | Verify, update, quorum | >95% |

### Integration Tests (cw-multi-test / Forge)

| Test Scenario | Description |
|--------------|-------------|
| Full lock-and-mint flow | Lock on bridge-core → mint on token-factory |
| Full burn-and-unlock flow | Burn on token-factory → unlock on bridge-core |
| Rate limit enforcement | Verify transfers are rejected when limits exceeded |
| Guardian quorum | Verify attestation requires minimum guardian count |
| Circuit breaker | Verify all operations fail when bridge is paused |
| IBC timeout refund | Verify tokens are refunded on IBC packet timeout |

### Fuzz Tests

| Target | Fuzz Parameters |
|--------|----------------|
| bridge-core lock | Amount (0, u128::MAX), token type, chain ID |
| guardian verify | Signature count, ordering, duplicates |
| rate-limiter | Rapid sequential transfers, boundary values |
| BridgeVault deposit | Amount, token address, reentrancy attempts |

### Invariant Tests (Forge)

| Invariant | Description |
|-----------|-------------|
| Total supply conservation | locked == wrapped_supply always |
| Nonce monotonicity | Nonces only increase, never repeat |
| Guardian quorum | No operation with < quorum signatures |
| Rate limit ceiling | Volume never exceeds configured cap |

---

## 9. Deliverables Checklist

- [ ] `bridge-core` CosmWasm contract: lock, unlock, IBC handlers, pause
- [ ] `token-factory` CosmWasm contract: register, mint, burn
- [ ] `guardian` CosmWasm contract: submit, verify, rotate, slash
- [ ] `rate-limiter` CosmWasm contract: check, update, query
- [ ] `alt-nexus-types` shared Rust library: message types, packet encoding
- [ ] `BridgeVault.sol`: deposit, withdraw, pause, access control
- [ ] `TokenFactory.sol`: deploy, mint, burn
- [ ] `Guardian.sol`: verify, update guardian set
- [ ] `BridgeToken.sol`: ERC-20 wrapped token template
- [ ] `RateLimiter.sol`: volume limit enforcement library
- [ ] All unit tests passing with >95% coverage
- [ ] Integration tests for all bridge flows
- [ ] Fuzz tests for all user-facing functions
- [ ] Invariant tests for economic guarantees
- [ ] All CosmWasm contracts pass `cosmwasm-check`
- [ ] All Solidity contracts compile with zero warnings
- [ ] Gas optimization report for EVM contracts

---

## 10. Exit Criteria

Phase 1 is complete when:

1. **All contracts compile**: CosmWasm (WASM) and Solidity builds succeed
2. **All tests pass**: Unit, integration, fuzz, and invariant tests green
3. **Coverage > 95%**: Both Rust (tarpaulin) and Solidity (forge coverage)
4. **`cosmwasm-check` passes**: All WASM bytecodes validated
5. **Gas report acceptable**: No single bridge operation exceeds 500K gas on EVM
6. **Code review complete**: All contracts reviewed by a second engineer
7. **Documentation complete**: NatSpec comments on all public Solidity functions, `///` docs on all public Rust functions
