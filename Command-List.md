<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `pw.py` 1.7.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`doctor`](#doctor) | what is installed |
| [`inspect`](#inspect) | report on a model file |
| [`skin-fix`](#skin-fix) | limit bones per vertex, drop helper joints, renormalize a .glb skin (no Blender) |
| [`render`](#render) | orthographic views and a contact sheet |
| [`light`](#light) | light version: voxel remesh, decimate, shrinkwrap, bake base colour, normal and ORM to one atlas |
| [`snap`](#snap) | raycast hardpoint markers onto a model's surface |
| [`spritecam`](#spritecam) | fit a game's orthographic sprite camera from ground diamonds (groundBase corners) in a JSON file |
| [`sprite`](#sprite) | render a model through a sprite camera: beauty, clay, depth, normal, id, pos, line passes, loop frames, groundBase |
| [`directions`](#directions) | render a model turned to N facings (and loop frames) under one fixed camera and sun: beauty, id, shadow, normal passes for a sprite sheet |
| [`framecam`](#framecam) | grid-search perspective cameras that put named points in screen boxes and keep text bands clear |
| [`scene`](#scene) | render a scene illustration's passes through a perspective camera preset: clay, beauty, depth, normal, id, line, scene.json |
| [`match`](#match) | render a model from an existing picture's camera (RGBA), paste it in, write a blend mask |
| [`convert`](#convert) | convert, scale, decimate |
| [`lods`](#lods) | levels of detail by decimation |
| [`printable`](#printable) | any mesh to one watertight solid in mm |
| [`union`](#union) | boolean-union the closed parts of a file into one solid |
| [`3mf`](#3mf) |  |
| [`check`](#check) | check a model against a target's budgets |
| [`specs`](#specs) | check a model's size and counts against the 3-5 sourced real specs in brief.md |
| [`normalize`](#normalize) | scale a .glb to a height and put its pivot at the feet or centre (no Blender) |
| [`new`](#new) | scaffold an asset folder with a manifest |
| [`manifest`](#manifest) | record sources, outputs, tools; validate |
| [`turnaround`](#turnaround) | eye-level views of a textured model on flat grey, a video model's reference pictures |
| [`mark`](#mark) | finish a generated figure: recolour, erase a smeared painted marking, put a clean one on, real size |
| [`lineup`](#lineup) | a few generated figures on a table, teams on fixed sides: colour, clay, depth, mask |
| [`bpy`](#bpy) | run a bpy script headless with condensed output |
| [`gen`](#gen) | image to 3D with Hunyuan3D-2 on ComfyUI |
| [`place`](#place) | a real place from OpenStreetMap and elevation data |
| [`crowd`](#crowd) | an army blockout in Blender with depth, pose, mask and clay passes for a video model |
| [`duel`](#duel) | two posed fighters in a set, through the shot's camera: clay, Canny, depth, thick-blade depth and pose controls |
| [`camplan`](#camplan) | timed, overlapping camera moves (dolly, orbit, follow, pan, zoom...) to a per-frame camera, a keyframed Blender camera and a framing check |
| [`overlaps`](#overlaps) | find intersecting boxes in a scene dump (doors crossed by struts, props in doorways) |
| [`contacts`](#contacts) | label part pairs intersecting, contact, near-gap or disjoint (trimesh, manifold3d) |
| [`compare`](#compare) | model vs reference mesh: Chamfer, Hausdorff-99, volume IoU (trimesh, manifold3d) |
| [`partdiff`](#partdiff) | two versions of one model, part by part: what changed, and exit 1 when a part outside --allow-change did (no Blender for .glb) |
| [`critique`](#critique) | region-by-region diff of a model's renders against reference images, worst regions first, fix rounds capped in a ledger |
| [`texture`](#texture) | quick height, normal and roughness maps from a photo |
| [`uvpad`](#uvpad) | check, and with --out fill, the gutter around UV islands so seams do not bleed at lower mips |
| [`exposure`](#exposure) | exposure gate for stills and videos (1 fps); exit 2 on fail |

## doctor

What is installed

<details><summary>Usage and options</summary>

```text
usage: pw.py doctor [-h] [--host HOST]

options:
  -h, --help   show this help message and exit
  --host HOST  ComfyUI URL(s), comma-separated
```

</details>

## inspect

Report on a model file

<details><summary>Usage and options</summary>

```text
usage: pw.py inspect [-h] [--fast] [--topology] [--interior] [--interior-grid INTERIOR_GRID]
                     [--skin] [--max-influences MAX_INFLUENCES]
                     file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --fast                skip topology checks (edges, parts, volume)
  --topology            also report quads, poles, flipped and stacked faces, loose parts, UV texel
                        spread (Blender)
  --interior            count faces no path from outside reaches: hidden shells image-to-3D meshes
                        carry (Blender)
  --interior-grid INTERIOR_GRID
                        voxels along the longest side for --interior
  --skin                check an auto-rig's skin weights in a .glb/.gltf (no Blender)
  --max-influences MAX_INFLUENCES
                        bones allowed per vertex for --skin (Roblox, Unity mobile: 4)
```

</details>

## skin-fix

Limit bones per vertex, drop helper joints, renormalize a .glb skin (no Blender)

<details><summary>Usage and options</summary>

```text
usage: pw.py skin-fix [-h] --out OUT [--max-influences MAX_INFLUENCES] [--drop DROP] file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --out OUT
  --max-influences MAX_INFLUENCES
                        bones kept per vertex (Roblox, Unity mobile, three.js: 4)
  --drop DROP           regex of joint names to remove (e.g. Twist|_end$); weight goes to the
                        nearest kept ancestor
```

</details>

## render

Orthographic views and a contact sheet

<details><summary>Usage and options</summary>

```text
usage: pw.py render [-h] --out OUT [--views VIEWS] [--size SIZE] [--color {clay,material,texture}]
                    [--engine {workbench,eevee,cycles}] [--cols COLS] [--no-sheet] [--cull]
                    [--mannequin M]
                    file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --out OUT
  --views VIEWS         names, or auto:N (N views by newly seen surface, front first, coverage %)
  --size SIZE
  --color {clay,material,texture}
  --engine {workbench,eevee,cycles}
  --cols COLS
  --no-sheet
  --cull                cull back faces as engines do: holes and flipped faces show as background
  --mannequin M         stand a figure this tall (e.g. 1.78) beside the model for scale
```

</details>

## light

Light version: voxel remesh, decimate, shrinkwrap, bake base colour, normal and ORM to one atlas

<details><summary>Usage and options</summary>

```text
usage: pw.py light [-h] --out OUT [--tris TRIS] [--size SIZE] [--voxel VOXEL]
                   [--voxel-div VOXEL_DIV] [--samples SAMPLES] [--no-ao]
                   file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --out OUT
  --tris TRIS
  --size SIZE           atlas pixels per side
  --voxel VOXEL         remesh voxel size (default bounding diagonal / --voxel-div)
  --voxel-div VOXEL_DIV
  --samples SAMPLES
  --no-ao               skip the AO bake (ORM red = 1)
```

</details>

## snap

Raycast hardpoint markers onto a model's surface

<details><summary>Usage and options</summary>

```text
usage: pw.py snap [-h] --points POINTS file

positional arguments:
  file

options:
  -h, --help       show this help message and exit
  --points POINTS  JSON file: [{"name":..,"at":[x,y,z],"dir":[0,0,-1]}]
```

</details>

## spritecam

Fit a game's orthographic sprite camera from ground diamonds (groundBase corners) in a JSON file

<details><summary>Usage and options</summary>

```text
usage: pw.py spritecam [-h] [--tiles TILES] [--tile-px TILE_PX] [--tile-m TILE_M]
                       [--max-rms MAX_RMS] [--like LIKE] [--out OUT]
                       bases

positional arguments:
  bases              any JSON holding groundBase {front,left,right} corners (a building registry)
                     or bare {front,left,right} objects

options:
  -h, --help         show this help message and exit
  --tiles TILES      footprint side in tiles of the diamonds to use
  --tile-px TILE_PX  canvas pixels per tile (canvas = tiles x tile-px)
  --tile-m TILE_M    metres per tile in the model
  --max-rms MAX_RMS  drop diamonds that fit worse than this (px)
  --like LIKE        name of one sprite whose footprint centre and scale the new one should take
  --out OUT          camera.json to write
```

</details>

## sprite

Render a model through a sprite camera: beauty, clay, depth, normal, id, pos, line passes, loop frames, groundBase

<details><summary>Usage and options</summary>

```text
usage: pw.py sprite [-h] --camera CAMERA --out OUT [--passes PASSES] [--frames FRAMES]
                    [--frame-passes FRAME_PASSES] [--samples SAMPLES] [--scale SCALE]
                    [--hide HIDE] [--footprint-m FOOTPRINT_M] [--pos-extent POS_EXTENT]
                    [--no-line] [--gpu] [--timeout TIMEOUT]
                    file

positional arguments:
  file                  the model; a .blend keeps its scene properties sprite_parts, loop, rings,
                        footprint_m

options:
  -h, --help            show this help message and exit
  --camera CAMERA       camera.json from pw.py spritecam
  --out OUT             output folder
  --passes PASSES       comma list: beauty, clay, depth, normal, id, pos
  --frames FRAMES       loop frames to render (the scene's loop property)
  --frame-passes FRAME_PASSES
                        passes per loop frame (add pos for model-driven animation)
  --samples SAMPLES
  --scale SCALE         render pixels per canvas pixel (default the camera's render_scale; 1024/96
                        for diffusion input)
  --hide HIDE           comma list of object-name prefixes left out (a plate without the moving
                        part)
  --footprint-m FOOTPRINT_M
                        X,Y footprint in metres when the scene does not say
  --pos-extent POS_EXTENT
                        pos pass: object coordinates in [-e, e] m map to 0..1
  --no-line             skip the line-art pass
  --gpu
  --timeout TIMEOUT
```

</details>

## directions

Render a model turned to N facings (and loop frames) under one fixed camera and sun: beauty, id, shadow, normal passes for a sprite sheet

<details><summary>Usage and options</summary>

```text
usage: pw.py directions [-h] --out OUT [--directions DIRECTIONS] [--offset-deg OFFSET_DEG]
                        [--front {-y,y,x,-x}] [--canvas CANVAS] [--scale SCALE]
                        [--px-per-m PX_PER_M] [--elevation ELEVATION] [--camera CAMERA]
                        [--sun-dir SUN_DIR] [--passes PASSES] [--frames FRAMES] [--clip CLIP]
                        [--frame-range FRAME_RANGE] [--parts PARTS] [--pivot PIVOT]
                        [--ground GROUND] [--pad PAD] [--samples SAMPLES] [--hide HIDE] [--gpu]
                        [--timeout TIMEOUT]
                        file

positional arguments:
  file                  the model; a .blend keeps its scene properties sprite_parts and loop

options:
  -h, --help            show this help message and exit
  --out OUT             output folder (images and directions.json)
  --directions DIRECTIONS
                        facings over the full circle, clockwise from north (away from the camera)
  --offset-deg OFFSET_DEG
                        first facing; 45 with --directions 4 gives the isometric diagonals
  --front {-y,y,x,-x}   the model's front axis in Blender (a glTF's front lands on -y)
  --canvas CANVAS       sprite size in game pixels, N or WxH; one fit serves every facing and
                        frame
  --scale SCALE         render pixels per game pixel
  --px-per-m PX_PER_M   fixed game pixels per metre, so a set of units shares one scale (default:
                        fill the canvas)
  --elevation ELEVATION
                        camera angle above the ground in degrees (default 45; 30 is the 2:1
                        isometric angle, 90 straight down)
  --camera CAMERA       camera.json from pw.py spritecam: takes its elevation, scale and sun
  --sun-dir SUN_DIR     X,Y,Z towards the sun (x right, y away from the camera, z up; default
                        upper left)
  --passes PASSES       comma list: beauty, clay, id, shadow, normal
  --frames FRAMES       animation frames per facing, from the scene's loop property or its
                        keyframes
  --clip CLIP           which animation to play when the file has several (walk, idle); all plays
                        every one together
  --frame-range FRAME_RANGE
                        FIRST,LAST keyframes to sample (default: the clip's whole range)
  --parts PARTS         comma list of NAME=PREFIX object-name prefixes for the id pass (default:
                        the scene's sprite_parts)
  --pivot PIVOT         the turning axis: centre (of the bounds), origin, or X,Y in metres
  --ground GROUND       ground height in metres (default: the model's lowest point)
  --pad PAD             clear pixels around the largest facing (an outline needs 1)
  --samples SAMPLES
  --hide HIDE           comma list of object-name prefixes left out
  --gpu
  --timeout TIMEOUT
```

</details>

## framecam

Grid-search perspective cameras that put named points in screen boxes and keep text bands clear

<details><summary>Usage and options</summary>

```text
usage: pw.py framecam [-h] [--out OUT] [--name NAME] [--top TOP] [--max-evals MAX_EVALS] problem

positional arguments:
  problem               JSON: points, boxes, keep_in_frame, bands, keep_out_of_bands,
                        size_measure, search (cli.md)

options:
  -h, --help            show this help message and exit
  --out OUT             cameras.json to write or merge the presets into
  --name NAME           preset name prefix (<name>_1 is the best)
  --top TOP             how many cameras to keep (at least 1.5 position steps apart)
  --max-evals MAX_EVALS
                        refuse searches with more cameras than this
```

</details>

## scene

Render a scene illustration's passes through a perspective camera preset: clay, beauty, depth, normal, id, line, scene.json

<details><summary>Usage and options</summary>

```text
usage: pw.py scene [-h] --cameras CAMERAS --camera CAMERA --out OUT [--size SIZE]
                   [--passes PASSES] [--samples SAMPLES] [--hide HIDE] [--keep-lights] [--sky SKY]
                   [--no-line] [--gpu] [--timeout TIMEOUT]
                   file

positional arguments:
  file               the scene (.blend keeps its scene properties scene_parts, rings,
                     scene_points)

options:
  -h, --help         show this help message and exit
  --cameras CAMERAS  cameras.json: {cameras: {NAME: {pos, target, lens_mm, depth_near_m,
                     depth_far_m}}, sun, sky}
  --camera CAMERA    preset name in cameras.json
  --out OUT          output folder
  --size SIZE        WxH; the paint workflow's first-pass size
  --passes PASSES    comma list: clay, beauty, depth, normal, id
  --samples SAMPLES  Cycles samples for beauty
  --hide HIDE        comma list of object-name prefixes left out (a plate without the hero)
  --keep-lights      keep the file's lights and world instead of the preset sun and sky
  --sky SKY          TOP:HORIZON colours R,G,B:R,G,B (0-255): also write beauty_sky.png, the sky
                     repainted through the id alpha
  --no-line          skip the line-art pass
  --gpu
  --timeout TIMEOUT
```

</details>

## match

Render a model from an existing picture's camera (RGBA), paste it in, write a blend mask

<details><summary>Usage and options</summary>

```text
usage: pw.py match [-h] --out OUT [--still STILL] [--size SIZE] --anchor-px ANCHOR_PX
                   [--anchor-local ANCHOR_LOCAL] --aim-px AIM_PX --aim-local AIM_LOCAL
                   [--depth DEPTH] [--lens LENS] [--horizon HORIZON] [--roll ROLL]
                   [--sun-dir SUN_DIR] [--keep-lights] [--engine {cycles,eevee}] [--gpu]
                   [--samples SAMPLES] [--hide HIDE] [--grow GROW] [--mask-add MASK_ADD]
                   file

positional arguments:
  file                  the model (.blend, .glb, ...), forward axis +X, up +Z

options:
  -h, --help            show this help message and exit
  --out OUT             RGBA render (.png); with --still also <out>_paste.png and <out>_mask.png
  --still STILL         the picture to match (sets the size) and paste into
  --size SIZE           WxH when there is no --still
  --anchor-px ANCHOR_PX
                        x,y pixel where the anchor lands (a hand holding it)
  --anchor-local ANCHOR_LOCAL
                        x,y,z of that point on the model, metres
  --aim-px AIM_PX       x,y pixel where the aim point must land (the tip)
  --aim-local AIM_LOCAL
                        x,y,z of the aim point on the model (ahead of the anchor along +X)
  --depth DEPTH         metres from camera to anchor: sets the size in frame (match a known width)
  --lens LENS           mm on a 36 mm sensor
  --horizon HORIZON     pixel row of the horizon (camera pitch); default the image centre
  --roll ROLL           degrees about the forward axis
  --sun-dir SUN_DIR     direction to the key light (x right, y into the picture, z up)
  --keep-lights         use the .blend's own lights
  --engine {cycles,eevee}
  --gpu                 Cycles on the GPU (default CPU: the GPU is often busy)
  --samples SAMPLES
  --hide HIDE           x0,y0,x1,y1 box of the render to drop (in front of the model); repeatable
  --grow GROW           px to grow the mask around the model
  --mask-add MASK_ADD   x0,y0,x1,y1 ellipse added to the mask (the hands); repeatable
```

</details>

## convert

Convert, scale, decimate

<details><summary>Usage and options</summary>

```text
usage: pw.py convert [-h] [--scale SCALE] [--size-m SIZE_M] [--ground] [--center] [--level]
                     [--tilt-deg TILT_DEG] [--max-tilt-deg MAX_TILT_DEG] [--join] [--apply]
                     [--max-tris MAX_TRIS] [--ratio RATIO] [--uv] [--fix-winding]
                     [--drop-interior] [--interior-grid INTERIOR_GRID] [--draco]
                     [--export-scale EXPORT_SCALE] [--fbx-bake-axes] [--clean-first] [--verify]
                     [--weld WELD] [--dust DUST] [--max-chamfer MAX_CHAMFER]
                     input output

positional arguments:
  input
  output

options:
  -h, --help            show this help message and exit
  --scale SCALE
  --size-m SIZE_M       scale so the longest side is this many metres
  --ground              lowest point to z=0
  --center              centre on x and y
  --level               stand it on its base: the largest flat face of its hull near the bottom
                        turned to face down (Pixal3D output leans by the camera's elevation)
  --tilt-deg TILT_DEG   instead of --level: rotate this many degrees about X (a known camera
                        elevation)
  --max-tilt-deg MAX_TILT_DEG
                        --level only considers bases within this angle of down
  --join
  --apply               flatten hierarchy and apply transforms
  --max-tris MAX_TRIS
  --ratio RATIO         decimate ratio 0..1
  --uv                  Smart UV Project every mesh (generated meshes have no UVs)
  --fix-winding         flip faces that wind against their neighbours (the flipped faces inspect
                        --topology counts), keeping UVs
  --drop-interior       delete faces no path from outside reaches (exterior voxel flood fill),
                        keeping UVs and skin weights; before rigging, baking or printing
  --interior-grid INTERIOR_GRID
                        voxels along the longest side for --drop-interior
  --draco
  --export-scale EXPORT_SCALE
                        global scale for OBJ/STL/PLY export (1000 for metres to mm)
  --fbx-bake-axes       FBX: bake the axis change into the mesh (Unity likes this)
  --clean-first         weld seam duplicates and delete dust parts before decimating
                        (arXiv:2611.20533); stops collapse tearing UV seams open
  --verify              measure open and non-manifold edges, parts, face count (+-20% of target)
                        and Chamfer against the input; retry a ladder of weld distances, keep the
                        best, exit 1 if none passes (implies --clean-first)
  --weld WELD           first weld distance as a fraction of the bounding diagonal
  --dust DUST           delete parts with fewer faces than this fraction of the total (0 keeps
                        all)
  --max-chamfer MAX_CHAMFER
                        --verify: largest Chamfer distance over the bounding diagonal
```

</details>

## lods

Levels of detail by decimation

<details><summary>Usage and options</summary>

```text
usage: pw.py lods [-h] --out OUT [--ratios RATIOS] [--format FORMAT] [--clean-first] [--verify]
                  [--weld WELD] [--dust DUST] [--max-chamfer MAX_CHAMFER]
                  input

positional arguments:
  input

options:
  -h, --help            show this help message and exit
  --out OUT
  --ratios RATIOS
  --format FORMAT
  --clean-first         weld seam duplicates and delete dust parts before decimating
                        (arXiv:2611.20533); stops collapse tearing UV seams open
  --verify              measure open and non-manifold edges, parts, face count (+-20% of target)
                        and Chamfer against the input; retry a ladder of weld distances, keep the
                        best, exit 1 if none passes (implies --clean-first)
  --weld WELD           first weld distance as a fraction of the bounding diagonal
  --dust DUST           delete parts with fewer faces than this fraction of the total (0 keeps
                        all)
  --max-chamfer MAX_CHAMFER
                        --verify: largest Chamfer distance over the bounding diagonal
```

</details>

## printable

Any mesh to one watertight solid in mm

<details><summary>Usage and options</summary>

```text
usage: pw.py printable [-h] [--size-mm SIZE_MM] [--size-axis {longest,height,width,depth}]
                       [--wall-mm WALL_MM] [--voxel-mm VOXEL_MM] [--base-cut-mm BASE_CUT_MM]
                       [--max-tris MAX_TRIS] [--drop DROP] [--up {z,y}] [--no-remesh]
                       [--no-planar] [--seal-mm SEAL_MM] [--hollow] [--blend BLEND]
                       [--timeout TIMEOUT]
                       input output

positional arguments:
  input
  output

options:
  -h, --help            show this help message and exit
  --size-mm SIZE_MM     the printed size along --size-axis, flat base included (default 100)
  --size-axis {longest,height,width,depth}
  --wall-mm WALL_MM     thickness given to open surfaces before remeshing
  --voxel-mm VOXEL_MM   remesh voxel; default size/500
  --base-cut-mm BASE_CUT_MM
                        how much of the underside is cut to a flat base (default 0.6); a height
                        asked for stays
  --max-tris MAX_TRIS
  --drop DROP           comma-separated name or material substrings to delete first
  --up {z,y}            y: source is Y-up and was not rotated on import
  --no-remesh
  --no-planar           keep the remesh's even triangles on flat faces
  --seal-mm SEAL_MM     a hollow shell's openings up to this wide are sealed before its inside is
                        filled (grooves this narrow fill too)
  --hollow              keep a hollow shell hollow (no cavity fill)
  --blend BLEND         also save the result as a .blend
  --timeout TIMEOUT
```

</details>

## union

Boolean-union the closed parts of a file into one solid

<details><summary>Usage and options</summary>

```text
usage: pw.py union [-h] [--scale SCALE] [--solver {manifold,exact}]
                   [--voxel-fallback VOXEL_FALLBACK] [--timeout TIMEOUT]
                   input output

positional arguments:
  input
  output

options:
  -h, --help            show this help message and exit
  --scale SCALE
  --solver {manifold,exact}
  --voxel-fallback VOXEL_FALLBACK
                        voxel size to remesh with if the union is not watertight
  --timeout TIMEOUT
```

</details>

## 3mf

<details><summary>Usage and options</summary>

```text
usage: pw.py 3mf [-h] --out OUT [--scale SCALE] inputs [inputs ...]

positional arguments:
  inputs

options:
  -h, --help     show this help message and exit
  --out OUT
  --scale SCALE  e.g. 1000 when the meshes are in metres
```

</details>

## check

Check a model against a target's budgets

<details><summary>Usage and options</summary>

```text
usage: pw.py check [-h] [--target TARGET] [--real-size-m REAL_SIZE_M]
                   [--thickness-samples THICKNESS_SAMPLES] [--no-thickness] [--list] [--rig]
                   [--spin [{auto,x,y,z}]] [--spin-node SPIN_NODE] [--spin-tol SPIN_TOL]
                   [file]

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --target TARGET
  --real-size-m REAL_SIZE_M
                        the real object's longest side, to catch unit mistakes
  --thickness-samples THICKNESS_SAMPLES
                        surface points for the wall-thickness pass (targets with min_feature)
  --no-thickness        skip the wall-thickness pass
  --list
  --rig                 game character rules from the glTF alone: pivot_grounded, clip_roles,
                        clip_root_travel
  --spin [{auto,x,y,z}]
                        wheel, gear or other round turning part, from the glTF alone: spin_centred
                        (pivot on the rim centre), spin_round (rim not oval); the axis in node
                        space, auto = the node's shortest side
  --spin-node SPIN_NODE
                        only mesh nodes whose name contains this (a wheel inside an assembly)
  --spin-tol SPIN_TOL   pivot offset and ovality allowed, as a share of the rim (default 0.01)
```

</details>

## specs

Check a model's size and counts against the 3-5 sourced real specs in brief.md

<details><summary>Usage and options</summary>

```text
usage: pw.py specs [-h] --specs SPECS [--tol TOL] [--up {x,y,z}] [--unit-scale UNIT_SCALE]
                   [--proportions]
                   file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --specs SPECS         brief.md or any file with a '## Verified specs' list
  --tol TOL             relative tolerance when a line gives none (default 0.05)
  --up {x,y,z}          vertical axis (default z; y for glTF read without Blender)
  --unit-scale UNIT_SCALE
                        model units per metre (1000 for a mm print)
  --proportions         ignore overall scale, compare shape only
```

</details>

## normalize

Scale a .glb to a height and put its pivot at the feet or centre (no Blender)

<details><summary>Usage and options</summary>

```text
usage: pw.py normalize [-h] --out OUT [--height HEIGHT] [--ground] [--origin {bottom,center,keep}]
                       file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --out OUT
  --height HEIGHT       target height in metres (glTF +Y)
  --ground              lowest point to y=0 (x/z unchanged)
  --origin {bottom,center,keep}
                        bottom: feet at 0 and x/z centred
```

</details>

## new

Scaffold an asset folder with a manifest

<details><summary>Usage and options</summary>

```text
usage: pw.py new [-h] --name NAME [--kind {real,imagined,hybrid}]
                 [--route {found,capture,place,generate,procedural,cad,hand,mixed}]
                 [--targets TARGETS] [--brief BRIEF] [--real-size-m REAL_SIZE_M] [--force]
                 dir

positional arguments:
  dir

options:
  -h, --help            show this help message and exit
  --name NAME
  --kind {real,imagined,hybrid}
  --route {found,capture,place,generate,procedural,cad,hand,mixed}
  --targets TARGETS
  --brief BRIEF
  --real-size-m REAL_SIZE_M
  --force
```

</details>

## manifest

Record sources, outputs, tools; validate

<details><summary>Usage and options</summary>

```text
usage: pw.py manifest [-h] [--add-source ADD_SOURCE] [--what WHAT] [--author AUTHOR]
                      [--licence LICENCE] [--add-output ADD_OUTPUT] [--target TARGET] [--inspect]
                      [--add-tool ADD_TOOL] [--tool-version TOOL_VERSION]
                      [--status {brief,references,blockout,model,review,delivered}] [--validate]
                      [--verify] [--height HEIGHT] [--height-tol HEIGHT_TOL] [--review REVIEW]
                      [--verdict VERDICT] [--by BY]
                      dir

positional arguments:
  dir

options:
  -h, --help            show this help message and exit
  --add-source ADD_SOURCE
  --what WHAT
  --author AUTHOR
  --licence LICENCE     of the source, or of the tool when no source is added
  --add-output ADD_OUTPUT
  --target TARGET
  --inspect             record tris, size and watertightness of the output
  --add-tool ADD_TOOL
  --tool-version TOOL_VERSION
  --status {brief,references,blockout,model,review,delivered}
  --validate            also compare output hashes
  --verify              re-import every output and diff tris, bone names, clip lengths, unloaded
                        images and height against the record
  --height HEIGHT       verify: expected height in metres (default the manifest's real_size_m)
  --height-tol HEIGHT_TOL
                        verify: allowed height error as a fraction (default 0.01)
  --review REVIEW       a review render (renders/<step>/sheet.png) to record with --verdict
  --verdict VERDICT     what the review found
  --by BY               agent or user (default agent)
```

</details>

## turnaround

Eye-level views of a textured model on flat grey, a video model's reference pictures

<details><summary>Usage and options</summary>

```text
usage: pw.py turnaround [-h] --out OUT [--views VIEWS] [--yaw YAW] [--height-m HEIGHT_M]
                        [--size SIZE] [--lens LENS] [--elev ELEV] [--grey GREY]
                        [--samples SAMPLES] [--gpu] [--no-sheet] [--timeout TIMEOUT]
                        file

positional arguments:
  file

options:
  -h, --help           show this help message and exit
  --out OUT
  --views VIEWS        front, 3q, side, 3q_back, back, 3q_left, left
  --yaw YAW            degrees about +Z that turn the model's face to -Y
  --height-m HEIGHT_M  scale to this height first (the picture is framed either way)
  --size SIZE
  --lens LENS
  --elev ELEV          camera degrees above the model's middle (20 for props)
  --grey GREY          backdrop as an sRGB value (0.5 = mid-grey)
  --samples SAMPLES
  --gpu
  --no-sheet
  --timeout TIMEOUT
```

</details>

## mark

Finish a generated figure: recolour, erase a smeared painted marking, put a clean one on, real size

<details><summary>Usage and options</summary>

```text
usage: pw.py mark [-h] --out OUT [--recolour RECOLOUR] [--from-hue FROM_HUE] [--min-sat MIN_SAT]
                  [--min-val MIN_VAL] [--erase {white,red}] [--head-frac HEAD_FRAC]
                  [--front-dot FRONT_DOT] [--text TEXT] [--colour COLOUR] [--font FONT]
                  [--text-frac TEXT_FRAC] [--width-frac WIDTH_FRAC] [--text-dx TEXT_DX]
                  [--text-dz TEXT_DZ] [--yaw YAW] [--height-m HEIGHT_M] [--longest-m LONGEST_M]
                  [--timeout TIMEOUT]
                  file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --out OUT             GLB (or any export format); the fixed texture lands beside it
  --recolour RECOLOUR   H,S,V (0-1) measured on the photo's plastic: matching texels get hue H,
                        saturation and value scaled so their medians become S and V
  --from-hue FROM_HUE   only texels whose hue is in LO,HI
  --min-sat MIN_SAT
  --min-val MIN_VAL     leave darker texels alone (a black body's faint tint)
  --erase {white,red}   clear this colour on the head's front faces only
  --head-frac HEAD_FRAC
                        top share of the model that is the head
  --front-dot FRONT_DOT
  --text TEXT           the marking, e.g. A or 2, as a thin text mesh on the head's front face
  --colour COLOUR       sRGB 0-1
  --font FONT           a .ttf/.otf; Blender's built-in font otherwise
  --text-frac TEXT_FRAC
                        letter height as a share of the face height
  --width-frac WIDTH_FRAC
                        and at most this share of its width
  --text-dx TEXT_DX
  --text-dz TEXT_DZ
  --yaw YAW
  --height-m HEIGHT_M
  --longest-m LONGEST_M
                        scale by the longest side instead (props lying any way)
  --timeout TIMEOUT
```

</details>

## lineup

A few generated figures on a table, teams on fixed sides: colour, clay, depth, mask

<details><summary>Usage and options</summary>

```text
usage: pw.py lineup [-h] --layout LAYOUT --out OUT [--frames FRAMES] [--fps FPS] [--card CARD]
                    [--samples SAMPLES] [--preview] [--timeout TIMEOUT]

options:
  -h, --help         show this help message and exit
  --layout LAYOUT    JSON: size, lens, cam, aim, table, backdrop_m, figures (cli.md)
  --out OUT
  --frames FRAMES    also loop the passes into control videos of these lengths, e.g. 107,362
  --fps FPS
  --card CARD        control_<card>_<pass>_<n>f.mp4
  --samples SAMPLES
  --preview          clay and depth only, half size
  --timeout TIMEOUT
```

</details>

## bpy

Run a bpy script headless with condensed output

<details><summary>Usage and options</summary>

```text
usage: pw.py bpy [-h] [--blend BLEND] [--timeout TIMEOUT] [--lines LINES] script ...

positional arguments:
  script
  args

options:
  -h, --help         show this help message and exit
  --blend BLEND      open this .blend first
  --timeout TIMEOUT
  --lines LINES
```

</details>

## gen

Image to 3D with Hunyuan3D-2 on ComfyUI

<details><summary>Usage and options</summary>

```text
usage: pw.py gen [-h] --image IMAGE [--left LEFT] [--back BACK] [--right RIGHT] --out OUT
                 [--host HOST] [--ckpt CKPT] [--turbo] [--steps STEPS] [--octree OCTREE]
                 [--seed SEED] [--no-prep] [--timeout TIMEOUT] [--workflow WORKFLOW]
                 [--save-api SAVE_API] [--set SET] [--unset NODE.input]

options:
  -h, --help           show this help message and exit
  --image IMAGE        front view
  --left LEFT
  --back BACK
  --right RIGHT
  --out OUT
  --host HOST
  --ckpt CKPT
  --turbo
  --steps STEPS
  --octree OCTREE      default 256
  --seed SEED          with --workflow it goes into every seed input
  --no-prep
  --timeout TIMEOUT    seconds from the start of the job; time behind other jobs is not counted
  --workflow WORKFLOW  any ComfyUI workflow (TRELLIS.2, Pixal3D, ...) instead of the built-in
                       Hunyuan3D-2 graph: API format, or as the editor saved it when it has no
                       subgraph
  --save-api SAVE_API  also write the graph as sent (API format), e.g. after converting a UI
                       workflow
  --set SET            NODE.input=VALUE (node id or class_type; @file uploads an image);
                       repeatable
  --unset NODE.input   take an optional input away, e.g. a view you have no picture of; repeatable
```

</details>

## place

A real place from OpenStreetMap and elevation data

<details><summary>Usage and options</summary>

```text
usage: pw.py place [-h] [--bbox BBOX] [--center CENTER] [--size-m SIZE_M] --out OUT
                   [--dem {auto,usgs,terrarium,flat}] [--res RES] [--no-trees]
                   [--wood-density WOOD_DENSITY] [--min-building-m2 MIN_BUILDING_M2]
                   [--max-km2 MAX_KM2] [--refresh] [--print-mm PRINT_MM] [--exaggerate EXAGGERATE]
                   [--base-mm BASE_MM] [--min-feature-mm MIN_FEATURE_MM] [--print-roads]
                   [--road-mm ROAD_MM] [--no-union]

options:
  -h, --help            show this help message and exit
  --bbox BBOX           S,W,N,E in degrees
  --center CENTER       LAT,LON
  --size-m SIZE_M
  --out OUT
  --dem {auto,usgs,terrarium,flat}
  --res RES             terrain grid spacing in metres (default size/256, at least 1)
  --no-trees
  --wood-density WOOD_DENSITY
                        trees per 100 m2 scattered in woods
  --min-building-m2 MIN_BUILDING_M2
  --max-km2 MAX_KM2
  --refresh             refetch instead of using data/ caches
  --print-mm PRINT_MM   also build a print tile this many mm on its longest side
  --exaggerate EXAGGERATE
                        vertical exaggeration for the print tile
  --base-mm BASE_MM
  --min-feature-mm MIN_FEATURE_MM
  --print-roads
  --road-mm ROAD_MM
  --no-union
```

</details>

## crowd

An army blockout in Blender with depth, pose, mask and clay passes for a video model

<details><summary>Usage and options</summary>

```text
usage: pw.py crowd [-h] --out OUT [--size SIZE] [--frames FRAMES] [--fps FPS] [--sides {1,2}]
                   [--ranks RANKS] [--cols COLS] [--spacing SPACING] [--rank-spacing RANK_SPACING]
                   [--gap GAP] [--jitter JITTER] [--action {hold,march,advance,charge,clash}]
                   [--action-b {hold,march,advance,charge,clash}] [--jitter-b JITTER_B]
                   [--kit-b KIT_B] [--scale-b SCALE_B] [--stagger-b STAGGER_B] [--stab STAB]
                   [--spear-radius SPEAR_RADIUS] [--spears-down] [--stab-max STAB_MAX] [--kit KIT]
                   [--view {side,behind,high}] [--lens LENS] [--cam-dist CAM_DIST]
                   [--cam-height CAM_HEIGHT] [--cam CAM] [--aim AIM]
                   [--move {static,push,crane,truck}] [--passes PASSES]
                   [--pose-min-px POSE_MIN_PX] [--scatter SCATTER] [--scatter-gap SCATTER_GAP]
                   [--scatter-depth SCATTER_DEPTH] [--far FAR] [--samples SAMPLES] [--gpu]
                   [--seed SEED] [--preview] [--save-blend] [--any-size]
                   [--camera-file CAMERA_FILE] [--timeout TIMEOUT]

options:
  -h, --help            show this help message and exit
  --out OUT             folder: depth/ mask/ clay/ pose/ PNGs, <pass>.mp4, joints.json,
                        camera.json, sheet.png
  --size SIZE           WxH, both divisible by 16 for Wan
  --frames FRAMES       4n+1 for Wan (49, 65, 81); 17k+5 for MiniMax H3 (56, 73, 209, with --fps
                        24)
  --fps FPS
  --sides {1,2}
  --ranks RANKS         rows deep per side
  --cols COLS           figures across the frontage per side
  --spacing SPACING     metres between figures in a rank
  --rank-spacing RANK_SPACING
                        metres between ranks
  --gap GAP             metres between the front ranks at frame 1 (default: they meet on screen
                        for clash and charge, 30 otherwise)
  --jitter JITTER       metres of random placement per figure
  --action {hold,march,advance,charge,clash}
                        side A (and B unless --action-b)
  --action-b {hold,march,advance,charge,clash}
  --jitter-b JITTER_B   side B's own jitter in metres; 1.5+ breaks its ranks into a loose swarm
  --kit-b KIT_B         side B's own kit (default: --kit); empty for bare figures
  --scale-b SCALE_B     side B's height against side A (0.8 = shoulder-high)
  --stagger-b STAGGER_B
                        side B charge: seconds of random start delay per figure
  --stab STAB           spearmen on side A aim at side B figures that come within this reach in
                        metres (2.4 suits the 2.6 m spear): the point goes through the chest or
                        head and stays in while the figure falls. Starting positions match the
                        same seed without it
  --spear-radius SPEAR_RADIUS
                        spear shaft radius in metres (default 0.018); 0.04-0.06 gives a depth pass
                        a shaft a video model can see at a distance. Starting positions match the
                        same seed without it
  --spears-down         side A spears are levelled from frame 1, not raised until the rank reaches
                        its line, so they are ready before the enemy closes. Starting positions
                        match the same seed without it
  --stab-max STAB_MAX   most stabs in the shot
  --kit KIT             any of spear, shield, helmet; empty for bare figures
  --view {side,behind,high}
  --lens LENS           mm on a 36 mm sensor; long lenses stack the ranks
  --cam-dist CAM_DIST   metres (default: both armies fit the frame)
  --cam-height CAM_HEIGHT
  --cam CAM             x,y,z camera position, overrides --view (battle line x=0, frontage along
                        +y)
  --aim AIM             x,y,z point the camera looks at
  --move {static,push,crane,truck}
  --passes PASSES       any of depth, mist, mask, clay, pose; mist is Blender's Mist pass, near
                        white, 16-bit
  --pose-min-px POSE_MIN_PX
                        skip skeletons of figures shorter than this on screen
  --scatter SCATTER     about this many standing background figures per side, scattered behind the
                        last rank (Geometry Nodes instances; no skeletons)
  --scatter-gap SCATTER_GAP
                        metres between scattered figures at least
  --scatter-depth SCATTER_DEPTH
                        metres deep behind the last rank
  --far FAR             metres where depth reaches black (default: past the farthest figure)
  --samples SAMPLES     Cycles samples for the depth pass
  --gpu                 Cycles on the GPU (default CPU: the GPU is often busy)
  --seed SEED
  --preview             render only the first, middle and last frame
  --save-blend          also save crowd.blend
  --any-size            skip the Wan size and frame-count check
  --camera-file CAMERA_FILE
                        camera.json from pw.py camplan (or a crowd or duel run): one camera per
                        frame, overrides --view, --cam and --move
  --timeout TIMEOUT
```

</details>

## duel

Two posed fighters in a set, through the shot's camera: clay, Canny, depth, thick-blade depth and pose controls

<details><summary>Usage and options</summary>

```text
usage: pw.py duel [-h] [--out OUT] [--preview] [--check] [--gpu] [--samples SAMPLES] [--any-size]
                  [--save-blend] [--camera-file CAMERA_FILE] [--timeout TIMEOUT]
                  duel

positional arguments:
  duel                  the duel file (JSON): room, camera, fighters with marks and keyed poses,
                        thrown props

options:
  -h, --help            show this help message and exit
  --out OUT             folder (default: <the file's folder>/<name>)
  --preview             render only frame 1, the check_s frames and the last frame
  --check               validate the file and print the schedule; no Blender
  --gpu                 Cycles on the GPU for the depth passes
  --samples SAMPLES
  --any-size            skip the Wan and H3 size and frame-count check
  --save-blend          also save duel.blend
  --camera-file CAMERA_FILE
                        camera.json from pw.py camplan: one camera per frame instead of the file's
                        camera
  --timeout TIMEOUT
```

</details>

## camplan

Timed, overlapping camera moves (dolly, orbit, follow, pan, zoom...) to a per-frame camera, a keyframed Blender camera and a framing check. Since 1.6.0 also focus: the operation `Focus Pull` (a subject, a point or metres, eased in 1/distance) and `focus` and `f_stop` on the camera; `framing.json` gives the framed subject's blur in pixels

<details><summary>Usage and options</summary>

```text
usage: pw.py camplan [-h] [--check] [--out OUT] [--blend [BLEND]] [--presets PRESETS]
                     [--timeout TIMEOUT]
                     shot

positional arguments:
  shot               SHOT.json: fps, duration_sec, size, camera {pos, aim, lens_mm} or {preset},
                     subjects, framing, operations

options:
  -h, --help         show this help message and exit
  --check            plan and check the framing only; no files, no Blender
  --out OUT          folder for camera.json and framing.json (and camplan.blend with --blend)
  --blend [BLEND]    also keyframe the camera into this room .blend (none: an empty scene) and
                     save OUT/camplan.blend; needed for subjects given as objects
  --presets PRESETS  cameras.json from pw.py framecam, for camera {preset: NAME}
  --timeout TIMEOUT
```

</details>

## overlaps

Find intersecting boxes in a scene dump (doors crossed by struts, props in doorways)

<details><summary>Usage and options</summary>

```text
usage: pw.py overlaps [-h] [--shrink SHRINK] boxes

positional arguments:
  boxes            JSON: a list (or {boxes: [...]}) of {name, min, max | center, size, group?,
                   filler?}

options:
  -h, --help       show this help message and exit
  --shrink SHRINK  shrink every box by this much first, so touching is not a clash
```

</details>

## contacts

Label part pairs intersecting, contact, near-gap or disjoint (trimesh, manifold3d)

<details><summary>Usage and options</summary>

```text
usage: pw.py contacts [-h] [--contact CONTACT] [--near NEAR] [--samples SAMPLES] file

positional arguments:
  file

options:
  -h, --help         show this help message and exit
  --contact CONTACT  gap counted as contact (model units)
  --near NEAR        gap counted as a near-gap
  --samples SAMPLES
```

</details>

## compare

Model vs reference mesh: Chamfer, Hausdorff-99, volume IoU (trimesh, manifold3d)

<details><summary>Usage and options</summary>

```text
usage: pw.py compare [-h] [--samples SAMPLES] [--align {none,center}] [--max-h99-rel MAX_H99_REL]
                     [--min-iou MIN_IOU]
                     model ref

positional arguments:
  model
  ref

options:
  -h, --help            show this help message and exit
  --samples SAMPLES
  --align {none,center}
  --max-h99-rel MAX_H99_REL
                        exit 1 above this share of the ref's box diagonal
  --min-iou MIN_IOU     exit 1 under this IoU
```

</details>

## partdiff

Two versions of one model, part by part: what changed, and exit 1 when a part outside --allow-change did (no Blender for .glb)

<details><summary>Usage and options</summary>

```text
usage: pw.py partdiff [-h] [--allow-change PART] [--allow-remove PART] [--tol TOL]
                      [--min-tris-ratio MIN_TRIS_RATIO]
                      before after

positional arguments:
  before
  after

options:
  -h, --help            show this help message and exit
  --allow-change PART   a part this edit may change or add; exact name or a pattern (leg_*);
                        repeat. Without it any part may change
  --allow-remove PART   a part this edit may remove; a removal always fails otherwise
  --tol TOL             how far two points may differ and still be the same, in model units
                        (default 4e-6 of the largest coordinate: 7 microns on a 1.8 m bench)
  --min-tris-ratio MIN_TRIS_RATIO
                        warn when a changed part keeps less than this share of its triangles
```

</details>

## critique

Region-by-region diff of a model's renders against reference images, worst regions first, fix rounds capped in a ledger

<details><summary>Usage and options</summary>

```text
usage: pw.py critique [-h] [--ref REF] --out OUT [--renders RENDERS] [--grid GRID]
                      [--align {bbox,width,height,frame,world}] [--m-per-px M_PER_PX]
                      [--axis-col AXIS_COL] [--ground-row GROUND_ROW] [--world-view WORLD_VIEW]
                      [--stage {blockout,forms}] [--supersample SUPERSAMPLE] [--top TOP]
                      [--pass PASS_AT] [--color-weight COLOR_WEIGHT] [--threshold THRESHOLD]
                      [--max-rounds MAX_ROUNDS] [--ledger LEDGER] [--size SIZE]
                      [--color {clay,material,texture}] [--engine {workbench,eevee,cycles}]
                      [model]

positional arguments:
  model                 the model to render (any file pw.py render reads); optional with --renders

options:
  -h, --help            show this help message and exit
  --ref REF             VIEW=IMAGE, a reference picture for one view (front, back, right, left,
                        top, bottom, iso, iso_back); repeat per view
  --out OUT             folder for renders, diff images and the ledger
  --renders RENDERS     use view_<view>.png files from this folder instead of rendering
  --grid GRID           regions per side of each view (default 4, so 16 regions)
  --align {bbox,width,height,frame,world}
                        bbox stretches each subject to the grid; width or height keep one scale,
                        bottom aligned, so a missing part shows; frame compares whole images;
                        world renders through an ortho camera pinned to the reference's world
                        window and adds IoU and band widths
  --m-per-px M_PER_PX   world: metres per reference pixel
  --axis-col AXIS_COL   world: image column of the vertical axis (world x=0 in front views, y=0 in
                        side views)
  --ground-row GROUND_ROW
                        world: image row of the ground (world z=0)
  --world-view WORLD_VIEW
                        world: VIEW=M,C,R for one view, overriding the three above
  --stage {blockout,forms}
                        world: IoU floor and band tolerance (blockout 0.85 and 0.05, forms 0.90
                        and 0.03)
  --supersample SUPERSAMPLE
                        world: render this many times larger, box-averaged to the reference size
  --top TOP             how many worst regions to list
  --pass PASS_AT        a region scoring at or above this still needs work
  --color-weight COLOR_WEIGHT
                        weight of the mean-colour difference (default 0 for clay renders, 0.5
                        otherwise)
  --threshold THRESHOLD
                        how far from the corner colour a pixel must be to count as subject (0-255)
  --max-rounds MAX_ROUNDS
                        fix-round cap kept in the ledger (default 4)
  --ledger LEDGER       round ledger JSON (default OUT/critique.json)
  --size SIZE
  --color {clay,material,texture}
  --engine {workbench,eevee,cycles}
```

</details>

## texture

Quick height, normal and roughness maps from a photo

<details><summary>Usage and options</summary>

```text
usage: pw.py texture [-h] --out OUT [--seamless] [--delight] [--strength STRENGTH]
                     [--convention {opengl,directx}]
                     image

positional arguments:
  image

options:
  -h, --help            show this help message and exit
  --out OUT
  --seamless
  --delight             divide out broad light gradients baked into the photo (blur of 1/8 the
                        image in linear light) before the other maps
  --strength STRENGTH
  --convention {opengl,directx}
```

</details>

## uvpad

Check, and with --out fill, the gutter around UV islands so seams do not bleed at lower mips

<details><summary>Usage and options</summary>

```text
usage: pw.py uvpad [-h] [--px PX] [--level LEVEL] [--out OUT] model

positional arguments:
  model

options:
  -h, --help     show this help message and exit
  --px PX        gutter width in texels
  --level LEVEL  mip level for the bleed measure
  --out OUT      padded .glb/.obj, or just the texture as .png/.jpg
```

</details>

## exposure

Exposure gate for stills and videos (1 fps); exit 2 on fail

<details><summary>Usage and options</summary>

```text
usage: pw.py exposure [-h] [--day] [--key {auto,low,normal}] [--json JSON] files [files ...]

positional arguments:
  files

options:
  -h, --help            show this help message and exit
  --day                 median up to 0.58, p5 up to 0.15
  --key {auto,low,normal}
                        low: skip flat/dull (auto: median < 0.08)
  --json JSON           also write the result here
```

</details>
