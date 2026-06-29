# Minecraft (Three.js)

A browser-based, single-file Minecraft clone built with [Three.js](https://threejs.org/). No build step, no dependencies to install — just open `index.html` in a modern browser.

![block](https://img.shields.io/badge/blocks-voxels-7cb342) ![three.js](https://img.shields.io/badge/three.js-r160-049ef4)

## Play

Open `index.html` directly in Chrome, Edge, or Firefox and **click to play**. Three.js is loaded from a CDN via an import map, so an internet connection is required on first load.

## Controls

| Action | Key |
| --- | --- |
| Move | `W` `A` `S` `D` |
| Look | Mouse |
| Jump / swim up | `Space` |
| Sprint | `Ctrl` |
| Break block | Left click |
| Place block | Right click |
| Select block | `1`–`8` or mouse wheel |
| Toggle fly | `F` (then `Space` up / `Shift` down) |
| Release mouse | `Esc` |

## Features

- **Infinite procedural world** — terrain, mountains, beaches, oceans, caves and trees generated from seeded Perlin noise. A new seed is chosen each load.
- **Chunked, face-culled meshing** — only block faces that touch air or water are emitted, and each 16×16×64 chunk becomes a single merged mesh for performance.
- **Dynamic chunk streaming** — chunks load and unload around the player as you explore.
- **Build & mine** — break and place 8 block types with a hotbar, using an Amanatides–Woo voxel raycast for pixel-perfect targeting and a selection outline.
- **Physics** — gravity, jumping, AABB collision, sprinting, and basic swimming.
- **Classic look** — procedurally generated 16×16 pixel-art textures, baked per-face shading, sky and distance fog.

## How it works

See the explainer doc linked from the pull request for a full walkthrough of the architecture (noise, chunk storage, meshing, physics, and raycasting).

## Tech notes

- Pure client-side; the only runtime dependency is `three@0.160.0` from jsDelivr.
- Textures are generated at runtime onto a `<canvas>` atlas (`NearestFilter`, no mipmaps) for a crisp pixelated style.
