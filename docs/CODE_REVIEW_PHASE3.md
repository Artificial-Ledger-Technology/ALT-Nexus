# Phase 3: Frontend Dashboard — Code Review & Kanban Tasks

> **Timeline**: Weeks 9–14  
> **Priority**: High — user-facing application  
> **Tech Stack**: Next.js 14, TypeScript, CosmJS, Ethers.js v6, TanStack Query, Framer Motion  
> **Dependencies**: Phase 1 (contract ABIs), Phase 2 (partial)

---

## Overview

This phase builds the production frontend for the ALT-Nexus bridge. Tasks progress from design system → wallet integration → bridge UI → tracking → analytics → governance.

---

## Task Breakdown

---

### P3-FE-001: Create Design System & Component Library

**Title**: Build Core Design System with Theme, Typography, and Base Components

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 8 |
| Dependencies | Phase 0 (Next.js initialized) |
| Labels | `frontend`, `design`, `components`, `phase-3` |

**Description**:  
Create the foundational design system with CSS variables, theme provider (dark/light), typography scale, and base components (Button, Card, Input, Modal, Badge, Spinner).

**Acceptance Criteria**:
- [ ] CSS variables for colors, spacing, typography, border-radius, shadows
- [ ] Dark mode (default) and light mode theme with toggle
- [ ] Inter font (body) and JetBrains Mono (monospace) loaded via `next/font`
- [ ] Base components: Button (primary, secondary, ghost), Card (glass, solid), Input, Modal, Badge, Spinner, Tooltip
- [ ] All components typed with TypeScript interfaces
- [ ] Framer Motion animation utilities (fade, slide, scale)
- [ ] Storybook-like visual test page (`/dev/components`)
- [ ] Components responsive across breakpoints (375px, 768px, 1024px, 1920px)

**Files**:
```
frontend/app/globals.css
frontend/components/ui/Button.tsx
frontend/components/ui/Card.tsx
frontend/components/ui/Input.tsx
frontend/components/ui/Modal.tsx
frontend/components/ui/Badge.tsx
frontend/components/ui/Spinner.tsx
frontend/components/ui/Tooltip.tsx
frontend/components/ui/index.ts
frontend/lib/theme.ts
```

---

### P3-FE-002: Implement Multi-Wallet Integration

**Title**: Build Wallet Connection for Cosmos (Keplr/Leap) and EVM (MetaMask/WalletConnect)

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 10 |
| Dependencies | P3-FE-001 |
| Labels | `frontend`, `wallet`, `web3`, `phase-3` |

**Description**:  
Implement multi-chain wallet connection supporting both Cosmos and EVM wallets. Create a unified wallet context with connection state management.

**Acceptance Criteria**:
- [ ] `WalletProvider` context wrapping the entire app
- [ ] Keplr wallet detection, connection, and chain switching
- [ ] MetaMask connection via EIP-6963 (multi-injected provider discovery)
- [ ] Leap wallet support (Keplr-compatible API)
- [ ] WalletConnect v2 integration
- [ ] Wallet connection modal with wallet list and icons
- [ ] Address display with copy and explorer link
- [ ] Auto-reconnect on page reload (persisted connection)
- [ ] Network switching prompts when wrong network detected
- [ ] Disconnect functionality
- [ ] Unit tests for wallet state management

**Files**:
```
frontend/lib/wallet/WalletProvider.tsx
frontend/lib/wallet/cosmos.ts
frontend/lib/wallet/evm.ts
frontend/lib/wallet/types.ts
frontend/components/wallet/ConnectButton.tsx
frontend/components/wallet/WalletModal.tsx
frontend/components/wallet/AddressDisplay.tsx
```

---

### P3-FE-003: Build Chain & Token Configuration Service

**Title**: Create Chain Registry and Token List Configuration

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 4 |
| Dependencies | P3-FE-001 |
| Labels | `frontend`, `config`, `chains`, `phase-3` |

**Description**:  
Create the chain and token configuration layer that defines supported chains, RPC endpoints, contract addresses, and token metadata.

**Acceptance Criteria**:
- [ ] Chain config type: chain ID, name, icon, RPC URLs, explorer URL, bridge contract address
- [ ] Token config type: symbol, name, decimals, icon, contract address per chain
- [ ] Chain registry for all supported chains (mainnet + testnet)
- [ ] Token list with all bridgeable tokens
- [ ] Chain compatibility matrix (which chains can bridge to which)
- [ ] Runtime validation with Zod schemas
- [ ] Environment-based config switching (testnet vs mainnet)

