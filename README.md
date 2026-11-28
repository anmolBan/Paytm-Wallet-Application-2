# Paytm Wallet

[![CI](https://github.com/anmolBan/Paytm-Wallet-Application-2/actions/workflows/ci.yml/badge.svg)](https://github.com/anmolBan/Paytm-Wallet-Application-2/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A Paytm-style digital wallet built as a **Turborepo** monorepo. Users can top up their wallet from a (simulated) bank, send money to other users peer-to-peer, and see their transaction history. Bank top-ups are confirmed asynchronously through a **webhook** service, the same way real payment gateways work.

## Architecture

```text
┌─────────────┐   1. start on-ramp    ┌──────────────────────┐
│  user-app   │ ────────────────────▶ │ hdfc-bank-dummy-api  │  (simulated bank, :3004)
│ (Next.js)   │                       └──────────┬───────────┘
│   :3000     │                                  │ 2. payment result
└──────┬──────┘                                  ▼
       │                              ┌──────────────────────┐
       │  reads balance / txns        │    bank-webhook      │  (Express, :3005)
       │                              │ verifies + credits   │
       ▼                              └──────────┬───────────┘
┌───────────────────────────────────────────────▼──────────┐
│                 PostgreSQL (via Prisma, @repo/db)         │
└───────────────────────────────────────────────────────────┘
```

## Apps and packages

| Path | Description |
|---|---|
| `apps/user-app` | Next.js wallet app: sign up / sign in (NextAuth), dashboard, add money, P2P transfers, transaction history |
| `apps/merchant-app` | Next.js app for merchants |
| `apps/bank-webhook` | Express service that receives bank callbacks, validates them and credits balances in a DB transaction |
| `apps/hdfc-bank-dummy-api` | Express service that simulates a bank's payment API |
| `packages/db` | Prisma schema and client (User, Merchant, Balance, OnRampTransaction, p2pTransfer, …) |
| `packages/ui` | Shared React components |
| `packages/store` | Shared client state |
| `packages/zod-types` | Shared Zod validation schemas |

## Tech stack

Next.js 14 · React · TypeScript · NextAuth · Express · Prisma · PostgreSQL · Zod · Tailwind CSS · Turborepo · Docker

## Getting started

**Prerequisites:** Node.js 20+, npm 10+, and a PostgreSQL database.

```bash
git clone https://github.com/anmolBan/Paytm-Wallet-Application-2.git
cd Paytm-Wallet-Application-2
npm install
```

Create the env files from the examples and fill in your values:

```bash
cp packages/db/.env.example packages/db/.env                       # DATABASE_URL
cp apps/user-app/.env.example apps/user-app/.env                   # NEXTAUTH_URL, NEXT_PUBLIC_HDFC_URL, ...
cp apps/bank-webhook/.env.example apps/bank-webhook/.env           # HDFC_SECRET
cp apps/hdfc-bank-dummy-api/.env.example apps/hdfc-bank-dummy-api/.env   # HDFC_URL, WEBHOOK_URL
```

Generate the Prisma client, run migrations and start everything:

```bash
npm run generate:db
cd packages/db && npx prisma migrate dev && cd ../..
npm run dev
```

### Docker

Each service has its own Dockerfile, and `docker-compose.yaml` runs the published images:

```bash
docker compose up
```

## Development

```bash
npm run build     # build all apps and packages
npm run lint      # lint all workspaces
npm run format    # format with Prettier
```

CI builds the whole monorepo on every push and pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © Anmol Bansal
