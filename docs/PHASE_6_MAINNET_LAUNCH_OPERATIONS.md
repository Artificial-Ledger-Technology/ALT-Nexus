# Phase 6: Mainnet Launch & Operations

> **Timeline**: Weeks 21–26  
> **Priority**: Critical — production deployment  
> **Status**: Not Started  
> **Dependencies**: Phase 5 (security audit cleared)

---

## Table of Contents

1. [Phase Objectives](#1-phase-objectives)
2. [Deployment Strategy](#2-deployment-strategy)
3. [Staged Rollout Plan](#3-staged-rollout-plan)
4. [Production Monitoring](#4-production-monitoring)
5. [On-Chain Governance](#5-on-chain-governance)
6. [Operational Documentation](#6-operational-documentation)
7. [Post-Launch Activities](#7-post-launch-activities)
8. [Deliverables Checklist](#8-deliverables-checklist)
9. [Exit Criteria](#9-exit-criteria)

---

## 1. Phase Objectives

Deploy ALT-Nexus to production with a staged rollout, production-grade monitoring, governance activation, and operational documentation for long-term maintenance.

- **Canary deployment**: Limited-access launch with capped volume
- **Full deployment**: Open access after canary validation
- **Monitoring**: Production dashboards with 24/7 alerting
- **Governance**: On-chain governance activation for decentralized upgrades
- **Documentation**: Runbooks, SOPs, architecture docs for ongoing operations

---

## 2. Deployment Strategy

### Contract Deployment Order

| Step | Action | Chain(s) | Verification |
|------|--------|----------|-------------|
| 1 | Deploy ALT-Nexus appchain genesis | ALT-Nexus | Chain starts producing blocks |
| 2 | Deploy CosmWasm contracts | ALT-Nexus | Contracts instantiated, queries work |
| 3 | Deploy EVM contracts — Ethereum | Ethereum | Etherscan verified |
| 4 | Deploy EVM contracts — L2s | Arbitrum, Base, Polygon | Explorer verified |
| 5 | Establish IBC channels — Cosmos | Osmosis, Neutron, Injective | Hermes relays test packet |
| 6 | Start guardian network | All EVM chains | Guardians online, DKG complete |
| 7 | Start Hermes relayers | All IBC channels | Packets relayed |
| 8 | Deploy frontend | CDN (Vercel/Cloudflare) | Domain resolves, app loads |

### Deployment Tooling

| Tool | Purpose |
|------|---------|
| `forge script` | Deterministic EVM contract deployment |
| `wasmd tx wasm store/instantiate` | CosmWasm contract deployment |
| `hermes create channel` | IBC channel establishment |
| GitHub Actions | Deployment automation with approval gates |
| Vercel / Cloudflare Pages | Frontend deployment with preview URLs |

---

## 3. Staged Rollout Plan

### Stage 1: Canary (Week 21–22)

| Parameter | Value |
|-----------|-------|
| Access | Allowlisted addresses only (100 testers) |
| Volume cap | $100K total / $10K per transaction |
| Chains | ALT-Nexus + Ethereum + Osmosis only |
| Monitoring | 24/7 by core team |
| Duration | 5–7 days minimum |

**Canary Success Criteria**:
- 50+ successful bridge transfers
- Zero failed transfers (that aren't user error)
- Average transfer time < 60s
- No security incidents
- Monitoring catches at least 1 test alert

### Stage 2: Limited Launch (Week 23–24)

| Parameter | Value |
|-----------|-------|
| Access | Open to public |
| Volume cap | $5M total / $100K per transaction |
| Chains | All supported chains (5+) |
| Monitoring | 24/7 by core team |
| Duration | 7–14 days |

**Limited Launch Criteria**:
- 500+ successful transfers
- Error rate < 0.1%
- No critical incidents
- Volume sustained without degradation

### Stage 3: Full Launch (Week 25–26)

| Parameter | Value |
|-----------|-------|
| Access | Open to public |
| Volume cap | $50M+ (governance-configurable) |
| Chains | All supported chains |
| Monitoring | 24/7 automated + on-call rotation |
| Duration | Ongoing |

---

## 4. Production Monitoring

### Dashboard Requirements

| Dashboard | Metrics |
|-----------|---------|
| **Bridge Health** | TVL, 24h volume, transfer count, success rate, avg time |
| **Chain Status** | Block height, sync status, RPC health per chain |
| **Relayer Health** | Hermes packet throughput, queue depth, gas balance |
| **Guardian Network** | Guardian uptime, attestation latency, quorum success rate |
| **Alerts** | Active alerts, recent incidents, on-call status |

### On-Call Rotation

| Role | Responsibility | Escalation |
|------|---------------|------------|
| Tier 1 | Monitor alerts, triage issues | Escalate if unresolved in 15 min |
| Tier 2 | Debug and resolve infrastructure issues | Escalate if unresolved in 1 hour |
| Tier 3 | Contract-level issues, emergency pause | Team-wide incident response |

### SLAs

| Metric | Target |
|--------|--------|
| Bridge uptime | 99.9% (8.7 hours downtime/year) |
| Transfer completion | < 60 seconds (P95) |
| Alert response | < 15 minutes (Critical/High) |
| Incident resolution | < 4 hours (Critical) |

---

## 5. On-Chain Governance

### Governance Parameters

| Parameter | Value |
|-----------|-------|
| Voting period | 7 days |
| Quorum | 33% of staked tokens |
| Pass threshold | 50% + 1 |
| Veto threshold | 33.4% (No with Veto) |
| Deposit required | 100 ALT tokens |
| Timelock after passing | 72 hours |

### Governable Parameters

| Parameter | Current Value | Range |
|-----------|--------------|-------|
| Rate limit per token | Configurable | $0 – $100M/day |
| Bridge fee basis points | 10 bps (0.1%) | 0 – 100 bps |
| Guardian quorum threshold | 2n/3 + 1 | n/2 + 1 to n |
| Timelock delay | 72 hours | 24 – 168 hours |
| Max transfer amount | $100K | $0 – unlimited |

---

## 6. Operational Documentation

### Documents Required

| Document | Purpose |
|----------|---------|
| Architecture Overview | High-level system diagram for new team members |
| Deployment Runbook | Step-by-step deployment procedure |
| Incident Response Plan | How to handle security incidents |
| Key Rotation Procedure | Guardian key rotation steps |
| Upgrade Procedure | Contract upgrade process with safety checks |
| On-Call Guide | What to monitor, when to escalate |
| Post-Mortem Template | Standardized incident post-mortem format |

---

## 7. Post-Launch Activities

### Week 1 Post-Launch

- [ ] Monitor all dashboards continuously
- [ ] Address any user-reported issues
- [ ] Collect user feedback on bridge UX
- [ ] Review gas consumption and optimize if needed

### Month 1 Post-Launch

- [ ] Performance analysis report
- [ ] Security metrics review (any bounty submissions?)
- [ ] Volume analysis vs. targets ($50M+ goal)
- [ ] Community AMA / governance discussion
- [ ] Plan Phase 7 (if applicable): additional chain integrations, advanced features

### Ongoing

- [ ] Weekly on-chain metrics report
- [ ] Monthly security review
- [ ] Quarterly governance parameter review
- [ ] Dependency updates and security patches

---

## 8. Deliverables Checklist

- [ ] ALT-Nexus appchain deployed and producing blocks
- [ ] All CosmWasm contracts deployed and verified
- [ ] All EVM contracts deployed and verified on explorers
- [ ] All IBC channels established and relaying
- [ ] Guardian network operational with full quorum
- [ ] Frontend deployed and accessible via custom domain
- [ ] Canary phase completed successfully
- [ ] Limited launch completed successfully
- [ ] Full launch volume caps set and governance active
- [ ] Production monitoring dashboards live
- [ ] On-call rotation established
- [ ] All operational documentation written
- [ ] Post-launch monitoring plan in place

---

## 9. Exit Criteria

Phase 6 is complete when:

1. **Bridge is live**: Users can bridge tokens between 5+ chains in production
2. **Volume targets progressing**: Bridge is processing transactions and growing toward $50M+ volume
3. **Transfer time met**: <60 second finality on all supported path
4. **Monitoring 24/7**: Dashboards live, alerts configured, on-call rotation active
5. **Governance active**: On-chain governance proposals can be created and voted on
6. **Documentation complete**: All operational runbooks and architecture docs published
7. **Stability**: 7 consecutive days with zero critical incidents after full launch
