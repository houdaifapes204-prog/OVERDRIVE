# OVERDRIVE

A mobile-first 3D open-world driving prototype built with Babylon.js.

## Run and test
Open the [live game](https://houdaifapes204-prog.github.io/OVERDRIVE/) on an Android browser in landscape orientation. An internet connection is required because Babylon.js, the GLB loader and optional vehicle/aircraft models are delivered through CDNs. The lightweight procedural car and aircraft remain as fallbacks when optional models fail to load.

## Phone controls
- Tap **START ENGINE** to dismiss the intro.
- Hold **◀ / ▶** to steer; hold **ACCELERATE** to move forward.
- Hold **BRAKE / REV** to brake, then reverse when stopped.
- Use **CAM: OUTSIDE / INSIDE** to change view. Drag the 3D view to orbit the outside camera or look around from the cockpit; double-tap to reset the camera.
- Use **RECOVER CAR** to return to the most recent safe road/terrain position if the vehicle becomes stuck.
- Open **MAP** to see the prototype island layout.

Keyboard controls: WASD or arrow keys.

## Current world prototype
The procedural coastal region includes bays, waterfront districts, a central high-rise skyline, spline-based coastal roads, downtown streets, road shoulders, sidewalks, guardrails, supported bridge decks, mountain terrain, forest areas, beaches, a commercial harbor and an airport.

## Vehicle and rendering
The active vehicle is a CC0 sedan GLB from a public CDN, scaled to approximately 4.6 metres. A procedural vehicle remains as fallback. The airport aircraft model is proximity-gated; a low-poly fallback is available. Rendering starts at an approximately 480-pixel internal vertical target based on the viewport and adapts downward when measured FPS is low. When FPS recovers, it now restores toward the correct viewport target rather than a fixed unrelated resolution. The 480p target is not a guaranteed fixed resolution or FPS.

## World visibility and collision
The game checks the rotated vehicle footprint at nine off-road points before allowing movement across terrain, and blocks unsafe shoreline positions. Building and road lookups use local spatial grids. District and vegetation visibility is culled by distance and direction, with ranges adjusted as render resolution changes. This reduces rendering work but does not unload procedural geometry from memory.

## Known unfinished work
- True memory-level chunk streaming and unloading.
- More accurate suspension, tyre grip, and rigid-body vehicle physics.
- Higher-detail authored buildings, traffic and pedestrians.
- Persistent save data and device-specific performance profiling.
- On-device verification of collision edges, cockpit framing, touch controls and FPS on the Condor NOVA 60i.

## Project principles
- Mobile-first; target test device: Condor NOVA 60i (Android 13, 6 GB RAM).
- Prefer original procedural assets and free/open-source dependencies.
- No paid APIs, paid assets or usage-billed generation services.
- Do not describe the game as fully tested until it has been tested on the target phone.

GitHub Pages and public CDN availability remain subject to their providers' service limits.


## Compact coastal-city test build
The city has been rebuilt as a compact, ordered district with exactly four internal streets, sidewalks, street lamps and eight placed buildings. The city and airport terrain pads are blended flat into the terrain height function so roads and building bases meet the ground more consistently. A parked coastal caravan sits near the west shore. Additional sandy strips mark the island's north, south, east and west shores. The airport runway, taxiway and apron are included in road-surface checks so the car can drive across them without the ordinary terrain collision test treating them as open water.

The test vehicle now starts on the compact city avenue. This is a procedural mobile game prototype, not a finished AAA open-world game. Please test for any remaining terrain seams, building overlaps and airport height mismatches on the target phone.
