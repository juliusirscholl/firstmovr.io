[README (1).md](https://github.com/user-attachments/files/29915419/README.1.md)
# firstmovr

**Relocation intelligence, automated.** firstmovr scans **171+ housing sources across 30+ cities in 13 European countries** every 60 seconds, matches listings to renters (or relocating employees) in real time, and closes the loop with instant alerts and AI-drafted applications.

Started as a single-city apartment-hunting bot for Berlin's brutal rental market. Now runs two products on one data pipeline:

- **Consumer** — automated apartment search, Telegram alerts, AI-scored matches, AI-generated cover letters. [firstmovr.io](https://firstmovr.io)
- **B2B — Relocation Intelligence** — an API and dashboard for relocation companies, HR teams, and global mobility managers: per-employee automated search, housing allowance / market-rate benchmarking (median, p25/p75, price/m²), and (in progress) car-leasing search. Cuts average placement time from **~90 days manual to ~14 days automated**.

## Scale

| | |
|---|---|
| Sources monitored | 171+ |
| Cities | 30+ |
| Countries | 13 |
| Scan cycle | 60 seconds |

*(Numbers are the live single source of truth in [`src/utils/platformStats.ts`](src/utils/platformStats.ts), kept in sync with the scraper registry.)*

## Technical highlight: staying up against 30+ independent anti-bot systems

The hardest engineering problem here isn't parsing HTML — it's **staying reliable against dozens of adversarial, uncooperative sites simultaneously**, each with its own WAF, without the failures being visible as failures.

The nastiest class of bug: several sites (ImmoScout24, Spotahome, Daft.ie) started returning **HTTP 200 with an empty body** — not a block page, not a 403, just a success-shaped response with nothing in it. Three unrelated root causes produced the identical symptom:

1. **IP reputation** — some WAFs silently drop connections from datacenter egress IPs (Railway's) while passing identical requests from residential IPs.
2. **A proxy-tier routing bug** — retries on `residential-it` fell through to the datacenter pool because tier comparison did an exact match against `'residential'`, missing country-suffixed tiers. Retries were labeled residential but routed datacenter.
3. **A compression bug masquerading as a block** — Bright Data's residential MITM proxy garbled brotli-encoded responses. The client correctly negotiated `br`, the proxy mangled the compressed bytes in transit, and the decoder silently returned an empty buffer — indistinguishable from "blocked" without inspecting the raw `Content-Length`.

Root-caused by instrumenting every blocked response with `x-brd-ip`, `Content-Length`, and the proxy vendor's own error codes — turning "it's blocked" into a falsifiable hypothesis instead of a guess. The brotli bug resolved to a one-line fix (drop `br` from `Accept-Encoding` for that site). A mid-run circuit breaker was added separately so a scraper that starts getting blocked stops burning proxy bandwidth on pages that will fail anyway.

This reliability layer is why the product can promise "we see new listings before humans do" — the promise is only as good as the weakest scraper's uptime.

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 19, Tailwind CSS v4, Vite 6, React Router 7 |
| Backend | Express, TypeScript, Prisma ORM |
| Database | PostgreSQL (via Prisma Postgres adapter) |
| Queue | BullMQ + Redis |
| Scrapers | Cheerio (HTML parsing), Axios / got-scraping, Playwright (JS-rendered sites) |
| Anti-bot / proxying | Tiered residential + datacenter proxy routing (Bright Data, Webshare), circuit breakers |
| AI | Google Gemini API — cover letters, listing scoring, embeddings |
| Payments | Stripe (checkout, billing portal, webhooks) |
| Email | Resend |
| Auth | JWT (access + refresh tokens), bcrypt |
| Infra | Railway (Postgres, Redis, object storage, deploys) |

## Quick Start

### Prerequisites

- Node.js 20+
- PostgreSQL 16+
- Redis 7+

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` with your values. Required:
- `DATABASE_URL` — PostgreSQL connection string
- `REDIS_URL` — Redis connection string
- `JWT_SECRET` / `JWT_REFRESH_SECRET` — random 64-char strings

Optional (features degrade gracefully):
- `STRIPE_SECRET_KEY`, `STRIPE_PRICE_STANDARD` — billing
- `RESEND_API_KEY` — transactional emails
- `GEMINI_API_KEY` — AI cover letters and chat
- `TELEGRAM_BOT_TOKEN` — notifications
- `GOOGLE_MAPS_PLATFORM_KEY` — map view

### 3. Set up database

```bash
npx prisma db push
npx prisma generate
npm run db:seed        # creates demo user (dev only)
```

### 4. Run

```bash
npm run dev:all        # starts API server + scraper worker
```

Or individually:

```bash
npm run dev            # API server on :3000
npm run dev:worker     # scraper + notification workers
```

## Docker

```bash
docker compose up --build
```

This starts the app, worker, PostgreSQL, and Redis. The app runs on `http://localhost:3000`.

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start API server (dev mode with Vite HMR) |
| `npm run dev:worker` | Start scraper + notification workers |
| `npm run dev:all` | Start both concurrently |
| `npm run build` | Build frontend for production |
| `npm test` | Run tests (Vitest) |
| `npm run test:watch` | Run tests in watch mode |
| `npm run lint` | TypeScript type check |
| `npm run db:deploy` | Apply committed Prisma migrations |
| `npm run db:push` | Push Prisma schema to DB |
| `npm run db:seed` | Seed demo data |
| `npm run db:studio` | Open Prisma Studio |

## Architecture

```
├── scrapers/          # 170+ source scrapers (cheerio + Playwright) across 13 countries
├── server/
│   ├── app.ts         # Express app setup
│   ├── config.ts      # Environment config + tier limits
│   ├── routes/        # API routes (auth, listings, billing, b2b, etc.)
│   ├── services/      # Business logic (auth, billing, email, AI)
│   ├── middleware/     # Auth, rate limiting, tier guards
│   ├── workers/       # BullMQ scraper + notification workers
│   └── db/            # Prisma client
├── src/
│   ├── pages/         # Landing, Vision (B2B), Login, Signup, Dashboard, Legal
│   ├── components/    # Tabs, modals, chat assistant
│   ├── contexts/      # Auth context
│   ├── i18n/          # DE/EN translations + language context
│   └── hooks/         # Dark mode, notifications
├── prisma/            # Schema + seed
└── tests/             # Vitest test suite
```

## Subscription Tiers (Consumer)

| Feature | Trial (24h) | Standard (€14.99/mo) |
|---------|------------|----------------------|
| Cities | 1 (your choice) | 1 (your choice) |
| Sources | All in your city | All in your city |
| Scan interval | 10 min | 60 sec |
| AI letters | 0 | Unlimited |
| Apply assist | 0 | Unlimited |
| Telegram alerts | No | Yes |
| History | 7 days | 90 days |

## Coverage highlights

### Germany (flagship — state-owned housing focus)
WBM, Gewobag, Degewo, HOWOGE, Gesobau, Deutsche Wohnen, Vonovia, Berlinovo, InBerlinWohnen (Berlin); SAGA (Hamburg); NHW, ABG (Frankfurt); GAG (Köln); wbg (Nürnberg); SWD (Düsseldorf); Allbau (Essen); WiD (Dresden)

### Rest of Europe
Live coverage across UK, Ireland, France, Italy, Spain, Portugal, Austria, Switzerland, Netherlands, Denmark, Sweden, and Finland — see [`src/utils/platformStats.ts`](src/utils/platformStats.ts) for current totals.

## License

Proprietary. All rights reserved.
