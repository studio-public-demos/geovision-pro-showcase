# GeoVision Pro — Immersive 3D Geospatial Product Showcase

> **Notice** - This repository is a public project showcase created using [NebulaCloud Studio](https://nebulacloud.studio). It contains only the showcase materials published here (and, where present, the client-side code needed to run the demonstration). The NebulaCloud Studio platform's proprietary source code, prompts, workflows, models, datasets, infrastructure and deployment configuration are not included, and no rights to them are granted.

This project is a high-performance, interactive 3D product showcase for a geomatics company, deployed as a demonstration of the capabilities enabled by **[NebulaCloud Studio](https://nebulacloud.studio)**.

An immersive WebGL-powered website featuring a procedurally-built LiDAR scanner, interactive terrain mapping, a full product catalog targeting 10 industry verticals, and a waitlist-driven lead capture flow — built entirely in a single, zero-dependency HTML file.

[![GeoVision Pro Screenshot](assets/screenshot.png)](https://studio-public-demos.github.io/geovision-pro-showcase/)

**[▶ Open Live Demo](https://studio-public-demos.github.io/geovision-pro-showcase/)**

---

## ☁️ Powered by NebulaCloud Studio

NebulaCloud Studio is the ultimate platform for geospatial professionals, engineering firms, and technical agencies that need to bridge the gap between complex data products and compelling, high-performance web-based product showcases.

### Elevate Your Sales Pipeline

- **Immersive Product Demos:** Replace static brochures and spec sheets with browser-native, interactive 3D product experiences that let prospects explore LiDAR and surveying instruments in real-time.
- **Target Every Vertical:** One asset, every audience. Surface relevant messaging for surveyors, civil engineers, mining operators, urban planners, environmental agencies, and infrastructure teams — all from a single codebase.
- **Capture Qualified Leads:** Integrated waitlist and inquiry forms built for geospatial buying cycles. Route high-intent prospects directly to your sales team or platform waitlist.
- **Rapid, Reliable Deployment:** Skip weeks of front-end development. NebulaCloud Studio delivers complete, production-ready product showcases in minutes — from concept to live deployment.

### 🌟 Join the Future of Geospatial Product Delivery

NebulaCloud Studio handles the heavy lifting of 3D visualization, responsive design, and lead capture infrastructure — allowing geospatial companies to focus on their hardware and data products.

**👉 Ready to transform your geospatial product marketing? [Join our waitlist at nebulacloud.studio](https://nebulacloud.studio)**

---

## Target Industries & Audiences

This use case template serves organizations across the geospatial ecosystem:

| Industry | Application |
|---|---|
| **Surveying & Mapping** | Terrestrial and aerial LiDAR for cadastral, topographic, and engineering surveys |
| **Civil Engineering** | Infrastructure design, road corridor mapping, bridge inspection |
| **Construction & BIM** | As-built verification, progress monitoring, digital twin creation |
| **Mining & Resources** | Stockpile volumetrics, pit mapping, geotechnical monitoring |
| **Urban Planning** | City modeling, asset inventory, zoning analysis |
| **Environmental** | Forest canopy analysis, coastal erosion, floodplain mapping |
| **Infrastructure** | Rail, highway, tunnel, and utility corridor mapping |
| **Utilities & Energy** | Power line inspection, pipeline routing, substation modeling |
| **Academia & Research** | Geospatial education, remote sensing research, algorithm development |
| **Defense & Security** | Terrain analysis, mission planning, threat modeling |

---

## Technical Highlights

- **Engine:** Three.js 0.160 with ES import maps — zero bundler, zero build step
- **Procedural 3D:** Fully code-generated LiDAR scanner model with tripod, rotating mirror head, laser beams, and ambient point cloud — no external assets
- **Interactive Terrain:** 8,000-point procedural terrain with heightfield mesh, wireframe overlay, and three visualization modes (Terrain / Point Cloud / Scan Animation) with OrbitControls
- **Product Catalog:** Six instrument cards with hover effects, tech specs, and responsive CSS Grid layout
- **Lead Capture:** Two integrated forms — product inquiry form and waitlist email capture with NebulaCloud Studio routing
- **Responsiveness:** Mobile-first design with hamburger navigation, fluid CSS Grid/Flexbox layouts, and 44px+ touch targets
- **Performance:** Shadow mapping (PCFSoft), fog rendering, instanced particle systems, adaptive pixel ratio

---

## Project Structure

```
.
├── index.html          # Complete application (HTML + CSS + JS — single file)
├── README.md           # This file
└── .gitignore
```

## Quick Start

**[▶ Open Live Demo](https://studio-public-demos.github.io/geovision-pro-showcase/)**

```bash
git clone https://github.com/studio-public-demos/geovision-pro-showcase.git
cd geovision-pro-showcase
python -m http.server 8080
# Open http://localhost:8080
```

Deployable to any static host: GitHub Pages, Netlify, Vercel, S3.

---

*LiDAR scanner model built procedurally using Three.js geometry. Products and company details are representative samples for demonstration purposes.*

*Built with [NebulaCloud Studio](https://nebulacloud.studio) — the AI-powered development platform for production-grade geospatial product delivery.*
