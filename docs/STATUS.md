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
- [x] Basic building collision checks, safe-ground rejection and low-speed recovery.
- [ ] Advanced suspension, tyre simulation and full vehicle physics.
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


## Latest playability and mobile pass
- [x] Connected the exact uploaded model at `assets/sample.glb` (1.52 MB GLB with embedded texture).
- [x] Positioned and scaled the GLB model to align with the existing car body height and follow camera.
- [x] Kept the procedural car as a fallback if the GLB loader or asset fails.
- [x] Improved high-DPI mobile render scaling to avoid excessive blur.
- [x] Added simple building collision response.
- [x] Added road-surface detection and extra off-road rolling resistance.
- [x] Rechecked both inline JavaScript blocks; both parse cleanly.
- [ ] Verify the uploaded model's facing direction and appearance in the live game.
- [ ] Verify handling, collision behavior and frame rate on the user's Android phone.


## Hand-built road network and landscape polish (2026-12-25)
- [x] Replaced long box-road segments and the rectangular street grid with connected Catmull-Rom spline road paths.
- [x] Built smooth road-surface ribbons with separate shoulders, raised edge lines and dashed center markings.
- [x] Added simple curbed sidewalks on selected downtown roads.
- [x] Added guardrails along the coastal loop and mountain pass.
- [x] Followed the terrain height profile when placing road surfaces and their markings.
- [x] Added more natural terrain variation and hill ridges.
- [x] Reworked the forest into instanced pine and broadleaf tree silhouettes for fewer repeated draw calls.
- [x] Moved the seeded random generator before its first use, fixing the reported `Cannot access 'rand' before initialization` startup error.
- [x] Corrected road-ribbon triangle winding so the road surface faces upward.
- [x] Rechecked embedded JavaScript syntax successfully.
- [ ] Confirm road appearance, car alignment and frame rate in the live Android build.

**Visual target:** this is a more deliberately authored procedural world, not yet Forza-level photorealism. True high-end realism still needs detailed environment assets, vehicle materials, high-quality PBR texture sets, terrain dressing and performance testing.


## Bridge and start-area stabilization (2026-12-25)
- [x] Defined the missing bridge material before the port pier meshes use it.
- [x] Raised road sections over bays above sea level instead of following underwater terrain heights.
- [x] Added support piers beneath spline-road sections that cross deep water.
- [x] Aligned road markings, guardrails and road-side lamps to elevated bridge decks.
- [x] Moved the player's starting position onto the dry coastal loop and aligned the vehicle heading to the route.
- [x] Rechecked both inline JavaScript blocks for syntax errors.
- [ ] Confirm the new road and bridge geometry visually on the target Android browser.



## High-quality environment and vehicle pass (2026-12-25)
- [x] Added a procedural blue-to-horizon sky dome, cloud layers and a soft sun disc.
- [x] Added an image-based environment reflection texture for GLTF/PBR car and aircraft materials.
- [x] Added animated water bump detail and bump textures for sand, asphalt and grass.
- [x] Replaced the blob-like uploaded sample as the active car with a remotely loaded CC0 modern sedan model, scaled by its imported bounds to a 4.45m overall length and aligned to the road surface.
- [x] Kept the local uploaded `assets/sample.glb` in the repository as an archive; the procedural car remains the offline fallback.
- [x] Added a CC0 passenger-airliner model for the airport and moving sky traffic, with a procedural airliner fallback if remote loading fails.
- [x] Expanded the airport with a glazed terminal face, control tower, hangar, apron, taxiway, runway edge lights and threshold markings.
- [x] Added instanced meadow grass, coastal palms and shoreline rocks, with distance/forward visibility culling for vegetation.
- [x] Added adaptive mobile render scaling: starts sharper, then lowers resolution only when measured FPS drops below target; raises detail again when FPS recovers.
- [x] Shared one GLTF loader promise between the vehicle and aircraft to avoid duplicate loader requests.
- [x] Rechecked the inline JavaScript blocks; both parse successfully.
- [ ] Confirm the remote CC0 car and aircraft load in the phone browser (requires CDN access).
- [ ] Confirm the sedan sits correctly on the road, faces forward, and inspect performance on the Condor NOVA 60i.
- [ ] Replace procedural low-rise buildings with detailed optimized building assets in future passes.

**Quality note:** the real sedan and passenger-airliner GLBs use CC0-licensed third-party assets loaded from a CDN; they need an internet connection. If they are unavailable, the fallback vehicle and plane remain visible. This is still a mobile-oriented prototype, not Forza-level realism, and frame rate has not yet been measured on the target phone.

