---
name: build123d
description: Parametric CAD with build123d through the build123d-mcp MCP server - model parts (brackets, cases, enclosures), render views to PNG/SVG, measure, validate, export STL/STEP/3MF; install, upgrade and verify the server. Use for 3D modeling, mechanical parts, 3D-print design, CAD MCP work, or setting up and repairing build123d tooling. Not for slicing or printer control, 2D image editing, or general shell scripting.
metadata:
  platforms: linux, windows
  tags: build123d, cad, mcp, opencascade, step, stl, 3d-printing, fit, clearance, tolerance, upgrade, install, uv
  version: "1.1"
  sources: "PyPI JSON API (build123d 0.14.0, build123d-mcp 0.3.91, cadquery-ocp-novtk 8.0.1.1.0), build123d-mcp 0.3.91 source (server.py tool definitions, session.py helpers) and --help, github.com/pzfreo/build123d-mcp and github.com/gumyr/build123d releases; checked 2026-12-08; fillet and chamfer section: run on build123d 0.13.0 and 0.14.0 (Windows), 2026-12-19"
  requires-bins: uv|pip
  verified-windows: "2026-12-08"
  verified-linux: "2026-12-08"
---

# build123d CAD via MCP

build123d is a Python library for parametric solid CAD on the OpenCascade kernel
(`OCP` bindings): algebra style (`Box(...) - Cylinder(...)`, `+`, `&`, `Pos/Rot`) or
builder (`with BuildPart() as p:`); units mm. Selectors (`edges().filter_by(Axis.Z)`,
`faces().sort_by(Axis.Z)[-1]`) pick the edges/faces that fillets, chamfers and holes act on. Exports STEP/STL/3MF/DXF/SVG, imports
STEP/STL/3MF. Pre-1.0 with frequent releases. Typical parts: brackets, plates,
enclosures, cases, 3D-print components. The MCP server is **build123d-mcp**
(github.com/pzfreo/build123d-mcp). For deeplake MCP mechanics (approvals, trust,
schemas) see the built-in skill `mcp`.

For meshes without Python (3D prints, GLB assets with materials, quick shapes) where an
exact STEP and true fillets are not needed, the `sculta` skill is lighter. For parts that will be
printed, load `fdm-design` too (orientation, walls, overhangs, fits, inserts).

**Not installed, out of date (upgrade), or broken? Read `references/install.md`** —
latest versions from PyPI, install types, registration, full verification, troubleshooting.

## How the server runs in deeplake

Register it in `mcp.json` (`deeplake mcp paths` shows where; servers go under `mcpServers`):
stdio, absolute shim path, session lifetime. Check with `deeplake mcp servers`.

```json
{ "mcpServers": {
    "build123d": { "command": "<abs path>/build123d-mcp", "lifetime": "session" }
} }
```

If the file already exists, add the entry to its `mcpServers` object; keep the other servers.

deeplake starts it at first approved use; the CAD state (Python namespace,
`current_shape`, `show()` registry, snapshots) survives across separate
`deeplake mcp call` invocations, is shared with subagents, and ends with the session.
`deeplake mcp stop build123d` resets it.

The first call can be slow (kernel + worker startup; ~3 s on Linux, up to ~40 s on a
cold Windows start). Pass `--timeout <s>` on every call that may be slow, e.g.
`deeplake mcp call --timeout 600 build123d execute -` (default 120 s).
The server also limits user code to 120 s by itself (`--exec-timeout`; raise it with
`"args": ["--exec-timeout", "600"]` in the mcp.json entry). A timed-out call keeps running
in the server: the next call waits for it and then sees its result — check `session_state`
before repeating a change.

If the server exits or crashes, state
is lost: rebuild, don't assume it is there.

## Quick check and upgrade

`deeplake mcp servers` shows the entry;
`deeplake mcp call --timeout 600 build123d health_check '{}'` → render_png / render_svg /
export_step / export_stl all `"ok": true`.
Upgrade: `uv tool upgrade build123d-mcp` — upgrade the pinned tool env explicitly.

