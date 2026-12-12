# MR Habitat architecture (one-page map)

A short map for someone about to change the code: how `src/` is layered, the event and asset contracts,
and the mistakes already caught once. Design choices are in [docs/DESIGN.md](docs/DESIGN.md); the asset
seam and its limits are in [docs/ASSETS.md](docs/ASSETS.md).

Checked against `main` on 2026-12-05.

## 1. Core module dependencies

React 19 + TypeScript + Vite; Three.js through React Three Fiber and Drei; `three-pathfinding` for
navigation ([`package.json`](package.json)). Arrows mean "imports".

```mermaid
flowchart TB
  MAIN["main.tsx"] --> APP["App.tsx<br/>shell, event demo, pause, camera"]
  APP --> SCENE & RT & ASSETS & UI["ui/<br/>About, dialog focus"] & WORLDS
  SCENE["scene/<br/>HabitatScene, Character, Room,<br/>Furniture, characterRig"] --> RT & ASSETS & WORLDS
  ASSETS["assets/<br/>WorldPackage / CharacterPackage,<br/>demo registration"] --> SCENE & WORLDS
  WORLDS["worlds/studio.ts<br/>floor bounds, obstacles, anchors"] --> RT
  RT["runtime/<br/>semantic.ts · navigation.ts · motion.ts"]
```

| Module | Owns |
|---|---|
| [`runtime/semantic.ts`](src/runtime/semantic.ts) | `PresenceEvent` validation (`acceptEvent`), choosing between an event and the ambient routine (`selectActivity`, `ambientAt`) |
| [`runtime/navigation.ts`](src/runtime/navigation.ts), [`runtime/motion.ts`](src/runtime/motion.ts) | Path finding on a rectangular floor around furniture; walking, docking, pause |
| [`worlds/studio.ts`](src/worlds/studio.ts) | The one shipped room: bounds, obstacle rectangles, spawn and activity anchors |
| [`assets/packages.ts`](src/assets/packages.ts), [`assets/demo.ts`](src/assets/demo.ts) | The replaceable world/character package seam and the built-in pair |
| [`scene/`](src/scene) | Three.js components; the character rig and animation clips |

`runtime/` imports nothing from the other folders; keep it that way, since it holds the testable logic.
`assets/` and `scene/` import each other (the demo package registers scene components).

## 2. Interface contracts

**Presence event** (the only input that could later come from Mind Runtime):

```ts
{ id: string, agentId: string, activity: "idle" | "working" | "reading" | "resting" | "sleeping" | "thinking",
  observedAt: number, expiresAt: number, speech?: string /* ≤ 180 chars */ }
```

`acceptEvent` returns `null` for anything malformed, for another agent, for `observedAt` in the future,
or for an expired event. Coordinates, animation commands and unknown fields never cross this boundary.
An expired event falls back to the ambient routine, which is visual pacing, not a claim about cognition.

**Asset packages** ([docs/ASSETS.md](docs/ASSETS.md)): a `WorldPackage` gives a `definition` (meters,
Y up, floor at 0, anchors with optional `dock`) and a `Surface` component; a `CharacterPackage` gives a
`Visual` (feet at Y = 0, facing +Z) and `clips()` for the slots `idle`, `walk`, `working`, `reading`,
`thinking`, `resting`, `sleeping` (missing slots fall back to `idle`). There is no file import or upload
yet.

## 3. Pitfalls already caught

From the independent review in [docs/VERIFICATION.md](docs/VERIFICATION.md) and the ledger in
[docs/PROGRESS.md](docs/PROGRESS.md):

| What went wrong | Status | Guard now |
|---|---|---|
| With reduced looping motion, the character's destination pose was not applied (it froze mid-move). | Fixed; failing test seen first, then passing | [`src/runtime/motion.test.ts`](src/runtime/motion.test.ts) |
| Blocked arrival at a target; camera zoom reset unexpectedly; modal dialogs did not contain keyboard focus; focus did not return to a detached hotspot. | All five review findings fixed; re-review clear | Motion and navigation tests; browser checks |
| Malformed events, expired input, furniture clearance and disconnected routes. | Covered from the start | [`src/runtime/semantic.test.ts`](src/runtime/semantic.test.ts), [`src/runtime/navigation.test.ts`](src/runtime/navigation.test.ts) |
| The production bundle is about 1.11 MB minified (309 KB gzip) and Vite warns about chunk size. | Kept visible on purpose; the warning threshold was not raised to hide it | — |

## 4. Rules a change must keep

- Habitat is a projection, never an authority: no write path into cognition, no credentials, no chat box.
- Pausing freezes the character and the local routine only; event expiry keeps running in real time.
- Panel content is a fixed sample, not real MR data, until a real adapter exists.
- All shipped assets stay original; no game or marketplace assets.

## 中文说明

本文是 MR Habitat 的一页架构地图：`runtime/` 是不依赖其他目录、可单独测试的逻辑层（事件校验、寻路、动作），
`scene/` 和 `assets/` 负责渲染和可替换的场景/角色包。第 2 节是唯一的输入契约 `PresenceEvent` 和资源包约定，
第 3 节是独立复查找到并已修复的问题。Habitat 只做投影，不写入任何认知状态。
