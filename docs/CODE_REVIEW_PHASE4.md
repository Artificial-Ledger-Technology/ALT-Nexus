# Phase 4: Multi-Chain Expansion — Code Review & Kanban Tasks

> **Timeline**: Weeks 13–18  
> **Priority**: High — achieves 5+ chain support KPI  
> **Tech Stack**: Rust, Solidity, Hermes, Guardian Node, Next.js  
> **Dependencies**: Phase 1 (contracts), Phase 2 (relayer), Phase 3 (frontend)

---

## Overview

This phase expands bridge support from 3 initial chains to 5+ blockchains. Tasks are organized by: EVM chain integrations first, then Cosmos chain integrations, then routing/fee normalization, then frontend updates.

---

## Task Breakdown

---

### P4-MULTI-001: Deploy EVM Contracts to Arbitrum

**Title**: Deploy BridgeVault, TokenFactory, and Guardian on Arbitrum One

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 6 |
| Dependencies | Phase 1 (EVM contracts), Phase 2 (guardian) |
| Labels | `deployment`, `arbitrum`, `evm`, `phase-4` |

**Description**:  
Deploy the EVM bridge contracts to Arbitrum One testnet and mainnet. Configure gas pricing for the L2 fee model.

**Acceptance Criteria**:
- [ ] BridgeVault, TokenFactory, Guardian, RateLimiter deployed to Arbitrum testnet (Sepolia)
- [ ] Arbitrum-specific gas estimation (L1 data + L2 execution)
- [ ] Deployment scripts with verification (Arbiscan)
- [ ] Wrapped token deployment for initial token set (WETH, USDC, ARB)
- [ ] Guardian node configured to observe Arbitrum events
- [ ] E2E test: Arbitrum → ALT-Nexus bridge flow
- [ ] E2E test: ALT-Nexus → Arbitrum bridge flow

**Files**:
```
contracts/evm/script/DeployArbitrum.s.sol
contracts/evm/config/arbitrum.json
relayer/guardian/config/chains/arbitrum.toml
```

---

### P4-MULTI-002: Deploy EVM Contracts to Base

**Title**: Deploy BridgeVault, TokenFactory, and Guardian on Base

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 4 |
| Dependencies | P4-MULTI-001 (reuse patterns) |
| Labels | `deployment`, `base`, `evm`, `phase-4` |

**Description**:  
Deploy the EVM bridge contracts to Base (OP Stack L2). Leverage the Arbitrum deployment patterns.

**Acceptance Criteria**:
- [ ] BridgeVault, TokenFactory, Guardian, RateLimiter deployed to Base testnet (Sepolia)
- [ ] OP Stack gas pricing configured
- [ ] Wrapped token deployment (WETH, USDC, cbETH)
- [ ] Guardian node configured for Base event observation
- [ ] E2E test: Base ↔ ALT-Nexus bridge flow

**Files**:
```
contracts/evm/script/DeployBase.s.sol
contracts/evm/config/base.json
relayer/guardian/config/chains/base.toml
```

---

### P4-MULTI-003: Deploy EVM Contracts to Polygon PoS

**Title**: Deploy BridgeVault, TokenFactory, and Guardian on Polygon

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 4 |
| Dependencies | P4-MULTI-001 |
| Labels | `deployment`, `polygon`, `evm`, `phase-4` |

**Description**:  
Deploy the EVM bridge contracts to Polygon PoS. Configure block confirmation settings for Polygon's checkpoint finality.

**Acceptance Criteria**:
- [ ] Contracts deployed to Polygon Mumbai (testnet) / Amoy
- [ ] Block finality set to 128 confirmations
- [ ] Wrapped token deployment (WMATIC, USDC, WETH)
- [ ] Guardian node configured for Polygon event observation
- [ ] E2E test: Polygon ↔ ALT-Nexus bridge flow

**Files**:
```
contracts/evm/script/DeployPolygon.s.sol
contracts/evm/config/polygon.json
relayer/guardian/config/chains/polygon.toml
```

---

### P4-MULTI-004: Establish IBC Channel — Neutron

**Title**: Create Native IBC Channel Between ALT-Nexus and Neutron

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 6 |
| Dependencies | Phase 2 (Hermes relayer) |
| Labels | `ibc`, `neutron`, `cosmos`, `phase-4` |

**Description**:  
Establish a direct IBC channel between the ALT-Nexus appchain and Neutron using Hermes. Configure packet filtering and client updates.

**Acceptance Criteria**:
- [ ] IBC client created on both ALT-Nexus and Neutron
- [ ] IBC connection established
- [ ] Bridge-specific IBC channel opened
- [ ] Hermes configured to relay on this channel
- [ ] Token registration for NTRN, USDC (Noble)
- [ ] E2E test: Neutron ↔ ALT-Nexus IBC bridge flow
- [ ] Verify IBC packet acknowledgment and timeout handling

**Files**:
```
relayer/config/hermes/chains/neutron.toml
relayer/scripts/create-channel-neutron.sh
```

