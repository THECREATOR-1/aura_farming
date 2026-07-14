# AquaSentinel — Street-Level Flood Monitoring & Early Warning

Built for **MadeInIndia 2026 Hackathon**.

## Run it
No build step — open `index.html` in a browser, or deploy the folder as-is to Netlify (drag-and-drop, or connect the repo). Every page ships in `DEMO_MODE`, so the dashboard, map, and charts work immediately with simulated live data, no keys required.

## Pages
| File | Purpose |
|---|---|
| `index.html` | Home — hero, mission, stats, how it works, advantages |
| `dashboard.html` | Live gauge, progress bar, history chart, alert table |
| `map.html` | Leaflet map of sensor nodes with alert-colored markers |
| `weather.html` | Current conditions + 5-day forecast (OpenWeatherMap) |
| `relief.html` | Searchable/filterable relief camp cards |
| `emergency.html` | SOS button, helplines, safety guide, checklist |
| `about.html` | Problem, solution, architecture, hardware, team |
| `404.html` | Custom not-found page |

## Shared files
- `config.js` — every placeholder credential (Supabase, OpenWeatherMap, Fast2SMS, sensor ID). Edit this before going live.
- `supabase.js` — data layer. Automatically simulates live sensor data until real Supabase credentials are added and `DEMO_MODE` is set to `false`.
- `style.css` — design tokens, alert theming, the "water column" signature gauge, and the shared animation library (fade/slide/glow/ripple/skeleton/counters).
- `script.js` — nav/footer injection, dark mode, mobile menu, toasts, offline banner, loading screen.

## Going from demo to live
1. Create a Supabase project with tables `sensor_readings`, `devices`, `alerts` (see field names referenced in `supabase.js`).
2. Fill in `SUPABASE_URL` / `SUPABASE_ANON_KEY` and set `DEMO_MODE: false` in `config.js`.
3. Add an OpenWeatherMap API key for the weather page.
4. Point your ESP32 firmware's HTTP client at your Supabase REST endpoint, and wire Fast2SMS on the device side for SMS fallback.

## Alert logic (distance = sensor to water surface)
- **Safe**: > 150 cm — green
- **Caution**: 100–150 cm — yellow
- **Warning**: 50–100 cm — orange
- **Danger**: < 50 cm — red

The whole UI's accent color re-themes automatically based on the current alert level via the `data-alert` attribute on `<body>`.
