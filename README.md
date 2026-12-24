# MR Habitat

[![CI](https://github.com/Jasonatafricanow/MR-Habitat/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Jasonatafricanow/MR-Habitat/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Three.js](https://img.shields.io/badge/Three.js-React%20Three%20Fiber-000000?logo=threedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/node-%E2%89%A522.12-339933?logo=node.js&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype%2C%20mock%20data-orange)

[English](README.md) | [简体中文](README.zh-CN.md) · [llms.txt](llms.txt)

**A warm 3D room where a long-running AI agent can be *seen* — turning invisible internal state into presence, movement, lighting, and speech bubbles instead of log walls and dashboards.**

<p align="center">
  <img src="docs/images/habitat-demo.gif" width="880" alt="MR Habitat live 3D demo: Mori in a wooden room with desk card, semantic event speech bubble, afternoon-to-night lighting, and smooth camera orbit">
</p>
<p align="center"><sub>Live local capture (<code>npm run dev</code>): warm afternoon scene, clickable desk card, external semantic event speech bubble, cozy evening lamp mode, and 3D camera orbit — running on mock events.</sub></p>

---

## Why MR Habitat

> *What should a long-running agent feel like when its internal state is no longer buried in text logs and status panels, but projected into a calm, observable space?*

| Pain Point in Agent Observability | What MR Habitat Does Differently |
| :--- | :--- |
| **JSON logs & tables kill any sense of presence** | **Spatial projection.** Mori walks, pauses by the window, works at the desk, reads, and rests on the sofa inside an interactive isometric wooden room. |
| **Visual layers accidentally become a second brain** | **Pure read-only projection, zero authority.** [Mind Runtime](https://github.com/Jasonatafricanow/Mind-Runtime) owns cognition; Habitat holds no chat box, no credentials, and no write path — deleting a Habitat deletes nothing it represents. |
| **UI freezes or drifts from real event lifecycles** | **TTL-driven semantic events.** External events (`working`, `new idea`, `reading`, `resting`) last 35s (8.5s bubble) and expire in real time even while visual motion is paused or the tab is hidden. |
| **Locked to custom engines or brittle game forks** | **Standard web stack & replaceable assets.** Built cleanly on React 19, Three.js / R3F / Drei, and `three-pathfinding` with world & character assets decoupled behind a narrow adapter interface. |

---

## 30-Second Quickstart

```bash
npm ci
npm run dev       # http://127.0.0.1:5173 (local only, zero API keys)
```

Try it right away:
- **Drag** to orbit, **scroll** to zoom, toggle **Afternoon / Night** lighting, or pause ambient motion.
- Click the **desk**, **bookshelf**, or **diary** for read-only sample cards (`Esc` closes).
- Click **`···`** (bottom right) to trigger mock external semantic events (`working` / `new idea` / `reading` / `resting`).
- Click **"Room"** (top left) to swap between two color palettes, demo looks, and reduced-motion settings.

---

## Verification & Honest Scope

```bash
npm test          # motion, navigation & semantic TTL unit tests
npm run build     # production Vite bundle check
npm run preview
```

**Explicit prototype boundaries**:
- Ships one room layout (two color schemes), an original low-poly puppet prototype, fixed sample cards, and mock activity events (`ambient` motion is visual rhythm, not cognitive evidence).
- Not yet implemented: generic GLB import, automatic skeleton retargeting, world editor, multiplayer, live Mind Runtime wiring, or long-run mobile thermal benchmarks.

---

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) — One-page module map, adapter boundaries, and known pitfalls
- [docs/DESIGN.md](docs/DESIGN.md) — Design philosophy and technology choices
- [docs/ASSETS.md](docs/ASSETS.md) — World / character asset replacement interface and limits
- [docs/PLAN.md](docs/PLAN.md) · [docs/VERIFICATION.md](docs/VERIFICATION.md) · [docs/product-experiment.md](docs/product-experiment.md)

React 19 · TypeScript · Vite · Three.js · React Three Fiber · Drei · `three-pathfinding` · MIT License ([LICENSE](LICENSE))
