# MURMURATION — Collective Intelligence

An autonomous, interactive wildlife exhibition in a single HTML file. Open `index.html` in a modern browser with WebGL 2 enabled. For GitHub Pages, serve the repository root from `main`. There is no build step, backend, API key, or asset download.

The exhibition starts at a golden-hour lake. The tour moves through a silver fish school, imaginary deep-sea creatures, a firefly forest, a butterfly meadow, summer insects, coastal migration, and a luminous particle field. All geometry, shaders, foliage textures, and environmental sound are generated locally.

## Explore

- Click the scene title for the environment picker. Heart your favorites to limit the tour.
- Press **Space** to pause. Drag to orbit, use the wheel to zoom, and use **WASD** to move the view in Manual mode. Double-click a subject to follow it.
- Click or hold to disturb the flock. Shift-drag moves a force through the scene. Settings lets you choose attraction, repulsion, vortex, or observation only.
- Press **C** for the camera menu and choose Documentary to resume automatic camera movement.
- Use **N** or the arrow keys to switch scenes, **M** for ambience, **F** for fullscreen, and **H** to hide controls. Move the pointer to reveal them again.
- Open Settings to change population, movement, light, quality, timing, and audio. Turn off both automatic changes to stay with a single species and habitat. The two switches also work independently for artistic combinations.
- Under Sound & music, choose a local audio file to loop. Sound requires a user gesture. The browser saves preferences where local storage is available. Music files and individual agent states stay in the current session.

## Simulation

A Web Worker runs the solver. On supported browsers, WebGPU compute shaders bin agents into a 3D grid and update a second state buffer from bounded local samples. Neighborhood rules combine alignment, spacing, attraction, predictive avoidance, and species-specific flow response. Fireflies couple their phases locally. Predator positions, camera proximity, and user input can change the motion. The formations have no recorded trajectories.

WebGL 2 draws the result with shared instanced geometry, vertex animation, distance-dependent detail, procedural terrain, a reflected scene pass, depth haze, and screen-space effects. The GPU solver copies state asynchronously to the renderer. Without WebGPU, the worker uses a typed-array spatial grid on the CPU. Append `?portable` to force that path.

Balanced mode starts with a 10,000-agent ceiling and adapts resolution, neighbor budget, and population to frame times. The exhibition grows the population gradually. The worker fallback has a 25,000-agent limit. WebGPU allows up to 500,000 animals or 1,000,000 luminous particles. These are selectable ceilings. Actual playback speed depends on memory bandwidth and hardware. Distant agents can be simplified or culled while still participating in the simulation. Settings reports the active solver and simulation count.

## Scope

This is a generative art piece. The animals are original procedural models, vegetation uses layered cutout geometry, and the soundscape is synthesized. The lighting, obstacle boundaries, and animal behavior are approximations. Habitat and species changes are artistic transformations that keep the simulation running.
