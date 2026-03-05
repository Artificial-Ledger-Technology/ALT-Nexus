# Phase 0: Project Initialization — Code Review & Kanban Tasks

> **Timeline**: Weeks 1–2  
> **Priority**: Critical — no other phase can begin without this  
> **Tech Stack**: Rust 1.77+, Foundry, Node.js 20 LTS, CosmWasm 2.0, Next.js 14, Docker

---

## Overview

This phase scaffolds the production-grade monorepo, installs tooling, and validates the development environment before writing a single line of contract or UI code. Every task in this phase is a **blocker** for Phase 1 and Phase 2.

---

## Task Breakdown

---

### P0-INIT-001: Create Monorepo Directory Structure

**Title**: Scaffold Root Monorepo with Rust, Foundry, and Next.js Workspaces

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 2 |
| Dependencies | None |
| Labels | `setup`, `infrastructure`, `phase-0` |

**Description**:  
Create the root project structure that separates CosmWasm contracts, EVM contracts, relayer, and frontend while keeping them in the same repository via Cargo workspaces (Rust) and npm workspaces (Node.js).

**Acceptance Criteria**:
- [ ] Root directory initialized with `Cargo.toml` (workspace) and `package.json` (workspaces)
- [ ] `contracts/cosmwasm/` directory created with sub-crate stubs: `bridge-core/`, `token-factory/`, `guardian/`, `rate-limiter/`, `packages/alt-nexus-types/`
- [ ] `contracts/evm/` directory created as a Foundry project
- [ ] `relayer/` directory created as a Rust crate
- [ ] `frontend/` directory created for Next.js app
- [ ] `infra/docker/` directory created for Docker configurations
- [ ] `docs/` directory created with all phase documentation
- [ ] `scripts/` directory created with utility scripts
- [ ] Root `Cargo.toml` defines workspace members
- [ ] Root `package.json` defines `"workspaces": ["frontend"]`

**Files to Create**:
```
Cargo.toml                              (workspace root)
package.json                            (npm workspace root)
contracts/cosmwasm/Cargo.toml           (sub-workspace)
contracts/cosmwasm/bridge-core/Cargo.toml
contracts/cosmwasm/bridge-core/src/lib.rs
contracts/cosmwasm/token-factory/Cargo.toml
contracts/cosmwasm/token-factory/src/lib.rs
contracts/cosmwasm/guardian/Cargo.toml
contracts/cosmwasm/guardian/src/lib.rs
contracts/cosmwasm/rate-limiter/Cargo.toml
contracts/cosmwasm/rate-limiter/src/lib.rs
contracts/cosmwasm/packages/alt-nexus-types/Cargo.toml
contracts/cosmwasm/packages/alt-nexus-types/src/lib.rs
contracts/evm/foundry.toml
contracts/evm/src/.gitkeep
contracts/evm/test/.gitkeep
contracts/evm/script/.gitkeep
relayer/Cargo.toml
relayer/src/main.rs
frontend/                               (Next.js init)
infra/docker/cosmos-node/Dockerfile
infra/docker/hermes/Dockerfile
scripts/setup.sh
scripts/build-all.sh
scripts/test-all.sh
docs/
```

---

### P0-INIT-002: Configure Rust Toolchain

**Title**: Pin Rust Toolchain and Configure CosmWasm Build Targets

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 1 |
| Dependencies | P0-INIT-001 |
| Labels | `setup`, `rust`, `phase-0` |

**Description**:  
Pin the Rust toolchain version for deterministic builds across all contributor machines. Configure the `wasm32-unknown-unknown` compilation target required for CosmWasm contracts.

**Acceptance Criteria**:
- [ ] `rust-toolchain.toml` created with pinned Rust stable version (1.77+)
- [ ] `wasm32-unknown-unknown` target listed in toolchain file
- [ ] `clippy` and `rustfmt` components included
- [ ] `rustfmt.toml` created with project formatting rules
- [ ] `clippy.toml` created with strict lint configuration
- [ ] `.cargo/config.toml` created with WASM build aliases
- [ ] `cargo build --workspace` compiles without errors
- [ ] `cargo build --target wasm32-unknown-unknown --release` compiles contract crates

**Files to Create**:
```
rust-toolchain.toml
rustfmt.toml
clippy.toml
.cargo/config.toml
```

---

### P0-INIT-003: Configure Foundry for EVM Contracts

**Title**: Initialize Foundry Project with OpenZeppelin Dependencies

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 1 |
| Dependencies | P0-INIT-001 |
| Labels | `setup`, `solidity`, `evm`, `phase-0` |

**Description**:  
Configure the Foundry project for EVM-side bridge contracts. Install OpenZeppelin contracts as a git submodule dependency. Set up the Solidity compiler version, optimizer settings, and remappings.