**Files**:
```
frontend/lib/chains/registry.ts
frontend/lib/chains/tokens.ts
frontend/lib/chains/types.ts
frontend/lib/chains/compatibility.ts
```

---

### P3-FE-004: Build Bridge Interface Page

**Title**: Implement the Core Bridge UI with Token Selection, Amount Input, and Fee Estimation

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 16 |
| Dependencies | P3-FE-002, P3-FE-003 |
| Labels | `frontend`, `bridge`, `ui`, `phase-3` |

**Description**:  
Build the main bridge page with source/destination chain selection, token selection, amount input with balance queries, fee estimation, and the review/confirm flow.

**Acceptance Criteria**:
- [ ] Source chain selector (dropdown with chain icons)
- [ ] Source token selector (searchable list with user balances)
- [ ] Amount input with MAX button and USD conversion
- [ ] Destination chain selector (auto-filtered based on compatibility)
- [ ] Destination address (auto-from wallet or manual input)
- [ ] Fee estimation display (bridge fee, gas fee, estimated time)
- [ ] Review modal with all transfer details
- [ ] Confirm button triggers wallet signature
- [ ] Transaction submitted toast notification
- [ ] Loading states for balance queries and fee estimation
- [ ] Error handling (insufficient balance, network error, wallet rejected)
- [ ] Swap direction button (reverse source ↔ destination)
- [ ] Mobile responsive layout
- [ ] Unit tests for bridge form validation

**Files**:
```
frontend/app/bridge/page.tsx
frontend/components/bridge/BridgeForm.tsx
frontend/components/bridge/ChainSelector.tsx
frontend/components/bridge/TokenSelector.tsx
frontend/components/bridge/AmountInput.tsx
frontend/components/bridge/FeeEstimate.tsx
frontend/components/bridge/ReviewModal.tsx
frontend/lib/bridge/estimate.ts
frontend/lib/bridge/execute.ts
```

---

### P3-FE-005: Build Transaction Tracker

**Title**: Implement Real-Time Transaction Status Tracking with Step-by-Step Progress

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 10 |
| Dependencies | P3-FE-004 |
| Labels | `frontend`, `tracker`, `realtime`, `phase-3` |

**Description**:  
Build the transaction tracker page showing step-by-step progress for cross-chain transfers with real-time status updates.

**Acceptance Criteria**:
- [ ] Transaction detail page (`/explorer/[txHash]`)
- [ ] Step-by-step progress visualization (deposit → confirmation → relay → mint → complete)
- [ ] Real-time updates via WebSocket (fallback to polling)
- [ ] Each step shows: status icon, timestamp, chain explorer link
- [ ] Animated progress between steps
- [ ] Browser push notification on completion (with user permission)
- [ ] Transaction history list page (`/explorer`)
- [ ] Search by transaction hash or address
- [ ] Filter by status, chain, token, date range
- [ ] Local transaction history persisted in localStorage

**Files**:
```
frontend/app/explorer/page.tsx
frontend/app/explorer/[txHash]/page.tsx
frontend/components/explorer/TxProgress.tsx
frontend/components/explorer/TxHistory.tsx
frontend/components/explorer/TxSearch.tsx
frontend/lib/explorer/status.ts
frontend/lib/explorer/websocket.ts
```

---

### P3-FE-006: Build Analytics Dashboard

**Title**: Create Analytics Page with TVL, Volume, and Transfer Metrics

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 8 |
| Dependencies | P3-FE-003 |
| Labels | `frontend`, `analytics`, `charts`, `phase-3` |

**Description**:  
Build the analytics dashboard with key bridge metrics, charts, and chain-specific breakdowns.

**Acceptance Criteria**:
- [ ] Summary cards: TVL, 24h Volume, Total Transfers, Average Time
- [ ] TVL line chart (7d, 30d, 90d, all-time toggles)
- [ ] Volume bar chart by chain
- [ ] Transfer count area chart
- [ ] Chain breakdown table (TVL, volume, transfers per chain)
- [ ] Token breakdown table (TVL, volume per token)
- [ ] Auto-refresh every 30 seconds
- [ ] Responsive layout (charts stack on mobile)
- [ ] Loading skeletons while data fetches

**Files**:
```
frontend/app/analytics/page.tsx
frontend/components/analytics/MetricCard.tsx
frontend/components/analytics/TVLChart.tsx
frontend/components/analytics/VolumeChart.tsx
frontend/components/analytics/ChainBreakdown.tsx
frontend/lib/analytics/queries.ts
```

---

### P3-FE-007: Build Governance Interface

