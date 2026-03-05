# Phase 6: Mainnet Launch & Operations — Code Review & Kanban Tasks

> **Timeline**: Weeks 21–26  
> **Priority**: Critical — production launch  
> **Tech Stack**: All (Rust, Solidity, Next.js, Docker, Hermes, Guardian, Grafana)  
> **Dependencies**: Phase 5 (security audit cleared)

---

## Overview

This phase deploys the bridge to production through a staged rollout (canary → limited → full), establishes 24/7 monitoring, activates on-chain governance, and creates all operational documentation.

---

## Task Breakdown

---

### P6-LAUNCH-001: Deploy ALT-Nexus Appchain to Mainnet

**Title**: Launch ALT-Nexus Cosmos Appchain with Validator Set

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 8 |
| Dependencies | Phase 5 (security cleared) |
| Labels | `deployment`, `cosmos`, `mainnet`, `phase-6` |

**Description**:  
Deploy the ALT-Nexus appchain with initial validator set, genesis configuration, and CosmWasm module enabled.

**Acceptance Criteria**:
- [ ] Genesis file finalized with initial validators, token distribution, and module parameters
- [ ] Chain binary built from audited source code (reproducible build)
- [ ] Validators coordinated and genesis signed
- [ ] Chain launches and produces blocks
- [ ] CometBFT RPC, REST API, and gRPC endpoints accessible
- [ ] Block explorer deployed for ALT-Nexus chain
- [ ] CosmWasm module enabled and accepting contract uploads

**Files**:
```
infra/mainnet/genesis.json
infra/mainnet/validator-setup.md
```

---

### P6-LAUNCH-002: Deploy CosmWasm Contracts to Mainnet

**Title**: Store and Instantiate All Bridge Contracts on ALT-Nexus Appchain

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 4 |
| Dependencies | P6-LAUNCH-001 |
| Labels | `deployment`, `cosmwasm`, `mainnet`, `phase-6` |

**Description**:  
Upload WASM bytecodes and instantiate all bridge contracts with production parameters.

**Acceptance Criteria**:
- [ ] bridge-core contract instantiated with production config
- [ ] token-factory contract instantiated and linked to bridge-core
- [ ] guardian contract instantiated with production guardian set
- [ ] rate-limiter contract instantiated with production limits
- [ ] All contract addresses documented
- [ ] Admin ownership correctly set to multi-sig governance
- [ ] Smoke test: query each contract returns expected state

**Files**:
```
scripts/deploy-cosmwasm-mainnet.sh
docs/deployment/mainnet-contract-addresses.md
```

---

### P6-LAUNCH-003: Deploy EVM Contracts to All Chains

**Title**: Deploy and Verify Bridge Contracts on Ethereum + L2s

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 6 |
| Dependencies | P6-LAUNCH-002 |
| Labels | `deployment`, `evm`, `mainnet`, `phase-6` |

**Description**:  
Deploy all EVM contracts to Ethereum, Arbitrum, Base, and Polygon mainnets. Verify on block explorers.

**Acceptance Criteria**:
- [ ] BridgeVault, TokenFactory, Guardian, RateLimiter deployed to Ethereum mainnet
- [ ] Same contracts deployed to Arbitrum, Base, and Polygon
- [ ] All contracts verified on respective explorers (Etherscan, Arbiscan, Basescan, Polygonscan)
- [ ] Admin ownership set to multi-sig wallet per chain
- [ ] Guardian set initialized on each chain
- [ ] Rate limits configured per production spec
- [ ] Smoke test: deposit and withdraw test with small amounts

**Files**:
```
contracts/evm/script/DeployMainnet.s.sol
docs/deployment/evm-contract-addresses.md
```

---

### P6-LAUNCH-004: Establish Production IBC Channels

**Title**: Create IBC Channels to Osmosis, Neutron, and Injective Mainnets

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 4 |
| Dependencies | P6-LAUNCH-001 |
| Labels | `deployment`, `ibc`, `mainnet`, `phase-6` |

