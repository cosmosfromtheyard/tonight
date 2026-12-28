# Tonight's Sky

A simple, mobile-friendly deep-sky tonight planner for ZWO Seestar smart telescopes — built by [@cosmosfromtheyard](https://www.google.com/search?q=https%3A%2F%2Fwww.instagram.com%2Fcosmosfromtheyard%2F) ([X](https://www.google.com/search?q=https%3A%2F%2Fx.com%2Fcosmosfromyard)).

## Features

- **All 5 ZWO Seestar models** (`S50 Pro`, `S30 Pro`, `S30 Plus`, `S50`, `S30`) in a persistent dropdown with accurate sensor & crop math (`Full Sensor`, `4:5 Portrait`, `1:1 Square`, `2× Zoom`).
- **153 curated global targets** — full Messier catalog (M1–M110), 29 NGC/IC showpieces, and 14 Southern Hemisphere icons, automatically filtered by your latitude with clear horizon explanations.
- **Smart Moon & Filter logic** — `Split Night`, `GO before moonrise`, and `GO after moonset` badges on bright Moon nights.
- **Live weather, dew heater & Bortle scaling** — rounded ~1 km coordinates via [Open-Meteo](https://www.google.com/search?q=https%3A%2F%2Fopen-meteo.com%2F) (no API key, no account), frost/dew-heater warnings, and Bortle-scaled integration goals and target scores.
- **On-device Shot Log** — track hours, nights, goals, and optional progress thumbnails privately in your browser's `localStorage`.
- **Add to Home Screen** — works standalone on iPhone and Android with zero login or tracking.

## Privacy

- No backend servers, accounts, cookies, analytics, or tracking.
- Your Shot Log, saved location, scope pick, and Bortle class stay strictly on your device.
- Weather and city search call Open-Meteo using rounded (~1 km) coordinates only.

## Disclaimer

Independent hobby tool — **not affiliated with or endorsed by ZWO / Seestar**. Forecasts and ephemeris calculations are for planning purposes only; always verify local weather conditions before setting up equipment.