**Title**: Create Governance Pages for Proposal Viewing and Voting

| Field | Value |
|-------|-------|
| Priority | P2 — Medium |
| Estimated Hours | 6 |
| Dependencies | P3-FE-002 |
| Labels | `frontend`, `governance`, `phase-3` |

**Description**:  
Build the governance section with proposal listing, detail view, and voting interface.

**Acceptance Criteria**:
- [ ] Proposal list page with status filters (Active, Passed, Rejected)
- [ ] Proposal cards with title, status badge, voting progress bar, deadline
- [ ] Proposal detail page with full description (markdown rendered)
- [ ] Vote buttons (Yes, No, Abstain, No with Veto) with wallet signing
- [ ] Voting power display for connected wallet
- [ ] Quorum progress indicator
- [ ] Vote confirmation modal
- [ ] Vote history for connected address

**Files**:
```
frontend/app/governance/page.tsx
frontend/app/governance/[proposalId]/page.tsx
frontend/components/governance/ProposalCard.tsx
frontend/components/governance/VotePanel.tsx
frontend/lib/governance/queries.ts
```

---

### P3-FE-008: SEO, Accessibility, and Performance Optimization

**Title**: Implement SEO Metadata, WCAG Accessibility, and Performance Optimization

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 4 |
| Dependencies | P3-FE-004 through P3-FE-007 |
| Labels | `frontend`, `seo`, `a11y`, `performance`, `phase-3` |

**Description**:  
Add SEO metadata, ensure WCAG 2.1 AA accessibility compliance, and optimize performance for Lighthouse scores.

**Acceptance Criteria**:
- [ ] Page-specific `<title>` and `<meta description>` tags
- [ ] Open Graph and Twitter Card metadata for social sharing
- [ ] `robots.txt` and `sitemap.xml` generated
- [ ] All interactive elements keyboard-navigable
- [ ] ARIA labels on all non-text elements
- [ ] Color contrast meets WCAG AA standards
- [ ] Focus indicators visible
- [ ] Lighthouse Performance > 90
- [ ] Lighthouse Accessibility > 90
- [ ] Bundle size analysis and optimization (tree shaking, dynamic imports)

**Files**:
```
frontend/app/layout.tsx (updated metadata)
frontend/public/robots.txt
frontend/app/sitemap.ts
```

---

### P3-FE-009: Frontend Testing Suite

**Title**: Write Unit Tests (Vitest) and E2E Tests (Playwright) for Bridge Flow

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 8 |
| Dependencies | P3-FE-004, P3-FE-005 |
| Labels | `frontend`, `testing`, `phase-3` |

**Description**:  
Write comprehensive unit tests for all components and E2E tests for the critical bridge flow.

**Acceptance Criteria**:
- [ ] Vitest configured for React component testing
- [ ] Unit tests for: BridgeForm validation, ChainSelector, TokenSelector, AmountInput
- [ ] Unit tests for: wallet connection state, fee estimation
- [ ] Unit tests for: TxProgress step transitions
- [ ] Playwright configured for E2E testing
- [ ] E2E test: connect wallet → select chain → select token → enter amount → review → confirm
- [ ] E2E test: search transaction by hash → view progress
- [ ] E2E test: navigate analytics page → verify charts render
- [ ] All tests pass in CI (`ci-frontend.yml`)

**Files**:
```
frontend/vitest.config.ts
frontend/tests/components/BridgeForm.test.tsx
frontend/tests/components/ChainSelector.test.tsx
frontend/tests/e2e/bridge-flow.spec.ts
frontend/tests/e2e/explorer.spec.ts
frontend/playwright.config.ts
```

---

## Summary

| Task ID | Title | Priority | Est. Hours | Status |
|---------|-------|----------|-----------|--------|
| P3-FE-001 | Design System & Component Library | P0 | 8 | To Do |
| P3-FE-002 | Multi-Wallet Integration | P0 | 10 | To Do |
| P3-FE-003 | Chain & Token Configuration | P0 | 4 | To Do |
| P3-FE-004 | Bridge Interface Page | P0 | 16 | To Do |
| P3-FE-005 | Transaction Tracker | P0 | 10 | To Do |
| P3-FE-006 | Analytics Dashboard | P1 | 8 | To Do |
| P3-FE-007 | Governance Interface | P2 | 6 | To Do |
| P3-FE-008 | SEO, Accessibility, Performance | P1 | 4 | To Do |
| P3-FE-009 | Frontend Testing Suite | P0 | 8 | To Do |
| **Total** | | | **74** | |
