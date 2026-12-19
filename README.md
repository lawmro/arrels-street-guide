# Arrels Street Guide — Data Hub (Single Source of Truth)

Built for **Hack the Map — Arrels Fundació (Barcelona)** with Python Barcelona & Capitole.

---

## Screenshots & Visual Tour

### 1. Public Resource Hub & Real-Time Filtration (`/`)
Single Source of Truth connecting Map, WhatsApp Bot, Printable PDF, and Partner Forms — 40 verified direct-access centres, 76 services, 3 always-pinned Social Services (`SOASS`, `SAIER`, `CAE`), and 6 official Arrels notices (`016`, `900 900 120`, `112`, `635 439 400`).

![Public Guide & Filters](screenshots/01-public-guide-map.png)

### 2. Arrels Staff Review Inbox (`/admin`)
Incoming partner emails pass through automated 5-gate triage + OpenStreetMap coordinate verification and render as plain-Spanish review cards with a live map pin preview and one-row **Confirmar y publicar · Editar · Descartar** controls. Publishing updates the Map, WhatsApp Bot, and PDF within ~2 seconds.

![Admin Triage Inbox](screenshots/02-admin-triage-inbox.png)

### 3. All Centres, Freshness Tracking & 1-Click Reminders (`/admin`)
Tracks review freshness across all 40 official centres with 1-click reminder links to pre-filled partner forms, manual centre creation with address geocoding, and strict separation of private internal contacts from public API feeds.

![Admin All Centres](screenshots/03-admin-all-resources.png)

### 4. Automated 172-Column Legacy Excel Cleaner (`/admin`)
Audits Arrels' legacy Jotform spreadsheet in 1 click to detect test/placeholder rows (`Prova`), duplicate clusters, referral-only shelters, and GPS coordinates outside Barcelona.

![Excel Hygiene Cleaner](screenshots/04-admin-excel-cleaner.png)

### 5. Pre-Filled Partner Update Form (`/partner/[id]`)
Entities never re-type their whole profile — 1 click confirms *"Todo sigue igual"* or edits only changed hours/conditions, entering the `/admin` validation queue.

![Partner Pre-filled Form](screenshots/05-partner-prefilled-form.png)

### 6. Unified Printable Street Guide (`/print`)
Generates a pocket-sized printable PDF map & directory directly from `GET /api/public/resources`, including `[CERRADO TEMPORALMENTE]` banners and pinned Social Services.

![Printable Street Guide](screenshots/06-print-guide.png)

### 7. Key Code: 5-Gate Triage Engine, Live Spam-Filtered Email Bridge & 21/21 Checks
Structured email parsing (`src/lib/triage-engine.ts`), real-time spam filtering (`scripts/mail-intake-bridge.mjs`), and all 21 adversarial & contract checks passing (`scripts/verify-api.mjs`).

![Architecture & Code Showcase](screenshots/07-architecture-code.png)

---

## Core Architecture
- **Public API (`GET /api/public/resources`, `/api/public/meta`, `/api/public/changes`, `/llms.txt`):**
  - CORS `*`, zero auth, `Cache-Control: no-store`, privacy-stripped (0 internal Arrels contact leaks).
  - Returns deduplicated `allForDisplay[]` (Social Services always pinned + service-level filtered centres) + `generalNotices[]`.
- **Automated 5-Gate Intake (`POST /api/intake`):**
  - Entity matching, direct-access eligibility firewall, schedule anomaly & temporary closure detection, Barcelona GPS bounds + OpenStreetMap address verification, reliability & completeness scoring.
- **Live Spam-Filtered Email Bridge (`scripts/mail-intake-bridge.mjs`):**
  - Polls Apple Mail every 3 seconds, drops newsletters/promos/unrelated mail, and forwards real partner updates into `POST /api/intake`.

## Quick Start
```bash
npm install
# Create .env.local with: ARRELS_ADMIN_PIN=<your-pin>
npm run build
npm run start
```

## Verification (21 Adversarial & Contract Checks)
Runs against an isolated store copy (`ARRELS_STORE_PATH`) without mutating live data:
```bash
cp data/store.json /tmp/arrels-test-store.json
ARRELS_STORE_PATH=/tmp/arrels-test-store.json ARRELS_ADMIN_PIN=test-pin npx next start -p 3099 &
ARRELS_STORE_PATH=/tmp/arrels-test-store.json ARRELS_ADMIN_PIN=test-pin BASE_URL=http://127.0.0.1:3099 node scripts/verify-api.mjs
```

> **Privacy note:** `.env.local`, raw internal Arrels contact spreadsheets (`docs/`), and live runtime stores (`data/store.json`, `data/*.db*`) are intentionally excluded from this repository. See `public-resources-canonical-snapshot.json` for the sanitized public dataset snapshot.
