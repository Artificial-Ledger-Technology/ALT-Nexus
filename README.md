<p align="center">
  <img src="docs/alt-nexus-banner.png" alt="ALT-Nexus Banner" width="100%" />
</p>

<h1 align="center">ALT-Nexus</h1>

<p align="center">
  <strong>Cross-Chain Token Bridge — Powered by Cosmos SDK, IBC v2, and CosmWasm</strong>
</p>

<p align="center">
  A trust-minimized, gas-efficient bridge for transferring assets between multiple blockchains with sub-minute finality.
</p>

<p align="center">
  <a href="#architecture"><img src="https://img.shields.io/badge/Architecture-Cosmos_SDK-6366F1?style=for-the-badge&logo=cosmos&logoColor=white" alt="Cosmos SDK"/></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/Contracts-CosmWasm_2.0-8B5CF6?style=for-the-badge&logo=webassembly&logoColor=white" alt="CosmWasm"/></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/EVM-Solidity_0.8.24-363636?style=for-the-badge&logo=solidity&logoColor=white" alt="Solidity"/></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/Language-Rust-DEA584?style=for-the-badge&logo=rust&logoColor=black" alt="Rust"/></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/Frontend-Next.js_14-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge" alt="License"/></a>
</p>

<p align="center">
  <a href="#-key-metrics">Key Metrics</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-supported-chains">Chains</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-development-roadmap">Roadmap</a> •
  <a href="#-security">Security</a> •
  <a href="#-documentation">Docs</a>
</p>

---

## 📊 Key Metrics

<table>
  <tr>
    <td align="center"><h3>5+</h3><sub>Supported Blockchains</sub></td>
    <td align="center"><h3>$50M+</h3><sub>Cross-Chain Volume Target</sub></td>
    <td align="center"><h3><1 min</h3><sub>Transaction Finality</sub></td>
    <td align="center"><h3>68</h3><sub>Engineering Tasks</sub></td>
    <td align="center"><h3>457+</h3><sub>Engineering Hours</sub></td>
  </tr>
</table>

---

## 🏗 Architecture

ALT-Nexus operates as a **sovereign Cosmos SDK appchain** with native IBC interoperability. It bridges assets between Cosmos-ecosystem chains (via IBC) and EVM chains (via a decentralized guardian network with MPC threshold signatures).

```
┌───────────────────────────────────────────────────────────────────────┐
│                         ALT-Nexus Architecture                        │
├───────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌──────────────┐    IBC v2 (Eureka)    ┌───────────────────────┐    │
│  │  Cosmos Hub   │◄───────────────────►│   ALT-Nexus Appchain   │    │
│  │  Osmosis      │    Native IBC        │   (Cosmos SDK +        │    │
│  │  Neutron      │    Channels          │    CometBFT +          │    │
│  │  Injective    │                      │    CosmWasm)            │    │
│  │  Celestia     │                      │                        │    │
│  └──────────────┘                      └───────────┬────────────┘    │
│                                                     │                 │
│                                         Light Client Proofs           │
│                                         + Guardian Attestations       │
│                                                     │                 │
│  ┌──────────────┐    Relayer Network    ┌───────────▼────────────┐   │
│  │  Ethereum     │◄───────────────────►│   EVM Bridge Contracts  │   │
│  │  Arbitrum     │    Threshold          │   (Solidity)            │   │
│  │  Base         │    Signatures         │   • BridgeVault.sol     │   │
│  │  Polygon      │    + Light Client     │   • TokenFactory.sol    │   │
│  │  BNB Chain    │    Proofs             │   • Guardian.sol        │   │
│  └──────────────┘                       └────────────────────────┘   │
│                                                                       │
│  ┌───────────────────────────────────────────────────────────────┐    │
│  │                   Frontend Dashboard (Next.js 14)              │    │
│  │   Bridge UI  •  Transaction Tracker  •  Analytics  •  Gov     │    │
│  └───────────────────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────────────────┘
```

### How It Works

<table>
<tr><th>EVM → Cosmos</th><th>Cosmos → EVM</th></tr>
<tr>
<td>

1. User deposits tokens into `BridgeVault.sol`
2. Guardian nodes observe the deposit event
3. MPC threshold signature generated
4. Attestation submitted to CosmWasm bridge
5. Wrapped tokens minted to user's Cosmos address

</td>
<td>

1. User burns wrapped tokens on ALT-Nexus
2. Burn proof constructed by relayer
3. Guardian network attests to the burn
4. `BridgeVault.sol` releases original tokens
5. User receives native tokens on EVM chain

