# ClimaScope

Zero-login **Climate & Space-Weather Claim-Tester, Live Telemetry Explorer, and Chart Lie Detector** built for Class 8–12 students in India (and curious learners everywhere).

## Highlights
- **Zero Login & Zero PII**: Opens instantly with no accounts, emails, or databases.
- **Deterministic Math Only**: All averages, OLS linear regression slopes per decade, anomalies, and percentile ranks run in `lib/stats.ts` — never computed by an LLM.
- **Interactive Chart Lie Detector**: Toggle **Truncate Y-Axis**, **Cherry-Pick 4-Year Window**, and **Unpin Model Seam (2017 Jump)** to see how identical data can be misrepresented visually.
- **Hypothesis-First Mode**: Prompts students to predict *Rising*, *Flat*, or *Falling* before lifting the frosted curtain to reveal real multi-decade ERA5 curves.
- **Grade 6 / 10 / 12 & Vernacular (EN / HI / PA)**: Instant reading-level and language switching with built-in Read Aloud (Web Speech API).
- **Birthday / Historical Time Machine**: Compare one calendar day across 85+ years of `models=era5` data.
- **Live Earth × Space Mission Control**: Keyless NOAA SWPC Planetary Kp index, solar wind plasma, translated alerts, NASA EONET v3 global events, and NASA LaRC POWER 30-day snapshots.
- **Export Project Card**: Download a Canvas-generated PNG card and copyable Markdown citation pack.

## Verified Zero-Key Scientific APIs
- `https://geocoding-api.open-meteo.com/v1/search` (City geocoding)
- `https://archive-api.open-meteo.com/v1/archive` (Historical weather, strictly pinned to `models=era5`)
- `https://power.larc.nasa.gov/api/temporal/daily/point` (30-day solar irradiance, temperature & rainfall)
- `https://services.swpc.noaa.gov/products/*` (Kp index, solar wind plasma, alerts)
- `https://eonet.gsfc.nasa.gov/api/v3/events` (Active global natural events)

All outbound fetches pass through an HTTPS hostname allowlist (`lib/security/urlAllowlist.ts`) with timeouts, in-memory TTL caching, and bundled offline JSON snapshots (`data/fallbacks/`).

## Scripts
```bash
npm run dev      # Start full-stack Express + Vite server on port 3000
npm test         # Run node:test unit suites (stats, SSRF allowlist, schemas)
npm run lint     # TypeScript type-check (tsc --noEmit)
npm run build    # Production Vite + server bundle
npm start        # Run production server (node dist/server.js)
```

## Open-Science Attribution
Data provided by **Open-Meteo (CC BY 4.0)**, **Copernicus ERA5**, **NASA LaRC POWER**, **NOAA SWPC**, and **NASA EONET v3**.
