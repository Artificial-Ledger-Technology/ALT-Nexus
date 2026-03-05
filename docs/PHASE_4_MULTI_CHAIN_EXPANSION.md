# Phase 4: Multi-Chain Expansion

> **Timeline**: Weeks 13–18  
> **Priority**: High — expands bridge to 5+ chains  
> **Status**: Not Started  
> **Dependencies**: Phase 1 (contracts), Phase 2 (relayer), Phase 3 (partial)

---

## Table of Contents

1. [Phase Objectives](#1-phase-objectives)
2. [Chain Integration Strategy](#2-chain-integration-strategy)
3. [Chain-Specific Adapters](#3-chain-specific-adapters)
4. [Cross-Chain Fee Normalization](#4-cross-chain-fee-normalization)
5. [Token Registry Expansion](#5-token-registry-expansion)
6. [Performance Optimization](#6-performance-optimization)
7. [Deliverables Checklist](#7-deliverables-checklist)
8. [Exit Criteria](#8-exit-criteria)

---

## 1. Phase Objectives

Extend the ALT-Nexus bridge from the initial 3 chains (ALT-Nexus appchain, Ethereum, Osmosis) to **5+ blockchains** with chain-specific adapters, fee normalization, and optimized routing.

**Target chains for expansion**:
- Arbitrum One (EVM L2)
- Neutron (Cosmos SDK — CosmWasm-enabled)
- Injective (Cosmos SDK — high-performance)
- Base (EVM L2 — Optimistic Rollup)
- Polygon PoS (EVM sidechain)

---

## 2. Chain Integration Strategy

### Integration Tiers

| Tier | Connection Type | Chains | Effort |
|------|----------------|--------|--------|
| **Tier 1** — Native IBC | Direct IBC channel to ALT-Nexus | Osmosis, Neutron, Injective | Low |
| **Tier 2** — IBC v2 Eureka | Eureka-based IBC for EVM chains | Ethereum (direct) | Medium |
| **Tier 3** — Guardian-bridged | Guardian attestation + light client | Arbitrum, Base, Polygon | Medium–High |

### Chain Adapter Pattern

Each chain integration follows a standardized adapter interface:

```rust
pub trait ChainAdapter {
    /// Initialize connection to the chain
    fn connect(&self, config: &ChainConfig) -> Result<()>;

    /// Query token balance for an address
    fn query_balance(&self, address: &str, token: &TokenInfo) -> Result<Uint128>;

    /// Submit a bridge deposit on this chain
    fn submit_deposit(&self, deposit: &DepositParams) -> Result<TxHash>;

    /// Submit a withdrawal proof on this chain
    fn submit_withdrawal(&self, withdrawal: &WithdrawalParams) -> Result<TxHash>;

    /// Get block finality confirmation count
    fn finality_blocks(&self) -> u64;

    /// Get gas price in native token
    fn gas_price(&self) -> Result<GasPrice>;
}
```

---

## 3. Chain-Specific Adapters

### Arbitrum One Adapter

| Property | Value |
|----------|-------|
| Chain ID | 42161 |
| Consensus | Optimistic Rollup (Nitro) |
| Finality | L2 soft finality: instant; L1 finality: ~1 week (challenge period) |
| Bridge approach | Guardian-attested at soft finality + optional fraud proof window |
| Special considerations | L1 → L2 messaging via Arbitrum Inbox; L2 gas pricing (L1 data + L2 execution) |

### Neutron Adapter

| Property | Value |
|----------|-------|
| Chain ID | neutron-1 |
| Consensus | CometBFT (Tendermint) |
| Finality | Instant (~6s blocks) |
| Bridge approach | Native IBC (direct channel) |
| Special considerations | CosmWasm-enabled; Interchain Queries (ICQ); Interchain Txs (ICTX) |

### Injective Adapter

| Property | Value |
|----------|-------|
| Chain ID | injective-1 |
| Consensus | CometBFT (Tendermint) |
| Finality | Instant (~1s blocks) |
| Bridge approach | Native IBC |
| Special considerations | Built-in exchange module; custom token standards (bank module) |

### Base Adapter

| Property | Value |
|----------|-------|
| Chain ID | 8453 |
| Consensus | Optimistic Rollup (OP Stack) |
| Finality | L2 soft finality: ~2s; L1 finality: ~1 week |
| Bridge approach | Guardian-attested |
| Special considerations | OP Stack standard bridge compatibility; Coinbase ecosystem |

### Polygon PoS Adapter

| Property | Value |
|----------|-------|
| Chain ID | 137 |
| Consensus | PoS + Heimdall checkpoints |
| Finality | ~2s blocks (128 confirmations recommended) |
| Bridge approach | Guardian-attested |
| Special considerations | Checkpoint-based finality; native bridge compatibility |

---

## 4. Cross-Chain Fee Normalization

### Fee Components

| Component | Source | Normalization |
|-----------|--------|--------------|
| Source chain gas fee | RPC gas oracle | Convert to USD via price feed |
| Destination chain gas fee | RPC gas oracle | Convert to USD via price feed |
| Bridge protocol fee | Fixed basis points (e.g., 0.1%) | Applied to transfer amount |
| Relayer incentive | Dynamic based on congestion | Included in total fee |

### Fee Calculation

```typescript
interface NormalizedFee {
  sourceGasUsd: string;
  destinationGasUsd: string;
  protocolFeeBps: number;         // Basis points (e.g., 10 = 0.1%)
  protocolFeeAmount: string;
  relayerIncentiveUsd: string;
  totalFeeUsd: string;
  estimatedTimeSeconds: number;
}
```

### Dynamic Routing

When multiple paths exist (e.g., Cosmos → Ethereum can go via IBC Eureka or via Guardian), the router selects the path with the best combination of:

1. **Cost** (lowest total fee)
2. **Speed** (fastest estimated time)
3. **Security** (preference for IBC over guardian)

---

## 5. Token Registry Expansion

### New Tokens Per Chain

| Chain | Key Tokens |
|-------|-----------|
| Arbitrum | WETH, USDC, ARB, GMX |
| Neutron | NTRN, USDC (Noble), wstETH |
| Injective | INJ, USDT, ATOM |
| Base | WETH, USDC, cbETH |
| Polygon | WMATIC, USDC, WETH |

### Token Mapping Contract Updates

- Deploy new `BridgeToken` contracts on new EVM chains
- Register new token pairs in both CosmWasm and Solidity registries
- Update frontend token list configuration

---

## 6. Performance Optimization

### Batch Transfer Processing

- Batch multiple small transfers into single relay transactions
- Reduces per-transfer gas cost by 40–60%
- Configurable batch size and timeout

### Parallel Relay

- Relayer processes multiple chain pairs concurrently
- Independent event loops per source chain
- Shared MPC signing coordinator

### Caching Layer

- Redis cache for frequently queried data (balances, fees, token lists)
- CDN for frontend static assets
- API response caching with appropriate TTLs

---

## 7. Deliverables Checklist

- [ ] Arbitrum One chain adapter deployed and tested
- [ ] Neutron IBC channel established and tested
- [ ] Injective IBC channel established and tested
- [ ] Base chain adapter deployed and tested
- [ ] Polygon PoS chain adapter deployed and tested
- [ ] BridgeVault deployed on Arbitrum, Base, and Polygon
- [ ] Wrapped tokens deployed on all new chains
- [ ] Fee normalization service operational
- [ ] Dynamic routing algorithm implemented
- [ ] Guardian node configured for all new EVM chains
- [ ] Hermes relayer configured for all new Cosmos chains
- [ ] Frontend updated with new chain and token selections
- [ ] E2E tests for each new chain pair
- [ ] Load test: simultaneous transfers across 5+ chains
- [ ] Documentation updated with new chain specifications

---

## 8. Exit Criteria

Phase 4 is complete when:

1. **5+ chains supported**: At minimum — ALT-Nexus, Ethereum, Osmosis, Arbitrum, Neutron, and one of (Injective, Base, Polygon)
2. **All chain pairs tested**: E2E bridge flow verified for every source-destination combination
3. **Fee normalization works**: Accurate fee estimates in USD for all chain pairs
4. **Frontend updated**: All new chains and tokens visible in the bridge UI
5. **Performance**: Bridge handles 100+ concurrent cross-chain transfers
6. **Transfer time**: All supported chains achieve < 60 second finality (at soft-confirmation level)