**Description**:  
Create and verify IBC channels between ALT-Nexus and all Cosmos mainnet chains.

**Acceptance Criteria**:
- [ ] IBC clients created on ALT-Nexus ↔ Osmosis
- [ ] IBC clients created on ALT-Nexus ↔ Neutron
- [ ] IBC clients created on ALT-Nexus ↔ Injective
- [ ] Channels opened and Hermes relaying test packets
- [ ] Channel IDs documented for all connections
- [ ] Client update frequency verified (trusting period adequate)

**Files**:
```
relayer/config/hermes/mainnet-config.toml
docs/deployment/ibc-channels.md
```

---

### P6-LAUNCH-005: Launch Guardian Network

**Title**: Start Production Guardian Nodes with MPC Key Generation

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 6 |
| Dependencies | P6-LAUNCH-003 |
| Labels | `deployment`, `guardian`, `mainnet`, `phase-6` |

**Description**:  
Coordinate guardian node operators, execute DKG ceremony, and start the production guardian network.

**Acceptance Criteria**:
- [ ] All guardian node operators onboarded and nodes configured
- [ ] DKG ceremony completed — all guardians hold key shares
- [ ] Guardian public key registered on all chains (Cosmos + EVM)
- [ ] All guardian nodes online and submitting attestations
- [ ] Quorum verification test: submit test attestation and verify on-chain
- [ ] Guardian monitoring dashboard shows all nodes healthy

**Files**:
```
docs/deployment/guardian-network-setup.md
```

---

### P6-LAUNCH-006: Deploy Frontend to Production

**Title**: Deploy Next.js Frontend to Production CDN with Custom Domain

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 3 |
| Dependencies | P6-LAUNCH-002, P6-LAUNCH-003 |
| Labels | `deployment`, `frontend`, `mainnet`, `phase-6` |

**Description**:  
Deploy the frontend to a production CDN (Vercel or Cloudflare Pages) with the custom domain, SSL, and production environment variables.

**Acceptance Criteria**:
- [ ] Frontend deployed to production CDN
- [ ] Custom domain configured with SSL
- [ ] Production environment variables set (contract addresses, RPC URLs)
- [ ] CDN caching configured for static assets
- [ ] CSP (Content Security Policy) headers configured
- [ ] Lighthouse scores: Performance > 90, Accessibility > 90
- [ ] OG image and social sharing metadata verified

**Files**:
```
frontend/.env.production
docs/deployment/frontend-deployment.md
```

---

### P6-LAUNCH-007: Execute Canary Deployment

**Title**: Run Canary Phase with Allowlisted Testers and Capped Volume

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 20 (5–7 days monitoring) |
| Dependencies | P6-LAUNCH-001 through P6-LAUNCH-006 |
| Labels | `launch`, `canary`, `testing`, `phase-6` |

**Description**:  
Execute the canary deployment with allowlisted addresses and volume caps. Monitor 24/7 for 5–7 days.

**Acceptance Criteria**:
- [ ] Allowlist configured in bridge contracts (100 addresses)
- [ ] Volume caps set: $100K total / $10K per transaction
- [ ] 50+ successful bridge transfers completed
- [ ] Zero failed transfers (excluding user error)
- [ ] Average transfer time < 60 seconds
- [ ] No security incidents
- [ ] Monitoring alerts tested (at least 1 test alert triggered and resolved)
- [ ] User feedback collected from testers
- [ ] Canary sign-off by core team

**Files**:
```
docs/launch/canary-checklist.md
docs/launch/canary-results.md
```

---

### P6-LAUNCH-008: Execute Full Launch

**Title**: Remove Volume Caps and Open Bridge to Public

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 4 |
| Dependencies | P6-LAUNCH-007 (canary success) |
| Labels | `launch`, `mainnet`, `production`, `phase-6` |

**Description**:  
Remove allowlist restrictions, raise volume caps, and open the bridge to the public. Activate on-chain governance.

