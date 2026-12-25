Real tasks, run between 2026-10-11 and 2026-10-17 on Windows 11 with Blender 5.2.1 and an RTX 5060 Ti 16 GB. The commands that go beyond the [verification program](https://github.com/m4bwav/polywright/blob/main/ai-docs/notes/2026-10-17-wiki-verify.py) say so; their numbers come from the development log, not from a rerun.

## A real park into a game and a print

```sh
python pw.py place --bbox 40.0000,-75.0000,40.0010,-74.9987 --dem flat --res 2 --out park --print-mm 60
```

On real coordinates, drop `--dem flat`, and use `--center LAT,LON --size-m 400` instead of a box. For the README's Central Park image the run was `place --center 40.7740,-73.9712 --size-m 400 --print-mm 150 --exaggerate 2`: USGS 1 m lidar, 17 m of relief, the Lake hydro-flattened, 35 trees, and a watertight 150 mm tile (not rerun by the wiki's program: it asks public servers). Then render the scene and compare it with an aerial photo:

```sh
python pw.py render park/print.stl --out park/renders --views front,top,iso --size 256
```

Flat places need `--exaggerate` 2 to 5 to show any relief; buildings and roads narrower than `--min-feature-mm` (1.2) are left off the tile. Credit OpenStreetMap on anything you ship, and on the base or packaging of a print.

## From a photo to a game prop and a print

The README's fountain, as run:

