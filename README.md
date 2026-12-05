# MR Habitat

[![CI](https://github.com/Jasonatafricanow/MR-Habitat/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Jasonatafricanow/MR-Habitat/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Three.js](https://img.shields.io/badge/Three.js-React%20Three%20Fiber-000000?logo=threedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/node-%E2%89%A522.12-339933?logo=node.js&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype%2C%20mock%20data-orange)

[English](README.md) | [简体中文](README.zh-CN.md)

**A small 3D room where a long-running agent can be seen: its state shows up as presence, movement and activity instead of logs and dashboards.**

- **A projection, never an authority.** Habitat only renders state it is given; [Mind Runtime](https://github.com/Jasonatafricanow/Mind-Runtime) stays the source of cognition, and deleting a Habitat deletes nothing it represents.
- **Event-driven, not chat.** External events (working, new idea, reading, resting) drive the character with time-limited states and speech bubbles; there is no chat box, no credentials and no write path into cognition.
- **Built on standard parts.** React Three Fiber, Drei and three-pathfinding with an original low-poly character; world and character assets sit behind a replaceable interface.

<p align="center"><img src="docs/images/habitat-room.png" alt="MR Habitat: an isometric 3D room where the agent Mori moves between a desk, bookshelf and diary" width="860"></p>
<p align="center"><sub>The local demo, driven by mock activity events (<code>npm run dev</code>). Drag to orbit, scroll to zoom, click objects to explore.</sub></p>

```bash
npm ci
npm run dev       # http://127.0.0.1:5173, local only
```

One-page architecture map (module dependencies, interface contracts, pitfalls already hit): [ARCHITECTURE.md](ARCHITECTURE.md).

## What it is

MR Habitat is an experimental interactive visualization layer for Mind Runtime. It extends the original Observation Window from a diagnostic interface into a lightweight spatial environment where an agent can be observed through presence, movement, activities, speech bubbles, objects and other visual projections.

Habitat is not meant to become another cognition system, memory system or primary chat interface. Existing interfaces such as Telegram or other agent clients remain the primary interaction surfaces.

It focuses on one question:

> What should a long-running agent feel like when its internal state is no longer represented only by text and dashboards, but by a persistent, observable environment?

The first milestone is not to build a virtual world. It is to find out whether spatial presence is a useful extension of the MR Observation Window. The design stays lightweight before feature-rich, world- and character-agnostic, read-oriented before write-oriented, compatible with externally authored assets, and loosely coupled to Mind Runtime through a narrow adapter boundary.

## What the first version does

- Watch Mori in a warm wooden 3D room: walking, pausing at the window, working at the desk, reading and resting on the sofa.
- Orbit, zoom and reset the camera; switch between afternoon and night; pause visual activity.
- Click the bookshelf, desk or diary for read-only sample information; Escape closes it.
- The `···` button (bottom right) opens an external-event demo: working / new idea / reading / resting. A state lasts 35 seconds and its speech bubble disappears after 8.5 seconds. On first load a working event plays after 12 seconds; manual actions take priority.
- The "Room" button (top left) switches between two color schemes and demo character looks, shows markers, and reduces looping motion.
- With no events, a low-intensity visual routine runs in 28-second segments. When the page is hidden, visual activity pauses while external events still expire in real time.

Pausing freezes only the character and the local routine clock. External event TTLs keep running, and the newest still-valid state is applied on resume. Camera controls are not paused.

## Scope and stack

React 19 · TypeScript · Vite · Three.js · React Three Fiber · Drei · three-pathfinding · Three AnimationMixer. No game project was forked, and there is no custom renderer or pathfinding engine.

Habitat keeps its own character position and animation state, camera and temporary UI. The bookshelf and similar panels show a fixed sample snapshot, not real MR content, and the ambient routine is visual rhythm, not cognitive evidence.

Only one room layout ships; the two color schemes are not two houses. The asset replacement interface is split out, but generic GLB import, automatic skeleton retargeting, a world editor and multiplayer are not implemented. The character is an original low-poly puppet prototype with stylized motion. Real MR integration, real phone performance and long-running stability still need validation.

## Verify

```bash
npm test
npm run build
npm run preview
```

GitHub Actions runs `npm ci`, `npm test` and `npm run build` on every push and pull request.

## Docs

- [Design and technology choices](docs/DESIGN.md)
- [Implementation plan](docs/PLAN.md)
- [World / character asset interface and limits](docs/ASSETS.md)
- [Verification record](docs/VERIFICATION.md)
- [Product experiment notes](docs/product-experiment.md)

## License

MIT — see [LICENSE](LICENSE).
