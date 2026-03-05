# Phase 3: Frontend Dashboard

> **Timeline**: Weeks 9–14  
> **Priority**: High — user-facing bridge interface  
> **Status**: Not Started  
> **Dependencies**: Phase 1 (contract ABIs), Phase 2 (partial — relayer APIs)

---

## Table of Contents

1. [Phase Objectives](#1-phase-objectives)
2. [UI/UX Architecture](#2-uiux-architecture)
3. [Wallet Integration](#3-wallet-integration)
4. [Bridge Interface](#4-bridge-interface)
5. [Transaction Tracker](#5-transaction-tracker)
6. [Analytics Dashboard](#6-analytics-dashboard)
7. [Governance Interface](#7-governance-interface)
8. [Tech Stack & Libraries](#8-tech-stack--libraries)
9. [Deliverables Checklist](#9-deliverables-checklist)
10. [Exit Criteria](#10-exit-criteria)

---

## 1. Phase Objectives

Build a premium, production-grade frontend dashboard that enables users to bridge tokens between supported chains, track transactions, view analytics, and participate in governance.

- **Bridge UI**: Token selection, chain selection, amount input, fee estimation, one-click bridging
- **Transaction Tracker**: Real-time status tracking with step-by-step progress visualization
- **Analytics**: Bridge volume, TVL, transaction counts, chain-specific metrics
- **Governance**: Proposal viewing, voting, delegation
- **Wallet Support**: Keplr (Cosmos), MetaMask (EVM), Leap (Cosmos), WalletConnect

---

## 2. UI/UX Architecture

### Page Structure (App Router)

```
frontend/app/
├── layout.tsx              # Root layout (header, footer, providers)
├── page.tsx                # Landing / Hero page
├── bridge/
│   └── page.tsx            # Main bridge interface
├── explorer/
│   ├── page.tsx            # Transaction explorer
│   └── [txHash]/
│       └── page.tsx        # Transaction detail view
├── analytics/
│   └── page.tsx            # Bridge analytics dashboard
├── governance/
│   ├── page.tsx            # Proposal list
│   └── [proposalId]/
│       └── page.tsx        # Proposal detail & voting
└── api/
    ├── bridge/
    │   └── estimate/route.ts   # Fee estimation API
    └── tx/
        └── [hash]/route.ts     # Transaction status API
```

### Design System

| Element | Specification |
|---------|--------------|
| Color scheme | Dark mode primary, light mode secondary |
| Primary gradient | `#6366F1` → `#8B5CF6` (indigo to violet) |
| Accent | `#10B981` (emerald for success), `#F59E0B` (amber for pending) |
| Typography | Inter (body), JetBrains Mono (addresses/hashes) |
| Border radius | 12px (cards), 8px (buttons), 24px (pills) |
| Animations | Framer Motion, 200ms ease-in-out transitions |
| Glass effects | `backdrop-blur: 12px` on cards over gradients |

---

## 3. Wallet Integration

### Supported Wallets

| Wallet | Chain Type | Library |
|--------|-----------|---------|
| Keplr | Cosmos | `@keplr-wallet/types` + CosmJS |
| Leap | Cosmos | Keplr-compatible API |
| MetaMask | EVM | Ethers.js v6 + EIP-6963 |
| Rabby | EVM | EIP-6963 multi-injected provider |
| WalletConnect | Both | WalletConnect v2 |

### Multi-Chain Wallet Context

```typescript
interface WalletState {
  cosmos: {
    connected: boolean;
    address: string | null;
    chainId: string | null;
    signer: OfflineSigner | null;
  };
  evm: {
    connected: boolean;
    address: string | null;
    chainId: number | null;
    provider: BrowserProvider | null;
  };
}
```

---

## 4. Bridge Interface

### Bridge Flow UX

1. **Select Source Chain** → dropdown with chain icons and names
2. **Select Source Token** → searchable token list with balances
3. **Enter Amount** → with MAX button and USD conversion
4. **Select Destination Chain** → auto-filtered compatible chains
5. **Destination Address** → auto-populated from connected wallet, or manual entry
6. **Fee Estimation** → show bridge fee, gas fee, estimated time
7. **Review** → summary modal with all details
8. **Confirm** → wallet signature prompt
9. **Track** → redirect to transaction tracker

### Fee Estimation

```typescript
interface BridgeEstimate {
  bridgeFee: {
    amount: string;
    token: string;
    usdValue: string;
  };
  gasFee: {
    sourceChain: string;
    destinationChain: string;
    totalUsd: string;
  };
  estimatedTime: string;    // e.g., "~45 seconds"
  exchangeRate: string;     // Source token → destination token
  slippage: string;         // Expected slippage (should be 0 for bridge)
  minimumReceived: string;
}
```

---

## 5. Transaction Tracker

### Status Steps

| Step | Status | Icon |
|------|--------|------|
| 1. Deposit Submitted | Pending → Confirmed | Clock → Check |
| 2. Source Chain Confirmation | Waiting → Confirmed | Spinner → Check |
| 3. Relayer Processing | Waiting → In Progress → Complete | Spinner → Dots → Check |
| 4. Destination Chain Minting | Waiting → Confirmed | Spinner → Check |
| 5. Transfer Complete | — → Complete | — → Celebration |

### Real-Time Updates

- WebSocket connection for live status updates
- Fallback to 5-second polling
- Push notification (browser) when transfer completes
- Transaction history persisted in localStorage + optional account linking

---

## 6. Analytics Dashboard

### Metrics Displayed

| Metric | Source | Update Frequency |
|--------|--------|-----------------|
| Total Value Locked (TVL) | On-chain queries | 30s |
| 24h Bridge Volume | Event indexer | 30s |
| Total Transfers | Event indexer | 30s |
| Average Transfer Time | Computed | 5min |
| Active Chains | Config | Static |
| Supported Tokens | Contract registry | 5min |
| Volume by Chain | Event indexer | 30s |
| Volume by Token | Event indexer | 30s |

### Charts

- **TVL over time**: Line chart (7d, 30d, 90d, all-time)
- **Volume by chain**: Stacked bar chart
- **Transfer count**: Area chart with trend line
- **Average time**: Line chart with SLA threshold line

---

## 7. Governance Interface

### Features

- **Proposal List**: Active, passed, rejected proposals with voting progress
- **Proposal Detail**: Full description, voting options, quorum progress
- **Vote**: Cast vote (Yes / No / Abstain / No with Veto) via wallet signature
- **Delegation**: Delegate voting power to another address

---

## 8. Tech Stack & Libraries

| Library | Version | Purpose |
|---------|---------|---------|
| Next.js | 14+ | App framework with SSR/RSC |
| React | 18+ | UI library |
| TypeScript | 5+ | Type safety |
| CosmJS (cosmjs) | 0.32+ | Cosmos chain interaction |
| Ethers.js | 6+ | EVM chain interaction |
| TanStack Query | 5+ | Data fetching and caching |
| Framer Motion | 11+ | Animations |
| Recharts | 2+ | Charts and analytics |
| Zustand | 4+ | State management |
| Zod | 3+ | Runtime type validation |
| Vitest | 1+ | Unit testing |
| Playwright | 1+ | E2E browser testing |

---

## 9. Deliverables Checklist

- [ ] Landing page with project overview and call-to-action
- [ ] Bridge interface with chain/token selection and amount input
- [ ] Fee estimation API and display
- [ ] Multi-wallet integration (Keplr, MetaMask, Leap, WalletConnect)
- [ ] Transaction confirmation and signing flow
- [ ] Real-time transaction tracker with step-by-step progress
- [ ] Transaction history (local + on-chain)
- [ ] Analytics dashboard with TVL, volume, and transfer metrics
- [ ] Charts (TVL over time, volume by chain, transfer count)
- [ ] Governance proposal list and detail pages
- [ ] Voting interface
- [ ] Responsive design (desktop + mobile)
- [ ] Dark mode (default) + light mode toggle
- [ ] SEO metadata on all pages
- [ ] Unit tests for all components (Vitest)
- [ ] E2E tests for bridge flow (Playwright)
- [ ] Accessibility audit (WCAG 2.1 AA)

---

## 10. Exit Criteria

Phase 3 is complete when:

1. **Bridge flow works**: User can connect wallet → select tokens → bridge → track transaction
2. **All wallets connect**: Keplr, MetaMask, and at least one additional wallet
3. **Analytics load**: Dashboard shows real-time TVL and volume metrics
4. **Governance works**: User can view proposals and cast votes
5. **Responsive**: Works on desktop (1920px) and mobile (375px)
6. **Tests pass**: Unit + E2E tests green in CI
7. **Lighthouse score**: Performance > 90, Accessibility > 90
