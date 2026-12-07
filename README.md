# VizCraft

A skill for turning an idea into an interactive 3D world that runs in a web browser. The default deliverable is a runnable web project, not just a description or still image.

## What it does

- Plans a scene with a clear visual identity, composition, and readable scale.
- Builds geometry, lighting, materials, atmosphere, and motion with Three.js.
- Adds mouse/touch exploration, clickable objects, and accessible controls.
- Tests the scene in a browser, fixes visible issues, and delivers the files and a screenshot.

## Get started

1. Install the skill by copying `SKILL.md` into your agent's skills folder.
2. Ask for a scene, for example: "Create an explorable fantasy village at dusk."
3. The agent should deliver a directory with `index.html`, run instructions, and a real screenshot of the scene.

The starter recipe in `examples/vila-fantasia/` is a web prototype that loads Three.js 0.187.0 and OrbitControls from pinned jsDelivr URLs. Internet access is required on first load when the library is not cached. Serve the directory with a local server (`python -m http.server`) and open the address shown in the terminal.

## What makes the result work

The scene starts with a composed view, distinct object shapes, and intentional lighting. Visitors can orbit, zoom, select points of interest, and change the environment. A short panel explains the controls. The final image is captured from the browser after testing the interactions.

## Honest limits

Quality depends on the environment and available resources. If the agent cannot run a browser, it should say visual validation was not performed. Scientific or historical models need sourced facts; decorative details are not evidence. Do not copy maps, characters, or protected assets.

## Repository layout

- `SKILL.md`: production and verification instructions.
- `examples/README.md`: index of the three demo worlds and run instructions.
- `examples/vila-fantasia/`: interactive example that demonstrates the workflow.
- `examples/vila-fantasia/README.md`: how to run and test the example.

Inspired by interactive 3D world creators, including the explorable reference shared by the author. Original code and text.
