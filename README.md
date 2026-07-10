# 🏎️ Turbo Kart

A Mario Kart-style 3D kart racer that runs entirely in the browser — no install, no build step. Play on desktop with the keyboard or on mobile with on-screen touch controls.

**▶️ Play: https://jamieclaw.github.io/turbo-kart/**

## Features
- **3D graphics** built on [Three.js](https://threejs.org/) with a physically-based rendering pipeline: environment-map reflections, ACES filmic tone mapping, 2048² soft shadows, and procedural asphalt/grass textures.
- **Cinematic post-processing**: SSAO (contact shading), Unreal-style bloom, and SMAA anti-aliasing — automatically scaled down on mobile to protect frame-rate.
- **Full race loop**: drifting with mini-turbo boost, 5 AI opponents, 3-lap timing, boost-pad items, and finish-position ranking.
- **Dual controls**:
  - **Keyboard** — `W`/`↑` gas · `S`/`↓` brake · `A` `D`/`←` `→` steer · `Shift`/`Space` drift · `E` item · `C` camera
  - **Mobile** — on-screen steering + pedals appear automatically on touch devices.

## Tech
Pure static site: a single `index.html` loading Three.js + addons from a CDN via an import map. Deployed on GitHub Pages.

## Run locally
```bash
python3 -m http.server 8099
# open http://localhost:8099
```
