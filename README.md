# TEMPO GRID 3D

A multi-layer 3D spatial movement logic puzzle built with Three.js, Tailwind CSS, and procedural Web Audio.

**[Play Online on GitHub Pages](https://cosmic-ian.github.io/tempo-grid-3d/)**

## Gameplay

Navigate a 3D multi-layer voxel grid to reach the golden Exit portal:

- **6-Direction 3D Movement**: Move horizontally (North, South, East, West) or ascend/descend vertically through stacked energy-rail shafts.
- **Accelerating Stride**: Your stride starts at `1` and increases by `+1` after every move (`1 → 2 → 3 → 4…`).
- **Anchors (`⚓`)**: Landing on a golden Anchor pad resets your stride back to `1`.
- **Cracked Glass (`❖`)**: Shatters as soon as you leave it, cutting off horizontal and vertical paths through that cell.
- **Turn Bumpers (`↱`)**: Deflect horizontal movement `90°` clockwise mid-stride.
- **10 BFS-Verified Campaign Levels** plus a **3D Voxel Level Editor** with built-in BFS solvability checking and JSON import/export.

## Controls

- **Mouse / Touch**: Drag to orbit 360°, scroll to zoom, click glowing 3D targets to move.
- **Keyboard**:
  - `WASD` / `Arrow Keys`: Move horizontally (camera-relative)
  - `E` / `Space` / `PageUp`: Ascend layer
  - `Q` / `Shift` / `PageDown`: Descend layer
  - `X`: Cycle layer X-Ray transparency mode (`SMART`, `ALL`, `FOCUS`)
  - `V`: Reset camera view
  - `Z`: Undo move
  - `R`: Restart level
  - `H`: Show optimal 3D BFS hint

## Running Locally

Open `index.html` directly in any modern browser (requires an internet connection for Three.js, Tailwind CSS, and Google Fonts CDNs).
