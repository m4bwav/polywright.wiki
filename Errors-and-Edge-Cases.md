Every error here came from a real run of 0.2.0 ([the saved output](https://github.com/m4bwav/polywright/blob/main/ai-docs/notes/2026-10-17-wiki-verify.out.txt)). `pw.py` never prints a bare traceback: an unexpected exception becomes `{"ok": false, "error": "<Type>: <message>"}` with exit code 1.

## A file that is not there

```sh
python pw.py inspect nothing-here.glb
```

```text
{
 "ok": false,
 "error": "file not found: nothing-here.glb"
}
```

Exit code 1.

## An unknown target

```sh
python pw.py check park/solid.stl --target game-godot
```

```text
{
 "ok": false,
 "error": "unknown target game-godot",
 "known": [
  "game-roblox",
  "game-unity",
  "game-unreal",
  "web-threejs",
  "ar-usdz",
  "commerce-gltf",
  "print-fdm",
  "print-resin",
  "video-blockout",
  "cad-step"
 ]
}
```

Exit code 2.

## A box the wrong way round

`--bbox` is south, west, north, east.

```sh
python pw.py place --bbox 40.0010,-75.0000,40.0000,-74.9987 --out park2
```

```text
{
 "ok": false,
 "error": "bbox must be S,W,N,E with S<N and W<E"
}
```

Exit code 2.

`place` also refuses a box over `--max-km2` (4 by default) before asking any server, and stops with every server's error when Overpass fails ([FAQ](FAQ#why-did-place-fail-with-an-overpass-error)).

## No ComfyUI host

```sh
python pw.py gen --image bricks.png --out raw.glb --host http://127.0.0.1:9
```

```text
{
 "ok": false,
 "error": "no ComfyUI host with hunyuan3d-dit-v2.safetensors or hunyuan3d-dit-v2-turbo.safetensors",
 "tried": [
  {
   "host": "http://127.0.0.1:9",
   "up": false,
   "error": "<urlopen error [WinError 10061] No connection could be made because the target machine actively refu"
  }
 ],
 "next": "start ComfyUI with the Hunyuan3D-2 checkpoints in models/checkpoints, set POLYWRIGHT_COMFYUI, or use a hosted generator (polywright-generate)"
}
```

Exit code 1.

With `--workflow`, `gen` looks for a host that has every node class in the workflow:

```sh
python pw.py gen --image bricks.png --workflow ui-workflow.json --out raw.glb --host http://127.0.0.1:9
```

```text
{
 "ok": false,
 "error": "no ComfyUI host has every node in the workflow",
 "tried": [
  {
   "host": "http://127.0.0.1:9",
   "up": false,
   "error": "<urlopen error [WinError 10061] No connection could be made because the target machine actively refu"
  }
 ],
 "next": "a server on another port: pass --host http://127.0.0.1:PORT or set POLYWRIGHT_COMFYUI (the default is only 8188)"
}
```

Exit code 1.

Since 0.2.0 the error says how to reach a server on another port. When a host rejects a graph, `gen` prints ComfyUI's own `node_errors` (since 0.1.2).

## A bpy script fails

```sh
python pw.py bpy old_api.py
```

where `old_api.py` calls `bpy.ops.import_scene.obj`, which Blender 4 removed:

```text
{
 "ok": false,
 "exit_code": 3,
 "seconds": "<s>",
 "blender": "5.2.1",
 "output": [],
 "errors": [
  "Traceback (most recent call last):",
  "  File \"old_api.py\", line 2, in <module>",
  "    bpy.ops.import_scene.obj(filepath=\"chair.obj\")",
  "    ~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^",
  "AttributeError: Calling operator \"bpy.ops.import_scene.obj\" error, could not be found",
  "Error: script failed, file: 'old_api.py', exiting."
 ],
 "traceback": [
  "Traceback (most recent call last):",
  "  File \"old_api.py\", line 2, in <module>",
  "    bpy.ops.import_scene.obj(filepath=\"chair.obj\")",
  "    ~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^",
  "AttributeError: Calling operator \"bpy.ops.import_scene.obj\" error, could not be found"
 ],
 "hint": "bpy API traps by Blender version: polywright-blender references/bpy-api-traps.md"
}
```

Exit code 1.

`exit_code` 3 is Blender's: `pw.py` runs it with `--python-exit-code 3`, because without that flag Blender exits 0 after a Python error.

## A terrain sheet made printable without --hollow

A known problem in 0.2.0, found by the wiki's verification run. `printable` now runs a hollow-shell fill by default, meant for image-to-3D shells. On an open surface such as a terrain sheet it reports filling 2,935 mm3 that the outside cannot reach, the planar dissolve is then dropped as breaking the solid, and the result has open edges and a volume of 0. The same command gave a watertight 2.28 cm3 solid in 0.1.2, and gives it again with `--hollow` ([Commands](Commands#printable)).

```sh
python pw.py printable park/roblox.glb park/solid-filled.stl --size-mm 60 --wall-mm 1.2
```

```text
{
 "out": {
  "path": "park\\solid-filled.stl",
  "bytes": 19677534
 },
 "steps": [
  "scaled x0.5404 to 60.0 mm (longest)",
  "open surface: solidified 1.20 mm inward",
  "voxel remesh 0.120 mm",
  "hollow shell: filled 2935 mm3 the outside cannot reach (seal 1.00 mm, 0.114 mm cells)",
  "flat base: clamped below 0.60 mm",
  "planar dissolve not kept (it broke the solid)"
 ],
 "tris": 393549,
 "dims_mm": [
  59.987,
  60.0,
  4.284
 ],
 "boundary_edges": 2,
 "non_manifold_edges": 1,
 "parts": 1,
 "volume_cm3": 0.0,
 "watertight": false,
 "ok": true,
 "action": "printable",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "next": "render it (pw.py render) and compare with the source; then check --target print-fdm; slicer last"
}
```

Exit code 1.

`ok` is true while the exit code is 1: `printable` exits 1 whenever the result is not watertight. Read `watertight` and the exit code, not `ok`. Pass `--hollow` for terrain, sheets and other open surfaces.

## A video size the model cannot take

```sh
python pw.py crowd --out crowd2 --size 830x480 --frames 80
```

```text
{
 "ok": false,
 "error": "--size 830x480: Wan wants both sides divisible by 16 (832x480, 1280x720); --frames 80: Wan wants 4n+1 frames (49, 65, 81), MiniMax H3 17k+5 at 24 fps (56, 73, 209)",
 "hint": "--any-size skips this check"
}
```

Exit code 2.

## An unknown turnaround view

The view list is checked inside Blender, so the error carries Blender's traceback:

```sh
python pw.py turnaround figure.stl --out turn2 --views top
```

```text
{
 "ok": false,
 "error": "ValueError: unknown view top (known: front, 3q, side, 3q_back, back, 3q_left, left)",
 "trace": "Traceback (most recent call last):\n  File \"plugin\\skills\\polywright\\scripts\\pw_bpy.py\", line 1924, in main\n    res = ACTIONS[action](params)\n  File \"plugin\\skills\\polywright\\scripts\\pw_bpy.py\", line 1501, in act_turnaround\n    raise ValueError(\"unknown view %s (known: %s)\" % (v, \", \".join(TURN_AZ)))\nValueError: unknown view top (known: front, 3q, side, 3q_back, back, 3q_left, left)\n",
 "action": "turnaround",
 "blender": "5.2.1 LTS",
 "seconds": "<s>"
}
```

Exit code 1.

## A check that fails

A failed check exits 1 with `status: fail`; see [How checks decide](How-Checks-Decide#reading-a-result).

## Known limits in 0.2.0

- `printable` breaks open surfaces (terrain sheets) unless `--hollow` is passed ([above](#a-terrain-sheet-made-printable-without---hollow)).
- `check` measures wall thickness only when Blender is found; otherwise `min_feature` is `unchecked`. With `--no-thickness` the row says "needs Blender" even when Blender is there.
- `printable` makes one solid by voxel remeshing, which softens sharp detail finer than the voxel (size/500 by default); `--voxel-mm` sets it. Its hollow-shell fill also fills grooves narrower than `--seal-mm`.
- `place` paints ground by land use without textures. Roof shapes other than gabled, hipped, pyramidal and skillion are mapped to the nearest of those, and a footprint far from a rectangle keeps a flat roof (11 of 82 roofs in the old-town test of 2026-10-17). That old town's print tile came out of the union's voxel fallback with 62 non-manifold edges, with or without roofs (development log).
- `crowd` was tested driving MiniMax H3; Wan VACE and Wan Fun Control, its default sizes' target, are untested.
- Blender discovery on macOS and Linux installs is written but not tested.
- `gen` was tested with Hunyuan3D-2 and both branches of ComfyUI's TRELLIS.2 and Pixal3D template, at the template's defaults only; hosted services were not tried.
