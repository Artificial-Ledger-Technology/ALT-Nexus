# Phase 0: Project Initialization

> **Timeline**: Weeks 1–2  
> **Priority**: Critical — all subsequent phases depend on this  
> **Status**: Not Started

---

## Table of Contents

1. [Phase Objectives](#1-phase-objectives)
2. [Tech Stack & Toolchain](#2-tech-stack--toolchain)
3. [Monorepo Architecture](#3-monorepo-architecture)
4. [Environment Setup](#4-environment-setup)
5. [CI/CD Pipeline](#5-cicd-pipeline)
6. [Local Development Environment](#6-local-development-environment)
7. [Coding Standards & Quality Gates](#7-coding-standards--quality-gates)
8. [Deliverables Checklist](#8-deliverables-checklist)
9. [Exit Criteria](#9-exit-criteria)

---

## 1. Phase Objectives

This phase establishes the production-grade development foundation before a single line of bridge logic is written. Specifically:

- Scaffold a multi-language monorepo (Rust + TypeScript + Solidity)
- Install and configure all toolchains with pinned versions
- Set up CI/CD pipelines for all three language ecosystems
- Create a Docker Compose local testnet (Cosmos chain + EVM fork)
- Establish coding standards, linting, formatting, and commit hooks
- Generate project documentation structure

**Zero bridge logic is implemented in this phase.** The sole purpose is to guarantee that every subsequent phase starts from a verified, reproducible development environment.

---

## 2. Tech Stack & Toolchain

### Required System Dependencies

| Dependency | Version | Purpose |
|-----------|---------|---------|
| Rust (rustup) | 1.77+ (stable) | CosmWasm contracts, relayer, guardian node |
| `wasm32-unknown-unknown` target | Latest | WASM compilation target for CosmWasm |
| Node.js | 20 LTS | Frontend (Next.js), scripting, package management |
| npm | 10+ | Package management with workspaces |
| Foundry (forge, cast, anvil) | Latest nightly | EVM contract development, testing, local chain |
| Docker + Docker Compose | 24+ / v2+ | Multi-chain local testnet |
| Git | 2.40+ | Version control |
| cosmwasm-check | Latest | WASM bytecode validation |
| cargo-generate | Latest | CosmWasm project scaffolding |

### Pinned Configuration Files

| File | Purpose |
|------|---------|
| `rust-toolchain.toml` | Pin Rust version for all contributors |
| `.nvmrc` | Pin Node.js version |
| `foundry.toml` | Foundry compiler settings, optimizer, remappings |
| `.editorconfig` | Cross-editor formatting consistency |
| `.prettierrc` | TypeScript/JavaScript formatting |
| `clippy.toml` | Rust lint configuration |
| `rustfmt.toml` | Rust formatting |

---

## 3. Monorepo Architecture

```
ALT-Nexus/
├── .github/
│   ├── workflows/
│   │   ├── ci-cosmwasm.yml      # Rust/CosmWasm CI
│   │   ├── ci-evm.yml           # Foundry/Solidity CI
│   │   ├── ci-frontend.yml      # Next.js CI
│   │   └── ci-relayer.yml       # Relayer CI
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── pull_request_template.md
├── contracts/
│   ├── cosmwasm/                # Cargo workspace
│   │   ├── Cargo.toml           # Workspace root
│   │   ├── bridge-core/         # Core lock/mint/burn/unlock
│   │   ├── token-factory/       # Wrapped token minting
│   │   ├── guardian/            # Guardian set management
│   │   ├── rate-limiter/        # Volume rate limiting
│   │   └── packages/
│   │       └── alt-nexus-types/ # Shared types & interfaces
│   └── evm/                     # Foundry project
│       ├── foundry.toml
│       ├── src/
│       ├── test/
│       ├── script/
│       └── lib/                 # Git submodule deps (OpenZeppelin)
├── relayer/
│   ├── Cargo.toml
│   ├── config/
│   │   └── hermes/
│   └── src/
├── frontend/
│   ├── package.json
│   ├── next.config.js
│   ├── app/
│   ├── components/
│   └── lib/
├── infra/
│   ├── docker/
│   │   ├── cosmos-node/
│   │   │   └── Dockerfile
│   │   └── evm-fork/
│   │       └── Dockerfile
│   └── monitoring/
│       ├── prometheus.yml
│       └── grafana/
├── scripts/
│   ├── setup.sh                 # One-command dev setup
│   ├── build-all.sh
│   └── test-all.sh
├── docs/
│   ├── PHASE_0_PROJECT_INITIALIZATION.md
│   ├── CODE_REVIEW_PHASE0.md
│   └── ... (further phase docs)
├── Cargo.toml                   # Root Cargo workspace
├── package.json                 # Root npm workspace
├── docker-compose.yml
├── rust-toolchain.toml
├── .nvmrc
├── .editorconfig
├── .gitignore
├── .prettierrc
├── clippy.toml
├── rustfmt.toml
└── README.md
```

### Workspace Configuration

**Root `Cargo.toml`** (Rust workspace):
```toml
[workspace]
resolver = "2"
members = [
    "contracts/cosmwasm/bridge-core",
    "contracts/cosmwasm/token-factory",
    "contracts/cosmwasm/guardian",
    "contracts/cosmwasm/rate-limiter",
    "contracts/cosmwasm/packages/alt-nexus-types",
    "relayer",
]

[workspace.dependencies]
cosmwasm-std = "2.0"
cosmwasm-schema = "2.0"
cw-storage-plus = "2.0"
cw2 = "2.0"
cw20 = "2.0"
schemars = "0.8"
serde = { version = "1.0", features = ["derive"] }
thiserror = "1.0"
```

**Root `package.json`** (npm workspace):
```json
{
  "name": "alt-nexus",
  "private": true,
  "workspaces": ["frontend"],
  "scripts": {
    "dev": "npm run dev --workspace=frontend",
    "build": "npm run build --workspace=frontend",
    "test": "npm run test --workspace=frontend",
    "lint": "npm run lint --workspace=frontend"
  }
}
```

---

## 4. Environment Setup

### One-Command Setup Script

The `scripts/setup.sh` script validates all dependencies and reports missing tools:

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== ALT-Nexus Development Environment Setup ==="

# Check Rust
rustc --version || { echo "ERROR: Rust not installed. Run: curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh"; exit 1; }
rustup target add wasm32-unknown-unknown

# Check Node.js
node --version || { echo "ERROR: Node.js not installed."; exit 1; }

# Check Foundry
forge --version || { echo "ERROR: Foundry not installed. Run: curl -L https://foundry.paradigm.xyz | bash && foundryup"; exit 1; }

# Check Docker
docker --version || { echo "ERROR: Docker not installed."; exit 1; }
docker compose version || { echo "ERROR: Docker Compose not installed."; exit 1; }

# Install cargo tools
cargo install cosmwasm-check --locked 2>/dev/null || true
cargo install cargo-generate --locked 2>/dev/null || true

# Install npm dependencies
npm install

# Install Foundry dependencies
cd contracts/evm && forge install OpenZeppelin/openzeppelin-contracts --no-commit && cd ../..

echo "=== Setup Complete ==="
```

---

## 5. CI/CD Pipeline

### GitHub Actions — CosmWasm CI (`ci-cosmwasm.yml`)

```yaml
name: CosmWasm CI

on:
  push:
    paths: ['contracts/cosmwasm/**', 'Cargo.toml', 'Cargo.lock']
  pull_request:
    paths: ['contracts/cosmwasm/**', 'Cargo.toml', 'Cargo.lock']

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          targets: wasm32-unknown-unknown
          components: clippy, rustfmt
      - uses: Swatinem/rust-cache@v2
      - run: cargo fmt --all -- --check
      - run: cargo clippy --all-targets --all-features -- -D warnings
      - run: cargo test --workspace
      - run: |
          for contract in contracts/cosmwasm/*/; do
            if [ -f "$contract/Cargo.toml" ] && grep -q "crate-type.*cdylib" "$contract/Cargo.toml"; then
              cargo build --target wasm32-unknown-unknown --release --manifest-path "$contract/Cargo.toml"
            fi
          done
      - run: |
          for wasm in target/wasm32-unknown-unknown/release/*.wasm; do
            cosmwasm-check "$wasm"
          done
```

### GitHub Actions — EVM CI (`ci-evm.yml`)

```yaml
name: EVM CI

on:
  push:
    paths: ['contracts/evm/**']
  pull_request:
    paths: ['contracts/evm/**']

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
      - working-directory: contracts/evm
        run: forge build
      - working-directory: contracts/evm
        run: forge test -vvv
      - working-directory: contracts/evm
        run: forge test --gas-report
```

---

## 6. Local Development Environment

### Docker Compose Multi-Chain Testnet

```yaml
# docker-compose.yml
version: "3.9"
services:
  cosmos-node:
    build: ./infra/docker/cosmos-node
    ports:
      - "26657:26657"   # CometBFT RPC
      - "1317:1317"     # Cosmos REST API
      - "9090:9090"     # gRPC
    volumes:
      - cosmos-data:/root/.alt-nexus
    environment:
      - CHAIN_ID=alt-nexus-testnet-1
      - MONIKER=validator-1

  evm-fork:
    image: ghcr.io/foundry-rs/foundry:latest
    entrypoint: ["anvil", "--host", "0.0.0.0", "--port", "8545", "--chain-id", "31337"]
    ports:
      - "8545:8545"

  hermes-relayer:
    build: ./infra/docker/hermes
    depends_on:
      - cosmos-node
      - evm-fork
    volumes:
      - ./relayer/config/hermes:/root/.hermes

volumes:
  cosmos-data:
```

---

## 7. Coding Standards & Quality Gates

### Rust (CosmWasm / Relayer)

| Rule | Enforcement |
|------|-------------|
| `rustfmt` formatting | CI check (fail on diff) |
| `clippy` lints (all warnings = errors) | CI check with `-D warnings` |
| No `unsafe` code in contracts | CI grep check + clippy lint |
| All public functions documented | `#[deny(missing_docs)]` |
| Minimum 90% test coverage | `cargo-tarpaulin` in CI |

### Solidity (EVM Contracts)

| Rule | Enforcement |
|------|-------------|
| Solidity style guide compliance | `forge fmt` check in CI |
| NatSpec documentation on all public functions | Manual review + lint |
| No floating pragmas (pinned `^0.8.24`) | CI check |
| Gas optimization (optimizer runs: 200) | `forge test --gas-report` |
| Slither static analysis | CI step |

### TypeScript (Frontend)

| Rule | Enforcement |
|------|-------------|
| ESLint (strict config) | CI check |
| Prettier formatting | CI check |
| No `any` types | TypeScript strict mode |
| Import sorting (auto) | ESLint plugin |

### Git Workflow

| Practice | Configuration |
|----------|--------------|
| Conventional Commits | `commitlint` + Husky pre-commit hook |
| Branch naming | `feature/`, `fix/`, `chore/`, `docs/` prefixes |
| PR template | `.github/pull_request_template.md` |
| Mandatory review | GitHub branch protection (1+ approval) |

---

## 8. Deliverables Checklist

- [ ] Root monorepo initialized with all workspace configs
- [ ] Rust toolchain pinned via `rust-toolchain.toml`
- [ ] Node.js version pinned via `.nvmrc`
- [ ] All CosmWasm contract crate stubs created (compile-only)
- [ ] All EVM contract stubs created (compile-only)
- [ ] Frontend Next.js app initialized
- [ ] Docker Compose local testnet operational
- [ ] All 4 CI/CD pipelines green
- [ ] Git hooks (Husky) configured for commit linting + formatting
- [ ] `scripts/setup.sh` validates environment successfully
- [ ] `README.md` with project overview and setup instructions
- [ ] All Phase documentation files created in `docs/`

---

## 9. Exit Criteria

Phase 0 is complete when:

1. **All toolchains compile**: `cargo build --workspace`, `forge build`, `npm run build` succeed
2. **All tests pass**: `cargo test`, `forge test`, `npm run test` pass (even if tests are minimal stubs)
3. **CI pipelines green**: All 4 GitHub Actions workflows pass on a PR
4. **Docker testnet boots**: `docker compose up -d` starts both Cosmos and EVM nodes
5. **New contributor onboards in <30 minutes**: Any engineer can clone, run `scripts/setup.sh`, and have a working environment