---

### P4-MULTI-005: Establish IBC Channel — Injective

**Title**: Create Native IBC Channel Between ALT-Nexus and Injective

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 4 |
| Dependencies | P4-MULTI-004 (reuse patterns) |
| Labels | `ibc`, `injective`, `cosmos`, `phase-4` |

**Description**:  
Establish a direct IBC channel with Injective. Handle Injective-specific considerations (bank module token format, fast finality).

**Acceptance Criteria**:
- [ ] IBC client, connection, and channel established
- [ ] Hermes configured for Injective relay
- [ ] Token registration for INJ, USDT, ATOM
- [ ] Handle Injective's ~1s block time in configuration
- [ ] E2E test: Injective ↔ ALT-Nexus IBC bridge flow

**Files**:
```
relayer/config/hermes/chains/injective.toml
relayer/scripts/create-channel-injective.sh
```

---

### P4-MULTI-006: Implement Cross-Chain Fee Normalization

**Title**: Build Fee Normalization Service with Dynamic Routing

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 10 |
| Dependencies | P4-MULTI-001 through P4-MULTI-005 |
| Labels | `backend`, `fees`, `routing`, `phase-4` |

**Description**:  
Build the fee calculation and route optimization service that normalizes gas fees across all supported chains and selects the best bridge path.

**Acceptance Criteria**:
- [ ] Gas price oracle queries for all EVM chains
- [ ] IBC fee estimation for Cosmos chains
- [ ] USD conversion using on-chain price feeds (Chainlink or Band)
- [ ] Protocol fee calculation (configurable basis points)
- [ ] Route scoring algorithm (cost, speed, security weighted)
- [ ] API endpoint: `/api/bridge/estimate` returns `NormalizedFee`
- [ ] Caching layer: gas prices cached for 15s, token prices for 60s
- [ ] Unit tests for fee calculation across all chain pairs
- [ ] Integration test: fee estimate accuracy within 5% of actual cost

**Files**:
```
frontend/app/api/bridge/estimate/route.ts
frontend/lib/fees/normalizer.ts
frontend/lib/fees/gasOracle.ts
frontend/lib/fees/router.ts
```

---

### P4-MULTI-007: Update Frontend for New Chains

**Title**: Add New Chain and Token Selections to Bridge UI

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 6 |
| Dependencies | P4-MULTI-001 through P4-MULTI-005, P3-FE-003 |
| Labels | `frontend`, `chains`, `phase-4` |

**Description**:  
Update the frontend chain registry, token lists, and compatibility matrix with all newly supported chains.

**Acceptance Criteria**:
- [ ] Chain config added for Arbitrum, Base, Polygon, Neutron, Injective
- [ ] Chain icons / logos for all new chains
- [ ] Token lists updated with new tokens per chain
- [ ] Compatibility matrix updated (which chains bridge to which)
- [ ] Fee estimation works for all new chain pairs
- [ ] Chain selector dropdown shows all chains with correct icons
- [ ] Analytics dashboard shows metrics for new chains
- [ ] E2E browser test: select each new chain and verify UI renders correctly

**Files**:
```
frontend/lib/chains/registry.ts (updated)
frontend/lib/chains/tokens.ts (updated)
frontend/public/chains/ (icon assets)
```

---

### P4-MULTI-008: Multi-Chain Load Test

**Title**: Load Test Simultaneous Transfers Across 5+ Chains

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 6 |
| Dependencies | All P4-MULTI tasks |
| Labels | `testing`, `performance`, `load-test`, `phase-4` |

**Description**:  
Execute a load test with simultaneous bridge transfers across all supported chains to verify performance under concurrent load.

**Acceptance Criteria**:
- [ ] Load test script: 100 concurrent transfers across 5+ chain pairs
- [ ] All transfers complete within 120 seconds
- [ ] No dropped transfers or stuck packets
- [ ] Relayer and guardian metrics remain healthy under load
- [ ] Gas costs within acceptable bounds
- [ ] Report: throughput (transfers/minute), latency (P50, P95, P99), error rate

**Files**:
```
scripts/load-test.ts
docs/load-test-report.md
```

---

## Summary

| Task ID | Title | Priority | Est. Hours | Status |
|---------|-------|----------|-----------|--------|
| P4-MULTI-001 | Deploy to Arbitrum | P0 | 6 | To Do |
| P4-MULTI-002 | Deploy to Base | P0 | 4 | To Do |
| P4-MULTI-003 | Deploy to Polygon | P1 | 4 | To Do |
| P4-MULTI-004 | IBC Channel — Neutron | P0 | 6 | To Do |
| P4-MULTI-005 | IBC Channel — Injective | P1 | 4 | To Do |
| P4-MULTI-006 | Fee Normalization & Routing | P0 | 10 | To Do |
| P4-MULTI-007 | Frontend Chain Updates | P0 | 6 | To Do |
| P4-MULTI-008 | Multi-Chain Load Test | P1 | 6 | To Do |
| **Total** | | | **46** | |