1. A reference image from an image model on white, flat light, three-quarter view (the polywright-references skill has the prompt).
2. `pw.py gen --image ref.png --out raw.glb --seed 7`: Hunyuan3D-2 on ComfyUI in about 100 seconds, 405,434 triangles, 3,048 non-manifold edges.
3. `pw.py convert raw.glb game.glb --size-m 1.0 --ground --center --max-tris 15000 --uv`: 14,998 triangles, then `check --target game-roblox --real-size-m 1.0` passed.
4. `pw.py printable raw.glb print.stl --size-mm 80 --size-axis height`: one watertight 80 mm solid of 45.8 cm3. (Run before 1.3.1, when the flat base's 0.6 mm came off the height. Now the print is 80 mm high after that cut, so it is a little larger.)
5. `pw.py 3mf print.stl --out print.3mf`; Bambu Studio's CLI re-exported it with "Success."

## TRELLIS.2 and Pixal3D from ComfyUI's template

ComfyUI 0.38 ships the template `3d_pixal3d_trellis2_image_to_model.json` in its install's `comfyui_workflow_templates_json/templates` folder, and the nodes are built in; the seven model files (14.5 GB, from Comfy-Org on Hugging Face) are a separate download. Pass the template as it is:

<!-- outputs: skip (commands; need a GPU host with the template's models) -->
```text
python pw.py gen --image ref.png --workflow 3d_pixal3d_trellis2_image_to_model.json --out pixal3d.glb
python pw.py gen --image ref.png --workflow 3d_pixal3d_trellis2_image_to_model.json --out trellis2.glb --set 316.value=true
```

`pw.py` converts the editor-format template with the host's node definitions. The template's switch, node 316, picks Pixal3D when false (the default) and TRELLIS.2 when true. On the 16 GB card, in GPU time from ComfyUI's history: TRELLIS.2 took 377 seconds and gave an upright, one-part model of 699k triangles with 4096 px PBR textures, the best detail of the three models tried. Pixal3D took 329 seconds for a similar model that stands in the camera's frame: it leans by the camera's elevation, so level it before finishing ([below](#levelling-pixal3d-output)). Hunyuan3D-2 took 99 seconds for an untextured shape.

## Levelling Pixal3D output

Pixal3D models stand in the camera's frame, tilted by the camera's elevation. Since 0.2.0, `convert --level` turns the largest flat face of the model's hull near the bottom to face down:

<!-- snippets: skip (needs a Pixal3D model from a GPU run) -->
```sh
python pw.py convert pixal3d.glb level.glb --level --ground
```

On the Pixal3D fountain of 2026-10-11 it found a tilt of 17.7 degrees and took 9 seconds; both side views stood upright (development log, 2026-10-17). `level.tilt_deg` in the output says how far it turned; when you know the camera's elevation, `--tilt-deg D` rotates by exactly that instead. The [Commands](Commands#levelling-a-leaning-model) page runs both on a test block.

## A printable figure from image-to-3D

TRELLIS.2 figures are double-walled shells open to the outside through gaps of 0.5 to 1 mm. In 0.1.2 `printable` turned one into a hollow solid: the new wall-thickness check found 74% of its surface under 0.9 mm, with legs as tubes of 0.3 to 0.5 mm walls. Since 0.2.0 `printable` seals the gaps, floods the outside and fills the rest. The route (the size here is an example):

<!-- snippets: skip (needs the TRELLIS.2 figure from a GPU run) -->
```sh
python pw.py gen --image figure.png --workflow 3d_pixal3d_trellis2_image_to_model.json --out raw.glb --set 316.value=true
python pw.py printable raw.glb figure.stl --size-mm 100 --size-axis height
python pw.py check figure.stl --target print-fdm
```

On that figure (development log, 2026-10-17) the volume went from 1.76 to 3.43 cm3 and the thin share from 74% to 4.8%. Smaller seals left more of it hollow: 0.25 mm left 51% thin, 0.5 mm left 27%. `steps` in the output names the fill ("hollow shell: filled ..."); the [Commands](Commands#filling-a-hollow-shell) page shows it on a test box. In 0.2.0 terrain and other open surfaces needed `--hollow`; since 0.2.1 they do not ([Errors and edge cases](Errors-and-Edge-Cases#a-terrain-sheet-in-020-fixed-in-021)).

## An army blockout for AI video

Video models break on crowds: clones, merged limbs, armies that swap sides. Blender places hundreds of figures with exact perspective, so `pw.py crowd` builds the army and the video model only paints the look.

1. Preview, read `sheet.png`, adjust ranks, lens, view and gap:

<!-- snippets: skip (the default 832x480 shot; the program runs a smaller preview on Commands) -->
```sh
python pw.py crowd --out work/crowd --action clash --preview
```

2. Drop `--preview` for the full shot: `depth.mp4` (the main control), `pose.mp4` (the front ranks), `mask.mp4` (side A red, side B blue), `clay.mp4`, `camera.json`.
3. Repaint clay frame 1 with an image model into an approved start still, then drive the video model with the depth video and that still. Prompt costume, colour per side, light and haze, not the head count.

On 2026-10-13, 240 figures, 81 frames and four passes at 832x480 rendered in 81 seconds on the CPU. The depth video then drove MiniMax H3 through Fun ControlNet Union 2.0 on the 16 GB card (608x352, 56 frames, 27 to 36 seconds): formation, direction, camera and the moment the lines meet followed the blockout. Wan VACE and Wan Fun Control are untested. Side A always starts left, so a cut between shots never flips a side. The skill's `references/crowd-blockouts.md` covers views, the depth convention and a two-fighter previs.

For a small cast of real figures or toys, the same idea uses `turnaround`, `mark` and `lineup` ([Commands](Commands#turnaround)); the skill's `references/figures-for-video.md` has the route.

## A horde against a line

Since 0.5.0, side B of `crowd` can be a loose swarm of different figures while side A keeps its ranks: `--jitter-b 1.5` (or more) breaks B's ranks so it runs right up to the line, `--kit-b ""` leaves it bare, `--scale-b 0.8` makes it shoulder-high, `--stagger-b` spreads its charge start. [Commands](Commands#two-different-sides) has a preview. In the one video test (10 spearmen against 10 creatures, 2026-10-25, the skill's `references/crowd-blockouts.md`) the swarm held as no formation at control strengths 0.6 and 0.8, but the height did not carry: say it in the prompt too. For wide shots render `--passes depth,mist` and keep the better take; on two figures add `--gap` and `--far` ([Commands](Commands#two-figures)).

## A duel previs for AI video

`pw.py duel` (0.3.0) stages two fighters from a JSON file: the set, the camera, marks, keyed poses, blades and thrown props.

1. Copy `skills/polywright/examples/duel.json` and its `duel_room.py`, change the marks, keys and camera, and validate without Blender: `python pw.py duel duel.json --check` prints the schedule and the sheet frames ([Commands](Commands#duel)).
2. `--preview` renders frame 1, the `check_s` frames and the last frame; read `sheet.png` for each fighter's facing and the blades, and `in_frame` and `warnings` for a fighter cut by the frame.
3. Drop `--preview` for the full passes and give the video model one control. The command's own hint: `depth_thick` holds a back to the camera (try 0.8 strength ending at 0.6), `canny` holds the start and end states, `pose` leaves out the nose and eyes of a head turned away.

The passes hold where the fighters stand and which way they face, but not a kneeling or lying pose; pin those with a guide still (lesson L-008).

## A game sprite from a model

When an image model keeps drawing a mechanism wrong in a game sprite (a wheel that is not round, a blade on the roof), the hub skill builds the model, renders it through the game's own camera, and lets the image model only paint. It was made for a waterwheel sawmill sprite (CHANGELOG, 0.4.0).

1. Fit the camera from the game's data: `python pw.py spritecam registry.json --like <sprite> --out camera.json`, with `--tile-m` the model's metres per tile ([Commands](Commands#spritecam)).
2. Build the model with a name prefix per part in the scene property `sprite_parts`, moving parts under a pivot empty, and the motion in the scene property `loop`.
3. `python pw.py sprite model.blend --camera camera.json --out renders/L1 --scale 10.6667` renders at 1024 px for a 96 px sprite; add `--frames N --frame-passes id,pos` for an animated part, `--hide wheel_` for a plate without it ([Commands](Commands#sprite)).
4. Check the size against same-class neighbours before painting. The hub skill uses artwright's `aw.py sprite`, which fails a coverage under 0.9 of their median; the diamond fit sets the ground scale, not how big the building reads.
5. Paint the beauty with a Canny of the clay as control, cut it with the render's alpha so the framing and `groundBase` stay exact, then check the painting against the id colours and ring rims in `sprite.json`.

<!-- snippets: skip (placeholders: a real registry, sprite and model) -->
```sh
python pw.py spritecam registry.json --like sawmill --out camera.json
python pw.py sprite model.blend --camera camera.json --out renders/L1 --scale 10.6667
```

## A unit in every direction

For a 2D game whose units turn: `pw.py directions` turns the model under one fixed camera and sun, so light, scale and the pivot's pixel are the same in every image. New in 1.4.0.

<!-- snippets: skip (needs Blender) -->
```sh
python pw.py bpy examples/tank.py -- /full/path/tank.blend
python pw.py directions tank.blend --out renders --directions 8 --canvas 64
```

1. The first line builds the example model. Your own `.blend`, GLB or FBX goes straight into the second; its front should face -Y in Blender (`--front` for another axis).
2. The folder holds `beauty_N_000.png` and so on (facing, frame), the parts in flat colours (`id_`), the shadow alone (`shadow_`, on its own canvas) and `directions.json`.
3. `--elevation 30 --directions 4 --offset-deg 45` fits 2:1 isometric tiles. `--camera camera.json` takes a game's own angle from [spritecam](Commands#spritecam).
4. `--frames 6 --clip Walk` renders an animation clip. A file with several clips is refused until one is named.
5. Give a set of units one `--px-per-m`, so that a truck stays larger than a car.
6. Pixel art: [pixelwright](https://github.com/m4bwav/pixelwright/wiki/Recipes#a-3d-model-in-every-direction)'s `rendersheet` turns the folder into one sheet.

![the example tank as pixel art](https://raw.githubusercontent.com/wiki/m4bwav/pixelwright/images/recipes/rendersheet-tank.png)

## A scene illustration from a model

A loading screen, key art or cover around a model that already exists, made the same way: the scene is built in Blender and the image model paints it (0.5.0, made for a loading-screen illustration around a mill model).

1. Build the scene with a name prefix per part in `scene_parts`, wheels and discs in `rings`, key points or paths in `scene_points`. Banks, dykes and walls along a path are one `sweep` each, imported from `scripts/pw_scene.py` in a `pw.py bpy` script ([Commands](Commands#scene) has a test scene).
2. `python pw.py framecam problem.json --out cameras.json`: the hero's screen box, points to keep in frame and out of the UI's text bands, and a size to maximise. The hub skill takes the bands from the real UI file (its padding and anchors), not a rule of thumb ([Commands](Commands#framecam)).
3. `python pw.py scene scene.blend --cameras cameras.json --camera framecam_1 --out renders/v1 --size 1280x720`; read clay and depth first, and leave the depth range to the scene's own measurement unless a preset needs it fixed.
4. Paint with depth or line as control, then gate the painting against `scene.json`: ring rims, points, id colours.

<!-- snippets: skip (placeholders: a real scene and problem file) -->
```sh
python pw.py framecam problem.json --out cameras.json
python pw.py scene scene.blend --cameras cameras.json --camera framecam_1 --out renders/v1 --size 1280x720
```

## Flipped faces in a generated mesh

Before a generated mesh goes to a game, the web or AR, `python pw.py inspect model.glb --topology` counts flipped faces (`winding_mismatch`), stacked faces, n-gons and UV texel spread, and `check` warns on them for those targets ([How checks decide](How-Checks-Decide#topology)). `python pw.py convert model.glb fixed.glb --fix-winding` flips faces back without merging vertices or touching UVs ([Commands](Commands#flipped-faces-and-topology)). The targets file records that flipped faces were in 9 of 13 AI-generated meshes among 22 real ones, and recalculating normals cleared every one.

<!-- snippets: skip (placeholder file names; the program runs the same commands on a test box on Commands) -->
```sh
python pw.py inspect model.glb --topology
python pw.py convert model.glb fixed.glb --fix-winding
```

## A long animation that can be stopped

Since 1.5.0. Both scripts are in `skills/polywright-blender/scripts`. Bake simulations first.

```sh
python render_lots.py film.blend --out frames
```

```text
{"ok": true, "out": "frames", "rendered": 6, "processes": 1, "black_retries": 0, "failed": {}, "warnings": [], "preview": "frames/preview.ffconcat", "start": 1, "end": 6, "complete": 6, "first_pass_seconds": 22.1, "seconds": 24.3}
```

Exit code 0. This is the last line of a run on a six-frame test scene, with `--max-black 1` because the scene has a black background, and with the folder paths shortened.

Every 4th frame comes first, so `ffplay frames/preview.ffconcat` plays the whole film coarsely early on. Stop it at any time and run the same line again: finished frames stay. If you change the samples or the file, it stops and changes nothing until you add `--keep` or `--redo`.

At 16 samples or fewer, `temporal_clean.py` takes flicker out after Cycles' own denoiser. Render multilayer EXR with the Depth and Vector passes and `cycles.use_animated_seed` on, then:

```sh
blender -b film.blend --python temporal_clean.py -- --in frames --out clean
```

It came 1.1 to 3.1 dB closer to a clean render at 4 samples and 0.6 dB at 16. At 64 samples it makes the picture worse.

## Your own Blender script

`hello_bpy.py`:

```python
import bpy, sys
args = sys.argv[sys.argv.index("--") + 1:]
bpy.ops.wm.read_factory_settings(use_empty=True)
bpy.ops.mesh.primitive_cylinder_add(radius=0.3, depth=float(args[0]))
print("[pw] height", round(bpy.context.active_object.dimensions.z, 3))
```

```sh
python pw.py bpy hello_bpy.py -- 2.5
```

```text
{
 "ok": true,
 "exit_code": 0,
 "seconds": "<s>",
 "blender": "5.2.1",
 "output": [
  "[pw] height 2.5"
 ],
 "errors": []
}
```

Exit code 0.

Print `[pw]` lines for the numbers you want back. The polywright-blender skill has eleven more scripts, each run by the test suite: reference images at scale, modifiers, booleans with a fallback, remeshing, UVs, baking, a 5.x material, turntables, depth and normal passes, exports per engine. The eleventh (since 0.2.0) builds a designed prop from a written description. Since 0.4.0 two more files hold nine more, also run by the test suite: `bpy-recipes-scenes.md` (a Geometry Nodes scatter, inverse depth and masks from one render, a clay override, Line Art, an MP4 encode) and `bpy-recipes-physics.md` (rigid-body and cloth bakes, a Rigify export, a volume remesh).

## Quick texture maps

```sh
python pw.py texture bricks.png --out tex --seamless
```

```text
{
 "ok": true,
 "maps": {
  "albedo_seamless": "tex\\bricks_seamless.png",
  "height": "tex\\bricks_height.png",
  "normal": "tex\\bricks_normal_opengl.png",
  "roughness": "tex\\bricks_roughness.png"
 },
 "seam_rank": {
  "h": 98.4,
  "v": 98.4,
  "warning": "the wrap edge is among the sharpest jumps in the image: it will show a seam when tiled; try --seamless"
 },
 "convention": "opengl",
 "note": "luminance-derived approximations (the classic CrazyBump trick), fine for props and terrain, wrong for measured materials; OpenGL = glTF, Blender, Unity; DirectX = Unreal"
}
```

Exit code 0.

The maps are luminance tricks, fine for props and terrain. Use `--convention directx` for Unreal.