**Acceptance Criteria**:
- [ ] `contracts/evm/foundry.toml` configured with Solidity 0.8.24+, optimizer (200 runs), and remappings
- [ ] OpenZeppelin contracts v5.x installed as a Foundry dependency
- [ ] `forge build` compiles without errors
- [ ] `forge test` runs (even if no tests exist yet)
- [ ] Gas report generation configured
- [ ] Stub `Counter.sol` contract compiles as a smoke test (to be removed in Phase 1)

**Files to Create/Modify**:
```
contracts/evm/foundry.toml
contracts/evm/remappings.txt
contracts/evm/src/Counter.sol           (smoke test, delete in Phase 1)
contracts/evm/test/Counter.t.sol        (smoke test, delete in Phase 1)
```

---

### P0-INIT-004: Initialize Next.js 14 Frontend

**Title**: Scaffold Next.js 14 App Router Frontend with TypeScript

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 1 |
| Dependencies | P0-INIT-001 |
| Labels | `setup`, `frontend`, `typescript`, `phase-0` |

**Description**:  
Initialize the Next.js 14 frontend application with App Router, TypeScript strict mode, and the base configuration. No bridge UI logic — just the scaffolding.

**Acceptance Criteria**:
- [ ] Next.js 14 app created in `frontend/` with App Router
- [ ] TypeScript strict mode enabled
- [ ] ESLint configured with strict rules
- [ ] Prettier configured and integrated with ESLint
- [ ] `npm run dev` starts the development server
- [ ] `npm run build` produces a production build
- [ ] `npm run lint` passes with zero warnings
- [ ] Base layout with ALT-Nexus branding placeholder

**Files to Create**:
```
frontend/package.json
frontend/tsconfig.json
frontend/next.config.js
frontend/app/layout.tsx
frontend/app/page.tsx
frontend/app/globals.css
frontend/.eslintrc.json
```

---

### P0-INIT-005: Set Up Docker Compose Multi-Chain Testnet

**Title**: Create Local Development Testnet with Cosmos Node + Anvil (EVM)

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 3 |
| Dependencies | P0-INIT-001 |
| Labels | `setup`, `infrastructure`, `docker`, `phase-0` |

**Description**:  
Create a Docker Compose configuration that spins up a local Cosmos SDK node (with CosmWasm support) and an Anvil instance (EVM fork) for end-to-end development and testing.

**Acceptance Criteria**:
- [ ] `docker-compose.yml` defines `cosmos-node`, `evm-fork`, and `hermes-relayer` services
- [ ] Cosmos node Dockerfile builds a minimal CosmWasm-enabled chain from `wasmd`
- [ ] Anvil instance runs on port 8545 with chain ID 31337
- [ ] Cosmos node exposes CometBFT RPC (26657), REST (1317), and gRPC (9090)
- [ ] `docker compose up -d` starts all services within 60 seconds
- [ ] Health check endpoints respond for both chains
- [ ] Volume mounts persist chain state across restarts
- [ ] Genesis file pre-funds test accounts

**Files to Create**:
```
docker-compose.yml
infra/docker/cosmos-node/Dockerfile
infra/docker/cosmos-node/genesis.json
infra/docker/cosmos-node/entrypoint.sh
infra/docker/hermes/Dockerfile
infra/docker/hermes/config.toml
```

---

### P0-INIT-006: Configure CI/CD Pipelines

**Title**: Set Up GitHub Actions for All Language Ecosystems

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 3 |
| Dependencies | P0-INIT-002, P0-INIT-003, P0-INIT-004 |
| Labels | `setup`, `ci-cd`, `github-actions`, `phase-0` |

**Description**:  
Create four separate CI pipelines for CosmWasm (Rust), EVM (Foundry), Frontend (Next.js), and Relayer (Rust). Each pipeline runs on push/PR to its respective paths.

**Acceptance Criteria**:
- [ ] `ci-cosmwasm.yml` — runs `cargo fmt --check`, `clippy`, `cargo test`, WASM build, `cosmwasm-check`
- [ ] `ci-evm.yml` — runs `forge build`, `forge test`, gas report
- [ ] `ci-frontend.yml` — runs `npm ci`, `npm run lint`, `npm run build`, `npm run test`
- [ ] `ci-relayer.yml` — runs `cargo fmt`, `clippy`, `cargo test` for relayer crate
- [ ] All pipelines use caching (Rust cache, npm cache, Foundry cache)
- [ ] All pipelines pass on a clean PR to `main`

**Files to Create**:
```
.github/workflows/ci-cosmwasm.yml
.github/workflows/ci-evm.yml
.github/workflows/ci-frontend.yml
.github/workflows/ci-relayer.yml
```

---

### P0-INIT-007: Configure Git Hooks and Commit Conventions

**Title**: Set Up Husky, Commitlint, and PR Templates

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 1 |
| Dependencies | P0-INIT-004 |
| Labels | `setup`, `dx`, `phase-0` |

