# Fourth Dimension — An Interactive Visual Guide

A dependency-free, single-file interactive animation that makes four-dimensional space easier to grasp through projections, slices, double rotations, higher-dimensional cubes and multiple 4D viewing angles.

**Live demo:** https://daidalos0x.github.io/fourth-dimension/

Just open [`index.html`](./index.html) in a browser — no build step and no network access required.

## Chapters

| Chapter | What it shows |
| --- | --- |
| **00 · Going Up** | A point is extruded step by step into a line, square, cube and finally a tesseract, with a live ledger of vertices, edges, faces and cells. |
| **01 · Tesseract** | A rotating hypercube with 16 vertices, 32 edges, 24 square faces and 8 cubic cells. Edges are color-coded by axis (X / Y / Z / W). |
| **02 · Slices** | Switch between two kinds of cross-sections: a 4D ball passing through 3D space (circle → sphere), or a tesseract cut diagonally (regular tetrahedron → truncated tetrahedron → regular octahedron), paired with a 2D analogy of slicing a cube. |
| **03 · Double Rotation** | Rotation in two orthogonal planes at once (XY + ZW). Compare it with the single-plane "XY only" mode to see why the fourth dimension makes the hypercube turn inside out. |
| **04 · Higher Dimensions** | Live projections of 4D, 5D, 6D and 7D hypercubes, with vertex / edge / face / cell counts and the general formula `C(n, k) × 2^(n−k)`. |
| **05 · Explorer** | A free playground: perspective vs. orthographic projection; wireframe, cell-by-cell highlight or a 3D net of 8 cubes; and four 4D viewing angles (cell-first, vertex-first, edge-first, face-first) in addition to continuous rotation. |

## Controls

- **Drag on the canvas** — rotate the 3D view
- **Space** — pause / resume
- **← / →** — previous / next chapter
- **1–6** — jump directly to a chapter
- **R** — replay from the beginning
- **Bottom progress bar / top navigation** — jump to any chapter

In the interactive chapters (Slices, Higher Dimensions, Explorer), manual interaction pauses automatic chapter switching and the status changes to **Free Explore**, so you can compare modes at your own pace. Press Replay or navigate to another chapter to resume the automatic tour.

## Highlights

- Pure HTML + CSS + Canvas 2D. Every 4D → 3D → 2D projection is computed in real time; there are no external libraries, fonts or images.
- The tesseract slice mode computes the actual 3D cross-section of the hypercube against `x + y + z + w = c` and builds its convex hull on the fly.
- The higher-dimensional mode uses recursive perspective projection from nD down to 4D, then to 3D and the screen.
- The explorer's 4D view presets project the hypercube along four symmetry directions: cell center, vertex, edge and square face.
- Titles stay on a single line, and the layout adapts to desktop, tablet, mobile portrait and landscape screens.

## Run Locally

Open `index.html` directly, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Repository

```text
.
├── index.html   # the complete interactive animation
└── README.md
```
