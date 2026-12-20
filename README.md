# Signals

Automated trading signal platform focused on **Gold (XAU/USD)**, crypto, and **Solana meme coins**.

Built as a full-stack web app + Telegram Mini App with Arabic RTL interface, dark/light mode, authentication, subscriptions, and real-time signals.

---

## Overview

- **Frontend**: React 19 + TypeScript + Vite + Tailwind CSS v4
- **Backend**: Express + TypeScript (`tsx`) with persistent SQLite
- **Auth & Billing**: Server-side sessions, roles, balances, deposit intents, subscriptions
- **Meme Coins (Solana)**: Cached DexScreener proxy, risk scoring, watchlists, Telegram notifications
- **Telegram**: Fully integrated Mini App + bot

> **Disclaimer**: All signals and analysis are for educational/informational purposes only and do not constitute financial advice. Crypto and meme coin trading involves high risk of capital loss.

---

## Requirements

- **Node.js** `>= 22.13.0`

## Quick Start

```bash
git clone https://github.com/Amarov007/signals.git
cd signals
npm install

cp .env.example .env
# Edit .env (SESSION_SECRET, ADMIN_EMAILS, ADMIN_PASSWORD, etc.)

npm run dev
```

### Production

```bash
npm run build
npm start
```

---

## Key Environment Variables

| Variable | Description |
|----------|-------------|
| `SESSION_SECRET` | Long random secret for signing sessions |
| `ADMIN_EMAILS` | Admin email(s) |
| `ADMIN_PASSWORD` | Initial admin password |
| `DATA_DIR` | Persistent data folder |
| `TELEGRAM_BOT_TOKEN` | Required in production |

---

## License

Private / All rights reserved.
