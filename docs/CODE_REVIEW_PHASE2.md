# Phase 2: Relayer Infrastructure — Code Review & Kanban Tasks

> **Timeline**: Weeks 7–12  
> **Priority**: Critical — enables cross-chain message passing  
> **Tech Stack**: Rust, Hermes IBC Relayer, RocksDB, Docker, Prometheus, Grafana  
> **Dependencies**: Phase 1 (partial — core contract interfaces finalized)

---

## Overview

This phase builds the off-chain infrastructure for cross-chain communication: the Hermes IBC relayer for Cosmos-to-Cosmos transfers, and the custom guardian node for EVM-to-Cosmos attestations. Tasks are ordered by dependency — relayer configuration first, then guardian node, then monitoring.

---

## Task Breakdown

---

### P2-RELAY-001: Configure Hermes IBC Relayer

**Title**: Set Up Hermes for Cosmos-to-Cosmos IBC Packet Relay

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 6 |
| Dependencies | Phase 1 (IBC channel setup in bridge-core) |
| Labels | `relayer`, `ibc`, `hermes`, `infrastructure`, `phase-2` |

**Description**:  
Configure the Hermes IBC relayer to relay bridge packets between the ALT-Nexus appchain and other Cosmos chains. Set up chain configurations, packet filtering, and gas management.

**Acceptance Criteria**:
- [ ] Hermes `config.toml` created with ALT-Nexus chain connection parameters
- [ ] Packet filter configured to only relay bridge-specific channels
- [ ] Client update frequency configured (trusting period, clock drift)
- [ ] Gas price and fee settings configured per chain
- [ ] Key management: relayer key securely stored
- [ ] `hermes start` successfully connects to both chains
- [ ] Manual packet relay test: IBC packet from Chain A → Chain B
- [ ] Hermes health check endpoint responds

**Files**:
```
relayer/config/hermes/config.toml
relayer/config/hermes/keys/     (gitignored)
relayer/scripts/start-hermes.sh
relayer/scripts/create-channel.sh
```

---

### P2-RELAY-002: Implement Hermes Failover & Redundancy

**Title**: Set Up Primary/Secondary Hermes Relayer with Automatic Failover

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 4 |
| Dependencies | P2-RELAY-001 |
| Labels | `relayer`, `reliability`, `phase-2` |

**Description**:  
Configure a secondary Hermes instance that monitors for missed packets and takes over if the primary fails. Implement health check-based failover logic.

**Acceptance Criteria**:
- [ ] Secondary Hermes instance configuration created
- [ ] Failover detection: secondary checks for unrelayed packets older than 30s
- [ ] Secondary activates only when primary misses 3+ consecutive packets
- [ ] Both instances share metrics endpoint for monitoring
- [ ] Docker Compose updated with primary and secondary relayer services
- [ ] Failover test: stop primary → secondary takes over within 60s
- [ ] Liveness probe script for container orchestration

**Files**:
```
relayer/config/hermes/config-secondary.toml
relayer/scripts/failover-check.sh
docker-compose.yml (updated)
```

---

### P2-RELAY-003: Build EVM Event Observer Module

**Title**: Create Rust-Based EVM Event Listener with Reorg Protection

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 12 |
| Dependencies | Phase 1 (BridgeVault.sol events defined) |
| Labels | `guardian`, `rust`, `evm`, `observer`, `phase-2` |

**Description**:  
Build the EVM event observer module in Rust that subscribes to `TokenDeposited` events from the BridgeVault contract. Includes block confirmation requirements, reorg detection, and reconnection logic.

**Acceptance Criteria**:
- [ ] WebSocket subscription to EVM node for bridge contract events
- [ ] Fallback to HTTP polling if WebSocket disconnects
- [ ] Block finality confirmation (64 blocks for Ethereum, configurable per chain)
- [ ] Reorg detection: discard events from orphaned blocks
- [ ] Event deduplication using event hash → processed set
- [ ] Persistent checkpoint in RocksDB (last processed block number)
- [ ] On restart, catch up from last checkpoint
- [ ] Reconnection with exponential backoff + jitter
- [ ] Unit tests: event parsing, reorg handling, checkpoint recovery
- [ ] Integration test with Anvil: deposit event observation

**Files**:
```
relayer/guardian/src/observer/mod.rs
relayer/guardian/src/observer/evm.rs
relayer/guardian/src/observer/reorg.rs
relayer/guardian/src/observer/checkpoint.rs
relayer/guardian/Cargo.toml
```

---

### P2-RELAY-004: Build Attestation Builder Module

**Title**: Create Attestation Construction from Observed Events

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 6 |
| Dependencies | P2-RELAY-003, P1-CORE-001 |
| Labels | `guardian`, `rust`, `attestation`, `phase-2` |

**Description**:  
Build the module that transforms observed EVM events into structured `BridgePacket` attestations ready for signing and submission.