## Vehicle, camera and nearby-zone repair (2026-12-25)
- [x] Added a spatial grid for road segments and building colliders; driving checks now query nearby cells instead of scanning every road and building record each frame.
- [x] Added a shoreline/water safety check so the car cannot continue into unsafe low terrain and disappear below the island.
- [x] Kept the vehicle camera target above the car origin after the realistic sedan finishes loading.
- [x] Added touch-camera orbit by dragging the 3D view and a double-tap reset gesture.
- [x] Improved steering response at speed, input release handling, and chunk visibility update frequency.
- [x] Enabled edge anti-aliasing, reduced heavy distance haze, and made resolution scaling respond to both low and recovered frame rates.
- [x] Added a GitHub Actions workflow that syntax-checks every inline JavaScript block with Node.js.
- [ ] Confirm the syntax workflow result and live Pages deployment.
- [ ] Test camera feel, shore barriers, building collisions and actual frame rate on the Condor NOVA 60i.
- [ ] Advanced suspension, tyre simulation, and true memory-unloading chunk streaming remain future work.

**Testing note:** the code changes are committed, but the target phone has not been tested in this session. The new GitHub Actions check was added; its execution result has not yet been confirmed by the available run-status query.


## Driving stability and sharper mobile rendering (2026-12-25)
- [x] Split fast vehicle movement into short substeps to reduce passing through buildings and unsafe shoreline gaps.
- [x] Tightened the off-road shoreline safety margin and preserve the last safe ground position.
- [x] Smooth the car's ride height and align its pitch/roll to nearby terrain slopes.
- [x] Make meadow visibility follow the direction of travel, including reverse driving.
- [x] Add nearby-building camera obstruction checks and raise the camera when nearby terrain would hide it.
- [x] Improve touch-camera handling: single-pointer orbit, bounded rotation, vertical framing control and double-tap reset.
- [x] Render with device-pixel-ratio-aware scaling, higher-detail 384px surface textures and stronger anisotropic filtering.
- [x] Reduce distant fog and tighten the shadow depth range to preserve more scene detail.
- [x] Keep resolution adaptive: reduce render resolution when measured FPS falls, then gradually restore it when performance recovers.
- [ ] Confirm the new visual quality and controls on the Condor NOVA 60i and measure its actual frame rate.

**Performance limitation:** district and vegetation chunks are currently hidden outside the nearby range; this reduces rendering work but does not unload their geometry from memory. The game still needs on-device profiling and later true chunk streaming.


## Low-end Android performance, ground and lighting repair (2026-12-25)
- [x] Fixed the ground texture canvas-size mismatch: the texture now fills its complete 256×256 canvas, preventing transparent/black unpainted areas.
- [x] Brightened grass, sand and terrain vertex colours so the coast and hills remain readable under mobile lighting.
- [x] Increased hemisphere fill light and softened the direct sun; disabled the expensive real-time shadow pass for the mobile profile.
- [x] Brighter building facade palettes, higher-contrast window textures and a subtle emissive contribution improve building visibility.
- [x] Removed costly bump maps and high anisotropic filtering; kept lighter diffuse surface detail.
- [x] Reduced terrain mesh subdivisions and trimmed distant grass, forest, palms, rocks, containers and runway lights.
- [x] Simplified each building to one main mesh and a small crown only on taller towers, reducing draw calls.
- [x] Disabled MSAA for the low-end mobile renderer and start at a reduced internal resolution; adaptive scaling now steps down faster below 32 FPS and recovers gradually above 46 FPS.
- [x] Added a loading overlay that clears after the first actual 3D frame.
- [ ] Measure FPS after this pass on the Condor NOVA 60i and adjust the ECO scale from the new on-screen counter.

**Performance caveat:** low-end mode trades some small details and real-time shadows for a stable, readable world. Building geometry and district visibility remain; this update does not introduce full GPU/CPU asset streaming or guarantee a particular FPS.


