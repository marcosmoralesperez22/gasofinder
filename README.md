# ⛽ GasoFinder

> Find the cheapest gas station near you and calculate the **real cost** of filling your tank — powered by live data from Spain's Ministry of Energy.

![GasoFinder dark mode screenshot](https://raw.githubusercontent.com/marcosmoralesperez22/gasofinder/main/screenshot.png)

---

## ✨ Features

- **Live prices** — queries the official [Ministerio para la Transición Ecológica](https://geoportalgasolineras.es) REST API (updated every 2 hours, no API key required)
- **Real cost calculator** — enter the exact liters you need; every station shows its total cost, not just the unit price
- **GPS-based search** — uses the browser Geolocation API; radius from 1 to 30 km
- **All fuel types** — Gasolina 95 E5, Gasolina 98 E5, Gasóleo A (Diesel), Gasóleo Premium
- **Smart sorting** — sort results by total cost, price per liter, or distance
- **Relative price bar** — visual indicator showing whether a station is cheap 🟢, average 🟡, or expensive 🔴 within your search area
- **Savings vs average** — summary bar shows how much you save at the cheapest station compared to the local average
- **Dark / light mode** toggle
- **Offline demo mode** — if GPS is denied or the API is unreachable, realistic mock data is generated so the UI is always testable
- **"Open in Maps" button** on every card — opens exact coordinates in Google Maps

---

## 🚀 Getting Started

This is a **single self-contained HTML file** with no build step, no dependencies, and no backend.

### Run locally

```bash
git clone https://github.com/marcosmoralesperez22/gasofinder.git
cd gasofinder
# open index.html in any modern browser
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Or serve it over HTTP (required for GPS in some browsers):

```bash
npx serve .
# or
python -m http.server 8080
```

Then open `http://localhost:8080`.

### Deploy to GitHub Pages

1. Go to **Settings → Pages** in this repository
2. Set source to **Deploy from branch → main → / (root)**
3. Your app will be live at `https://marcosmoralesperez22.github.io/gasofinder`

---

## 🛠️ How It Works

```
Browser GPS  ──►  Geolocation API
                        │
                        ▼
          MinETUR REST API (all ~11,000 stations)
          GET /EstacionesTerrestres/
                        │
                        ▼
          Haversine filter (user radius)
                        │
                        ▼
          Sort: cost / price per liter / distance
                        │
                        ▼
          Render ranked cards with cost breakdown
```

### Data source

```
GET https://sedeaplicaciones.minetur.gob.es/ServiciosRESTCarburantes/
        PreciosCarburantes/EstacionesTerrestres/
```

- No authentication required
- Returns JSON with field `ListaEESSPrecio` (array of ~11,000 stations)
- Prices use Spanish decimal format (`1,459` → parsed as `1.459`)
- Coordinates: `Latitud` and `Longitud (WGS84)` also use comma as decimal separator

### Distance calculation

Uses the **Haversine formula** to compute the great-circle distance between the user's GPS coordinates and each station's coordinates, filtering those beyond the selected radius.

```js
function haversine(la1, lo1, la2, lo2) {
  const R = 6371, r = Math.PI / 180;
  const dlat = (la2 - la1) * r, dlon = (lo2 - lo1) * r;
  const a = Math.sin(dlat/2)**2 + Math.cos(la1*r)*Math.cos(la2*r)*Math.sin(dlon/2)**2;
  return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
}
```

---

## 🗂️ Project Structure

```
gasofinder/
└── index.html      # Complete app — HTML + CSS + JS in one file (~1100 lines)
```

| Section | Lines | Description |
|---|---|---|
| CSS variables | 1–50 | Dark/light theme tokens |
| Layout & form | 51–280 | Header, form card, chips, slider, button |
| Cards & states | 281–520 | Result cards, skeleton, empty/error states |
| JavaScript | 521–1100 | API fetch, Haversine, render logic, mock data |

---

## ⚙️ Tech Stack

| Layer | Choice |
|---|---|
| Language | Vanilla JavaScript (ES2020) |
| Styling | CSS custom properties, CSS Grid, Flexbox |
| Fonts | [Inter](https://fonts.google.com/specimen/Inter) + [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) via Google Fonts |
| API | MinETUR REST (CORS-enabled, public) |
| Location | Browser `navigator.geolocation` |
| Build tool | None — open the file directly |

---

## 📱 Browser Compatibility

| Browser | Support |
|---|---|
| Chrome / Edge 90+ | ✅ Full |
| Firefox 88+ | ✅ Full |
| Safari 14+ (iOS/macOS) | ✅ Full |
| Samsung Internet 14+ | ✅ Full |

GPS geolocation requires either `localhost` or an `https://` origin.

---

## 🧩 Key Implementation Details

### No re-fetch on filter changes
Once the API data is loaded, changing the fuel type, sort order, or number of liters **recalculates entirely in the browser** without a new network request. The full station list is kept in memory and filtered on every interaction.

### Fallback / demo mode
If the user denies GPS or the MinETUR API is unreachable, the app generates 40 realistic mock stations distributed around a demo city (Madrid, Barcelona, or Seville). This ensures the UI is always demonstrable without a live connection.

### Price relative bar
Each result card shows a visual bar indicating where the station falls within the **price range of the current search results** — making it easy to see at a glance if a nearby station is worth the extra distance.

---

## 📄 License

MIT — free to use, modify, and distribute.

---

## 🙏 Acknowledgements

- Station price data: [Geoportal Gasolineras — Ministerio para la Transición Ecológica y el Reto Demográfico](https://geoportalgasolineras.es)
- Fonts: Google Fonts (Inter, Space Grotesk)
