# Chameleon Capstan

> **Jungle River Rescue** — A tactical fantasy jungle hauling game using pigment-shift capstan winches to guide a heavy cargo barge past treacherous currents, sound-sensitive sentries, and camouflaged predators.

## Table of Contents

- [Overview](#overview)
- [Core Gameplay Loop](#core-gameplay-loop)
- [Pigment-Shift Winch Modes](#pigment-shift-winch-modes)
- [Controls Reference](#controls-reference)
- [Campaign Structure (4 Phases · 25 Sectors)](#campaign-structure-4-phases--25-sectors)
- [Field Journal](#field-journal)
- [Running Locally](#running-locally)
- [Deployment](#deployment)
- [Project Structure](#project-structure)
- [SEO Audit Summary](#seo-audit-summary)
- [Troubleshooting](#troubleshooting)

## Overview

Help the chameleon engineer pull a stranded supply boat upriver past rushing currents, sharp-eared hounds, and hidden predators. Chameleon Capstan combines tactical stealth, resource heat management, and river-current navigation across 25 handcrafted sectors.

## Core Gameplay Loop

1. **Move** — Navigate the chameleon engineer along the riverbank and wooden walkways using `WASD` (desktop) or directional tap controls (mobile/touch).
2. **Dock** — Attach to a river capstan winch when positioned nearby (`[E]` key or **Tap Dock**).
3. **Haul** — Hold `[Space]` (or **Hold Haul**) to crank the capstan and tow the supply barge upriver while managing noise, river currents, and winch heat.

## Pigment-Shift Winch Modes

Switch between three pigment-infused winch modes on the fly to adapt to river hazards:

| Mode | Shortcut | Pull Speed | Quietness | Special Trait |
| :--- | :---: | :---: | :---: | :--- |
| **Green** | `[1]` | 2 / 3 | 2 / 3 | **Low Heat** — balanced hauling without rapid overheating |
| **Blue** | `[2]` | 1 / 3 | 3 / 3 | **Wave Hold** — ultra-quiet steady hold against currents |
| **Orange** | `[3]` | 3 / 3 | 1 / 3 | **Gets Hot** — maximum pull power, high noise & heat buildup |

## Controls Reference

### Desktop
- **Move:** `W`, `A`, `S`, `D`
- **Dock / Undock Winch:** `E`
- **Haul Cargo:** Hold `Space`
- **Switch Winch Mode:** `1` (Green), `2` (Blue), `3` (Orange)
- **Start Sector:** `Enter`

### Touch / Mobile
- **Move:** On-screen directional pad (`▲`, `▼`, `◀`, `▶`) or tap navigation
- **Dock / Haul:** Dedicated **Tap Dock** and **Hold Haul** buttons
- **Switch Winch Mode:** Tap the Green, Blue, or Orange mode cards directly

## Campaign Structure (4 Phases · 25 Sectors)

The expedition spans **25 sectors** organized into **4 phases**:

- **Phase 1:** Sectors 1–8
- **Phase 2:** Sectors 9–13
- **Phase 3:** Sectors 14–20
- **Phase 4:** Sectors 21–25

### Phase 1 Sectors (1–8)

1. **Sector 1:** Jungle Training *(Upper Nursery Bank)* — Diff 1/5
2. **Sector 2:** Predator Territory *(Briar Crossing)*
3. **Sector 3:** The Reedmaze Bend *(Lower Fen)*
4. **Sector 4:** The Reedglass Oxbow *(Reedglass Marsh)*
5. **Sector 5:** The Siltglass Cut *(Pale Silt Oxbow)*
6. **Sector 6:** The Sedgeglass Reach *(Reed-Island Channel)*
7. **Sector 7:** The Reedglass Reach *(Braided Marsh)*
8. **Sector 8:** The Limestone Loop *(Limestone Shelf)*

## Field Journal

The **Field Journal** tracks `0/23` entries discovered throughout your upriver rescue expedition, recording hazards, river ecology, and tactical notes as you progress through the sectors.

## Running Locally

> **Important:** Do not open `index.html` directly via `file://` — modern browsers block ES modules and external assets when loaded straight from a folder. Always serve the directory over HTTP.

### Windows
Double-click `Start website (Windows).bat` (or run `start-website.ps1` via PowerShell). Your default browser will open at `http://localhost:8080/` (or the next available port).

### macOS & Linux
- **macOS:** Double-click `Start website (Mac).command` (if Gatekeeper prompts on first run, right-click → **Open**).
- **Linux:** Run `bash "Start website (Mac).command"` in the project directory.

### Node.js / VS Code Live Server
If you have Node.js or VS Code installed, you can also serve the project with:

```bash
npx serve .
```

Or right-click `index.html` in VS Code and choose **Open with Live Server**.

## Deployment

This project is a static web bundle and can be deployed to any static hosting provider:

- **Netlify:** Drag and drop the project folder to [app.netlify.com/drop](https://app.netlify.com/drop)
- **Cloudflare Pages:** Connect this GitHub repository and deploy the root directory
- **Custom Server:** Upload the files via SCP/SFTP and point your web root to this directory

### GitHub Pages & Vercel
- **GitHub Pages:** In your repository settings, go to **Pages → Deploy from a branch**, select `main` and `/ (root)`.
- **Vercel:** Run `vercel deploy` from the project root or import the repository in the Vercel dashboard.

## Project Structure

```text
.
├── index.html                   # Main game entry point and UI shell
├── nce-runtime.js               # Export runtime helper script
├── start-website.ps1            # PowerShell local HTTP server
├── Start website (Windows).bat  # Windows one-click launcher
├── Start website (Mac).command  # macOS/Linux one-click launcher
├── seo-report/
│   ├── data.json                # Automated SEO audit metrics
│   ├── index.html               # Visual SEO report viewer
│   └── README.md                # SEO report notes
└── README.md                    # Project documentation
```

## SEO Audit Summary

The included `seo-report/` directory captures an automated audit of the site metadata:

- **Overall Score:** `96 / 100`
- **Passed Checks:** Title tag, single `<h1>` heading, Open Graph tags, viewport meta tag, and language attribute (`en`).
- **Notes:** Meta description is 183 characters (may be truncated in search snippets) and no canonical URL is specified.

## Asset & Network Notes

- Exported on **2026-12-09** from `2d-game-theta.vercel.app` using **NoCodeExport** in hotlink mode.
- The compiled game bundle (`index-DfbrUsxu.js`), stylesheet (`index-Dbmuhcn5.css`), and Google Fonts (`Fraunces`, `IBM Plex Mono`, `Lora`) are loaded remotely, so an active internet connection is required to play.

## Browser Compatibility & Display

- Uses a responsive `1280×720` HTML5 `<canvas>` scaled to `100dvh` with touch-action controls and short-landscape layout support.
- Works in modern Chromium, Firefox, and Safari browsers on both desktop and mobile viewports.

## Troubleshooting

- **Blank screen or missing scripts when opening `index.html`:** Make sure you are accessing the site through `http://localhost:8080/` via one of the launcher scripts rather than `file://`.
- **Port 8080 already in use:** The built-in `start-website.ps1` and `Start website (Mac).command` launchers automatically fall back to the next free port.

## Repository Info

- **Repository:** [Harshini-M16/G1664-Chameleon-Capstan](https://github.com/Harshini-M16/G1664-Chameleon-Capstan)
- **Category:** 2D Tactical Jungle Hauling Game

---
*Documentation maintained in [README.md](./README.md).*
