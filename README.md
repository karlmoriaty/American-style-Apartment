<div align="center">

<h1>The Apartment of friends</h1>

<p><strong>American-style-Apartment</strong> &middot; short name <strong>Apartment</strong></p>

<p>
A procedural Three.js WebGPU recreation of Monica's apartment 20,<br />
Chandler &amp; Joey's apartment 19, and Central Perk — walkable in first person,<br />
and generated entirely at runtime.created by <a href="https://github.com/karlmoriarty/GloamingLegend">GloamingLegend</a>.
</p>

<p>
  <a href="https://threejs.org"><img src="https://img.shields.io/badge/Three.js-r182-111111?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js r182" /></a>
  <a href="https://www.w3.org/TR/webgpu/"><img src="https://img.shields.io/badge/WebGPU-required-4B5563?style=flat-square" alt="WebGPU required" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript strict" /></a>
  <a href="https://vite.dev/"><img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 8" /></a>
  <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/Node-22%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node 22+" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-4B5563?style=flat-square" alt="MIT License" /></a>
</p>

<img src="assets/scene-living.jpg" alt="Monica's living room, rendered in real time with Three.js WebGPU" width="880" />

<p>
  <a href="#features">Features</a> &middot;
  <a href="#quick-start">Quick start</a> &middot;
  <a href="#controls">Controls</a> &middot;
  <a href="#the-sets">The sets</a> &middot;
  <a href="#documentation">Documentation</a>
</p>

</div>

---

Pick a door in the shared hallway and walk in. Every wall, moulding, cushion and lamp is built in code — only a handful of poster and painting textures ship as images; the rest of the geometry, every material, the night sky and the mid-ground city are generated from seeded constants. The theme loop is synthesized live from a MIDI-derived score rather than played back from an audio file.

## Features

| Capability | Detail |
|:--|:--|
| **Three playable sets** | Monica's apartment `20`, Chandler & Joey's apartment `19`, and Central Perk — all reached from one hallway landing |
| **Fully procedural** | Geometry, materials, sky, stars and city are generated at runtime; no downloaded models |
| **Hand-ported from Blender** | Each set is a 1:1 port of its Blender build script, held to render parity rather than approximate resemblance |
| **First person** | Pointer-lock walking, circle-vs-OBB collision, and authored sit / stand / couch-scoot choreography |
| **Generated score** | The theme is cast to a synth bank and scheduled on the Web Audio clock — no audio files |
| **WebGPU only** | TSL node materials, GTAO, bloom and a Blender Filmic view transform in one post chain |

## Quick start

```sh
npm install
npm run dev
```

Open the printed `localhost` URL in a desktop Chromium browser with WebGPU enabled. The first visit to a set builds and compiles it behind the loading veil; later visits reuse the in-memory cache.

## Controls

| Input | Action |
|:--|:--|
| `W` `A` `S` `D` | Walk |
| Mouse | Look |
| `Esc` | Pause |
| `E` near a seat | Sit down |
| `A` / `D` while seated | Scoot along the couch |
| `E` at the front door | Walk back out to the hallway |

## The sets

| Set | Id | Ground truth |
|:--|:--|:--|
| Monica's apartment | `20` | `build_scripts/Monicas_apt/` |
| Chandler & Joey's apartment | `19` | `build_scripts/Joeys_apt/` |
| Central Perk | `perk` | `build_scripts/Central_Perk/` |

<p align="center">
  <img src="assets/scene-monica.jpg" alt="Monica's apartment 20" width="47%" />
  &nbsp;
  <img src="assets/scene-joey.jpg" alt="Chandler and Joey's apartment 19" width="47%" />
</p>

<p align="center">
  <sub>Left — Monica's apartment <code>20</code> &nbsp;·&nbsp; Right — Chandler &amp; Joey's apartment <code>19</code></sub>
</p>

The Blender sources are the authority. The TypeScript side matches their geometry, layout, material patterns and light energies technically, and matches the *render* where the pipelines genuinely diverge. The two standing deviations — the shared night sky and the practical-light budget — are user-approved and recorded in `src/scenes/joey/contract.ts`.

## Tech stack

| Layer | Choice |
|:--|:--|
| Renderer | Three.js `WebGPURenderer` with TSL node materials — no WebGL fallback |
| Post chain | 4× MSAA MRT (color + view-space normal) → GTAO → bloom → Blender Filmic (Very High Contrast) |
| Build | Vite 8, TypeScript in strict mode, ESLint |
| Audio | Web Audio synthesis from a generated score |

## Documentation

| Doc | Covers |
|:--|:--|
| [architecture.md](dev_docs/architecture.md) | Boot flow, scene registry and contract, build → compile → warm lifecycle |
| [rendering.md](dev_docs/rendering.md) | WebGPU renderer, post chain, shadow strategy, GPU budgets |
| [geometry-and-world.md](dev_docs/geometry-and-world.md) | MeshData pipeline, modelling helpers, colliders, RNG parity |
| [materials.md](dev_docs/materials.md) | TSL ports of the Blender shading nodes and the material library |
| [scenes.md](dev_docs/scenes.md) | The three sets: file maps, build-script correspondence, parity rules |
| [player.md](dev_docs/player.md) | First-person controls, collision, seating choreography, hints |
| [ui.md](dev_docs/ui.md) | The hallway landing, pause, loading and fatal veils |
| [audio.md](dev_docs/audio.md) | The generated theme loop, its parity proof and the synth bank |

## Development

| Command | Does |
|:--|:--|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Typecheck and build for production |
| `npm run preview` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | `tsc -b` |
| `npm test` | Regression suite via `node --test` |
| `npm run score` | Regenerate `src/audio/score.ts` from `assets/*.mid` |
| `npm run verify:score` | Prove the generated score matches the MIDI |

## Requirements

- A desktop Chromium-based browser with WebGPU support
- Node.js 22 or newer, and npm

## License

[MIT](LICENSE) © karlmoriaty

---

<div align="center">

<p><strong>Author &amp; copyright holder</strong> &nbsp;<a href="https://github.com/karlmoriaty">karlmoriaty</a></p>

<p><sub>© karlmoriaty &nbsp;·&nbsp; <a href="https://github.com/karlmoriaty/American-style-Apartment">Repository</a> &nbsp;·&nbsp; <a href="https://github.com/karlmoriaty">Profile</a></sub></p>

<p><sub>Built with Three.js, WebGPU and TSL.</sub></p>

</div>