</td>
</tr>
</table>

> **Cosmos ↔ Cosmos** transfers use native **IBC v2 (Eureka)** — fully trustless with on-chain light client verification. No guardian set required.

---

## ⚡ Tech Stack

### Core Infrastructure — Future-Proof for 5–10+ Years

| Layer | Technology | Why |
|:------|:-----------|:----|
| **Consensus** | CometBFT (Tendermint) v0.38+ | Battle-tested BFT with instant finality; 10K+ TPS; active 10-year roadmap |
| **Framework** | Cosmos SDK v0.50+ | Sovereign appchain with native IBC; modular architecture; 100+ production chains |
| **Cosmos Contracts** | CosmWasm 2.0 (Rust/WASM) | Memory-safe; sandboxed execution; reentrancy-proof actor model; W3C standard |
| **EVM Contracts** | Solidity 0.8.24+ | Industry standard; broadest EVM ecosystem; mature security tooling |
| **Interoperability** | IBC v2 Eureka | Trust-minimized; light-client verified; native Ethereum support; ZK-ready |
| **Relayer** | Hermes (ibc-rs) v1.8+ | Production IBC relayer in Rust; configurable packet filtering |
| **Threshold Crypto** | MPC / FROST / GG20 | No single signing key exists; distributed key generation; ECDSA compatible |

### Development Tooling

| Tool | Purpose |
|:-----|:--------|
| **Foundry** (forge, cast, anvil) | EVM dev/test/deploy — 10–100× faster than Hardhat |
| **cargo** / cargo-generate | Rust/CosmWasm build tooling |
| **cosmwasm-check** | WASM bytecode validation |
| **Next.js 14** (App Router) | SSR/RSC frontend framework |
| **CosmJS** / **Ethers.js v6** | Chain interaction libraries |
| **Docker Compose** | Local multi-chain testnet |
| **GitHub Actions** | CI/CD pipelines |
| **Grafana + Prometheus** | Monitoring & alerting |
| **Certora** / **Kani** | Formal verification (Solidity / Rust) |

---

## 🌐 Supported Chains

### Launch Chains (Phase 1–2)

| Chain | Type | Connection | Finality |
|:------|:-----|:-----------|:---------|
| **ALT-Nexus Appchain** | Cosmos SDK | Hub | ~6s |
| **Ethereum Mainnet** | EVM | IBC v2 Eureka | ~12s |
| **Osmosis** | Cosmos SDK | Native IBC | ~6s |

### Expansion Chains (Phase 4)

| Chain | Type | Connection | Finality |
|:------|:-----|:-----------|:---------|
| **Arbitrum One** | EVM L2 | Guardian + Light Client | <1s (soft) |
| **Neutron** | Cosmos SDK | Native IBC | ~6s |
| **Injective** | Cosmos SDK | Native IBC | ~1s |
| **Base** | EVM L2 (OP Stack) | Guardian + Light Client | ~2s |
| **Polygon PoS** | EVM | Guardian + Light Client | ~2s |

---

## 🚀 Quick Start

### Prerequisites

