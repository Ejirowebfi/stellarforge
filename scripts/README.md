# Scripts

This directory contains helper scripts for contributors.

## pre-commit

A git pre-commit hook that automatically checks code formatting and linting before each commit.

### Installation

```bash
cp scripts/pre-commit .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

See [CONTRIBUTING.md](../CONTRIBUTING.md#pre-commit-hook-optional-but-recommended) for more details.

## seed.sh

Deploys and initializes all five StellarForge contracts with realistic sample data on a local or testnet Stellar network. Safe to run multiple times — already-deployed contracts are skipped.

### Usage

```bash
# Requires a funded identity named "seed-admin":
stellar keys generate seed-admin --network standalone --fund

bash scripts/seed.sh [--network standalone|testnet]
```

Override the identity or network via environment variables:

```bash
IDENTITY=my-key NETWORK=testnet bash scripts/seed.sh
```

Contract IDs are persisted to `.seed-state` in the project root.