## 480p mobile pass, camera modes and near-field world loading (2026-12-25)
- [x] Set the mobile render target to approximately 480 vertical pixels on the phone viewport; if FPS remains below 24, adaptive scaling can lower the internal resolution further for stability.
- [x] Added a visible camera-mode button to switch between the exterior chase camera and an in-car cockpit camera.
- [x] Added a simple dashboard and steering wheel to the procedural fallback vehicle; cockpit look can be adjusted by dragging the view.
- [x] Increased the fallback vehicle scale slightly and raised the imported sedan target size from 4.45m to 4.6m.
- [x] Improved sea coverage and blue water shading, and reduced the specular sharpness for a calmer surface.
- [x] Tightened terrain safety checks to sample the car centre and all four footprint corners before allowing movement off-road; this should prevent edge/shoreline drop-through.
- [x] Tightened district, vegetation, palm/rock and airport visibility ranges; chunks behind the driving direction are hidden except when close.
- [x] Delayed the higher-detail airport airliner download until the player is within 330 world units of the airport; the lightweight fallback aircraft remains available.
- [ ] Measure FPS, cockpit framing, water visibility and edge collisions on the Condor NOVA 60i.

**Performance caveat:** Babylon.js visibility culling prevents distant chunks from rendering, and the aircraft download is proximity-gated. Procedural world meshes are still generated at startup; this is not yet full geometry memory streaming. 480p is the initial render target, not a guaranteed fixed output if the adaptive controller needs to reduce resolution for FPS.


## Rotated collision footprint and FPS-aware visibility (2026-12-25)
- [x] Rotate the vehicle's off-road footprint samples with the car heading instead of testing an axis-aligned rectangle.
- [x] Sample the centre, four corners and four edge midpoints before allowing off-road movement, reducing the chance of the vehicle slipping through angled shoreline boundaries.
- [x] Scale district and vegetation visibility ranges down as the adaptive renderer lowers resolution under load.
- [x] Add small enter/exit hysteresis to chunk visibility to reduce rapid popping near range limits.
- [ ] Verify collision behaviour on steep edges and compare FPS on the Condor NOVA 60i.

**Limitations:** Road-centred movement retains the existing road safety path; this change improves off-road checks but is not a full rigid-body physics engine. FPS-aware visibility hides meshes from rendering; it does not unload already-created geometry from memory.


## Recovery control and corrected adaptive 480p baseline (2026-12-25)
- [x] Added a RECOVER CAR button that returns the vehicle to its latest safe position and resets speed and tilt.
- [x] Added a cockpit-only dashboard and steering wheel visibility mode so fallback cockpit parts also show when the imported sedan is active.
- [x] Replaced the fixed 1.68 adaptive-resolution recovery floor with the viewport-derived 480p baseline; when FPS recovers the render scale moves back toward the intended target.
- [x] Recalculate the 480p target after device orientation or viewport resize changes.
- [x] Updated README controls, asset size, rendering limitations and known unfinished work.
- [ ] Confirm recovery, cockpit view and resolution recovery on the actual Android phone.

**Performance limitation:** the target is an approximate internal render height based on the viewport; the adaptive controller may lower it when frame rate is poor. Procedural chunks remain allocated in memory even when hidden.


## Compact coastal city and terrain repair pass (2026-12-25)
- [x] Replace the dense, random multi-district building scatter with eight planned buildings in four clear city blocks.
- [x] Reduce the city chunk radius and use exactly four internal streets, with sidewalks, centre markings and street lamps.
- [x] Route the west-to-city highway around the city edge instead of diagonally cutting through the centre.
- [x] Blend the city pad to a stable height and blend the airport runway area to a stable pad height in the same terrain function used by the terrain mesh and driving checks.
- [x] Place building bases on the sampled terrain height and add visible entrances.
- [x] Add a parked coastal caravan and include its footprint in vehicle collision checks.
- [x] Add sandy strips around the north, south, east and west island shores.
- [x] Register the runway, taxiway and apron as driveable paved surfaces and check each vehicle footprint point even when the vehicle centre is on a road.
- [x] Reduce distant fog slightly and start the test car on the city avenue for immediate testing.
- [ ] Verify no building overlap, terrain sinking, airport runway height mismatch, or FPS regression on the Condor NOVA 60i.

**Limitations:** City, caravan, shore and airport details are procedural meshes. The new flat terrain pads reduce mismatches but do not replace a full rigid-body collision system or device testing.


## Final surface alignment and presentation check (2026-12-25)
- [x] Give the city and airport terrain pads distinct surface colors instead of inheriting the low-elevation beach sand color.
- [x] Lower road centre dashes onto the actual road surface so they no longer appear to float above the asphalt.
- [x] Raise runway threshold markings above the runway mesh so they remain visible.
- [x] Use the runway, taxiway and apron top heights for vehicle ride height rather than a generic terrain height.
- [ ] Confirm final appearance and vehicle contact on the physical test phone.