| Tool | Version | Install |
|:-----|:--------|:--------|
| Rust | 1.77+ (stable) | `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh` |
| Node.js | 20 LTS | [nodejs.org](https://nodejs.org/) |
| Foundry | Latest | `curl -L https://foundry.paradigm.xyz \| bash && foundryup` |
| Docker | 24+ | [docker.com](https://www.docker.com/) |

### Setup

```bash
# Clone the repository
git clone https://github.com/Artificial-Ledger-Technology/ALT-Nexus.git
cd ALT-Nexus

# Run the automated setup script
./scripts/setup.sh

# Or manually:

# 1. Install Rust WASM target
rustup target add wasm32-unknown-unknown

# 2. Install Node.js dependencies
npm install

# 3. Install Foundry dependencies
cd contracts/evm && forge install && cd ../..

# 4. Build all contracts
cargo build --workspace                                    # CosmWasm
cd contracts/evm && forge build && cd ../..                # EVM

# 5. Run all tests
cargo test --workspace                                     # CosmWasm tests
cd contracts/evm && forge test -vvv && cd ../..            # EVM tests
cd frontend && npm run test && cd ..                        # Frontend tests
```

### Local Multi-Chain Testnet

```bash
# Start a local Cosmos node + Anvil (EVM fork) + Hermes relayer
docker compose up -d

# Cosmos node:  http://localhost:26657  (CometBFT RPC)
# EVM node:     http://localhost:8545   (Anvil)
# Grafana:      http://localhost:3000   (Monitoring)
```

### Run the Frontend

```bash
cd frontend
npm run dev
# Open http://localhost:3000
```

---

## 📂 Repository Structure

```
ALT-Nexus/
│
├── contracts/
│   ├── cosmwasm/                    # 🦀 Rust — CosmWasm Bridge Contracts
│   │   ├── bridge-core/             #    Lock, mint, burn, unlock, IBC handlers
│   │   ├── token-factory/           #    Wrapped token creation & management
│   │   ├── guardian/                #    Guardian set & threshold attestation
│   │   ├── rate-limiter/            #    Sliding-window volume rate limiting
│   │   └── packages/
│   │       └── alt-nexus-types/     #    Shared Rust types & interfaces
│   │
│   └── evm/                         # ⟠  Solidity — EVM Bridge Contracts
│       ├── src/
│       │   ├── BridgeVault.sol      #    Token lock/unlock vault
│       │   ├── TokenFactory.sol     #    Wrapped ERC-20 deployment
│       │   ├── BridgeToken.sol      #    ERC-20 + EIP-2612 permit
│       │   ├── Guardian.sol         #    On-chain signature verification
│       │   └── libraries/
│       │       └── RateLimiter.sol  #    EVM-side rate limiting
│       ├── test/                    #    Foundry unit + fuzz + invariant tests
│       └── script/                  #    Deployment scripts
│
├── relayer/
│   ├── config/hermes/               # 🔗 Hermes IBC Relayer configuration
│   ├── guardian/                    # 🛡️  Guardian Node (Rust binary)
│   │   ├── src/
│   │   │   ├── observer/           #    EVM event listener + reorg protection
│   │   │   ├── attestation/        #    Attestation builder & validator
│   │   │   ├── signer/             #    MPC threshold signature module
│   │   │   └── submitter/          #    Cosmos transaction submitter
│   │   └── config/
│   └── scripts/                     #    Relayer management scripts
│
├── frontend/                        # 🖥️  Next.js 14 App Router
│   ├── app/                         #    Pages: bridge, explorer, analytics, governance
│   ├── components/                  #    React components + design system
│   └── lib/                         #    Chain configs, wallet, fee estimation
│
├── infra/
│   ├── docker/                      # 🐳 Docker: Cosmos node + Anvil + Hermes
│   └── monitoring/                  # 📊 Prometheus + Grafana dashboards
│
├── docs/                            # 📚 Phase documentation & kanban tasks
│   ├── PHASE_0_PROJECT_INITIALIZATION.md
│   ├── PHASE_1_CORE_BRIDGE_CONTRACTS.md
│   ├── PHASE_2_RELAYER_INFRASTRUCTURE.md
│   ├── PHASE_3_FRONTEND_DASHBOARD.md
│   ├── PHASE_4_MULTI_CHAIN_EXPANSION.md
│   ├── PHASE_5_SECURITY_AUDIT_HARDENING.md
│   ├── PHASE_6_MAINNET_LAUNCH_OPERATIONS.md
│   ├── CODE_REVIEW_PHASE0.md  ─┐
│   ├── CODE_REVIEW_PHASE1.md   │  Kanban tasks for
│   ├── CODE_REVIEW_PHASE2.md   │  GitHub Project boards
│   ├── CODE_REVIEW_PHASE3.md   │  (68 total tasks)
│   ├── CODE_REVIEW_PHASE4.md   │
│   ├── CODE_REVIEW_PHASE5.md   │
│   └── CODE_REVIEW_PHASE6.md  ─┘
│
├── scripts/                         # 🔧 Build, test, deploy utilities
├── Cargo.toml                       #    Rust workspace root
├── package.json                     #    npm workspace root
├── docker-compose.yml               #    Local testnet orchestration
└── README.md                        #    ← You are here
```

---

## 📅 Development Roadmap

```
Phase 0 ──── Phase 1 ──────────── Phase 2 ────────── Phase 3 ─────────
 Wk 1-2       Wk 3-8               Wk 7-12            Wk 9-14
  Init       Core Contracts       Relayer Infra      Frontend UI
  Setup      CosmWasm + EVM       Hermes + Guardian   Bridge + Analytics

                         Phase 4 ──────── Phase 5 ──────── Phase 6
                          Wk 13-18         Wk 17-22         Wk 21-26
                         Multi-Chain      Security Audit    Mainnet Launch
                         5+ Chains        Formal Verify     Staged Rollout
```

| Phase | Name | Duration | Tasks | Hours | Key Deliverables |
|:------|:-----|:---------|:------|:------|:-----------------|
| **0** | Project Initialization | Wk 1–2 | 10 | 15.5h | Monorepo, toolchains, CI/CD, Docker testnet |
| **1** | Core Bridge Contracts | Wk 3–8 | 12 | 98h | CosmWasm contracts, Solidity contracts, IBC handlers, >95% test coverage |
| **2** | Relayer Infrastructure | Wk 7–12 | 10 | 71h | Hermes config, Guardian node, MPC signer, monitoring |
| **3** | Frontend Dashboard | Wk 9–14 | 9 | 74h | Bridge UI, wallet integration, tx tracker, analytics |
| **4** | Multi-Chain Expansion | Wk 13–18 | 8 | 46h | 5+ chain support, fee normalization, dynamic routing |
| **5** | Security Audit & Hardening | Wk 17–22 | 9 | 88h+ | 2× external audits, formal verification, bug bounty |
| **6** | Mainnet Launch | Wk 21–26 | 10 | 65h | Canary → full launch, 24/7 monitoring, governance |
| | | **Total** | **68** | **457.5h** | |

> For detailed task breakdowns with acceptance criteria and file lists, see `docs/CODE_REVIEW_PHASE*.md`.

---

## 🛡️ Security

### Trust Minimization Model

| Connection | Trust Level | Verification Method |
|:-----------|:------------|:-------------------|
| **Cosmos ↔ Cosmos** | 🟢 Trustless | On-chain light client verification via CometBFT |
| **Cosmos ↔ EVM** (IBC v2) | 🟡 Trust-minimized | Bidirectional light client proofs |
| **EVM ↔ EVM** (via hub) | 🟠 Guardian-secured | MPC threshold signatures (t-of-n) + fraud proofs |

### Defense-in-Depth Layers

```
┌─────────────────────────────────────────────────────────────────┐
│  Layer 1: Contract Security                                      │
│  CosmWasm actor model (no reentrancy) • Rust memory safety       │
│  Solidity CEI pattern • ReentrancyGuard • Access control         │
├─────────────────────────────────────────────────────────────────┤
│  Layer 2: Cryptographic Security                                 │
│  IBC light client proofs • MPC threshold signatures              │
│  EIP-712 domain separation • Nonce-based replay protection       │
├─────────────────────────────────────────────────────────────────┤
│  Layer 3: Economic Security                                      │
│  Guardian staking/slashing • Rate limiting (sliding window)      │
│  Circuit breakers • Maximum transfer caps • Timelock governance  │
├─────────────────────────────────────────────────────────────────┤
│  Layer 4: Operational Security                                   │
│  Multi-sig admin • Emergency pause • Key rotation                │
│  24/7 monitoring • Incident response plan • Bug bounty ($250K+) │
└─────────────────────────────────────────────────────────────────┘
```

### Critical Invariant

```
∀ token T, ∀ chain pair (source, destination):
    locked_amount(source, T) == wrapped_total_supply(destination, T)
```

This invariant is enforced by atomic operations, IBC acknowledgments, and formally verified via [Certora](https://www.certora.com/) (Solidity) and [Kani](https://model-checking.github.io/kani/) (Rust).

### Security Audits

| Audit | Firm | Status |
|:------|:-----|:-------|
| CosmWasm + Solidity Contracts | TBD (Tier 1) | Planned — Phase 5 |
| CosmWasm + Solidity Contracts | TBD (Tier 1) | Planned — Phase 5 |
| Formal Verification | Internal (Certora + Kani) | Planned — Phase 5 |
| Penetration Testing | TBD | Planned — Phase 5 |
| Bug Bounty | Immunefi | Planned — Phase 5 |

---

## 🧪 Testing Strategy

ALT-Nexus employs a **5-layer testing pyramid** to ensure production-grade reliability:

| Layer | Tool | What It Tests | Coverage |
|:------|:-----|:-------------|:---------|
| **Unit** | `cargo test` / `forge test` | Individual functions and state transitions | >95% |
| **Integration** | `cw-multi-test` / Forge multi-contract | Cross-contract flows (lock→mint, burn→unlock) | All flows |
| **Fuzz** | `cargo-fuzz` / `forge --fuzz-runs 10000` | Random inputs to find edge cases | All entry points |
| **Invariant** | `forge test --match-contract Invariant` | Economic guarantees hold under any sequence | Critical invariants |
| **E2E** | Docker multi-chain testnet | Full bridge flow across real chains | Happy + error paths |

### Run Tests

```bash
# All CosmWasm tests
cargo test --workspace

# All EVM tests with verbose output
cd contracts/evm && forge test -vvv

# EVM fuzz tests (10,000 runs)
cd contracts/evm && forge test --fuzz-runs 10000

# EVM invariant tests
cd contracts/evm && forge test --match-contract Invariant

# EVM gas report
cd contracts/evm && forge test --gas-report

# Frontend tests
cd frontend && npm run test

# Full E2E (requires Docker)
docker compose up -d && ./scripts/e2e-test.sh
```

---

## 📚 Documentation

### Phase Documentation

Each phase has two companion documents:

| Document | Purpose |
|:---------|:--------|
| `PHASE_X_*.md` | Technical specification, architecture, deliverables, exit criteria |
| `CODE_REVIEW_PHASEX.md` | Kanban tasks with IDs, acceptance criteria, file lists — GitHub-ready |

| Phase | Documentation | Kanban |
|:------|:-------------|:-------|
| Phase 0 — Initialization | [`PHASE_0_PROJECT_INITIALIZATION.md`](docs/PHASE_0_PROJECT_INITIALIZATION.md) | [`CODE_REVIEW_PHASE0.md`](docs/CODE_REVIEW_PHASE0.md) |
| Phase 1 — Contracts | [`PHASE_1_CORE_BRIDGE_CONTRACTS.md`](docs/PHASE_1_CORE_BRIDGE_CONTRACTS.md) | [`CODE_REVIEW_PHASE1.md`](docs/CODE_REVIEW_PHASE1.md) |
| Phase 2 — Relayer | [`PHASE_2_RELAYER_INFRASTRUCTURE.md`](docs/PHASE_2_RELAYER_INFRASTRUCTURE.md) | [`CODE_REVIEW_PHASE2.md`](docs/CODE_REVIEW_PHASE2.md) |
| Phase 3 — Frontend | [`PHASE_3_FRONTEND_DASHBOARD.md`](docs/PHASE_3_FRONTEND_DASHBOARD.md) | [`CODE_REVIEW_PHASE3.md`](docs/CODE_REVIEW_PHASE3.md) |
| Phase 4 — Multi-Chain | [`PHASE_4_MULTI_CHAIN_EXPANSION.md`](docs/PHASE_4_MULTI_CHAIN_EXPANSION.md) | [`CODE_REVIEW_PHASE4.md`](docs/CODE_REVIEW_PHASE4.md) |
| Phase 5 — Security | [`PHASE_5_SECURITY_AUDIT_HARDENING.md`](docs/PHASE_5_SECURITY_AUDIT_HARDENING.md) | [`CODE_REVIEW_PHASE5.md`](docs/CODE_REVIEW_PHASE5.md) |
| Phase 6 — Launch | [`PHASE_6_MAINNET_LAUNCH_OPERATIONS.md`](docs/PHASE_6_MAINNET_LAUNCH_OPERATIONS.md) | [`CODE_REVIEW_PHASE6.md`](docs/CODE_REVIEW_PHASE6.md) |

---

## 🤝 Contributing

We welcome contributions from the community. Please read our [Contributing Guide](CONTRIBUTING.md) before submitting a Pull Request.

### Development Workflow

```
1. Fork the repository
2. Create a feature branch:   git checkout -b feature/your-feature
3. Write code + tests
4. Ensure all checks pass:    cargo test && forge test && npm run lint
5. Commit (conventional):     git commit -m "feat: add token registry"
6. Push and open a PR
```

### Commit Convention

We use [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Usage |
|:-------|:------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `chore:` | Maintenance (deps, CI, configs) |
| `docs:` | Documentation changes |
| `test:` | Test additions or modifications |
| `refactor:` | Code refactoring (no behavior change) |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🔗 Links

| Resource | Link |
|:---------|:-----|
| **Repository** | [github.com/Artificial-Ledger-Technology/ALT-Nexus](https://github.com/Artificial-Ledger-Technology/ALT-Nexus) |
| **Cosmos SDK** | [cosmos.network](https://cosmos.network/) |
| **IBC Protocol** | [ibcprotocol.dev](https://ibcprotocol.dev/) |
| **CosmWasm** | [cosmwasm.com](https://cosmwasm.com/) |
| **Foundry** | [getfoundry.sh](https://getfoundry.sh/) |
| **CometBFT** | [cometbft.com](https://cometbft.com/) |

---

<p align="center">
  <sub>Built with 🦀 Rust, ⟠ Solidity, and ⚛️ React by the <a href="https://github.com/Artificial-Ledger-Technology">Artificial Ledger Technology</a> team.</sub>
</p>

<p align="center">
  <sub>© 2026 ALT-Nexus. All rights reserved.</sub>
</p>
