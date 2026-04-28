# 🌍 ImpactAlloc — AI-Powered Volunteer Coordination for NGOs

> **Google Solution Challenge 2026** · Community Impact Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![HTML](https://img.shields.io/badge/Built%20with-HTML%2FCSS%2FJS-1D9E75.svg)](index.html)
[![Status](https://img.shields.io/badge/Status-MVP%20Demo-blue.svg)]()

---

## 📌 Problem Statement

Local NGOs collect critical community needs data through paper surveys, field reports, and digital forms. This data is **fragmented, unstructured, and siloed** — making it nearly impossible to:
- Identify which needs are most urgent
- Know which volunteers are available and where
- Deploy resources efficiently across zones

The result: critical needs go unmet while available volunteers sit idle.

---

## 💡 Solution: ImpactAlloc

ImpactAlloc is a **data-driven, AI-powered coordination platform** that bridges the gap between community needs and volunteer capacity.

### How it works:
1. **Ingest** — Aggregates data from paper surveys, PDFs, Google Forms, KoboToolbox, and CSVs
2. **Extract** — AI pipeline performs OCR, entity extraction, and deduplication
3. **Prioritize** — Auto-scores and ranks needs by urgency, zone, and category
4. **Match** — Smart matching engine pairs volunteers to needs by skill, location, and availability
5. **Coordinate** — Real-time dashboard for NGO coordinators to take action

---

## 🎯 Features

| Feature | Description |
|---|---|
| 📊 **Overview Dashboard** | KPI cards, zone urgency heatmap, category breakdown, activity log |
| 📋 **Community Needs** | Searchable/filterable needs list with urgency badges and volunteer gaps |
| 🙋 **Volunteers** | Grid view of all volunteers with skills, zones, and availability status |
| 🔍 **Smart Matching** | AI-simulated matching engine with ranked volunteer suggestions |
| 📥 **Data Intake** | Drag-and-drop upload, Google Forms/KoboToolbox connectors, AI pipeline visualizer |

---

## 🖥️ Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Fonts:** DM Sans, Syne, JetBrains Mono (Google Fonts)
- **No backend required** — fully client-side, data simulated with JSON
- **No dependencies / frameworks** — runs directly in any modern browser

---

## 🚀 Getting Started

### Option 1: Open directly in browser
```bash
# Clone the repo
git clone https://github.com/SafaaMujahid05/ImpactAlloc.git
cd ImpactAlloc

# Open in browser
open index.html
# or just double-click index.html
```

### Option 2: Serve locally
```bash
# Using Python
python3 -m http.server 8000

# Using Node.js
npx serve .

# Then visit http://localhost:8000
```

### Option 3: Deploy on GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Set Source to `main` branch, `/ (root)` folder
3. Your site will be live at `https://safaamujahid05.github.io/ImpactAlloc/`

---

## 📁 Project Structure

```
ImpactAlloc/
├── index.html          # Full application (single-file MVP)
├── README.md           # This file
├── .gitignore          # Git ignore rules
└── assets/             # (future: images, icons, screenshots)
```

---

## 🗺️ Roadmap

- [ ] **Backend integration** — Firebase / Supabase for real data persistence
- [ ] **Gemini AI API** — Live OCR and entity extraction from uploaded documents
- [ ] **Google Maps API** — Real geographic heatmap instead of simulated zones
- [ ] **SMS/WhatsApp alerts** — Notify volunteers when matched (Twilio)
- [ ] **Multi-language support** — Localization for regional NGOs
- [ ] **Offline mode** — PWA support for field workers with poor connectivity
- [ ] **Role-based access** — Separate views for coordinators vs. volunteers

---

## 🎨 Design System

| Token | Value |
|---|---|
| Primary (Teal) | `#1D9E75` |
| Critical (Red) | `#D85A30` |
| High (Amber) | `#C07B1A` |
| Medium (Green) | `#3A7D11` |
| Background | `#F4F6F4` |
| Font (Display) | Syne |
| Font (Body) | DM Sans |
| Font (Mono) | JetBrains Mono |

---

## 👥 Team

Built for the **Google Solution Challenge 2026** by Team ImpactAlloc.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">
  <strong>Made with ❤️ to empower NGOs and communities</strong><br>
  <sub>ImpactAlloc · Google Solution Challenge 2026</sub>
</div>
