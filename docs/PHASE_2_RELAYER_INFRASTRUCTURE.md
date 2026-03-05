# Phase 2: Relayer Infrastructure

> **Timeline**: Weeks 7–12  
> **Priority**: Critical — enables cross-chain communication  
> **Status**: Not Started  
> **Dependencies**: Phase 1 (partial — bridge contracts core logic complete)

---

## Table of Contents

1. [Phase Objectives](#1-phase-objectives)
2. [Relayer Architecture](#2-relayer-architecture)
3. [Hermes IBC Relayer Configuration](#3-hermes-ibc-relayer-configuration)
4. [Guardian Node Software](#4-guardian-node-software)
5. [MPC Threshold Signature Module](#5-mpc-threshold-signature-module)
6. [Event Indexer & Observer](#6-event-indexer--observer)
7. [Monitoring & Alerting](#7-monitoring--alerting)
8. [Operational Runbooks](#8-operational-runbooks)
9. [Deliverables Checklist](#9-deliverables-checklist)
10. [Exit Criteria](#10-exit-criteria)

---

## 1. Phase Objectives

Build the off-chain infrastructure that observes events on source chains, constructs proofs/attestations, and relays them to destination chains. This layer is the communication backbone of the bridge.

- **Hermes IBC Relayer**: Configure and deploy the official Cosmos IBC relayer for Cosmos-to-Cosmos transfers
- **Guardian Node**: Custom Rust service that watches EVM events and submits attestations to the Cosmos chain
- **MPC Module**: Threshold signature generation for guardian attestations (no single key)
- **Event Indexer**: Robust event monitoring with reorg protection for EVM chains
- **Monitoring**: Prometheus metrics, Grafana dashboards, PagerDuty alerts

---

## 2. Relayer Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                     Relayer Infrastructure                      │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌──────────────────────────────────────────┐                  │
│  │         Hermes IBC Relayer               │                  │
│  │  (Cosmos ↔ Cosmos native IBC)            │                  │
│  │                                          │                  │
│  │  - Channel monitoring                    │                  │
│  │  - Packet relay                          │                  │
│  │  - Timeout detection                    │                  │
│  │  - Client updates                       │                  │
│  └──────────────────────────────────────────┘                  │
│                                                                │
│  ┌──────────────────────────────────────────┐                  │
│  │         Guardian Node (Rust)             │                  │
│  │  (EVM → Cosmos attestation relayer)      │                  │
│  │                                          │                  │
│  │  ┌──────────┐  ┌───────────┐  ┌───────┐ │                  │
│  │  │ EVM      │  │ Attestation│  │ MPC   │ │                  │
│  │  │ Observer │→│ Builder    │→│ Signer│ │                  │
│  │  └──────────┘  └───────────┘  └───────┘ │                  │
│  │       │                          │       │                  │
│  │       ▼                          ▼       │                  │
│  │  ┌──────────┐            ┌───────────┐  │                  │
│  │  │ Event    │            │ Cosmos    │  │                  │
│  │  │ Indexer  │            │ Submitter │  │                  │
│  │  └──────────┘            └───────────┘  │                  │
│  └──────────────────────────────────────────┘                  │
│                                                                │
│  ┌──────────────────────────────────────────┐                  │
│  │         Monitoring Stack                  │                  │
│  │                                          │                  │
│  │  Prometheus → Grafana → PagerDuty        │                  │
│  └──────────────────────────────────────────┘                  │
└────────────────────────────────────────────────────────────────┘
```

---

## 3. Hermes IBC Relayer Configuration

### Configuration Approach

Hermes is the production-standard IBC relayer written in Rust by Informal Systems. We configure it for:

- **Cosmos ↔ ALT-Nexus appchain**: Relay IBC packets between any IBC-connected Cosmos chain and the ALT-Nexus hub
- **Packet filtering**: Only relay bridge-specific packets (not all IBC traffic)
- **Client updates**: Maintain light client freshness on both sides
- **Redundancy**: Multiple Hermes instances in active-passive configuration

### Key Configuration Parameters

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `max_msg_num` | 30 | Batch multiple messages per Tx |
| `max_tx_size` | 180000 | Bytes per Tx |
| `clock_drift` | 5s | Acceptable clock drift between chains |
| `trusting_period` | 14 days | Light client trust period |
| `packet_filter` | Allow specific ports/channels | Only bridge traffic |
| `gas_price` | Dynamic | Chain-specific gas pricing |
| `memo_prefix` | `ALT-Nexus Relayer` | For attribution |

### Failover Strategy

1. **Primary relayer** handles all traffic
2. **Secondary relayer** monitors for missed packets (> 30s delay)
3. Secondary takes over if primary misses 3 consecutive packets
4. Health endpoint reports relayer status

---

## 4. Guardian Node Software

### Architecture

The guardian node is a custom Rust application that:

1. **Observes** EVM chain events (deposit, withdrawal) via WebSocket subscriptions
2. **Validates** events against on-chain state (confirm block finality)
3. **Constructs** attestations with structured data matching the on-chain `BridgePacket` format
4. **Signs** attestations using an MPC threshold signature scheme
5. **Submits** signed attestations to the guardian contract on the Cosmos chain

### Modules

```rust
// Guardian node architecture
mod observer {
    // EVM event listener with reorg protection
    // Waits for N block confirmations before processing
    // Reconnection logic with exponential backoff
}

mod attestation {
    // Constructs BridgePacket from observed events
    // Validates against expected event schema
    // Deduplicates already-processed events
}

mod signer {
    // MPC threshold signature generation
    // Communicates with other guardian nodes for distributed signing
    // Key refresh and rotation support
}

mod submitter {
    // Submits signed attestations to Cosmos chain
    // Retry logic with exponential backoff
    // Gas estimation and management
}

mod health {
    // Prometheus metrics endpoint
    // Liveness and readiness probes
    // Event processing lag tracking
}
```

### Block Finality Confirmation

| Chain | Required Confirmations | Rationale |
|-------|----------------------|-----------|
| Ethereum | 64 blocks (~13 min) | Post-merge finality |
| Arbitrum | 1 block + L1 confirmation | Sequencer finality + L1 proof |
| Base | 1 block + L1 confirmation | OP Stack finality |
| Polygon | 128 blocks (~4.5 min) | Fork probability threshold |

---

## 5. MPC Threshold Signature Module

### Design

The guardian set uses a t-of-n threshold signature scheme where:

- **n** = total number of guardian nodes
- **t** = quorum threshold (typically 2n/3 + 1)
- No single guardian holds the full signing key
- Key shares are generated via distributed key generation (DKG)
- Supports key refresh without changing the public key

### Protocol

1. **DKG (Distributed Key Generation)**: All guardians participate in a DKG ceremony to generate key shares
2. **Threshold Signing**: For each attestation, t guardians generate partial signatures
3. **Aggregation**: Partial signatures are combined into a single ECDSA signature
4. **Verification**: The aggregated signature is verified on-chain against the guardian set's public key

### Library Choice

- **FROST (Flexible Round-Optimized Schnorr Threshold)**: For Schnorr-based threshold signatures
- **GG20 / GG18**: For ECDSA-compatible threshold signatures (required for EVM `ecrecover`)

---

## 6. Event Indexer & Observer

### EVM Event Indexing

| Feature | Implementation |
|---------|---------------|
| Event subscription | WebSocket + fallback to polling |
| Reorg protection | Wait for N confirmations, track canonical chain |
| Event deduplication | Event hash → processed set in RocksDB |
| Reconnection | Exponential backoff with jitter |
| Catch-up | On restart, scan from last processed block |
| Persistence | RocksDB for local state, PostgreSQL for history |

### Cosmos Event Indexing

| Feature | Implementation |
|---------|---------------|
| Block subscription | CometBFT WebSocket `/subscribe` |
| Event filtering | Filter by contract address and event type |
| Finality | CometBFT instant finality — 1 block confirmation |
| Persistence | RocksDB for processing state |

---

## 7. Monitoring & Alerting

### Prometheus Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `bridge_packets_relayed_total` | Counter | Total packets relayed |
| `bridge_packet_latency_seconds` | Histogram | Time from source event to destination confirmation |
| `bridge_guardian_attestations_submitted` | Counter | Attestations submitted by this node |
| `bridge_evm_observer_lag_blocks` | Gauge | How far behind the observer is |
| `bridge_hermes_pending_packets` | Gauge | Unrelayed IBC packets |
| `bridge_relayer_balance` | Gauge | Relayer fee account balance |
| `bridge_guardian_quorum_reached` | Counter | Successful quorum events |
| `bridge_errors_total` | Counter | Error count by type |

### Grafana Dashboards

1. **Bridge Health Overview**: Transfer volume, latency, success rate
2. **Relayer Performance**: Packet throughput, pending queue, gas usage
3. **Guardian Status**: Guardian uptime, attestation timing, quorum history
4. **EVM Observer**: Block lag, event processing rate, reorg count

### Alert Rules

| Alert | Condition | Severity |
|-------|-----------|----------|
| Relayer down | No heartbeat for 60s | Critical |
| Packet stuck | Pending > 5 minutes | High |
| Guardian offline | No attestation from node for 10 min | High |
| Low relayer balance | Balance < threshold | Warning |
| High latency | P99 > 60s | Warning |
| Reorg detected | EVM chain reorg > 2 blocks | Warning |

---

## 8. Operational Runbooks

### Runbook: Relayer Restart

1. Check relayer logs for error cause
2. Verify chain node connectivity (RPC endpoints)
3. Check relayer balance (top up gas if needed)
4. Restart relayer service: `systemctl restart hermes-relayer`
5. Verify packets are flowing: check `bridge_packets_relayed_total` metric
6. If stuck packets exist: `hermes tx ft-transfer --help` for manual relay

### Runbook: Guardian Key Rotation

1. Initiate DKG ceremony with all guardian nodes
2. Generate new key shares (old shares remain valid during transition)
3. Submit `UpdateGuardianSet` governance proposal
4. After timelock passes, new guardian set is active
5. Old key shares are securely destroyed

### Runbook: Emergency Bridge Pause

1. Guardian multi-sig submits `Pause` transaction to bridge-core
2. All bridge-core and BridgeVault operations halt
3. Investigate the cause of the emergency
4. Fix deployed (or false alarm confirmed)
5. Multi-sig submits `Unpause` transaction
6. Post-incident report generated

---

## 9. Deliverables Checklist

- [ ] Hermes IBC relayer fully configured for ALT-Nexus ↔ Cosmos chains
- [ ] Hermes failover (primary/secondary) operational
- [ ] Guardian node Rust binary compiled and deployable
- [ ] EVM event observer with reorg protection
- [ ] MPC threshold signature module integrated
- [ ] Event indexer with persistence (RocksDB)
- [ ] Cosmos attestation submitter with retry logic
- [ ] Prometheus metrics exported from all components
- [ ] Grafana dashboards for bridge health, relayer, guardian
- [ ] Alert rules configured (PagerDuty / Slack integration)
- [ ] Operational runbooks for restart, key rotation, emergency pause
- [ ] Docker Compose updated with relayer + guardian services
- [ ] Integration test: full EVM → Cosmos bridge flow via relayer/guardian
- [ ] Load test: relayer handles 100+ packets/minute sustained

---

## 10. Exit Criteria

Phase 2 is complete when:

1. **IBC relay operational**: Hermes successfully relays packets between local Cosmos chains
2. **Guardian attestation flow works**: Guardian node observes EVM events and submits to Cosmos
3. **MPC signing works**: Threshold signatures generated and verified on-chain
4. **Monitoring live**: Grafana dashboards show real-time metrics
5. **Alerts configured**: At least critical and high-severity alerts fire correctly
6. **E2E test passes**: Full EVM → Cosmos bridge flow works via the relayer infrastructure
7. **Load test passes**: Sustained 100+ packets/minute without degradation
