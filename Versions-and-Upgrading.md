All releases are on GitHub ([releases](https://github.com/m4bwav/polywright/releases)); there is no package registry. Dates are the CHANGELOG's; a release published on another day says so. Each release's zip holds `skills/`, the README, LICENSE and SECURITY.md. To upgrade a Claude Code install, update the marketplace and the plugin; to upgrade plain skills, replace the folders. Nothing in an asset folder (`manifest.json`, outputs) changed format between these releases.

| Version | Date | What changed for users |
|---|---|---|
| 1.7.0 | 2026-12-25 | a recipe for soil that gives way round leaves, twigs and other thin things ([bpy-recipes-props.md](https://github.com/m4bwav/polywright/blob/main/skills/polywright-blender/references/bpy-recipes-props.md)); `camplan` keeps a frame rate like 23.976 (it was cut to 23); its `camera.json` can be the listener of `sfx.py scene` in sfxwright 0.36 |
| 1.6.0 | 2026-12-25 | `camplan` pulls focus and says how blurred the framed subject is; `camplan --blend` without a room starts from an empty scene |
| 1.5.0 | 2026-12-25 | polywright-blender gets `render_lots.py` for long animations and `temporal_clean.py` against flicker at few samples ([recipe](Recipes#a-long-animation-that-can-be-stopped)), and a tested first-person camera recipe |
| 1.4.0 | 2026-12-25 | `directions` renders a model in any number of facings for a 2D game ([recipe](Recipes#a-unit-in-every-direction)); `inspect` and `check` no longer count the bone sphere of a rigged glTF, so its height is right |
| 1.3.2 | 2026-12-23 | `critique` counts its rounds for one set of reference pictures and refuses to go on with others in the same folder |
| 1.3.1 | 2026-12-23 | `printable` keeps the height asked for: before, the flat base's 0.6 mm came off it |
| 1.3.0 | 2026-12-23 | `partdiff` compares a model with its last version part by part; `gen --workflow` puts every value of an editor file on its own input, `--unset`; the background cut-out uses a model that may be used commercially; five commands exit 1 when a check failed |
| 1.2.0 to 1.2.3 | 2026-12-13 to 2026-12-22 | `gen` waits for a busy ComfyUI and reports lost jobs; notes on mechanical limbs, on texture maps from a photo and on the licence of the TRELLIS.2 template |
| 1.0.0 to 1.1.1 | 2026-12-05 to 2026-12-13 | commands, recipes and references declared stable; toon material script; add-on parts for a model that exists; vehicles players ride |
| 0.9.0 to 0.9.2 | 2026-12-05 | `specs` checks a model against sourced real measurements |
| 0.8.0 | 2026-12-04 | `contacts` labels every pair of parts as touching, apart or intersecting |
| 0.7.0 | 2026-12-03 | `exposure` checks the brightness of renders and frames |
| 0.6.0 to 0.6.34 | 2026-11-09 to 2026-12-03 | `inspect --interior` and `--skin`, `convert --drop-interior` and `--clean-first`, `critique`, `camplan`, `normalize`, `uvpad`, `overlaps`, `snap`, `light`, `render --views auto:N`, `manifest --verify`; a volume script for Blender |
| 0.5.2, 0.5.3 | 2026-11-01, 2026-11-02 | notes on animation clips and on Blender 5 scripts |
| 0.5.1 | 2026-10-26 | crowd refusal messages restore `--size` and `--frames`; README counts, eval history, CI and video dependencies corrected; CHANGELOG records PR #34 under 0.5.0 and 0.3.0 as untagged; duel and inspect result semantics documented without API changes |
| 0.5.0 | 2026-10-24 (tagged 2026-10-26) | scene illustrations from a model: `framecam` searches perspective cameras against screen rules, `scene` renders clay, beauty, depth, normal, id and line passes through one preset with `scene.json`; `crowd` side B can differ from side A (`--jitter-b`, `--kit-b`, `--scale-b`, `--stagger-b`); `crowd`'s `next` hint names only the passes written; exact-colour crowd masks and `texture --delight` |
| 0.4.0 | 2026-10-23 (released 2026-10-24) | game sprites from a model: `spritecam` fits an orthographic sprite camera from a registry's ground diamonds, `sprite` renders a model through it; `crowd --passes mist` and `--scatter`; `inspect --topology`, topology rows in `check` for game, web and AR targets, `convert --fix-winding`; `crowd` and `duel` videos through Blender's own FFmpeg when ffmpeg is missing; Blender API traps and two recipe files (scenes, physics) in polywright-blender, topology rules in polywright-finish |
| 0.3.0 | 2026-10-18 (never tagged: its changes first shipped in the 0.4.0 zip) | `duel`: a two-fighter previs for AI video controls (clay, Canny, depth, thick-blade depth and pose passes) from a JSON file, `--check` without Blender, an example in `skills/polywright/examples` |
| 0.2.1 | 2026-10-17 | `printable` no longer runs its hollow-shell fill on solid models and terrain slabs (0.2.0's regression on open surfaces); `check --no-thickness` says the pass was skipped; new reference pages in four skills (web and three.js, Roblox, Unity, film and AI video, images for image-to-3D, supports and slicing) |
| 0.2.0 | 2026-10-17 | new commands for AI video: `crowd` (army blockouts), `turnaround`, `mark` and `lineup` (real figures as video references), `match` (a model rendered from a picture's camera); `place` builds roof shapes, `min_height` and building parts; `check` measures wall thickness for print targets; `printable` fills hollow image-to-3D shells (`--seal-mm`, `--hollow`); `convert --level` and `--tilt-deg`; `manifest --review`; `bpy` takes its options after the script name; `tests/run_evals.py` |
| 0.1.2 | 2026-10-11 | `printable` no longer crushes an open surface lying on the ground; its planar dissolve takes seconds and is kept only when it watertightly halves the faces; `gen --workflow` takes editor-format workflows and ComfyUI templates as they are, prints ComfyUI's `node_errors` when a graph is rejected, and has `--save-api`; `--version` prints the real version |
| 0.1.1 | 2026-10-11 | skill descriptions say when to fire (trigger tests went from 17 to 23 of 28); `printable` merges coplanar faces after the remesh; `--no-planar` |
| 0.1.0 | 2026-10-11 | first release: seven skills and `pw.py` |

## From 1.2 to 1.3.0

- A script that ran `overlaps`, `lods`, `crowd`, `duel` or `lineup` and looked only at the exit code can now see a failure that was hidden before.
- A model that you made with `gen --workflow` from an editor file may have used other values than the file shows. Compare its `.gen.json`, or make it again.
- If rembg cut out the background of a picture for `gen`, look which model it used: since rembg 2.0.80 its default is for non-commercial use only. `gen` names its model now.
- A shell loop over files works: ffmpeg no longer takes the list as key presses.

Each version's full notes are in the [CHANGELOG](https://github.com/m4bwav/polywright/blob/main/CHANGELOG.md).

## From 0.5.0 to 0.5.1

No commands, options, geometry or JSON result fields changed. Crowd's refusal message restores the flag names `--size` and `--frames`; duel validation still names JSON keys without dashes. The existing refusal test now runs even without Blender.

`duel` still reports clip duration in `seconds` and has no `action` or `blender` fields on success. Blender-backed `inspect` still reports edge closure as `watertight`, not proof of correct winding. Use `--topology` for flipped faces. Regression assertions preserve both contracts.

The README now records 69 unit/Blender tests, 20 recipes, the completed action/outcome runs and weak outcome baselines, Blender-app CI and FFmpeg fallback. The installed skills folder is 768 KB (YELLOW; red at 800 KB). The corrected CHANGELOG places PR #34's changes in 0.5.0 and labels 0.3.0 as never separately released.

## From 0.4.0 to 0.5.0

No command or option was removed, and asset folders need no change. New: `framecam` and `scene` ([Commands](Commands#framecam)), and side B options for `crowd` ([Commands](Commands#two-different-sides)). What can change for a run that worked in 0.4.0:

- `crowd`'s `next` hint names only the passes the run wrote. It always said `depth.mp4 (and pose.mp4 ...)` and "Wan VACE or Fun Control"; it now names the passes written and "the video model's control (Wan VACE, Fun Control, H3)".
- `crowd`'s mask frames hold only the two side colours and black: the mask pass renders with anti-aliasing and dither off ([Commands](Commands#mask-colours)). Depth, Mist and clay frames are unchanged (CHANGELOG).
- Each crowd figure carries only its own side's kit (`--kit-b` defaults to `--kit`).
- `texture --delight` is new; without it `texture` gives what it gave.

The mask change and `--delight` were in the 0.5.0 zip (this wiki's program ran them from it). The 0.5.1 CHANGELOG correction records that release history.

## From 0.2.1 to 0.4.0

0.3.0 was never tagged, so 0.4.0 is the first zip with its changes. No command or option was removed, and asset folders need no change. New: `duel` ([Commands](Commands#duel)), `spritecam` and `sprite` ([Commands](Commands#spritecam)), `crowd --passes mist` and `--scatter`, `inspect --topology`, `convert --fix-winding`. What can change for a run that worked in 0.2.1:

- `check` against a game, web or AR target (game-roblox, game-unity, game-unreal, web-threejs, ar-usdz, commerce-gltf) runs the topology pass when Blender is found and adds three or four rows (n-gons are judged for the game targets only) and their advice lines. A model that passed can now warn, on flipped faces above all ([How checks decide](How-Checks-Decide#topology)). The park on [Commands](Commands#check) gets four `pass` rows, and its `inspect` object holds `topology` instead of `"thickness": null`.
- `check --no-thickness` no longer prints `"thickness": null` in its `inspect` object.
- In 0.4.0 and 0.5.0, `crowd`'s size refusal reads "size 830x480: ..." and "frames 80: ..." where 0.2.1 wrote "--size 830x480" and "--frames 80". Version 0.5.1 restores the dashes.
- `crowd` and `duel` videos: with no ffmpeg on `PATH` they are encoded through Blender's own FFmpeg instead of being skipped.
- Tracebacks from Blender name other line numbers in `pw_bpy.py` (the file grew); see [Errors and edge cases](Errors-and-Edge-Cases#an-unknown-turnaround-view).

## From 0.2.0 to 0.2.1

No command or option changed. Two outputs did:

- `printable` on an open surface (a terrain sheet) is watertight again without `--hollow`: the park on [Commands](Commands#printable) gives 4,610 triangles and 2.28 cm3, as in 0.1.2. `--hollow` still works and gives the same solid:

```sh
python pw.py printable park/roblox.glb park/solid-hollow.stl --size-mm 60 --wall-mm 1.2 --hollow
```

- `check --no-thickness` reports `min_feature` as "skipped (--no-thickness)" instead of "not measured (needs Blender)".

The image-to-3D shell on [Commands](Commands#filling-a-hollow-shell) is still filled; its fill reads 7,003 mm3 where 0.2.0 read 7,076, with the same volume. `check` against `game-roblox` gives new advice lines (texture sizes, the emissive mask, studs and the importer's Scale Unit).

## From 0.1.2 to 0.2.0

No command or option was removed, and asset folders need no change. What can change for a run that worked in 0.1.2:

- `check` against `print-fdm` or `print-resin` now measures wall thickness when Blender is found, so a model that passed can now warn. The park tile on [Commands](Commands#printable) went from `pass` to `warn`: most of its surface is a sheet thinner than 0.9 mm. `--no-thickness` gives the old row (`unchecked`).
- `printable` fills hollow shells by default. For image-to-3D figures that is the point. In 0.2.0 it also broke an open surface (a terrain sheet) unless `--hollow` was passed: the result was not watertight and exited 1. 0.2.1 fixed that ([Errors and edge cases](Errors-and-Edge-Cases#a-terrain-sheet-in-020-fixed-in-021)).
- `place` builds roofs from `roof:shape` and replaces outlines that have `building:part` areas, so buildings of an old scene can change height and shape; `counts.roofs` is new in its output.
- `bpy SCRIPT --timeout 60` gave `--timeout 60` to the script in 0.1.2; it now goes to `pw.py`. Put script arguments after `--`.
- `gen` without a reachable host adds a `next` line naming `--host` and `POLYWRIGHT_COMFYUI`.

## From 0.1.1 to 0.1.2

- `python pw.py --version` printed `0.1.0` in 0.1.1; it prints `0.1.2` now.
- `printable` on an open flat surface (a terrain sheet) gave a non-watertight result in 0.1.1: the wiki's first verification run reported 59,198 non-manifold edges and 0 cm3 for the park scene below. 0.1.2 gives one watertight solid:

```sh
python pw.py printable park/roblox.glb park/solid.stl --size-mm 60 --wall-mm 1.2
```

```text
{
 "out": {
  "path": "park\\solid.stl",
  "bytes": 230584
 },
 "steps": [
  "scaled x0.5404 to 60.0 mm (longest)",
  "open surface: solidified 1.20 mm inward",
  "voxel remesh 0.120 mm",
  "flat base: clamped below 0.60 mm",
  "planar dissolve 0.5 deg: 391651 -> 4610 faces"
 ],
 "tris": 4610,
 "dims_mm": [
  59.987,
  60.0,
  4.304
 ],
 "boundary_edges": 0,
 "non_manifold_edges": 0,
 "parts": 1,
 "volume_cm3": 2.28,
 "watertight": true,
 "ok": true,
 "action": "printable",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "next": "render it (pw.py render) and compare with the source; then check --target print-fdm; slicer last"
}
```

Exit code 0.

- A workflow saved by ComfyUI's editor was refused in 0.1.1 ("this is a UI workflow; export it with Workflow > Export (API) in ComfyUI"); 0.1.2 converts it.

## From 0.1.0 to 0.1.1

Only the skills' descriptions and `printable`'s face count changed; no command or option was removed.
