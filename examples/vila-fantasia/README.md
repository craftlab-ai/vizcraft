# Fantasy Village: Lanternwood

An interactive Three.js 3D prototype demonstrating the kind of result the VizCraft skill guides agents to build. The demo includes three selectable worlds: Lanternwood, Neon City, and Skybound Isle.

## Run it

The example uses Three.js 0.187.0 from a pinned jsDelivr URL, so internet access is needed to load the library. From this directory, run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in a modern browser. Opening `index.html` directly may not work because browsers restrict ES module imports from `file://` URLs.

## Controls

- Drag to orbit around the scene; use the mouse wheel to zoom.
- Click or tap a landmark to read its description.
- Use **Collect Nearby** or press **E** to collect a nearby light fragment.
- Choose **Forest**, **Neon City**, or **Sky Isle** to switch worlds.
- Use **Guided Tour** to move through the points of interest.
- Use the moon button to toggle the day/night lighting.
- Use the recenter button to return to the starting view.

## Test checklist

1. Confirm the scene loads and the title and progress panel are visible.
2. Switch through all three worlds and confirm each title and environment changes.
3. Run the guided tour, toggle day/night, and recenter the camera.
4. Select landmarks and collect a nearby fragment; confirm the progress and XP update.
5. Check the page at desktop and narrow/mobile widths for clipping and overflow.

The environment uses original procedural geometry rather than third-party game assets. Browser checks and screenshots should be reported by the person making a new adaptation of this example.
