# OVERDRIVE

A mobile-first 3D open-world driving prototype built with Babylon.js.

## Run
Open [the game](https://houdaifapes204-prog.github.io/OVERDRIVE/) after GitHub Pages has deployed the latest commit. Babylon.js is loaded from its official CDN, so an internet connection is required.

## Controls
- Touch: left/right steering, brake, accelerate.
- Keyboard: WASD or arrow keys.

## Current world prototype
A large procedural coastal region with bays, waterfront districts, a central high-rise skyline, winding spline-based coastal roads, curved downtown streets, marked road shoulders, sidewalks and guardrails, supported bridge decks across bays, a mountain spine, forest belt, beaches, commercial harbor and airport runway/terminal area. District visibility is distance-based to reduce distant draw load.

## Supplied vehicle
The user's blue sedan model is stored at `assets/sample.glb` and is loaded automatically through Babylon.js GLB support. If the model cannot load, a procedural fallback vehicle remains available.

## Not finished yet
True chunk loading/unloading, vehicle collisions, refined handling, save data and target-phone performance profiling remain pending. The world is procedural geometry, not photorealistic scanned terrain.

## Project principles
- Mobile-first; target test device: Condor NOVA 60i (Android 13, 6 GB RAM).
- Prefer original procedural assets and free/open-source dependencies.
- No paid APIs, paid assets or usage-billed generation services.
- Do not describe the game as fully tested until it has been tested on the target phone.

GitHub Pages and CDN availability remain subject to their providers' service limits.
