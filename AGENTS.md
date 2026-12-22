# MR-Habitat Agent Rules

## Architecture & Projection Boundaries (SSOT: `ARCHITECTURE.md`)
- **`src/runtime/` zero-UI-import rule**: `semantic.ts`, `navigation.ts`, and `motion.ts` MUST NOT import from `scene/`, `ui/`, `assets/`, `worlds/`, React, or Three/R3F.
- **Projection-only view boundary**: Habitat is a read-only spatial observation window, never a cognition write authority—no MR credentials, backend writes, or chat inputs.
- **Untrusted event boundary**: `acceptEvent` in `src/runtime/semantic.ts` is the sole external `PresenceEvent` gate; fail closed (`null`) on malformed, expired, future-dated, or foreign-agent events. Never accept raw coordinates or animation IDs.
- **Ambient vs evidence**: Ambient pacing is visual only, never cognitive evidence; pausing freezes local motion while event expiry keeps running in real time.
- **World, asset & render seams**: Room geometry/anchors live in `src/worlds/studio.ts` (depends only on `runtime/`); replaceable package contracts live in `src/assets/packages.ts`. Keep per-frame 3D transforms outside React state renders and keep shipped assets original.

## Code Density & Stopping Invariant
- **Stopping invariant**: Do not over-abstract spatial, navigation, motion, or benchmark/game invariants into speculative frameworks, physics engines, or generic registries.
- **Net LOC discipline**: Fixes and refactors should be net-negative or minimal; justify any net LOC growth with a concrete invariant or feature contract.
- **No check/warning weakening**: Never relax `strict`, `noUnusedLocals`, `noUnusedParameters`, Prettier formatting, Vite chunk-size warnings, or CI `permissions: contents: read`.

## Verification & Testing Law
- **No internal mocks**: Test real `src/runtime/` and `src/scene/characterRig.ts` contracts directly via `vitest` (real navigation paths, clearances, expiry, poses).
- **Local & CI gates**: Run `npx prettier --check src` (or `--end-of-line auto` on Windows CRLF checkouts), `npm test`, and `npm run build` (`tsc -b && vite build`).
