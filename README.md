# POSR — AI-Powered Restaurant POS & Management System

**Offline-first, source-available restaurant POS software** for ordering, kitchen display (KDS), inventory, recipes, staff scheduling, payroll, accounting, delivery, fiscalization, and AI-powered restaurant analytics — delivered by **Kashif**, POSR's in-app AI assistant — in one platform.

POSR is a **source-available restaurant POS and restaurant management system** built for modern food businesses. It combines point-of-sale ordering, kitchen display systems (KDS), inventory and recipe management, staff scheduling and payroll, accounting, delivery, fiscalization (FBR / PRA), and AI restaurant analytics powered by **Kashif** in one **offline-first** platform.

React · TypeScript · Vite · Bun · SurrealDB · WebSockets · IndexedDB

## Links

- **[Documentation](https://ahmedali5530.xyz/posr/docs)**
- **[Live demo](https://ahmedali5530.xyz/posr)** — pins `1234`, `0000`, `5555` (super admin)
- **Integrations framework (dev):** [docs/integrations/framework.md](docs/integrations/framework.md)
- **Auth gateway:** [docs/security/GATEWAY.md](docs/security/GATEWAY.md)

---

## Who is POSR for?

POSR is designed for **restaurants, cafés, coffee shops, bakeries, bars, hotels, cloud kitchens, food courts, catering, and multi-location restaurant groups** that need a full operations stack — not just a cash register.

## Why POSR?

Traditional restaurant POS software often depends on cloud connectivity and separate tools for inventory, accounting, staff, delivery, and analytics. POSR combines those workflows in one **offline-first, extensible** platform.

- **Source-available** — inspect, modify, extend, and self-host
- **Offline-first** — keep selling during internet outages; sync when back online
- **AI-native** — **Kashif** for natural-language reporting, inventory/staff forecasts, and proposed configuration changes; plus AI Import for bulk file uploads
- **Real-time** — WebSocket sync across POS, KDS, manager, and delivery apps
- **Restaurant-specific** — tables, seats, modifiers, recipes, kitchen production, buffet, fiscalization
- **Extensible** — event-driven Integration Manager for fiscal, accounting, logging, and more

---

## Running the Project

### Prerequisites

- **Docker & Docker Compose** (recommended — runs SurrealDB and all backend services)
- **Bun** (recommended for the frontend, or **Node.js 20+ / npm**)

> **Note:** On a fresh database, `root`/`root` is rejected. Always use matching `SURREAL_USER`, `SURREAL_PASS`, and `GATEWAY_JWT_SECRET` across the root and service `.env` files.

### Service Ports

| Service | Directory | Default Port | Purpose |
| --- | --- | --- | --- |
| Frontend (Vite) | `src/` | `5173` | POS, KDS, Delivery, Admin, Reports, QR Self-Order |
| Auth Gateway | `gateway/` | `3142` | Session JWT auth, SurrealDB WS relay, backups, self-order |
| SurrealDB | — | `8000` | Primary database (`surrealkv://database`) |
| API Server | `api/` | `3140` | AI assistant proxy (Kashif), QuickBooks Online, Fiscal (FBR/PRA) |
| Payment Server | `payments/` | `3134` | Stripe, PayPal, Razorpay, JazzCash, M-Pesa, Telebirr, Nano |
| Print Server | `printing/` | `3132` | ESC/POS USB, Serial, Network, Bluetooth thermal printing |
| Tracking API | `tracking-api/` | `3138` | Activity & order tracking ingestion |
| Sync Service | `sync-service/` | `3136` | Branch-to-HQ sync (optional) |

---

### Option 1: Run with Docker Compose (Recommended)

#### 1. Copy environment templates

**Linux / macOS (bash):**

```bash
cd restaurant-pos-master
cp .env.example .env
cp api/.env.example api/.env
cp gateway/.env.example gateway/.env
cp payments/.env.example payments/.env
```

**Windows (PowerShell):**

```powershell
cd restaurant-pos-master
Copy-Item .env.example .env
Copy-Item api\.env.example api\.env
Copy-Item gateway\.env.example gateway\.env
Copy-Item payments\.env.example payments\.env
```

#### 2. Configure matching credentials

Generate a shared JWT secret:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

Update these values so they **match** across `.env`, `api/.env`, `gateway/.env`, and `payments/.env`:

- `SURREAL_USER=posr`
- `SURREAL_PASS=<your-password>` (replace `CHANGE_ME_BEFORE_DEPLOY` / `posr-local-dev-change-me`)
- `GATEWAY_JWT_SECRET=<generated-96-char-hex>`
- In root `.env`, also add:
  ```env
  GATEWAY_PORT=3142
  ```
- *(Optional, required in production)* Generate a 32-byte hex encryption key (`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`) for `INTEGRATION_TOKEN_ENCRYPTION_KEY` in `api/.env` and `PAYMENT_CREDENTIAL_ENCRYPTION_KEY` in `payments/.env`.

> **Auth gateway mode (default):** The SPA connects to the gateway on port **3142** (`VITE_GATEWAY_URL` / `VITE_DB_WEBDOCKET`), not directly to SurrealDB on **8000**. Do **not** set `VITE_DB_USER` or `VITE_DB_PASS` in the browser bundle. See [docs/security/GATEWAY.md](docs/security/GATEWAY.md).

#### 3. Install frontend dependencies & start all services

```bash
bun install        # or: npm install
docker compose up -d
```

Wait a few seconds for SurrealDB and the Node services to install dependencies and boot.

#### 4. Initialize database schema & migrations (first run)

On a brand-new database, run the migration runner against SurrealDB (`latest.surql` + all pending `.surql` migrations). Set `SEED_DEMO_DATA=true` if you want demo roles and sample login users:

**Linux / macOS (bash):**

```bash
SURREAL_URL=ws://localhost:8000/rpc \
SURREAL_USER=posr \
SURREAL_PASS=<your-password> \
SEED_DEMO_DATA=true \
node migrations/scripts/run-prod-migrations.cjs
```

**Windows (PowerShell):**

```powershell
$env:SURREAL_URL="ws://localhost:8000/rpc"
$env:SURREAL_USER="posr"
$env:SURREAL_PASS="<your-password>"
$env:SEED_DEMO_DATA="true"
node migrations/scripts/run-prod-migrations.cjs
```

> Make sure step 3 (`bun install` or `npm install`) has finished first so `surrealdb` and `ws` are available to Node.

#### 5. Open the application

- **POS App:** `http://localhost:5173`
- **QR Self-Order Page:** `http://localhost:5173/order.html`
- **Demo PINs (when `SEED_DEMO_DATA=true`):**
  - Manager (Master role): `5555`
  - Cashier: `1122`

To stop the stack:

```bash
docker compose down
```

---

### Option 2: Run Locally Without Docker (Dev Mode)

1. **Start SurrealDB v3.0.5** on port `8000`:
   ```bash
   surreal start --user posr --pass <your-password> surrealkv://database --bind 0.0.0.0:8000
   ```
2. **Copy `.env.example` files and align `SURREAL_USER`, `SURREAL_PASS`, `GATEWAY_JWT_SECRET`** (same as Option 1, Steps 1–2).
3. **Run database migrations** (Option 1, Step 4).
4. **Install & start each backend service** in separate terminals:
   ```bash
   cd gateway && npm install && npm start
   cd api && npm install && npm start
   cd payments && npm install && npm start
   cd printing && npm install && npm start
   cd tracking-api && npm install && npm start
   # Optional branch-to-HQ sync:
   cd sync-service && npm install && npm start
   ```
5. **Start the frontend:**
   ```bash
   bun install   # or: npm install
   bun run dev   # or: npm run dev
   ```
   Open `http://localhost:5173`.

---

### Common Scripts & Verification

```bash
# Build frontend for production (outputs to dist/)
bun run build        # or: npm run build

# Run frontend unit tests (Vitest)
bun run test         # or: npm run test

# Run sync & pricing tests
bun run test:sync    # or: npm run test:sync

# Run ESLint
bun run lint         # or: npm run lint

# Verify i18n translation keys & parity
bun run i18n:verify && bun run i18n:verify-keys
```

For production web hosting behind Nginx, use [nginx.conf](nginx.conf) to serve `dist/` and reverse-proxy `/auth/`, `/rpc`, `/self-order/`, `/customer-display-api/`, and `/backup/` to the gateway (`127.0.0.1:3142`).

---

## Project Folder Structure

```text
restaurant-pos-master/
├── src/                  # React + TypeScript frontend (POS, KDS, Admin, Reports, HR, Accounts, Inventory, Self-Order)
├── gateway/              # Auth gateway (port 3142): JWT auth, SurrealDB WS relay, backups, self-order, licensing
├── api/                  # General backend API (port 3140): Kashif AI proxy, QuickBooks Online, FBR/PRA fiscalization
├── payments/             # Payment server (port 3134): Stripe, PayPal, Razorpay, JazzCash, M-Pesa, Telebirr, Nano
├── printing/             # ESC/POS print server (port 3132): USB, Serial, Network, Bluetooth thermal printing
├── tracking-api/         # Order & activity tracking ingestion API (port 3138)
├── sync-service/         # Optional branch-to-HQ SurrealDB sync worker (port 3136)
├── migrations/           # SurrealDB baseline schema (latest.surql), demo-data.surql, .surql migrations & runners
├── shared/               # Shared backend middleware (session-auth.middleware.js)
├── public/               # Static PWA icons and favicon assets
├── scripts/              # i18n verification, backfill, and discount migration scripts
├── docs/                 # ADRs, security/gateway docs, integration framework docs, user guides, screenshots
├── docs-automation/      # Playwright & script pipeline to generate localized user-guide docs & PDFs
├── docker-compose.yml    # Full multi-service dev/self-hosted container stack
├── nginx.conf            # Production Nginx config for SPA + gateway reverse proxy
├── index.html            # Main POS SPA entry
├── order.html            # Customer QR self-order entry
├── package.json          # Frontend dependencies & scripts
├── vite.config.ts        # Vite + PWA + self-order proxy configuration
└── vitest.config.ts      # Vitest test configuration
```

---

## Screenshots

![Floor layout](docs/images/floor_layout.png)
![AI Report](docs/images/ai-intro.png)
![menu](docs/images/menu.png)
![kds panel](docs/images/kds_panel.png)
![payment](docs/images/payment.png)
![delivery](docs/images/delivery.png)

---

## Roadmap

1. [ ] Multi-branch synchronization improvements
2. [ ] Extend AI to CRUD / autonomous operations
3. [x] QR code and self-ordering
4. [ ] Tap-to-pay on mobile apps
5. [ ] Targeted sales / performance
6. [ ] Multi-currency support
7. [ ] Loyalty module