**Acceptance Criteria**:
- [ ] Allowlist removed — open access to all addresses
- [ ] Volume caps raised to production limits (governance-configurable)
- [ ] On-chain governance activated (proposals can be submitted)
- [ ] Announcement published (blog post, social media)
- [ ] Support channels staffed (Discord, Telegram)
- [ ] On-call rotation active for 24/7 coverage

**Files**:
```
docs/launch/full-launch-checklist.md
```

---

### P6-LAUNCH-009: Production Monitoring & Alerting Finalization

**Title**: Finalize Production Dashboards and Alert Rules

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 4 |
| Dependencies | P6-LAUNCH-006 |
| Labels | `monitoring`, `production`, `phase-6` |

**Description**:  
Finalize all production monitoring dashboards and alert rules based on canary phase learnings.

**Acceptance Criteria**:
- [ ] All Grafana dashboards updated with production endpoints
- [ ] Alert thresholds refined based on canary data
- [ ] PagerDuty / Slack integration verified
- [ ] On-call schedule created and published
- [ ] SLA monitoring configured (uptime, transfer time)
- [ ] Monthly reporting automation set up

**Files**:
```
infra/monitoring/production/prometheus.yml
infra/monitoring/production/alert-rules.yml
docs/operations/on-call-schedule.md
```

---

### P6-LAUNCH-010: Write Post-Launch Operational Documentation

**Title**: Create All Operational Runbooks and Architecture Documentation

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 6 |
| Dependencies | All P6-LAUNCH tasks |
| Labels | `documentation`, `operations`, `phase-6` |

**Description**:  
Write comprehensive operational documentation for ongoing bridge maintenance and operations.

**Acceptance Criteria**:
- [ ] Architecture overview document with diagrams
- [ ] Deployment runbook (step-by-step, repeatable)
- [ ] Contract upgrade procedure (UUPS + CosmWasm migration)
- [ ] Key rotation procedure
- [ ] On-call guide (what to monitor, when to escalate)
- [ ] Post-mortem template
- [ ] Quarterly review checklist (security, governance, performance)
- [ ] All documents reviewed by operations team

**Files**:
```
docs/operations/architecture-overview.md
docs/operations/deployment-runbook.md
docs/operations/upgrade-procedure.md
docs/operations/key-rotation.md
docs/operations/on-call-guide.md
docs/operations/post-mortem-template.md
docs/operations/quarterly-review.md
```

---

## Summary

| Task ID | Title | Priority | Est. Hours | Status |
|---------|-------|----------|-----------|--------|
| P6-LAUNCH-001 | Deploy Appchain | P0 | 8 | To Do |
| P6-LAUNCH-002 | Deploy CosmWasm Contracts | P0 | 4 | To Do |
| P6-LAUNCH-003 | Deploy EVM Contracts | P0 | 6 | To Do |
| P6-LAUNCH-004 | IBC Channels | P0 | 4 | To Do |
| P6-LAUNCH-005 | Guardian Network | P0 | 6 | To Do |
| P6-LAUNCH-006 | Frontend Deployment | P0 | 3 | To Do |
| P6-LAUNCH-007 | Canary Deployment | P0 | 20 | To Do |
| P6-LAUNCH-008 | Full Launch | P0 | 4 | To Do |
| P6-LAUNCH-009 | Monitoring Finalization | P0 | 4 | To Do |
| P6-LAUNCH-010 | Operational Documentation | P1 | 6 | To Do |
| **Total** | | | **65** | |

---

## Grand Total — All Phases

| Phase | Tasks | Estimated Hours |
|-------|-------|----------------|
| Phase 0 — Project Initialization | 10 | 15.5 |
| Phase 1 — Core Bridge Contracts | 12 | 98 |
| Phase 2 — Relayer Infrastructure | 10 | 71 |
| Phase 3 — Frontend Dashboard | 9 | 74 |
| Phase 4 — Multi-Chain Expansion | 8 | 46 |
| Phase 5 — Security Audit & Hardening | 9 | 88 (+audit firm time) |
| Phase 6 — Mainnet Launch & Operations | 10 | 65 |
| **Grand Total** | **68 tasks** | **457.5 hours** |
