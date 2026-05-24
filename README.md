# 🌍 ECOWAS Economic Dashboard

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![HTML](https://img.shields.io/badge/HTML-5-orange)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS-3-blueviolet)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Status](https://img.shields.io/badge/status-BETA-yellow)]()

> Regional economic dashboard for 15 West African member states. Real-time indicators, country comparisons, and regional aggregates.

**Part of the [Axel Dev Group (ADG)](https://axeldevlab.com) portal ecosystem.**

---

## 🚀 Live Demo

Visit **[portal.axeldevlab.com](https://portal.axeldevlab.com)** → Navigate to **ECOWAS Dashboard**

> ⚠️ Portal access requires login credentials. Contact the ADG team for access.

![ECOWAS Dashboard Screenshot](docs/screenshot.png)

---

## ✨ Features

- 🗺️ **Interactive Map** — Visual overview of ECOWAS member states via inline SVG
- 📊 **Regional Snapshot** — Key aggregates (total GDP, population, inflation, trade balance)
- 📈 **Country Comparison** — Side-by-side indicator comparison across any set of countries
- 🏆 **Top Rankings** — Top exporters, largest economies, population leaders
- 📉 **Trend Analysis** — Time-series charts for any indicator
- 🏷️ **Indicator Browser** — Search and filter through 88+ economic indicators
- 🌙 **Dark Theme** — Professional data visualization aesthetic
- 📱 **Responsive** — Adapts to desktop, tablet, and mobile viewports

---

## 🏗️ Architecture

```
┌──────────────┐     ┌──────────────────────┐     ┌──────────────────┐
│   Browser    │────▶│   Portal API         │────▶│   PostgreSQL     │
│  (Vanilla    │     │   (Python FastAPI)   │     │   (datasci_db)   │
│   HTML/CSS/  │◀────│                      │◀────│                  │
│   JS)        │     │  /api/data/economic/*│     │  political_      │
│              │     │                      │     │  economy.*       │
└──────────────┘     └──────────────────────┘     │  public.*        │
                                                   └──────────────────┘
```

The app renders an interactive SVG map and charting interface entirely in the browser.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Vanilla HTML5, CSS3 (custom properties), JavaScript (ES6+) |
| **Charts** | Chart.js (via CDN) |
| **Icons** | Font Awesome (via CDN) |
| **Map Rendering** | Inline SVG (no Leaflet/Mapbox dependency) |
| **Backend** | Python FastAPI |
| **Database** | PostgreSQL 15 (`datasci_db`) |
| **Data Sources** | World Bank API, UNDP, Google Drive CSV |
| **Deployment** | Portal module viewer on `portal.axeldevlab.com` |

---

## 📊 Data Sources

| Source | Data | Coverage |
|--------|------|----------|
| **World Bank WDI** | GDP, inflation, trade, employment | 1960–2023 |
| **World Bank (Google Drive)** | ECOWAS-specific economic data | 1960–2023 |
| **UNDP HDR** | Human Development Index | 1990–2022 |
| **Natural Earth** | Country boundaries and metadata | Static |

---

## 📁 Repository Structure

```
adg-ecowas-dashboard/
├── README.md               # This file
├── LICENSE                 # MIT License
├── CHANGELOG.md            # Version history
├── CONTRIBUTING.md         # How to contribute
├── src/
│   └── index.html          # Single-file app (production HTML)
├── docs/
│   └── screenshot.png      # App screenshot
├── data/
│   └── schema.md           # Database schema reference
├── scripts/
│   └── deploy.sh           # Deployment script
└── .github/
    └── workflows/          # GitHub Actions (future)
```

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