**Acceptance Criteria**:
- [ ] Map `TokenDeposited` event fields to `BridgePacket` struct
- [ ] Validate event data against expected schema (amount > 0, valid addresses)
- [ ] Include block hash and transaction hash for provenance
- [ ] Compute attestation hash using deterministic serialization (EIP-712 style)
- [ ] Queue attestations for MPC signing
- [ ] Deduplication: skip already-attested events
- [ ] Unit tests: valid event mapping, invalid event rejection, hash computation

**Files**:
```
relayer/guardian/src/attestation/mod.rs
relayer/guardian/src/attestation/builder.rs
relayer/guardian/src/attestation/validator.rs
```

---

### P2-RELAY-005: Implement MPC Threshold Signer

**Title**: Integrate MPC/FROST Threshold Signature Module

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 16 |
| Dependencies | P2-RELAY-004 |
| Labels | `guardian`, `rust`, `cryptography`, `mpc`, `security`, `phase-2` |

**Description**:  
Implement the MPC threshold signature module that enables distributed signing across the guardian set. No single guardian holds the complete signing key.

**Acceptance Criteria**:
- [ ] Distributed Key Generation (DKG) ceremony implementation
- [ ] Threshold signing protocol (GG20 for ECDSA compatibility)
- [ ] Inter-guardian communication layer (P2P or relay-based)
- [ ] Key share storage (encrypted at rest)
- [ ] Key refresh protocol (refresh shares without changing public key)
- [ ] Timeout handling: signing round fails gracefully if quorum not reached
- [ ] Unit tests: DKG, signing, verification, timeout
- [ ] Integration test: 3-of-5 threshold signing round
- [ ] Signature is `ecrecover`-compatible on EVM

**Files**:
```
relayer/guardian/src/signer/mod.rs
relayer/guardian/src/signer/dkg.rs
relayer/guardian/src/signer/threshold.rs
relayer/guardian/src/signer/keystore.rs
relayer/guardian/src/signer/communication.rs
```

---

### P2-RELAY-006: Build Cosmos Attestation Submitter

**Title**: Create Module to Submit Signed Attestations to the Cosmos Guardian Contract

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 6 |
| Dependencies | P2-RELAY-005, P1-CORE-006 |
| Labels | `guardian`, `rust`, `cosmos`, `submitter`, `phase-2` |

**Description**:  
Build the module that takes signed attestations and submits them as transactions to the guardian contract on the Cosmos chain.

**Acceptance Criteria**:
- [ ] Construct CosmWasm execute message with attestation data and signature
- [ ] Sign and broadcast transaction to the Cosmos chain
- [ ] Gas estimation before submission
- [ ] Retry logic with exponential backoff on failure
- [ ] Transaction confirmation check (wait for inclusion in block)
- [ ] Error handling: insufficient gas, nonce mismatch, contract rejection
- [ ] Unit tests: message construction, retry logic
- [ ] Integration test with local Cosmos node: submit attestation → verify on-chain

**Files**:
```
relayer/guardian/src/submitter/mod.rs
relayer/guardian/src/submitter/cosmos.rs
relayer/guardian/src/submitter/gas.rs
relayer/guardian/src/submitter/retry.rs
```

---

### P2-RELAY-007: Guardian Node Main Binary & CLI

**Title**: Assemble Guardian Node Binary with CLI Commands

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 4 |
| Dependencies | P2-RELAY-003 through P2-RELAY-006 |
| Labels | `guardian`, `rust`, `cli`, `phase-2` |

**Description**:  
Assemble all guardian modules into a single binary with a CLI interface for operations: start, status, key generation, and configuration.

**Acceptance Criteria**:
- [ ] `alt-nexus-guardian start` — starts the observer → signer → submitter pipeline
- [ ] `alt-nexus-guardian status` — shows processing status, lag, health
- [ ] `alt-nexus-guardian keygen` — initiates DKG ceremony
- [ ] `alt-nexus-guardian config` — validates configuration file
- [ ] Configuration file: chain RPC endpoints, contract addresses, key paths
- [ ] Graceful shutdown: complete in-flight attestations before exit
- [ ] Structured logging (JSON format) with configurable log level
- [ ] Binary builds for Linux x86_64 and ARM64

**Files**:
```
relayer/guardian/src/main.rs
relayer/guardian/src/cli.rs
relayer/guardian/src/config.rs
relayer/guardian/config/guardian.toml
```

---

### P2-RELAY-008: Set Up Monitoring Stack

**Title**: Deploy Prometheus + Grafana Monitoring for Relayer and Guardian

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 6 |
| Dependencies | P2-RELAY-001, P2-RELAY-007 |
| Labels | `monitoring`, `infrastructure`, `observability`, `phase-2` |

**Description**:  
Set up Prometheus metrics collection and Grafana dashboards for the Hermes relayer, guardian nodes, and bridge health. Configure alert rules.

