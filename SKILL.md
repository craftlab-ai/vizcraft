---
name: vizcraft
description: Build a runnable, explorable browser-based 3D world from an idea. Use for interactive environments, game scenes, product viewers, or visualizations where users need to move around and inspect objects. Works in Brazilian Portuguese unless asked otherwise.
---

# VizCraft

Turn an idea into a working 3D scene that can be opened and explored. Default deliverable: a small, runnable web project, not just a scene description or a still image. State the intended view in one sentence before building.

## 1. Resolve the brief

Identify theme, mood, audience, target device, important objects, and what the visitor should be able to do. Ask one focused question only when a missing choice blocks a materially different result. Otherwise state a reasonable assumption and proceed. Keep decorative invention separate from factual claims. For science, engineering, or history, verify claims with reliable sources and label uncertain or illustrative details.

## 2. Plan the experience

Write a short scene plan before coding:

- One-sentence premise and visual direction.
- 3-6 landmarks with distinct silhouettes, relative sizes, and placement.
- A clear start view, focal point, foreground/midground/background, and camera limits.
- One primary interaction loop (explore, collect, compare, inspect, or discover) with a visible goal and completion feedback.
- At least one optional environmental control (day/night, weather, or light).
- UI and controls appropriate to mouse, keyboard, and touch.

Favor a coherent world with deliberate composition over piles of primitives. Build the central landmark first, then supporting shapes, ground, sky, lighting, and small details. Use procedural geometry and materials when no approved assets are available; never imply a generated placeholder is a detailed model.

## 3. Choose a runnable path

For an explorable browser world, use Three.js (ES modules) by default. Produce `index.html` and local source files in the requested output directory. Keep dependencies explicit, pin or document versions. If using a CDN, pin its exact version and disclose the network dependency. If a local development server is needed, include the exact start command. Pick Blender for a detailed still/export or Godot for a game that needs richer physics only when the user's goal supports it; explain the tradeoff before changing the default browser deliverable.

If the environment cannot write files, run a browser, or install/use the needed renderer, do not claim the world is complete. Offer the strongest artifact that environment can actually deliver and identify the missing capability.

## 4. Minimum interactive world

Implement, unless the user asks otherwise:

- Orbit/drag camera, zoom, and a reliable reset-to-start button.
- At least three meaningful landmarks or interactable objects, not only a rotating central mesh.
- Click/tap selection with a readable name and short explanation.
- A visible mission or exploration goal with progress feedback when it fits the brief.
- One functional environment toggle, such as day/night.
- On-screen controls, including touch-friendly buttons; keyboard movement only if it is implemented and collision/camera behavior makes sense.
- Loading, error, and completion states that explain what happened.

Every visible control must work. If a feature is removed for scope, update the instructions and report the limit rather than leaving a fake control.

## 5. Visual quality

- Compose the initial camera like a cover image: focal point, depth layers, readable scale, uncluttered silhouette.
- Use a limited palette with contrast between landmarks. Give materials distinct roughness/color and avoid default-gray primitives as final art direction.
- Use more than one light role (key plus ambient/fill); keep highlights and labels readable.
- Add atmosphere only when it helps orientation or mood. Do not bury landmarks in fog, bloom, particles, or UI.
- Use camera framing and sensible near/far planes to avoid clipping. Preserve frame rate by instancing repeated objects or limiting expensive effects.

## 6. Verify, fix, and deliver

Run the project in a real browser or supported renderer. Inspect an actual screenshot, not only source code. Test at desktop and narrow/mobile viewport when available. Exercise each visible button, drag/zoom, selection, reset, and the primary loop. Check console/runtime errors, missing imports/assets, clipping, unreadable UI, floating objects, and whether progress is accurate. Fix what fails, then take a new screenshot. Include the final capture in the deliverable.

If browser execution or visual inspection is unavailable, report exactly which checks remain unverified. Never claim a successful test based only on code or a build command.

Deliver: project files, exact run instructions, controls, a short statement of what works and what could not be verified, and the final screenshot. Ask what one change the user wants next.

## Example target: three-world exploration

For the fantasy-village recipe or a request like the user's reference, build a cohesive explorable environment with distinct landmarks and a small loop. A useful target is three world modes with clear names and descriptions, a few collectible points, progress/XP feedback, orbit/zoom, recenter, guided tour, and a night-mode switch. Treat that list as an example, not mandatory scope; build only controls that are functional and visually evident.

## Safety and rights

Use original geometry, text, and assets or assets whose license permits the use. Do not reproduce protected characters, maps, or proprietary assets from a game. A user-shared visual reference is guidance for broad composition and interaction, not permission to copy its assets or branding.

## Example run

The repository's `examples/vila-fantasia/index.html` is a reference implementation. Open it in a modern browser or run `python -m http.server` from that directory. Verify its orbit, zoom, selection, day/night control, guided tour, and reset before calling it working.
