# mai hu kabadiwala (मैं हूँ कबाड़ीवाला)

e-waste, a phone, a PIN, and a few recyclers.

a collector logs a pickup, snaps a photo, finds out what the material is, sees a price, picks an offer, hands the lot over with a PIN, then checks the earnings. that loop is the whole point. everything else here is in service of it.

## what this is

a working prototype of the collector side of e-waste. the backend is FastAPI on `/api/v1`. sqlite is the source of truth at `apps/backend/data/mhk.db`. the phone app is Expo. the recycler and admin consoles are just static HTML and JS, so there is no build step for them.

stack, if you care. python and FastAPI on the server, React Native through Expo on the phone, sqlite in both places, local CLIP for the vision, plain HTML/JS for the web consoles.

interactive API docs are at [localhost:8000/docs](http://localhost:8000/docs). `/health` says what is real and what is still pretending.

## why i made it

i wanted to see how far the day-to-day loop could go with free, local tools. no paid vision API. no hosted database. no merchant account. a kabadiwala should be able to capture a pickup, get a fair idea of its value, and prove the handover happened. the PIN part mattered to me. the backend owns the PIN and checks it, so the handover is not just a checkbox on a screen.

the money side is honestly fake for now. i would rather say that out loud than dress it up.

## the pieces

- `apps/backend` is the FastAPI app. lots, offers, valuation, handover, collectors, EPR receipts, reports, sync, and admin all live behind `/api/v1`. sqlite state is in `apps/backend/data/mhk.db`. CLIP runs locally, so there is no vision API key.
- `apps/collector-mobile` is the Expo app. camera capture, local sqlite for offline work, voice and TTS, i18n in english/hindi/marathi, offers, handover, and earnings. it talks to the backend over HTTP.
- `apps/recycler-web` is the recycler console. enter a lot id and PIN, verify, confirm the delivered weight, and see the UTR and EPR receipt.
- `apps/admin-web` is the admin console. it reads the `/api/v1/admin` endpoints and starts the same way as the recycler one.
- `docs` has the long-form notes. start with [architecture](docs/architecture.md), then [status](docs/status.md), then [demo script](docs/demo-script.md).

python 3.10+ and pip on the backend side, node 20+ and npm 10+ for the phone app. expo go on a device, an emulator, or a browser. torch gets installed separately and the first run pulls model weights.

## run it

### backend

```bash
cd apps/backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install torch --index-url https://download.pytorch.org/whl/cpu
python -m uvicorn main:app --reload --port 8000
```

on windows the activate line is `.venv\Scripts\activate`. the database is created on first boot. a few demo lots and one collector get seeded. recyclers come from `apps/backend/data/recyclers_seed.json` if that untracked file is there.

if the demo state gets stale, stop the server and delete `mhk.db`. next boot starts fresh. do not keep real keys, passwords, or payment credentials in source files. `.env.example` is copied to an untracked `.env`, and the values in the example files are placeholders.

### collector app

```bash
cd apps/collector-mobile
cp .env.example .env
npm install
npx expo start --clear
```

scan the QR with expo go, press `a` for an android emulator, or `w` for web. set `EXPO_PUBLIC_API_BASE_URL` in `.env` to something the device can actually reach. `http://10.0.2.2:8000/api` works for the android emulator. a physical device needs your machine's LAN IP. plain `localhost` only works on the same host or on web.

### recycler console

```bash
cd apps/recycler-web
python -m http.server 3000
```

open `http://localhost:3000`. it points at `http://localhost:8000` by default, change the API base in `index.html` if the backend is elsewhere. `apps/admin-web` starts the same way on a different port.

### tests

```bash
cd apps/backend
python test_backend.py
```

then, from a second terminal

```bash
cd apps/collector-mobile
npm test
```

the recorded backend run in [status](docs/status.md) has all 22 assertions passing. note that it was not re-run during cleanup, since FastAPI, SQLAlchemy, and the vision deps were not installed there. the suite touches health, lot CRUD, PIN accept and reject paths, spatial matching, handover with EPR, aggregation, and reports. `npm run typecheck` is also there for mobile. CLIP on a real captured photo is still an unchecked box.

## a demo walkthrough

1. open the mobile app and log in as `+919876543210`. you land on Home.
2. tap Collect. take a photo, set the material to Copper, set weight to 35 kg.
3. on Market, look at the going price and the live recycler offers.
4. pick an offer. that creates the lot on the backend.
5. on Handover, read the PIN the server issued.
6. in the recycler console at `localhost:3000`, enter the lot id and that PIN, then verify.
7. enter the delivered weight, confirm. the UTR and EPR receipt show up.
8. back on the phone, the lot flips to `PAID` and Home stats refresh.

there is a signup and simulated-KYC walkthrough in [docs/demo-script.md](docs/demo-script.md). code `1234` is the demo OTP, no SMS is sent.

## real vs still fake

[docs/status.md](docs/status.md) is the honest list. it is a dated audit, not a live coverage report, and newer routers are not counted as extra coverage there.

real, as in it actually runs. sqlite persistence, lot CRUD, server-generated and server-checked PINs, CLIP vision with local weights, spatial offer matching, collector accounts, EPR receipts, aggregator pooling, and the traceability handover.

still fake, and labelled as such in code and in the API. payments and settlement UTRs, KYC identity checks, CPCB report numbers, the price forecast, and the national-context figures. OTP delivery is a fixed code, and selfie verification is skipped.

the scorecard in that doc weighted the original 25 categories at roughly 55 percent. that number is from the audit, so read it as a snapshot. `/health` is the quick check when you are changing things.

## things i would fix next

- run CLIP against a real captured image and stop deferring it.
- swap the national-context placeholders for real public data.
- finish the mobile offline sync queue, multi-photo lots, and proper network error states.
- add speech-to-text. TTS works, voice input does not.
- bring the newer backend routers, demands, admin, risk, and the recycler console, into cleaner client flows.
- add an impact card on Home and a one-command startup.
- connect a real payment gateway and stop printing pretend UTRs.

the full priority list is in [docs/status.md](docs/status.md).

## license

[MIT](LICENSE) © 2026 Sakshamcozykun.
