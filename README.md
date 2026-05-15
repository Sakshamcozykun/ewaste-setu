# Mai Hu Kabadiwala (मैं हूँ कबाड़ीवाला)

![Backend: FastAPI](https://img.shields.io/badge/backend-FastAPI-009688?logo=fastapi)
![Mobile: React Native / Expo](https://img.shields.io/badge/mobile-React%20Native%20%2F%20Expo-076585?logo=expo)
![Database: SQLite](https://img.shields.io/badge/database-SQLite-003B57?logo=sqlite)
![Vision: CLIP](https://img.shields.io/badge/vision-CLIP-EC4899?logo=openai)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

An e-waste collector captures a pickup, vision identifies the material, the lot is
valued, recyclers bid, a PIN-verified handover settles it, and the collector sees the
earnings — a complete collector-to-recycler loop.

## Architecture

```text
 ┌──────────────────────┐   ┌──────────────────────┐   ┌──────────────────────┐
 │ collector-mobile     │   │ recycler-web         │   │ admin-web            │
 │ Expo / React Native  │   │ static HTML/JS       │   │ static HTML/JS       │
 └──────────┬───────────┘   └──────────┬───────────┘   └──────────┬───────────┘
            │ HTTP/JSON                 │ HTTP/JSON                 │ HTTP/JSON
            └───────────────┬───────────┴───────────────────────────┘
                            ▼
                ┌───────────────────────────────┐
                │ backend — FastAPI, /api/v1    │
                │ lots · offers · handover ·    │
                │ collectors · demands · risk · │
                │ reports · sync · admin        │
                └───────────────┬───────────────┘
                                ▼
              ┌────────────────────────────────────┐
              │ SQLite file (source of truth) +    │
              │ local CLIP vision + seed files     │
              └────────────────────────────────────┘
```

The backend owns persistent state; both clients are thin consumers. Interactive API
docs are served at `http://localhost:8000/docs`, and `GET /health` reports which
components are real and which are simulated.

## Components

| Component | Location | What it does |
|---|---|---|
| Backend API | `apps/backend/` | FastAPI + SQLAlchemy/SQLite, PIN handover, marketplace, valuation, EPR, reports |
| Collector app | `apps/collector-mobile/` | Expo app: on-device SQLite, voice/TTS, i18n, camera capture, offers, earnings |
| Recycler console | `apps/recycler-web/` | Single-page console: verify PIN, confirm weight, view UTR and EPR receipt |
| Admin console | `apps/admin-web/` | Single-page oversight dashboard backed by `/api/v1/admin` |
| Docs | `docs/` | [Status](docs/status.md), [architecture](docs/architecture.md), [demo script](docs/demo-script.md) |

## Prerequisites

- Python 3.10+ with pip (3.13 was used in development)
- Node.js 20+ and npm 10+
- Expo Go on a physical device, or an Android emulator / web browser, for the mobile app
- `torch` installed separately for CLIP inference (first run downloads model weights)

## Quick start

### 1. Backend

```bash
cd apps/backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install torch --index-url https://download.pytorch.org/whl/cpu
python -m uvicorn main:app --reload --port 8000
```

The SQLite database is created on first boot at `apps/backend/data/mhk.db`. The server
seeds demo lots and a collector; recyclers are loaded from
`apps/backend/data/recyclers_seed.json` if that (untracked) file is provided. Stop and
delete `mhk.db` to reset the demo state.

### 2. Collector mobile app

```bash
cd apps/collector-mobile
cp .env.example .env
npm install
npx expo start --clear
```

Scan the QR code with Expo Go, press `a` for an Android emulator, or `w` for web.
Set `EXPO_PUBLIC_API_BASE_URL` in `.env` to a host the device can reach:
`http://10.0.2.2:8000/api` for the Android emulator, or your machine's LAN IP for a
physical device (plain `localhost` only works on the same host/web).

### 3. Recycler web console

```bash
cd apps/recycler-web
python -m http.server 3000
```

Open `http://localhost:3000`. The console targets `http://localhost:8000` by default;
change the API base in `index.html` if the backend runs elsewhere. The admin console in
`apps/admin-web/` starts the same way on a different port.

## 8-step demo

1. Mobile: log in as `+919876543210` → Home.
2. Collect: capture a photo, set material **Copper** and weight **35 kg**.
3. Market: check the best price and compare live recycler offers.
4. Select an offer → a lot is created on the backend.
5. Handover: read the server-issued pickup PIN.
6. Recycler console: enter Lot ID + PIN → verify.
7. Enter delivered weight → confirm → UTR and EPR certificate appear.
8. Mobile: the lot flips to `PAID` and Home stats refresh.

For the new-collector signup and simulated-KYC walkthrough, see
[docs/demo-script.md](docs/demo-script.md).

## Real vs simulated

Work against `/health` and the [project status](docs/status.md) for the honest breakdown.
In short: SQLite persistence, PIN generation/verification, CLIP vision, spatial offer
matching, collector accounts, EPR receipts, aggregator pooling, and the traceability
handover are implemented. Payments/settlement UTRs, KYC identity checks, CPCB report
numbers, the price forecast, and national-context figures are simulated or configurable —
they are labelled as such in code and in the API. OTP delivery in the demo uses the
fixed code `1234`. The status document is a dated audit: it reports roughly 55% of the
original 25-category spec, and newer backend routers are not counted as extra coverage.

Never put real API keys, passwords, or payment credentials in source files. Copy
`.env.example` to an untracked `.env` for local configuration; sample values in the
`*.env.example` files are placeholders.

## Project structure

```text
.
├── apps/
│   ├── backend/           # FastAPI app, routers, services, SQLAlchemy models, tests
│   │   ├── db.py          # SQLite engine, schema, demo seeders
│   │   ├── main.py        # App, CORS, router registration, /health
│   │   ├── models/        # Pydantic schemas
│   │   ├── routers/       # /api/v1 endpoints
│   │   ├── services/      # Lots, matching, collectors, EPR, risk, ML, sync, reports
│   │   └── test_backend.py
│   ├── collector-mobile/  # Expo app (screens, components, services, store, SQLite)
│   ├── recycler-web/      # Recycler verification console (single HTML file)
│   └── admin-web/         # Admin oversight console (single HTML file)
├── docs/                  # status.md, architecture.md, demo-script.md
├── LICENSE                # MIT
└── README.md
```

## Testing

```bash
# Backend — from apps/backend, with dependencies installed and a freshly seeded DB
cd apps/backend && python test_backend.py

# Mobile — from apps/collector-mobile
cd apps/collector-mobile && npm test
```

The backend suite covers health, lot CRUD, PIN verification and rejection paths,
spatial matching, handover + EPR, aggregation, and reports. It requires FastAPI,
SQLAlchemy, and the vision dependencies; it was not run in this cleanup environment.
`npm run typecheck` is also available for the mobile app. CLIP inference with a real
image remains an untested, deferred check.

## Design decisions

- **SQLite, not Postgres** — zero-cost, single file, offline-friendly demos.
- **CLIP, not a fine-tuned model** — real zero-shot inference with no training dataset.
- **Simulated payments and KYC** — no merchant account or identity-verification contract.
- **Server-owned PINs** — the handover secret is generated and checked by the backend.
- **Offline-first mobile** — local SQLite and a sync outbox for patchy connectivity.
- **Data/logic separation** — recycler and context data live in seed files, not code.

## Roadmap

1. Verify CLIP against a real captured image (deferred; large model download).
2. Replace national-context placeholders with real public data.
3. Add an impact card to Home and a one-command startup.
4. Finish the mobile offline sync queue, multi-photo lots, and network error states.
5. Wire the newer backend routers (demands, admin, risk, recycler console) into polished
   client workflows; add STT voice entry and a real payment gateway.

See [docs/status.md](docs/status.md) for the full priority list and category scorecard.

## License

[MIT](LICENSE) © 2026 Sakshamcozykun.
