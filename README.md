# Telegram Bot Webhook

A multi-bot Telegram backend built with TypeScript, Express and [Telegraf](https://telegraf.js.org). One server hosts several bots, each on its own webhook path, with per-user stats stored in Firebase Firestore.

## Bots included

| Bot | Purpose | Main commands |
| --- | --- | --- |
| **Menfess** | Anonymous confessions posted to a channel. Requires a hashtag, enforces a character limit and a daily quota, and has a premium tier with higher limits. | `/start`, `/status`, `/about`, `/rules`, `/resetme` |
| **Promote** | Self-promotion ("send bio") posts to a channel, with the same hashtag, quota and premium rules. | `/start`, `/status`, `/about`, `/rules`, `/resetme` |
| **GCWatcher** | Group admin bot: spam scoring and automatic actions, mute and warning system, welcome and farewell messages, per-user stats and a leaderboard. | `/me`, `/leaderboard`, `/spam_check`, `/spam_stats`, `/member_info`, `/appeal_spam`; admin: `/warn`, `/mute`, `/unwarn`, `/reset_spam`, `/approve_appeal`, `/spam_whitelist`, `/spam_config`, `/send_ad` |

Every bot also answers `/help` with its own command list. A bot is only started when its token is set, so you can run any subset.

## Features

- Several bots on one Express server, each with its own webhook path.
- Optional shared webhook secret, checked against the `X-Telegram-Bot-Api-Secret-Token` header.
- Webhooks are registered automatically on startup. If registration fails, or no `WEBHOOK_BASE_URL` is set, bots fall back to long polling, which is handy for local development.
- Firestore-backed user stats, daily quotas and spam scores.
- `GET /health` and `GET /info` endpoints, and graceful shutdown on `SIGINT` / `SIGTERM`.
- Adding a bot means adding one entry in `src/bots/index.ts` and a folder with its handlers.

## Tech stack

TypeScript · Node.js · Express 5 · Telegraf 4 · Firebase Admin SDK (Firestore) · dotenv · nodemon + ts-node

## Getting started

**Requirements:** Node.js 18+, npm, a Telegram bot token from [@BotFather](https://t.me/botfather) for each bot you run, and a Firebase project with Firestore (for user stats).

```bash
git clone https://github.com/psudocode/telegram-bot-webhook.git
cd telegram-bot-webhook
npm install
cp .env.example .env     # then fill in your values
npm run dev              # nodemon + ts-node
```

For a production build:

```bash
npm run build            # compile to dist/
npm start                # node dist/server.js
```

To receive webhooks locally, expose the port with a tunnel such as ngrok (`ngrok http 3000`) and set `WEBHOOK_BASE_URL` to the public HTTPS URL.

## Configuration

Copy `.env.example` to `.env`. Never commit `.env` or any Firebase credentials.

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | Server port (default `3000`) |
| `WEBHOOK_BASE_URL` | No | Public HTTPS base URL. Without it, bots use long polling |
| `WEBHOOK_SECRET` | No | Shared secret token for webhook verification |
| `MENFESS_BOT_TOKEN`, `MENFESS_WEBHOOK_URI`, `MENFESS_CHANNEL_ID`, `MENFESS_HASHTAG`, `MENFESS_TEXT_LIMIT` | For Menfess | Token, webhook path, target channel, required hashtag, text limit |
| `PROMOTE_BOT_TOKEN`, `PROMOTE_WEBHOOK_URI`, `PROMOTE_CHANNEL_ID`, `PROMOTE_HASHTAG`, `PROMOTE_TEXT_LIMIT` | For Promote | Same settings for the Promote bot |
| `SPAM_BOT_TOKEN`, `SPAM_WEBHOOK_URI`, `SPAM_ADMIN_ID` | For GCWatcher | Token, webhook path, admin Telegram ID |
| `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY` | Yes | Firebase service account credentials |
| `DEV_RESET_PASSWORD` | No | Password for the development `/resetme` command |

See [ENVIRONMENT_SETUP.md](./ENVIRONMENT_SETUP.md) for extra notes on environment files.

## API endpoints

- `POST /<webhook-path>`: one per bot (defaults: `menfess-webhook`, `promote-webhook`, `gcwatcher-webhook`)
- `GET /health`: health check, lists active bots
- `GET /info`: configured bots, webhook URLs and commands

## Project structure

```
src/
  server.ts          # Express app, webhook routes, startup and shutdown
  bot.ts             # TelegramBot wrapper (commands, handlers, help)
  bots/
    index.ts         # Bot registry (config per bot)
    menfess/         # Menfess bot: commands, limiter, user stats, premium menu
    promote/         # Promote bot: commands, limiter, user stats
    gcwatcher/       # GCWatcher bot: spam detection, members, stats, admin commands
  config/firebase.ts # Firebase Admin / Firestore setup
```

## License

ISC, as declared in `package.json`.

---

Create with ❤️ Love
