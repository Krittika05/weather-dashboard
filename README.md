# Skyline — Live Weather Dashboard

A modern, animated single-page weather dashboard built with vanilla HTML, CSS,
and JavaScript. Open `index.html` in any browser — **no API key, no build step,
no dependencies to install.**

🌍 **Live demo:** _enable GitHub Pages on this repo to get a free URL_

---

## ✨ Features

- **Zero configuration** — uses the free [Open-Meteo](https://open-meteo.com)
  API (no signup, no API key)
- **Weather-aware animated hero scene** that morphs with current conditions:
  - ☀️ Glowing sun with rotating ray rings + pulsing highlight beams (clear day)
  - 🌙 Spinning moon with twinkling star field (clear night)
  - ☁️ Drifting cloud sprites at multiple depths
  - 🌧 Angled rain streaks with wind effect
  - ❄️ Drifting snow particles
  - ⛈ Lightning flash overlay for thunderstorms
  - 💨 Horizontal wind gust streaks when wind speed is high
- **Rotating Earth** watermark and parallax clouds in the page background
- **Real-time data:** current temperature, feels-like, humidity, wind speed
  and direction, UV index with severity label, sunrise / sunset
- **7-day forecast** with daily highs and lows
- **Interactive temperature trend chart** (Chart.js)
- **Air Quality** widget with European AQI ring and pollutant breakdown
  (PM2.5, PM10, O₃, NO₂)
- **Geolocation** auto-detect on load (with London fallback if denied)
- **City search** with live autocomplete
- **Favorites** persisted to `localStorage`
- **Dark / light theme** toggle, persisted
- **Glassmorphism UI** with `backdrop-filter`, smooth animations,
  Manrope + Inter typography
- **Fully responsive** — works on mobile, tablet, desktop

---

## 🚀 Usage

Just open `index.html` in any modern browser.

For best results (Geolocation requires a secure context), serve over a local
HTTP server:

```bash
# Python 3
python -m http.server 8000

# Node
npx serve .
```

Then open `http://localhost:8000`.

---

## 🛠 Built with

- Vanilla **HTML / CSS / JavaScript** — no frameworks, no build tools
- [**Open-Meteo**](https://open-meteo.com) for weather, geocoding, and air
  quality data (free, no API key)
- [**Chart.js**](https://www.chartjs.org/) via CDN for the temperature graph
- **Google Fonts:** Manrope & Inter

---

## 📦 Project structure

```
weather-dashboard/
├── index.html      # everything (HTML + inline CSS + inline JS)
└── README.md
```

That's the whole project — one file does it all.

---

## 📄 License

MIT — feel free to fork, remix, and learn from it.
