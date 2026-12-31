# 3dzy

3dzy is a small browser based 3D geometry editor. Move a cone marker with commands, drop vertices, make faces, and save reference planes for local movement. It runs as a static site and can be hosted on GitHub Pages.

## Run it

Serve the folder over HTTP in a modern browser with internet access. The browser blocks the Three.js module import when `index.html` is opened directly as a `file://` URL, which leaves the viewport blank. From this folder, run `python -m http.server 8000`, then open `http://localhost:8000`. Three.js and the UI fonts load from public CDNs. Project data is saved in the current browser's local storage. Use the top tabs to create, switch between, save, and delete multiple models.

## GitHub Pages

Push this repository to GitHub. In **Settings → Pages**, choose **GitHub Actions** as the build and deployment source. The included workflow publishes the static site from the repository root on pushes to `main`.

## Commands

| Command | What it does |
| --- | --- |
| `fwd 2`, `back 1`, `left 1`, `right 1` | Move the marker in the active plane |
| `pitch up 15`, `pitch down 15`, `pitch 20`, `level` | Point outside the current plane, set pitch, or align back to the plane |
| `origin` | Return to the active reference plane origin |
| `rise 1`, `fall 1` | Move along the active plane normal |
| `drop` | Add a vertex at the marker |
| `drop 2 3 4` | Add a vertex at global XYZ coordinates |
| `edge v1 v2` | Connect two vertices with an edge |
| `face v1 v2 v3` | Create a face from named vertices |
| `turn 30` | Rotate marker heading on the active plane |
| `plane r1` | Save the current marker position and pointing direction as a reference plane |
| `set plane r1` | Make a saved reference plane active |
| `tilt up 15`, `tilt down 15` | Tilt a saved reference plane |
| `roll 15` | Roll a saved reference plane around the marker direction |
| `select v1` | Select a named geometry item |
| `group create [name]` | Group the current selection |
| `undo`, `redo` | Step through geometry edits |

Shift-click vertices to add them to a multi-selection. The Face tool creates a face once three or more vertices are selected.
Double-click empty viewport space to arm box selection, then drag a rectangle over vertices, edges and faces. Double-click a vertex, edge, or face to select it directly. Expand an inspector row for visibility, opacity, measurement, clone, group, delete, and **Add to command** controls. Lateral movement follows the updated left/right directions.

## Export

**Save** keeps the editable project in this browser. **Export OBJ** downloads geometry for another 3D tool. OBJ is a common interchange format, but game-ready assets can still need UVs, materials, collision setup, rigging, scale adjustments, and engine-specific import settings.
