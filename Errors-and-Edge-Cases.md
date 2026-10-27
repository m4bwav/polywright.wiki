These errors were rechecked on 2026-10-26 against the published 0.5.1 release zip ([saved output](https://github.com/m4bwav/polywright/blob/main/ai-docs/notes/2026-10-26-wiki-verify-0.5.1.out.txt)). `pw.py` never prints a bare traceback: an unexpected exception becomes `{"ok": false, "error": "<Type>: <message>"}` with exit code 1.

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

## A terrain sheet in 0.2.0 (fixed in 0.2.1)

In 0.2.0, `printable` ran its new hollow-shell fill on solid models and terrain slabs too. On the park's terrain sheet ([Commands](Commands#printable)) it reported filling 2,935 mm3 that the outside could not reach, dropped the planar dissolve as breaking the solid, and wrote 393,549 triangles with 2 boundary edges, 1 non-manifold edge and a volume of 0. It exited 1 while the JSON said `"ok": true`. The wiki's verification run found it; the workaround was `--hollow`.

Fixed in 0.2.1: only air the outside reaches through the gaps counts, and the same command gives the watertight solid of 0.1.2 again (4,610 triangles, 2.28 cm3, exit 0), with or without `--hollow` ([Versions and upgrading](Versions-and-Upgrading#from-020-to-021)).

`printable` still exits 1 whenever its result is not watertight, and `ok` can be true at the same time: read `watertight` and the exit code, not `ok`.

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
 "trace": "Traceback (most recent call last):\n  File \"plugin\\skills\\polywright\\scripts\\pw_bpy.py\", line 2841, in main\n    res = ACTIONS[action](params)\n  File \"plugin\\skills\\polywright\\scripts\\pw_bpy.py\", line 2131, in act_turnaround\n    raise ValueError(\"unknown view %s (known: %s)\" % (v, \", \".join(TURN_AZ)))\nValueError: unknown view top (known: front, 3q, side, 3q_back, back, 3q_left, left)\n",
 "action": "turnaround",
 "blender": "5.2.1 LTS",
 "seconds": "<s>"
}
```

Exit code 1.

## A camera search no camera can meet

`framecam` fails with exit 1 and names each rule no camera in the search met, with how many cameras met it on its own:

```sh
python pw.py framecam aimed.json
```

```text
{
 "ok": false,
 "action": "framecam",
 "error": "no camera in the search meets every rule; never met: box:hero (0 of 4455 cameras pass it alone); widen the search or relax the rule"
}
```

Exit code 1. The problem is the one on [Commands](Commands#framecam) with the aim fixed on the hero, which keeps the hero at the centre of every frame. Widen the search where the rule binds, or relax the rule. When the search succeeds but the best camera sits on its edge, the output says so in `best_at_search_edge` and `hint`.

## An unknown scene camera

`scene` checks the preset, the passes and `--size` before it starts Blender:

```sh
python pw.py scene scene.blend --cameras scene_cameras.json --camera close --out scene2
```

```text
{
 "ok": false,
 "action": "scene",
 "error": "no camera 'close' in scene_cameras.json",
 "known": [
  "low"
 ]
}
```

Exit code 2. An unknown pass (`mist` is a `crowd` pass, not a `scene` one) and a `--size` that is not `WxH` exit 2 the same way (the repository's tests).

## A check that fails

A failed check exits 1 with `status: fail`; see [How checks decide](How-Checks-Decide#reading-a-result).

## Known limits in 0.5.1

- `check` measures wall thickness and topology only when Blender is found; otherwise `min_feature` is `unchecked` with "needs Blender". With `--no-thickness` it is `unchecked` with "skipped (--no-thickness)" (0.2.0 said "needs Blender" there too).
- Blender-backed `inspect` uses `watertight` for edge closure on welded positions, independently of face orientation or self-intersections. A box with one flipped triangle has zero boundary/non-manifold edges and three winding mismatches. `inside_out` uses signed volume per object and can miss that triangle. Use `--topology` (`winding_mismatch`) and `convert --fix-winding`; the game, web and AR checks warn too ([Commands](Commands#flipped-faces-and-topology)). The texel-spread limit of 2.5 is uncalibrated.
- `printable` makes one solid by voxel remeshing, which softens sharp detail finer than the voxel (size/500 by default); `--voxel-mm` sets it. Its hollow-shell fill also fills grooves narrower than `--seal-mm`.
- `place` paints ground by land use without textures. Roof shapes other than gabled, hipped, pyramidal and skillion are mapped to the nearest of those, and a footprint far from a rectangle keeps a flat roof (11 of 82 roofs in the old-town test of 2026-10-17). That old town's print tile came out of the union's voxel fallback with 62 non-manifold edges, with or without roofs (development log).
- `crowd` and `duel` were tested driving MiniMax H3; Wan VACE and Wan Fun Control, the default sizes' target, are untested. Mist against inverse depth was compared on two shots only. `--scale-b` sets the blockout's height, but in the one video test the height did not carry into the render.
- `sprite` and `scene` were run here on the small test scenes of [Commands](Commands#sprite); the jobs they were made for (a waterwheel sawmill sprite for a game, a loading-screen illustration built around a mill model, per the CHANGELOG) are not reproduced on this wiki.
- Blender discovery is tested in CI on macOS (the Homebrew cask in `/Applications`) and Linux (the blender.org tarball unpacked in the home folder); snaps and distro packages are not.
- `gen` was tested with Hunyuan3D-2 and both branches of ComfyUI's TRELLIS.2 and Pixal3D template, at the template's defaults only; hosted services were not tried.
