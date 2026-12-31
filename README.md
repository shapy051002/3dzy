# 3dzy

3dzy is a small browser based 3D geometry editor. Move a cone marker with commands, drop vertices, make faces, and save reference planes for local movement. It runs as a static site and can be hosted on GitHub Pages.

## Run it

Serve the folder over HTTP in a modern browser with internet access. The browser blocks the Three.js module import when `index.html` is opened directly as a `file://` URL, which leaves the viewport blank. From this folder, run `python -m http.server 8000`, then open `http://localhost:8000`. Three.js and the UI fonts load from public CDNs. Project data is saved in the current browser's local storage. Use the top tabs to create, switch between, save, and delete multiple models.

## GitHub Pages

Push this repository to GitHub. In **Settings → Pages**, choose **GitHub Actions** as the build and deployment source. The included workflow publishes the static site from the repository root on pushes to `main`.

## Commands

| Command | What it does |
| --- | --- |
| `fwd 2`, `back 1`, `left 1`, `right 1` | Move the marker in the active plane and point it along the travel direction |
| `pitch 15`, `pitch down 15`, `level` | Positive pitch points up; align back to the plane |
| `origin`, `origin global` | Return to the active plane origin or global origin, pointing +X |
| `rise 1`, `fall 1` | Move along the active plane normal |
| `drop` | Add a vertex at the marker |
| `drop 2 3 4` | Add a vertex at global XYZ coordinates |
| `edge v1 v2` | Connect two vertices with an edge |
| `face v1 v2 v3` | Create a face from named vertices |
| `arc x1 z1 x2 z2 cx cz [segments]` | Create a curved edge on the active plane from endpoints and center (the endpoints must share a radius) |
| `sphere x y z radius [slices] [stacks]` | Create a grouped, triangulated sphere mesh |
| `cylinder x1 y1 z1 x2 y2 z2 radius [segments]` | Create a grouped cylinder between two global XYZ endpoints |
| `hedronize selected 8` | Turn selected curves into 8 line segments or subdivide selected faces into a finer triangle mesh; a group can be named instead of `selected` |
| `turn 30` | Turn the marker opposite the entered direction |
| `plane p1` | Save a reference plane without changing the marker pose |
| `set plane p1` | Make a saved reference plane active |
| `move v1 1 0 0 p1` | Move geometry in a reference plane's local coordinates; omit `p1` for global XYZ |
| `tilt up 15`, `tilt down 15` | Tilt a saved reference plane |
| `roll 15` | Roll a saved reference plane around the marker direction |
| `select v1` | Select a named geometry item |
| `group create [name]` | Group the current selection |
| `undo`, `redo` | Step through geometry edits |

Shift-click vertices to add them to a multi-selection. The Face tool creates a face once three or more vertices are selected. Ctrl + left-drag box-selects vertices, edges and faces; Ctrl + left-click adds an object. Double-click empty viewport space also arms box selection. Empty viewport clicks do not create geometry; use `drop` to place a vertex at the marker. The Objects & Planes inspector has scrollable, collapsible categories. Expand an object to show actions and expand a group, face, or edge to inspect its members. Clone and Delete are available there; Delete also works with a selection and the Delete key. Click a command in the quick reference to put an editable template in the command line. The left panel keeps recent actions and undo/redo controls. Plane visibility is controlled by its eye button, and axis rulers can be toggled in Plane & axes.

## Export

**Save** keeps the editable project in this browser. **Export OBJ** downloads geometry for another 3D tool. OBJ is a common interchange format, but game-ready assets can still need UVs, materials, collision setup, rigging, scale adjustments, and engine-specific import settings.
