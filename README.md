# GeoVision Pro - Immersive 3D Geospatial Product Showcase

**A modern, immersive 3D website for a geomatics company showcasing LiDAR scanning, mobile mapping, and surveying products with interactive WebGL visualizations.**

Built as a reference use case by [NebulaCloud Studio](https://nebulacloud.studio) demonstrating how AI-powered development can deliver production-grade 3D experiences for the geospatial industry.

---

## Target Industries & Audiences

This use case is relevant to organizations across the geospatial and surveying ecosystem:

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

## Features

- **Animated 3D LiDAR Scanner** — Fully procedural Three.js model with rotating mirror, laser beams, and surrounding point cloud
- **Interactive Terrain Demo** — Toggle between terrain mesh, point cloud, and scan animation views with orbit controls
- **Product Catalog** — Six product cards (terrestrial scanner, UAV LiDAR, mobile mapper, SLAM handheld, software, total station) with tech specs
- **Industry-Audience Badges** — Targeted messaging for surveying, civil engineering, construction, mining, urban planning, and more
- **Waitlist CTA** — Email capture form directing qualified leads to nebulacloud.studio/waitlist
- **Contact Form** — Inquiry form with product interest selection
- **Responsive Design** — Mobile-first with hamburger navigation, fluid layouts, touch-friendly targets (44px+)
- **Performance Optimized** — Import map-based Three.js loading, shadow mapping, fog, particle systems

---

## Tech Stack

- **Three.js 0.160** — WebGL rendering, orbit controls, procedural geometry
- **Vanilla HTML/CSS/JS** — Zero build step, no framework dependencies
- **CSS Grid + Flexbox** — Responsive layout system
- **Python HTTP Server** — Simple local deployment (or any static host)

---

## Quick Start

```bash
# Clone the repo
git clone https://github.com/nebulacloud-studio/geovision-pro-3d-showcase.git
cd geovision-pro-3d-showcase

# Serve locally (Python 3)
python -m http.server 8080

# Open in browser
# http://localhost:8080
```

Or deploy to any static hosting (Netlify, Vercel, GitHub Pages, S3).

---

## Project Structure

```
.
├── index.html          # Complete application (HTML + CSS + JS)
├── README.md           # This file
└── .gitignore
```

---

## Why This Matters

For geospatial companies, the gap between technical capability and market perception is often the sales bottleneck. An immersive 3D product showcase:

- **Builds trust** — Seeing LiDAR in 3D signals technical competence
- **Educates buyers** — Interactive demos explain complex scanning concepts intuitively
- **Qualifies leads** — Waitlist + industry targeting captures high-intent prospects
- **Differentiates** — Most surveying company sites are static brochures; this stands out

---

## Built with NebulaCloud Studio

This project was built end-to-end using **NebulaCloud Studio** — the AI-powered development platform that lets you describe a product and receive a complete, production-ready deliverable in minutes.

**[Join the waitlist at nebulacloud.studio →](https://nebulacloud.studio)**

---

## License

MIT — Use this as a template, starter, or reference for your own geospatial product showcase.
