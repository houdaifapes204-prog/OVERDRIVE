# OVERDRIVE development status

## Coastal metropolis world update
- [x] Large irregular coastal landmass with several bays and separated shoreline areas.
- [x] Dense central skyline, waterfront districts, suburbs and low-rise neighborhoods.
- [x] Winding coastal highway, city grid, expressway links and bay bridges.
- [x] Mountain spine, forest belt, beaches, commercial harbor and runway/terminal area.
- [x] Procedural map overlay updated to reflect the coastline and districts.
- [x] Distance-based district visibility to avoid drawing every distant district at once.
- [x] Reduced render resolution on high-density phone screens and trimmed object counts.

## Playable systems
- [x] Babylon.js 3D scene and chase camera.
- [x] Starter vehicle, touch/keyboard steering, throttle and brake.
- [x] Speed, gear and location HUD.

## Still required
- [ ] Confirm the scene renders on the target Android browser after Pages redeploys.
- [ ] Real chunk loading/unloading (current district visibility is culling, not full memory streaming).
- [ ] Collision and improved vehicle physics.
- [ ] Better road/terrain alignment and detailed building/vehicle models.
- [ ] Performance profiling on Condor NOVA 60i.

**Truthful status:** this is still an early game prototype. The new world is generated from procedural geometry; it is not a photorealistic scanned city, and it has not yet been verified on the target phone.


## Visual and driving upgrade (2026-12-25)
- [x] Increased camera follow distance and height for a clearer road view.
- [x] Added ACES tone mapping and adjusted sunlight / ambient lighting.
- [x] Added procedural grass, sand, asphalt and facade-window textures.
- [x] Raised road surfaces and lane markings above the terrain to prevent visual overlap.
- [x] Added simple streetlight props along the central road.
- [x] Rebuilt the starter car with body panels, glass, lamps, bumpers, spoiler, alloy rims and tires.
- [x] Improved touch driving with acceleration, braking, reverse, steering geometry and wheel rotation.
- [x] Verified both inline JavaScript blocks parse successfully.
- [ ] Confirm actual visual result and frame rate on the target Android phone.
- [ ] Further tune vehicle collisions, suspension, road grip and distant detail streaming.

**Important:** the project is still a procedural prototype. The procedural textures and models are generated at runtime; this upgrade does not add downloaded high-resolution vehicle or environment assets.


## Supplied vehicle + world polish (2026-12-25)
- [x] Verified the supplied blue sedan GLB is present in the repository at `assets/sample.glb` (about 1.5 MB, including its embedded texture).
- [x] Added automatic Babylon GLB import from `assets/sample.glb`, keeping the procedural vehicle as a fallback.
- [x] Added sidewalks, highway edge lines, shrubs and additional road details.
- [x] Fixed roadside decoration initialization to avoid referencing the random generator before setup.
- [x] Confirmed `assets/sample.glb` is uploaded in the repository.
- [ ] Verify the model's forward direction and ground clearance in the live scene.
- [ ] Verify frame rate and memory use on the target Android phone.

**Asset note:** the original user-supplied GLB and embedded texture are stored in the repository. The runtime loader now points to that exact file. The live visual result and model facing direction still require confirmation on the phone.
