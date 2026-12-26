# CropXense

CropXense is an Indian agricultural crop-health intelligence, surveillance, and decision-support platform. It combines AI-assisted leaf diagnostics, real-time IoT microclimate telemetry over the Web Serial API, multilingual voice reporting, offline-first field syncing, and a strict three-role workflow connecting **farmers**, **field extension officers**, and **plant protection experts**.

---

## Features

- **Three-Role Architecture** — Dedicated workspaces with role-based routing and guards for Farmers (`/farmer`), Field Extension Officers (`/app`), and Plant Protection Experts (`/expert`).
- **Crop Leaf Diagnostics** — Client-side Canvas pixel analysis (`imageAnalysis.ts`) paired with server-side **Google Gemini 2.0 Flash** (`geminiService.ts`) to surface visible symptoms, uncertainty, confidence scores, and recommended next actions without claiming definitive pathology diagnoses.
- **IoT Microclimate Telemetry & Decision Engine** — Connects directly to Arduino/ESP32/Pico sensor nodes via the **Web Serial API** at `115200` baud (`hardwareSerial.ts`), with offline simulation fallback. Converts temperature, humidity, and capacitive soil moisture (% VWC) into soil condition classes, crop suitability scores, irrigation guidance, 3-vector stress analysis, and fungal/heat risk alerts (`iotDecisionEngine.ts`).
- **Multilingual UI** — Built-in localization across **English (`en`)**, **Marathi (`mr`)**, **Hindi (`hi`)**, and **Tamil (`ta`)** for UI copy, crops, growth stages, districts, and symptoms.
- **Voice Reporting** — Audio-to-text transcription for rural field reports powered by server-side **AssemblyAI** (`assemblyAiService.ts`) and **Speechmatics** (`speechmaticsService.ts`), with browser speech recognition support.
- **Offline-First Field Sync** — IndexedDB queue (`offlineService.ts`) storing field observations, voice transcripts, scan metadata, and images locally with automatic sync when connectivity returns.
- **Surveillance Maps & Forecasting** — Interactive district and field surveillance maps using **Leaflet / React Leaflet**, plus telemetry sparklines and risk forecast visualizations using **Recharts**.
- **Farmer Support & Case Workflows** — End-to-end case timelines, officer visits, expert specimen review and validation lab, localized advisories, pest traps, assisted reports, and government scheme listings.

---

## User Roles & Demo Accounts

Pre-seeded demo accounts are defined in `cropxense new/src/auth/roles.ts` for walkthroughs and presentations.

| Role | Dashboard | Route | Email | Password |
| --- | --- | --- | --- | --- |
| **Farmer** | My Farm | `/farmer` | `farmer@cropxense.demo` | `cropxense` |
| **Field Extension Officer** | Field Operations | `/app` | `officer@cropxense.demo` | `cropxense` |
| **Plant Protection Expert** | Expert Validation | `/expert` | `expert@cropxense.demo` | `cropxense` |

---

## Tech Stack

- **Web Framework:** TanStack Start, TanStack Router, TanStack Query, React 19, TypeScript, Vite 8, Nitro
- **Styling & UI:** Tailwind CSS v4, Radix UI, Lucide React, Motion, Sonner
- **Data Visualization & Maps:** Recharts, Leaflet, React Leaflet
- **Forms & Validation:** React Hook Form, Zod
- **Backend & Storage:** Supabase (Postgres, Auth, Row-Level Security, Storage)
- **AI & Speech Services:** Google Gemini (`gemini-2.0-flash`), AssemblyAI, Speechmatics
- **Hardware / IoT:** Arduino / ESP32 / ESP8266 / Raspberry Pi Pico with DHT22/DHT11 and analog soil moisture sensor (Web Serial API)

---

## Repository Structure

```text
CropXense/
├── .github/workflows/
│   └── keep-alive.yml          # Scheduled ping to prevent Supabase free-tier pause
├── cropxense_node.ino          # Reference Arduino/ESP32 microclimate sensor firmware
├── README.md                   # This file
└── cropxense new/              # Main TanStack Start web application
    ├── AGENTS.md               # Lovable integration notes
    ├── package.json            # Dependencies and scripts
    ├── vite.config.ts          # Vite / TanStack Start / Nitro configuration
    ├── cropxense_node.ino      # Copy of the reference sensor node firmware
    ├── public/
    │   └── crops/              # Reference crop disease & pest imagery
    ├── src/
    │   ├── auth/               # Auth context, store, route guards, role definitions
    │   ├── components/         # UI primitives, landing, farmer, expert, map, app components
    │   ├── data/               # Agronomic thresholds, reference crops/pests, seed & schemes data
    │   ├── hooks/              # Custom React hooks (incl. useArduinoSerial)
    │   ├── i18n/               # English, Marathi, Hindi, and Tamil dictionaries
    │   ├── lib/                # Supabase client and utility helpers
    │   ├── routes/             # File-based TanStack Router routes (_public, _auth, farmer, app, expert)
    │   └── services/           # AI, ASR, Web Serial, IoT decision engine, offline sync, Supabase services
    └── supabase/
        ├── schema.sql          # Core database schema
        ├── schema-round2.sql   # Voice reports, assisted reports, schemes, timeline events
        ├── rls.sql             # Row-Level Security policies
        ├── storage.sql         # Storage bucket policies for crop-scans
        └── execute-schema.mjs  # Script to verify tables and storage bucket existence
```