## Procedure for modeling work

1. `deeplake mcp tools build123d --grep <word>`; `deeplake mcp schema build123d <tool>`
   before first use. Stuck? `workflow_hints`, `repair_hints`, `repair_advice`, `last_error`.
2. Build with `execute` (arg `code`); register results with `show(part, "name")` —
   prints volume/face count immediately. After any boolean (`-`, `+`, `&`) call
   `measure()` and check topology to confirm it succeeded.
3. Read state back with `session_state` (objects, variables, snapshots).
4. Look: render a part to PNG (or SVG) with `render_view`, `objects: "name1,name2"` —
   registered names; if a compound/assembly fails with a generic TOOL ERROR, render
   its parts by name instead; absolute `save_to`; `direction` iso/top/front/…; `format` png or svg.
5. Check before export: `validate` (CAD validity gate), `measure`, `compare` with
   `kind: "fit"` between parts (clearance, touching/interpenetrating, overlap volume),
   `analyze_printability` for FDM. Inside `execute`, the helper `clearance(a, b)` gives the
   same as a Python dict. There is no `interference` tool.
6. `export` — export STL for printing, STEP for CAD. Arg is **`filename`** (absolute
   path, no extension), `format: "step,stl"` (also 3mf, dxf, svg), and **`object_name`**.
   Always pass `object_name` to `export`, `measure`, `validate`, `analyze_printability`:
   without it they use the current shape, which is whatever was `show()`n last. NOT `save_to`
   (that is render_view's arg). Use absolute paths everywhere: relative paths resolve
   against the server's cwd, not yours.
7. Long-lived work: `save_snapshot` / `restore_snapshot`; compare
   snapshots with `compare` `kind: "snapshot"` (there is no `diff_snapshot` tool); `script`
   returns all successfully executed code as one .py; `execute_file` runs a canonical
   .py in a clean namespace and atomically promotes its result. Keep such a parametric
   .py per project and re-export after edits — it is the real source of truth.

Put code longer than a few lines in a `.py` file and run it with `execute_file`, trials too:
inline code has to be escaped for both JSON and the shell.

## Fillets and chamfers

"Failed creating a fillet/chamfer" usually means the geometry leaves no room, or the operations
are in a bad order. Changing the order at random rarely helps; change the construction:

1. **Put rounded corners in the sketch**, not on the solid: `extrude(RectangleRounded(w, h, r), z)`.
2. **Finish the outer body before cutting** pockets and holes, while its edges are still simple.
3. **Round pocket corners concentric with the outside:** inner radius = outer radius - wall. A sharp
   pocket corner inside a rounded one thins the wall there, and bevels from both sides collide.
4. **Check the room:** bevels on both sides of a wall must leave a flat top. At a sharp inner
   corner a bevel reaches 1.41 times its length.
5. **Select edges by what they belong to**, one group per call, re-selected after each operation:
   `face.outer_wire().edges()`, `face.inner_wires()`.
6. **Still failing: build the bevel into the cutter.** Cut with a pocket plus a `loft` that flares
   at the opening. That needs booleans only, no chamfer on the finished part.

Tray with rounded corners, beveled pocket openings and beveled outer edges:

```python
from build123d import *
W, H, Z, floor, wall, web, R, n = 97.3, 82.8, 26, 4, 2.4, 2.0, 4.0, 8
L, S = W - 2*wall, (H - 2*wall - (n-1)*web) / n
top = lambda p: p.faces().sort_by(Axis.Z)[-1]
bottom = lambda p: p.faces().sort_by(Axis.Z)[0]
part = extrude(RectangleRounded(W, H, R), Z)
part = chamfer(top(part).outer_wire().edges(), 0.8)
part = chamfer(bottom(part).outer_wire().edges(), 0.5)
pocket = extrude(RectangleRounded(L, S, R - wall), Z)
for i in range(n):
    part -= Pos(0, -H/2 + wall + S/2 + i*(S + web), floor) * pocket
part = chamfer([e for w in top(part).inner_wires() for e in w.edges()], 0.8)
assert part.is_valid and len(part.solids()) == 1
```

The flared cutter for the same pocket (then skip the last chamfer):

```python
d, c = Z - floor, 0.8
sk, big = RectangleRounded(L, S, R - wall), RectangleRounded(L + 2*c, S + 2*c, R - wall + c)
pocket = extrude(sk, d) + loft([Pos(0, 0, d - c) * sk, Pos(0, 0, d) * big])
```

## Check shapes with numbers

Count and measure with `measure`, `find_holes`, `cross_sections` and `compare`. A rendered image, or
a description of one, is for presentation: it can miscount repeated features and hide a missing one.

## Tool map (48 tools as of 2026-12-08, v0.3.91)

- Core: `execute`, `execute_file`, `session_state`, `reset` (destructive), `version`,
  `health_check`, `script`, `workflow_hints`.
- Checks: `measure`, `validate`, `locate_gate_defects`, `design_audit`,
  `analyze_printability`, `cross_sections`, `compare` (`kind`: fit/align/shape/snapshot),
  `inspect_part`, `resolve` (selector expressions).
- Features (quiddity): `find_holes`, `find_hole_patterns`, `find_bosses`,
  `find_bored_bosses`, `find_countersinks`, `recognise_features`, `find_candidates`,
  `interface_features`, `edit_feature` (transactional plain-hole resize),
  `mesh_section`, `mesh_holes`.
- I/O: `render_view`, `export`, `bank_candidate` (gate-clean STEP checkpoint),
  `import_cad_file`.
- State: `save_snapshot`, `restore_snapshot`, `list_sessions`,
  `destroy_session` (destructive).
- Repair: `last_error`, `repair_hints`, `repair_advice`.
- `install_skill` copies an upstream workflow skill into the current project: don't use
  it (it leaves foreign files in the user's project). To read upstream guidance, use the
  resource instead: `deeplake mcp resources build123d --read build123d://skill/modeling`
  (also /edit, /repair).
- Part library (`search_library`, `load_part`): only present when a library is installed;
  not counted in the 48.
- Raster drawing inspection: `prepare_drawing`, `crop_drawing` (look at an image of a
  drawing). Tools whose description starts with DEPRECATED (#465: `inspect_drawing`,
  `lint_drawing`, `render_drawing`, `view_axes`, `save_drawing_annotations`,
  `suggest_view_layout`) moved to draftwright — don't build on them.
- Resources (`deeplake mcp resources build123d`): `build123d://quickref`,
  `://selectors`, `://session`, `://bd_warehouse`, `://presentation`, `://skill/<name>`;
  `://drafting*` are deprecated.

## CAD sandbox and model files

build123d code sent to `execute` runs in the server's sandbox: `os`, `pathlib`,
`subprocess`, `open` are blocked. Model files go in and out only through tools: `export`,
`import_cad_file`, `render_view(save_to=)`. `save_json(name, obj)` writes analysis data
to a server scratch file and returns its path — use it for large measurement results. Analysis helpers (`measure`,
`clearance`, `find_holes`, `cross_sections`, …) are also callable INSIDE `execute`
and return real Python objects to compose with.

## Persistence model

Nothing survives a server restart except files on disk: exported STEP/STL/3MF, saved
renders, the `script` dump. Snapshots live in the worker only. Durable project state =
canonical parametric .py (via `execute_file`) + exported files.

## Rendering

PNG rendering uses VTK offscreen; when unavailable it falls back to SVG automatically —
check which file you got. OS-specific notes follow (platform section).

## Plain scripting without MCP

`uv run --python 3.12 --with build123d python script.py` — the explicit `python` is
required (uv rejects a bare `-c`). Outside MCP, `show()` needs a viewer or a capturing
shim; for headless scripts use build123d's own exporters (`export_step`, `export_stl`).
