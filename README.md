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
The uploaded `assets/sample.glb` is retained in the repository as an archive. The active vehicle is a CC0 modern-sedan GLB loaded from a public CDN, scaled from its imported bounds to a 4.45m body length and aligned to the road. If the CDN/model loader is unavailable, the procedural fallback vehicle remains available. A CC0 passenger-airliner model is also loaded for the airport and sky traffic, with a low-poly aircraft fallback.

## Visual and performance systems
The environment includes a procedural sky dome, sun halo, image-based lighting, textured water/grass/sand/asphalt, instanced meadow grass and coastal palms, shoreline rocks, and an expanded airport with terminal, control tower, hangar, runway lights and aircraft. Render resolution adapts to measured frame rate. Current district and vegetation visibility use distance/forward culling, not full memory-unloading chunks.

## Driving, camera and nearby-zone optimization
Road and building collision checks use a local spatial grid, so each driving update queries nearby records instead of scanning the complete road/building lists. Driving is blocked at unsafe shoreline/water edges; basic building collision response remains active. The chase camera tracks a point above the vehicle even after the external sedan loads. Drag the open 3D view to orbit the camera; double-tap to reset it. The renderer enables edge anti-aliasing and adapts internal resolution to measured frame rate.
## Not finished yet
True chunk loading/unloading, detailed authored city buildings, refined suspension/tyre physics, save data and target-phone performance profiling remain pending. The world is procedural geometry, not photorealistic scanned terrain.

## Project principles
- Mobile-first; target test device: Condor NOVA 60i (Android 13, 6 GB RAM).
- Prefer original procedural assets and free/open-source dependencies.
- No paid APIs, paid assets or usage-billed generation services.
- Do not describe the game as fully tested until it has been tested on the target phone.

GitHub Pages and CDN availability remain subject to their providers' service limits.
