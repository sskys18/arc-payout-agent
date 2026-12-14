# Arc Payout Agent

A local demo for recurring USDC contractor payouts on Arc testnet. It combines a deterministic payout planner, a single-process runner, an append-only event ledger, and a Next.js operator dashboard. The mock mode demonstrates the full planning-to-receipt UI flow without sending transactions.

## Architecture

```text
Next.js dashboard
  | API routes
  v
@arc/payout: contractor store, due planner, payout runner
  | amounts, cadence, idempotency, ledger, transaction and signer primitives
  v
@arc/core
  |
  +--> Mock signer: local demo only, no chain calls
  +--> EOA fallback: Arc testnet transaction path
  +--> Circle Wallets adapter: stub, not wired for transfers
```

`@arc/core` contains shared amount, cadence, idempotency, ledger, transaction, Arcscan-link, and signer primitives. `@arc/payout` owns contractor storage, due-run planning, and the payout runner. The dashboard calls the local API routes and displays wallet status, due payouts, and receipts.

A run plans contractors due for their weekly or monthly schedule, then submits the payouts serially. The runner records planning, broadcast, and terminal events in the ledger and uses an in-process lock. These controls demonstrate duplicate suppression in a single process; they are not an exactly-once guarantee across process crashes, restarts, or multiple instances.

## Demo mode

With no `CIRCLE_API_KEY` or `EOA_PRIVATE_KEY`, the dashboard uses its mock signer and in-memory contractor store and ledger. It makes no on-chain calls. The displayed balance and transaction hashes are synthetic, and generated Arcscan links do not resolve to real transactions. Seeded contractors make the first due-run demo non-empty.

The mock flow is suitable for local walkthroughs only. No USDC moves in mock mode.

## Local setup

Requirements: Node.js 22 and npm 10.

```sh
npm install
npm run dev
```

Open the local URL printed by Next.js, usually `http://localhost:3000`. To use a different port:

```sh
npm run dev -w app -- -p 4311
```

Build and start the dashboard:

```sh
npm run build
npm run start
```

Run the core and payout package test suites:

```sh
npm test
```

## Testnet signer configuration

Copy `.env.example` to `.env` only when using the testnet path. Never use a production key or production funds.

| Variable | Purpose and current behavior |
| --- | --- |
| `EOA_PRIVATE_KEY` | Enables the local EOA fallback signer. It can submit testnet transactions, so protect the key and use a test wallet only. |
| `ARC_RPC_URL` | Arc RPC endpoint passed to the EOA fallback. |
| `USDC_ADDRESS` | USDC token address used by the dashboard and transfer path. |
| `CIRCLE_API_KEY` | Selects the Circle Wallets adapter, which is currently a stub and throws until API access is implemented. Setting this key does not enable Circle payouts. |
| `CIRCLE_WALLET_ID` | Wallet ID passed to the Circle adapter stub. |

With neither signer credential configured, the app stays in mock mode. The [Circle faucet](https://faucet.circle.com) can fund a testnet wallet for a real testnet transaction.

## Demo boundary and production gaps

This repository is an operator-dashboard demo, not a production payroll service or custody system.

- Contractor storage and the dashboard ledger use in-memory implementations and reset when the process restarts.
- The runner's lock is in-process only. Multi-instance operation needs durable storage, a distributed lock, recovery and reconciliation procedures, and monitoring.
- Mutation API routes do not have authentication. Keep the app local; do not expose it publicly with live credentials.
- The Circle Wallets signer is not implemented. The EOA fallback is a development/testnet path, not production custody.
- `DATABASE_URL` and `ADMIN_SECRET` are listed in the environment template as future deployment settings, but the current demo does not wire durable database storage or mutation-route authentication.
- Mock transaction hashes and balances are synthetic and must not be reported as on-chain activity.

See [`docs/demo-script.md`](docs/demo-script.md) for a walkthrough and [`docs/production-path.md`](docs/production-path.md) for the explicit work required before multi-instance or public operation.

## Repository layout

```text
packages/core/      @arc/core primitives
packages/payout/    @arc/payout store, planner, runner
app/                Next.js dashboard and API routes
docs/               Demo script and production-path notes
.env.example        Environment variable names and placeholders
```