**Description**:  
Install Husky for Git hooks, configure commitlint for conventional commits, and create PR/issue templates for consistent contribution workflows.

**Acceptance Criteria**:
- [ ] Husky installed and configured with pre-commit hook
- [ ] Pre-commit hook runs `cargo fmt --check` and `prettier --check`
- [ ] Commitlint enforces conventional commit format (`feat:`, `fix:`, `chore:`, `docs:`)
- [ ] PR template created with checklist (description, testing, screenshots)
- [ ] Bug report and feature request issue templates created
- [ ] `CONTRIBUTING.md` with development workflow guide

**Files to Create**:
```
.husky/pre-commit
.commitlintrc.json
.github/pull_request_template.md
.github/ISSUE_TEMPLATE/bug_report.md
.github/ISSUE_TEMPLATE/feature_request.md
CONTRIBUTING.md
```

---

### P0-INIT-008: Create .gitignore and Environment Configuration

**Title**: Configure Git Ignore Rules and Environment Templates

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 0.5 |
| Dependencies | P0-INIT-001 |
| Labels | `setup`, `phase-0` |

**Description**:  
Create comprehensive `.gitignore` covering Rust, Node.js, Foundry, and Docker artifacts. Create `.env.example` templates for all services.

**Acceptance Criteria**:
- [ ] `.gitignore` covers: `target/`, `node_modules/`, `out/`, `cache/`, `.env`, build artifacts
- [ ] `.env.example` created with all required environment variables (no secrets)
- [ ] `.editorconfig` created for cross-editor consistency
- [ ] No secrets or private keys committed to repository

**Files to Create**:
```
.gitignore
.env.example
.editorconfig
```

---

### P0-INIT-009: Write README and Setup Documentation

**Title**: Create Comprehensive README with Architecture Overview and Quick Start

| Field | Value |
|-------|-------|
| Priority | P1 — High |
| Estimated Hours | 2 |
| Dependencies | P0-INIT-001 through P0-INIT-008 |
| Labels | `documentation`, `phase-0` |

**Description**:  
Write a production-quality README.md covering project overview, architecture diagram, tech stack, prerequisites, quick start guide, and development workflow.

**Acceptance Criteria**:
- [ ] Project name, description, and badges (CI status, license)
- [ ] Architecture diagram (text-based, matching the implementation plan)
- [ ] Tech stack table with version requirements
- [ ] Quick start guide (clone → setup → run → test)
- [ ] Directory structure explanation
- [ ] Development workflow (branch → code → test → PR)
- [ ] License information
- [ ] Contributing guidelines link

**Files to Create/Modify**:
```
README.md
```

---

### P0-INIT-010: Validate Full Environment End-to-End

**Title**: Run `scripts/setup.sh` and Verify All Components Build and Test

| Field | Value |
|-------|-------|
| Priority | P0 — Critical |
| Estimated Hours | 1 |
| Dependencies | All P0-INIT tasks |
| Labels | `validation`, `phase-0` |

**Description**:  
Execute the setup script on a clean clone of the repository and verify that all components compile, all tests pass, all CI pipelines are green, and the Docker testnet boots successfully.

**Acceptance Criteria**:
- [ ] `scripts/setup.sh` runs without errors on a fresh machine
- [ ] `cargo build --workspace` succeeds
- [ ] `cargo test --workspace` passes
- [ ] `forge build` succeeds (in `contracts/evm/`)
- [ ] `forge test` passes (in `contracts/evm/`)
- [ ] `npm run build` succeeds (in `frontend/`)
- [ ] `docker compose up -d` starts all services
- [ ] All CI workflows pass on a PR to `main`
- [ ] New contributor can onboard in < 30 minutes

---

## Summary

| Task ID | Title | Priority | Est. Hours | Status |
|---------|-------|----------|-----------|--------|
| P0-INIT-001 | Scaffold Root Monorepo | P0 | 2 | To Do |
| P0-INIT-002 | Configure Rust Toolchain | P0 | 1 | To Do |
| P0-INIT-003 | Configure Foundry for EVM | P0 | 1 | To Do |
| P0-INIT-004 | Initialize Next.js Frontend | P0 | 1 | To Do |
| P0-INIT-005 | Docker Compose Multi-Chain Testnet | P0 | 3 | To Do |
| P0-INIT-006 | Configure CI/CD Pipelines | P0 | 3 | To Do |
| P0-INIT-007 | Git Hooks and Commit Conventions | P1 | 1 | To Do |
| P0-INIT-008 | Gitignore and Environment Config | P1 | 0.5 | To Do |
| P0-INIT-009 | README and Documentation | P1 | 2 | To Do |
| P0-INIT-010 | Full Environment Validation | P0 | 1 | To Do |
| **Total** | | | **15.5** | |