---

## Getting Started

### Prerequisites

- **Node.js** (v20+ recommended) and **npm** (or **Bun**, as a `bun.lock` is included)
- A **Supabase** project (optional for local exploration; a default client URL/publishable key is configured in `src/lib/supabase.ts`)
- A Chromium-based browser (Chrome / Edge) if connecting physical Arduino/ESP32 hardware via the Web Serial API

### Installation

```bash
git clone https://github.com/Abhishek090406/CropXense.git
cd "CropXense/cropxense new"
npm install
```

### Environment Variables

Create a `.env` file inside `cropxense new/` (ignored by Git):

| Variable | Scope | Description |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Client | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Client | Supabase anonymous/publishable API key (also accepts `VITE_SUPABASE_PUBLISHABLE_KEY`) |
| `VITE_DEMO_MODE` | Client | Set to `"true"` to show the demo panel outside dev mode |
| `GEMINI_API_KEY` | Server | Google Gemini API key for server-side crop leaf analysis |
| `ASSEMBLYAI_API_KEY` | Server | AssemblyAI API key for server-side audio transcription |
| `SPEECHMATICS_API_KEY` | Server | Speechmatics API key for multilingual server-side ASR |
| `SUPABASE_SERVICE_ROLE_KEY` | Script | Service role key used by `supabase/execute-schema.mjs` (also accepts `SUPABASE_SECRET_KEY`) |

> **Note:** Keep `GEMINI_API_KEY`, `ASSEMBLYAI_API_KEY`, `SPEECHMATICS_API_KEY`, and `SUPABASE_SERVICE_ROLE_KEY` server-only (without a `VITE_` prefix).

### Development & Build Commands

Run these from inside `cropxense new/`:

```bash
npm run dev        # Start Vite dev server
npm run build      # Production build (Vite + Nitro)
npm run build:dev  # Development-mode build
npm run preview    # Preview the built application
npm run lint       # Run ESLint across the project
npm run format     # Format files with Prettier
```

---

## Supabase Database & Storage Setup

To provision a fresh Supabase project, run the SQL files in `cropxense new/supabase/` in the Supabase SQL Editor in the following order:

1. `schema.sql` — Core tables (`profiles`, `farms`, `crop_scans`, `crop_health_cases`, `case_evidence`, `officer_visits`, `expert_reviews`, `advisories`, `follow_ups`, `pest_traps`, `pest_readings`, `weather_observations`, `sensors`, `sensor_readings`, `farmer_feedback`)
2. `schema-round2.sql` — Extended tables (`voice_reports`, `assisted_reports`, `scheme_information`, `case_timeline_events`)
3. `rls.sql` — Row-Level Security policies
4. `storage.sql` — Policies for the `crop-scans` storage bucket

You can then check table availability and ensure the `crop-scans` bucket exists:

```bash
cd "cropxense new"
SUPABASE_URL="<your-url>" SUPABASE_SERVICE_ROLE_KEY="<your-service-key>" node supabase/execute-schema.mjs
```

### Keep-Alive Workflow

`.github/workflows/keep-alive.yml` runs every 3 days (`0 6 */3 * *` UTC) and supports manual `workflow_dispatch` triggers to ping the Supabase Auth health and REST endpoints so free-tier projects remain active. Configure `SUPABASE_URL` and `SUPABASE_ANON_KEY` as GitHub repository secrets if pointing at your own project.

---

## IoT Microclimate Node (`cropxense_node.ino`)

The reference firmware targets **Arduino Uno / Nano / ESP32 / ESP8266 / Raspberry Pi Pico** and streams telemetry every 2 seconds over Serial at **115200 baud**.

### Wiring

| Sensor | Pin | Notes |
| --- | --- | --- |
| **DHT22 / DHT11** (Temp & Humidity) | `D4` | Requires the `DHT` Arduino library |
| **Analog Soil Moisture Probe** | `A0` | Calibrate `DRY_VALUE` (`580`) and `WET_VALUE` (`240`) for your probe |

### Serial Output Formats

Each cycle emits both a human-readable block and a compact CSV line:

```text
TEMP:28.40,HUM:64.20,SOIL:48.50
```

On sensor read failure, the node prints `ERR,ERR,ERR`. Connect the device over USB and pair it directly from the app UI via the **Web Serial API** (supported in Chrome and Edge). When no hardware is connected, the built-in simulator mode allows testing alerts and decision logic offline.

---

## Notes

- The `cropxense new/` app is connected to [Lovable](https://lovable.dev). Per `cropxense new/AGENTS.md`, avoid force-pushing, rebasing, amending, or squashing published commits on the connected branch so project sync history stays intact.