**Acceptance Criteria**:
- [ ] Prometheus metrics endpoint in guardian node (`/metrics` on port 9090)
- [ ] Hermes built-in telemetry configured (Prometheus format)
- [ ] `prometheus.yml` scrape targets for all relayer/guardian services
- [ ] Grafana dashboard: Bridge Health Overview (volume, latency, success rate)
- [ ] Grafana dashboard: Relayer Performance (throughput, pending, gas)
- [ ] Grafana dashboard: Guardian Status (uptime, attestation timing)
- [ ] Alert rules: relayer down, packet stuck, guardian offline, low balance
- [ ] Docker Compose updated with Prometheus + Grafana services
- [ ] Alert notification channel configured (Slack webhook or PagerDuty)

**Files**:
```
infra/monitoring/prometheus.yml
infra/monitoring/grafana/dashboards/bridge-health.json
infra/monitoring/grafana/dashboards/relayer-performance.json
infra/monitoring/grafana/dashboards/guardian-status.json
infra/monitoring/grafana/provisioning/dashboards.yml
infra/monitoring/grafana/provisioning/datasources.yml
infra/monitoring/alertmanager/config.yml
docker-compose.yml (updated)
```

---

### P2-RELAY-009: Write Operational Runbooks

**Title**: Create Runbooks for Relayer Operations, Key Rotation, and Emergency Response

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 3 |
| Dependencies | P2-RELAY-001 through P2-RELAY-008 |
| Labels | `documentation`, `operations`, `phase-2` |

**Description**:  
Write operational runbooks that operations engineers can follow for common and emergency scenarios.

**Acceptance Criteria**:
- [ ] Runbook: Relayer restart procedure
- [ ] Runbook: Guardian key rotation (DKG ceremony steps)
- [ ] Runbook: Emergency bridge pause procedure
- [ ] Runbook: Manual packet relay (when automatic fails)
- [ ] Runbook: Adding a new guardian node
- [ ] Runbook: Removing/slashing a misbehaving guardian
- [ ] All runbooks include exact CLI commands and expected outputs
- [ ] Runbooks stored in `docs/runbooks/`

**Files**:
```
docs/runbooks/relayer-restart.md
docs/runbooks/guardian-key-rotation.md
docs/runbooks/emergency-pause.md
docs/runbooks/manual-packet-relay.md
docs/runbooks/add-guardian.md
docs/runbooks/slash-guardian.md
```

---

### P2-RELAY-010: End-to-End Relayer Integration Test

**Title**: Full EVM → Cosmos Bridge Flow via Relayer Infrastructure

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 8 |
| Dependencies | All P2-RELAY tasks |
| Labels | `testing`, `integration`, `e2e`, `phase-2` |

**Description**:  
Execute the full bridge flow using the relayer infrastructure: deposit tokens on EVM (Anvil) → guardian observes → signs → submits attestation → Cosmos bridge contract verifies → wrapped tokens minted.

**Acceptance Criteria**:
- [ ] Docker Compose spins up: Cosmos node, Anvil, Hermes, Guardian node
- [ ] Deposit ETH/ERC-20 into BridgeVault on Anvil
- [ ] Guardian node observes `TokenDeposited` event within 10s
- [ ] MPC signing round completes within 5s
- [ ] Attestation submitted to Cosmos guardian contract
- [ ] Bridge-core processes attestation and mints wrapped tokens
- [ ] Wrapped token balance verified on Cosmos side
- [ ] Entire flow completes in < 60 seconds
- [ ] Reverse flow tested: burn on Cosmos → unlock on EVM
- [ ] Test script automated and runnable in CI

**Files**:
```
scripts/e2e-test.sh
scripts/e2e-test-bridge-flow.ts
```

---

## Summary

| Task ID | Title | Priority | Est. Hours | Status |
|---------|-------|----------|-----------|--------|
| P2-RELAY-001 | Configure Hermes IBC Relayer | P0 | 6 | To Do |
| P2-RELAY-002 | Hermes Failover & Redundancy | P1 | 4 | To Do |
| P2-RELAY-003 | EVM Event Observer Module | P0 | 12 | To Do |
| P2-RELAY-004 | Attestation Builder Module | P0 | 6 | To Do |
| P2-RELAY-005 | MPC Threshold Signer | P0 | 16 | To Do |
| P2-RELAY-006 | Cosmos Attestation Submitter | P0 | 6 | To Do |
| P2-RELAY-007 | Guardian Node Binary & CLI | P0 | 4 | To Do |
| P2-RELAY-008 | Monitoring Stack Setup | P1 | 6 | To Do |
| P2-RELAY-009 | Operational Runbooks | P1 | 3 | To Do |
| P2-RELAY-010 | E2E Relayer Integration Test | P0 | 8 | To Do |
| **Total** | | | **71** | |
