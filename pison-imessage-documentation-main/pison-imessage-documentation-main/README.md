# Pison AI Agent — Research Documentation Site

Public-facing research documentation for the Pison AI Agent project, built at MIT Media Lab for MAS.664 Intelligent Multimodal Machines, Spring 2026.

**Live site:** https://pison-research-production.up.railway.app

---

## What this is

A static single-page documentation site that describes the Pison AI Agent — a physiological coaching system built on Pison wearable data that delivers personalized coaching over iMessage.

The site covers:
- What the system does and how it works (offline and online paths)
- Research findings from HW7 (context architecture experiments) and HW8 (scale experiments)
- API reference (for research transparency — not publicly accessible)
- Tech stack overview

---

## Project structure

```
pison-site/
├── index.html          # Single-page site, all 6 sections
├── styles.css          # All styles — no inline styles, no external libraries
├── server.py           # Python stdlib HTTP server for Railway
├── railway.toml        # Railway deployment config
├── requirements.txt    # Empty — zero dependencies
└── assets/
    ├── ready_score_trajectory.png
    ├── hrv_night_profile.png
    ├── strain_vs_recovery.png
    ├── circadian_performance_curve.png
    └── stress_sleepiness_heatmap.png
```

---

## Running locally

No dependencies to install.

```bash
cd pison-site
python server.py
```

Open http://localhost:8080 in your browser.

---

## Deployment

Hosted on Railway. Redeploy after any change:

```bash
cd pison-site
git add .
git commit -m "your message"
railway up --detach
```

---

## Authors

Daniel Tecum-Puac · Jerry Chen  
MIT Media Lab · MAS.664 · Spring 2026
