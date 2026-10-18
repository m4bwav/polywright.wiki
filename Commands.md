Every `pw.py` command with output from a real run of 0.2.1 on Windows 11 with Blender 5.2.1 (the [verification program](https://github.com/m4bwav/polywright/blob/main/ai-docs/notes/2026-10-17-wiki-verify.py) and its [saved output](https://github.com/m4bwav/polywright/blob/main/ai-docs/notes/2026-10-17-wiki-verify.out.txt)). Each command prints one JSON object. Timings are replaced with `"<s>"`. The examples build on each other: `place` makes `park/`, which the later commands read. The test meshes in the later sections (a block, a leaning box, a box figure, a spear) are small STL files the program writes first.

Exit codes: 0 when the command did what it was asked, 1 when it failed or a check failed, 2 for a usage error (a bad argument, an unknown target). `ok: false` always comes with an `error` or a list of `problems`.

Commands new in 0.2.0: [crowd](#crowd), [turnaround](#turnaround), [mark](#mark), [lineup](#lineup), [match](#match). Changed: [place](#roofs-and-building-parts) builds roofs and building parts, [check](#wall-thickness) measures wall thickness, [convert](#levelling-a-leaning-model) levels leaning models, [printable](#filling-a-hollow-shell) fills hollow shells, [manifest](#recording-a-review) records reviews, and [bpy](#options-after-the-script-name) takes its own options after the script name.

## new

Scaffolds an asset folder with `refs/`, `work/`, `out/`, `renders/`, a `brief.md` and `manifest.json`. It refuses to overwrite an existing manifest without `--force`.

```sh
python pw.py new fountain --name Fountain --kind imagined --route generate --targets game-roblox,print-fdm --real-size-m 1.0
```

```text
{
 "ok": true,
 "dir": "fountain",
 "manifest": "fountain\\manifest.json",
 "layout": {
  "refs/": "reference images, blueprints, textures (each listed in sources)",
  "work/": ".blend and intermediates",
  "out/": "deliverables, one per target",
  "renders/": "review sheets"
 }
}
```

Exit code 0.

## place

Builds a real place from OpenStreetMap and elevation. Without `--dem flat` it asks the USGS 3DEP service (inside the US) or the terrain tiles on AWS. This run reads a small invented extract placed in `park/data/osm.json` beforehand, so no server is asked (`notes` says "OSM from cache"); a real run fetches that file from Overpass.

```sh
python pw.py place --bbox 40.0000,-75.0000,40.0010,-74.9987 --dem flat --res 2 --out park --print-mm 60
```

```text
{
 "ok": true,
 "out": "park",
 "scene": "park\\scene.glb",
 "bbox": [
  40.0,
  -75.0,
  40.001,
  -74.9987
 ],
 "center": [
  40.0005,
  -74.99935
 ],
 "size_m": [
  111.0,
  111.0
 ],
 "grid": [
  56,
  56
 ],
 "res_m": 2.0,
 "dem": "flat",
 "relief_m": 0.0,
 "elevation_min_m": 0.0,
 "counts": {
  "water_points_flattened": 0,
  "buildings": 1,
  "building_height_source": {
   "osm height": 1
  },
  "roofs": {
   "flat": 1
  },
  "road_segments": 1,
  "trees": 1,
  "ground_cells": {
   "default": 869,
   "park": 2156
  }
 },
 "frame": "glTF: metres, +Y up, -Z north, +X east, origin at the bbox centre, y=0 at the lowest ground",
 "credits": [
  "Map data (c) OpenStreetMap contributors, ODbL 1.0 (openstreetmap.org/copyright)"
 ],
 "notes": [
  "OSM from cache"
 ],
 "print": {
  "parts_stl": "park\\print_parts.stl",
  "tris": 6720,
  "size_mm": [
   60.0,
   60.0,
   7.9
  ],
  "scale": "1:1851",
  "exaggerate": 1.5,
  "base_mm": 3.0,
  "buildings_dropped_under_min_feature": 0,
  "note": "overlapping closed shells; slicers union them, but run union for one manifold solid",
  "union": {
   "ok": true,
   "solver": "MANIFOLD",
   "watertight": true,
   "tris": 6742,
   "error": null,
   "non_manifold_edges": 0,
   "boundary_edges": 0
  },
  "print_stl": "park\\print.stl"
 },
 "next": "render scene.glb (pw.py render, --color material) and compare with an aerial photo; hand-detail landmarks; credits go in the game's or print's notes"
}
```

Exit code 0.

`scene.glb` is in metres, +Y up, -Z north, with the origin at the box centre. `print.stl` is millimetres. `credits` holds the lines to ship with anything made from the data. `counts.roofs` (new in 0.2.0) says which roof shapes were built.

### Roofs and building parts

Since 0.2.0, buildings follow OpenStreetMap's Simple 3D Buildings scheme. `roof:shape` gabled, hipped, pyramidal and skillion are built, other shapes are mapped to the nearest one, and the roof height comes from `roof:height`, `roof:levels`, `roof:angle` or a 30 degree pitch. `min_height` and `building:min_level` lift a part off the ground, and `building:part` areas replace the outline they stand in. In a print, a lifted part stands on the ground, since nothing prints in mid-air.

This run used the same invented extract plus a few more ways. A house has `height` 9 and a gabled roof with `roof:height` 3. A two-level house has a hipped roof of one level, and a building with no height has a pyramidal roof. A church outline is drawn by two `building:part` areas: a gabled nave 10 m high, and a tower from `min_height` 4 to 18 m with a 6 m pyramidal roof.

```sh
python pw.py place --bbox 40.0000,-75.0000,40.0010,-74.9987 --dem flat --res 2 --out town --print-mm 60
```

```text
{
 "ok": true,
 "out": "town",
 "scene": "town\\scene.glb",
 "bbox": [
  40.0,
  -75.0,
  40.001,
  -74.9987
 ],
 "center": [
  40.0005,
  -74.99935
 ],
 "size_m": [
  111.0,
  111.0
 ],
 "grid": [
  56,
  56
 ],
 "res_m": 2.0,
 "dem": "flat",
 "relief_m": 0.0,
 "elevation_min_m": 0.0,
 "counts": {
  "water_points_flattened": 0,
  "buildings": 6,
  "building_height_source": {
   "osm height": 4,
   "levels": 1,
   "default": 1
  },
  "roofs": {
   "flat": 1,
   "gabled": 2,
   "hipped": 1,
   "pyramidal": 2
  },
  "road_segments": 1,
  "trees": 1,
  "ground_cells": {
   "default": 869,
   "park": 2156
  }
 },
 "frame": "glTF: metres, +Y up, -Z north, +X east, origin at the bbox centre, y=0 at the lowest ground",
 "credits": [
  "Map data (c) OpenStreetMap contributors, ODbL 1.0 (openstreetmap.org/copyright)"
 ],
 "notes": [
  "OSM from cache"
 ],
 "print": {
  "parts_stl": "town\\print_parts.stl",
  "tris": 6816,
  "size_mm": [
   60.0,
   60.0,
   17.6
  ],
  "scale": "1:1851",
  "exaggerate": 1.5,
  "base_mm": 3.0,
  "buildings_dropped_under_min_feature": 0,
  "note": "overlapping closed shells; slicers union them, but run union for one manifold solid",
  "union": {
   "ok": true,
   "solver": "EXACT (MANIFOLD dropped operands)+voxel",
   "watertight": true,
   "tris": 451640,
   "error": null,
   "non_manifold_edges": 0,
   "boundary_edges": 0
  },
  "print_stl": "town\\print.stl"
 },
 "next": "render scene.glb (pw.py render, --color material) and compare with an aerial photo; hand-detail landmarks; credits go in the game's or print's notes"
}
```

Exit code 0.

Six buildings, not seven: the church outline is drawn by its two parts. The print's union fell back from Manifold to EXACT and a voxel pass here, which is why the tile has far more triangles than the park's. On a real European old town (development log, 2026-10-17, not rerun by the program) `place` built 229 buildings with 82 roofs.

## inspect

```sh
python pw.py inspect park/scene.glb --fast
```

```text
{
 "file": "park\\scene.glb",
 "objects": 6,
 "tris": 6196,
 "verts": 3458,
 "bbox_min": [
  -55.50565,
  -55.51731,
  -0.3
 ],
 "bbox_max": [
  55.50565,
  55.51731,
  7.0
 ],
 "dims": [
  111.01131,
  111.03461,
  7.3
 ],
 "units_note": "Blender units; metres unless the source used other units (an STL in mm reads as 1000x too big)",
 "materials": [
  "buildings",
  "ground_default",
  "ground_park",
  "roads",
  "tree_trunks",
  "trees"
 ],
 "images": [],
 "max_image_px": 0,
 "uv_missing": [
  "ground_park",
  "ground_default",
  "roads",
  "buildings",
  "trees",
  "tree_trunks"
 ],
 "armatures": 0,
 "actions": 0,
 "cameras": 0,
 "lights": 0,
 "unapplied_scale": [],
 "seconds": "<s>",
 "object_rows": [
  {
   "name": "ground_park",
   "tris": 4312,
   "verts": 2250,
   "faces": 4312,
   "materials": [
    "ground_park"
   ],
   "uv_layers": [],
   "color_attributes": [],
   "modifiers": [],
   "scale": [
    1.0,
    1.0,
    1.0
   ],
   "shape_keys": 0
  },
  {
   "name": "ground_default",
   "tris": 1738,
   "verts": 1072,
   "faces": 1738,
   "materials": [
    "ground_default"
   ],
   "uv_layers": [],
   "color_attributes": [],
   "modifiers": [],
   "scale": [
    1.0,
    1.0,
    1.0
   ],
   "shape_keys": 0
  },
  {
   "name": "roads",
   "tris": 110,
   "verts": 112,
   "faces": 110,
   "materials": [
    "roads"
   ],
   "uv_layers": [],
   "color_attributes": [],
   "modifiers": [],
   "scale": [
    1.0,
    1.0,
    1.0
   ],
   "shape_keys": 0
  },
  {
   "name": "buildings",
   "tris": 12,
   "verts": 8,
   "faces": 12,
   "materials": [
    "buildings"
   ],
   "uv_layers": [],
   "color_attributes": [],
   "modifiers": [],
   "scale": [
    1.0,
    1.0,
    1.0
   ],
   "shape_keys": 0
  },
  {
   "name": "trees",
   "tris": 12,
   "verts": 8,
   "faces": 12,
   "materials": [
    "trees"
   ],
   "uv_layers": [],
   "color_attributes": [],
   "modifiers": [],
   "scale": [
    1.0,
    1.0,
    1.0
   ],
   "shape_keys": 0
  },
  {
   "name": "tree_trunks",
   "tris": 12,
   "verts": 8,
   "faces": 12,
   "materials": [
    "tree_trunks"
   ],
   "uv_layers": [],
   "color_attributes": [],
   "modifiers": [],
   "scale": [
    1.0,
    1.0,
    1.0
   ],
   "shape_keys": 0
  }
 ],
 "ok": true,
 "action": "inspect",
 "blender": "5.2.1 LTS",
 "backend": "blender",
 "file_bytes": 155132
}
```

Exit code 0.

`--fast` skips the topology pass (boundary and non-manifold edges, parts, volume). Without it, edges are counted on welded positions, because glTF and STL store a vertex per face when normals are split, which would make every closed mesh look open.

## check

```sh
python pw.py check park/scene.glb --target game-roblox --real-size-m 110
```

```text
{
 "ok": false,
 "target": "game-roblox",
 "status": "fail",
 "results": [
  {
   "rule": "max_tris",
   "status": "pass",
   "detail": "6196 tris (limit 20000)"
  },
  {
   "rule": "max_tris_per_object",
   "status": "pass",
   "detail": "ground_park has 4312 tris (limit 20000)"
  },
  {
   "rule": "max_materials",
   "status": "warn",
   "detail": "6 materials (limit 1)"
  },
  {
   "rule": "max_image_px",
   "status": "pass",
   "detail": "largest texture 0 px (limit 1024)"
  },
  {
   "rule": "require_uvs",
   "status": "fail",
   "detail": "objects without UVs: ground_park, ground_default, roads, buildings, trees, tree_trunks"
  },
  {
   "rule": "real_scale",
   "status": "pass",
   "detail": "longest side 111 m vs expected 110 m (x1.01)"
  }
 ],
 "advice": [
  "20,000 triangles per mesh (create.roblox.com specifications, checked 2026-10-11; vendors quote 21,000, test the importer). Split bigger models into several MeshParts.",
  "One material per mesh; SurfaceAppearance takes colour, normal (OpenGL, Y+), roughness, metalness and an optional emissive mask (create.roblox.com surface-appearance, checked 2026-10-17).",
  "Textures upload up to 4096 px, but Roblox's budget tops out at 1024 px per map (about 256 px per 2x2x2 studs); rigid-accessory non-colour maps at most 256 px (create.roblox.com texture-specifications and rigid-accessory specifications, checked 2026-10-17).",
  "1 stud = 0.28 m: a 1.8 m person is about 6.4 studs. Model in studs (Blender Unit System None) or set the Importer's Scale Unit to the file's unit; FBX: Apply Scalings = FBX Unit Scale, Add Leaf Bones off (create.roblox.com blender and importer pages, checked 2026-10-17).",
  "At most 4 bone influences per vertex, root joint at the origin, no zero-thickness surfaces. CollisionFidelity Box or Hull for props."
 ],
 "inspect": {
  "tris": 6196,
  "objects": 6,
  "dims": [
   111.01131,
   111.03461,
   7.3
  ],
  "watertight": false,
  "parts": 6,
  "materials": [
   "buildings",
   "ground_default",
   "ground_park",
   "roads",
   "tree_trunks",
   "trees"
  ],
  "max_image_px": 0,
  "backend": "blender",
  "blender": "5.2.1 LTS",
  "thickness": null
 }
}
```

Exit code 1.

The rules and where each number comes from: [How checks decide](How-Checks-Decide).

### Wall thickness

Since 0.2.0, a print target (`print-fdm`, `print-resin`) measures wall thickness when Blender is found, instead of reporting `min_feature` as unchecked. Two meshes in millimetres: a 20 mm block, then the same block with a fin 0.5 mm thick standing beside it.

```sh
python pw.py check block.stl --target print-fdm
```

```text
{
 "ok": true,
 "target": "print-fdm",
 "status": "pass",
 "results": [
  {
   "rule": "max_tris",
   "status": "pass",
   "detail": "12 tris (limit 1000000)"
  },
  {
   "rule": "require_watertight",
   "status": "pass",
   "detail": "boundary edges 0, non-manifold edges 0"
  },
  {
   "rule": "single_part",
   "status": "pass",
   "detail": "1 separate parts (loose pieces print as separate islands or fall off)"
  },
  {
   "rule": "max_dims",
   "status": "pass",
   "detail": "size [20.0, 20.0, 20.0] mm (largest allowed [256, 256, 256] mm; rotation is allowed)"
  },
  {
   "rule": "min_feature",
   "status": "pass",
   "detail": "0.0% of the surface is thinner than 0.9 mm (thinnest None, 5th percentile None; 48 sample points)"
  }
 ],
 "advice": [
  "Walls at least 2 perimeters (about 0.9 mm), better 1.2 to 1.6 mm. Details under 0.5 mm vanish.",
  "Overhangs past about 45 degrees need support; chamfer rather than fillet bed-facing edges; 0.3 mm clearance for parts that move or slot together (Prusa guide).",
  "Too big for the bed: split with pins (3 mm, 0.2 mm clearance) or the slicer's Cut tool.",
  "Hand the slicer a 3MF when a printer-specific skill or the slicer CLI is available; the STL stays the verified artefact."
 ],
 "inspect": {
  "tris": 12,
  "objects": 1,
  "dims": [
   20.0,
   20.0,
   20.0
  ],
  "watertight": true,
  "parts": 1,
  "materials": [],
  "max_image_px": 0,
  "backend": "blender",
  "blender": "5.2.1 LTS",
  "thickness": {
   "minimum": 0.9,
   "samples": 48,
   "thin_fraction": 0.0,
   "thinnest": null,
   "p05": null,
   "method": "inward rays from 48 surface points, area-weighted",
   "thin_spots": []
  }
 }
}
```

Exit code 0. No wall of the block is under 0.9 mm.

The block with the fin:

```sh
python pw.py check fin.stl --target print-fdm
```

```text
{
 "ok": true,
 "target": "print-fdm",
 "status": "warn",
 "results": [
  {
   "rule": "max_tris",
   "status": "pass",
   "detail": "24 tris (limit 1000000)"
  },
  {
   "rule": "require_watertight",
   "status": "pass",
   "detail": "boundary edges 0, non-manifold edges 0"
  },
  {
   "rule": "single_part",
   "status": "warn",
   "detail": "2 separate parts (loose pieces print as separate islands or fall off)"
  },
  {
   "rule": "max_dims",
   "status": "pass",
   "detail": "size [50.0, 20.0, 20.0] mm (largest allowed [256, 256, 256] mm; rotation is allowed)"
  },
  {
   "rule": "min_feature",
   "status": "warn",
   "detail": "24.0% of the surface is thinner than 0.9 mm (thinnest 0.5, 5th percentile 0.5; 96 sample points): 0.5 mm at [35.597, 0.5, 4.663]; 0.5 mm at [42.592, 0.5, 19.973]; 0.5 mm at [39.22, 0.5, 10.376]"
  }
 ],
 "advice": [
  "Walls at least 2 perimeters (about 0.9 mm), better 1.2 to 1.6 mm. Details under 0.5 mm vanish.",
  "Overhangs past about 45 degrees need support; chamfer rather than fillet bed-facing edges; 0.3 mm clearance for parts that move or slot together (Prusa guide).",
  "Too big for the bed: split with pins (3 mm, 0.2 mm clearance) or the slicer's Cut tool.",
  "Hand the slicer a 3MF when a printer-specific skill or the slicer CLI is available; the STL stays the verified artefact."
 ],
 "inspect": {
  "tris": 24,
  "objects": 1,
  "dims": [
   50.0,
   20.0,
   20.0
  ],
  "watertight": true,
  "parts": 2,
  "materials": [],
  "max_image_px": 0,
  "backend": "blender",
  "blender": "5.2.1 LTS",
  "thickness": {
   "minimum": 0.9,
   "samples": 96,
   "thin_fraction": 0.2396,
   "thinnest": 0.5,
   "p05": 0.5,
   "method": "inward rays from 96 surface points, area-weighted",
   "thin_spots": [
    {
     "at": [
      35.597,
      0.5,
      4.663
     ],
     "thickness": 0.5
    },
    {
     "at": [
      42.592,
      0.5,
      19.973
     ],
     "thickness": 0.5
    },
    {
     "at": [
      39.22,
      0.5,
      10.376
     ],
     "thickness": 0.5
    },
    {
     "at": [
      49.683,
      0.0,
      1.014
     ],
     "thickness": 0.5
    },
    {
     "at": [
      33.021,
      0.5,
      19.899
     ],
     "thickness": 0.5
    }
   ]
  }
 }
}
```

Exit code 0.

The fin's two large faces are about a quarter of the surface, so 24% of the sample points are thinner than the 0.9 mm rule. `thin_spots` lists where: x from 30 to 50 mm is the fin. A thin wall is a warning, not a failure, so the exit code stays 0. The block took 48 sample points and the fin file 96. The pass takes up to `--thickness-samples` points (20,000), but at most four per triangle, and these meshes have 12 and 24. `thinnest` is `null` when no ray found the far wall within four times the minimum.

`--no-thickness` skips the pass:

```sh
python pw.py check fin.stl --target print-fdm --no-thickness
```

```text
{
 "ok": true,
 "target": "print-fdm",
 "status": "warn",
 "results": [
  {
   "rule": "max_tris",
   "status": "pass",
   "detail": "24 tris (limit 1000000)"
  },
  {
   "rule": "require_watertight",
   "status": "pass",
   "detail": "boundary edges 0, non-manifold edges 0"
  },
  {
   "rule": "single_part",
   "status": "warn",
   "detail": "2 separate parts (loose pieces print as separate islands or fall off)"
  },
  {
   "rule": "max_dims",
   "status": "pass",
   "detail": "size [50.0, 20.0, 20.0] mm (largest allowed [256, 256, 256] mm; rotation is allowed)"
  },
  {
   "rule": "min_feature",
   "status": "unchecked",
   "detail": "skipped (--no-thickness): render it and look for parts thinner than 0.9 mm"
  }
 ],
 "advice": [
  "Walls at least 2 perimeters (about 0.9 mm), better 1.2 to 1.6 mm. Details under 0.5 mm vanish.",
  "Overhangs past about 45 degrees need support; chamfer rather than fillet bed-facing edges; 0.3 mm clearance for parts that move or slot together (Prusa guide).",
  "Too big for the bed: split with pins (3 mm, 0.2 mm clearance) or the slicer's Cut tool.",
  "Hand the slicer a 3MF when a printer-specific skill or the slicer CLI is available; the STL stays the verified artefact."
 ],
 "inspect": {
  "tris": 24,
  "objects": 1,
  "dims": [
   50.0,
   20.0,
   20.0
  ],
  "watertight": true,
  "parts": 2,
  "materials": [],
  "max_image_px": 0,
  "backend": "blender",
  "blender": "5.2.1 LTS",
  "thickness": null
 }
}
```

Exit code 0.

Since 0.2.1 the detail says the pass was skipped; 0.2.0 printed "not measured (needs Blender)" here although Blender was found.

## convert

```sh
python pw.py convert park/scene.glb park/roblox.glb --join --uv --max-tris 5000
```

```text
{
 "path": "park\\roblox.glb",
 "bytes": 127588,
 "tris": 5000,
 "dims": [
  111.011307,
  111.034615,
  7.3
 ],
 "notes": [
  "hierarchy flattened, transforms applied, non-mesh objects removed",
  "Smart UV Project on 1 object(s)"
 ],
 "ok": true,
 "action": "convert",
 "blender": "5.2.1 LTS",
 "seconds": "<s>"
}
```

Exit code 0.

`--size-m X` scales the longest side to X metres, `--ground` and `--center` move the model onto the origin, `--draco` compresses glTF, `--export-scale 1000` writes an OBJ, STL or PLY in millimetres, `--fbx-bake-axes` bakes the axis change into an FBX for Unity. Output formats: glb, gltf, obj, fbx, stl, ply, usd, usda, usdc, usdz, abc, blend.

### Levelling a leaning model

Pixal3D builds a model in the camera's frame, so it leans by the camera's elevation. `--level` (new in 0.2.0) finds the largest flat face of the model's convex hull within `--max-tilt-deg` (45) of straight down and turns it to face down. `--tilt-deg D` rotates about X by a known angle instead. The test mesh is a 1 by 1 by 2 m block tilted 20 degrees about X; `inspect` on it reports dims of 1.0 by 1.62 by 2.22 m.

```sh
python pw.py convert leaning.stl level.glb --level --ground
python pw.py convert leaning.stl given.glb --tilt-deg -20
```

```text
{
 "path": "level.glb",
 "bytes": 1456,
 "tris": 12,
 "dims": [
  1.0,
  1.0,
  2.0
 ],
 "notes": [
  "levelled by 20.00 deg (hull base)",
  "hierarchy flattened, transforms applied, non-mesh objects removed"
 ],
 "level": {
  "tilt_deg": 20.0,
  "base_share": 0.1,
  "base_normal": [
   0.0,
   0.342,
   -0.9397
  ],
  "how": "hull base"
 },
 "ok": true,
 "action": "convert",
 "blender": "5.2.1 LTS",
 "seconds": "<s>"
}
```

Exit code 0.

and with the angle given:

```text
{
 "path": "given.glb",
 "bytes": 1456,
 "tris": 12,
 "dims": [
  1.0,
  1.0,
  2.0
 ],
 "notes": [
  "levelled by -20.00 deg (given)"
 ],
 "level": {
  "tilt_deg": -20.0,
  "how": "given"
 },
 "ok": true,
 "action": "convert",
 "blender": "5.2.1 LTS",
 "seconds": "<s>"
}
```

Exit code 0.

## render

```sh
python pw.py render park/print.stl --out park/renders --views front,top,iso --size 256
```

```text
{
 "shots": [
  {
   "view": "front",
   "path": "park\\renders\\view_front.png",
   "projection": "ortho",
   "metres_per_px": 0.253072
  },
  {
   "view": "top",
   "path": "park\\renders\\view_top.png",
   "projection": "ortho",
   "metres_per_px": 0.253125
  },
  {
   "view": "iso",
   "path": "park\\renders\\view_iso.png",
   "projection": "perspective"
  }
 ],
 "dims": [
  59.98741,
  60.0,
  7.86335
 ],
 "engine": "BLENDER_WORKBENCH",
 "sheet": {
  "path": "park\\renders\\sheet.png",
  "layout": "3 columns, row-major in the order of shots"
 },
 "ok": true,
 "action": "render",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "next": "Read sheet.png (one image) and judge silhouette, proportions, scale, missing parts, shading artifacts"
}
```

Exit code 0.

Orthographic views report `metres_per_px` (scene units per pixel), so a render can be laid over a blueprint. `sheet.png` holds every view in one image. `--color material` or `texture` and `--engine eevee` or `cycles` change the look.

## lods

```sh
python pw.py lods park/roblox.glb --out park/lods --ratios 1,0.5,0.25
```

```text
{
 "ok": true,
 "lods": [
  {
   "lod": 0,
   "ratio": 1.0,
   "path": "park\\lods\\roblox_LOD0.glb",
   "ok": true,
   "tris": 5000,
   "error": null
  },
  {
   "lod": 1,
   "ratio": 0.5,
   "path": "park\\lods\\roblox_LOD1.glb",
   "ok": true,
   "tris": 2499,
   "error": null
  },
  {
   "lod": 2,
   "ratio": 0.25,
   "path": "park\\lods\\roblox_LOD2.glb",
   "ok": true,
   "tris": 1250,
   "error": null
  }
 ],
 "note": "Unity: name LOD children <name>_LOD0.. for automatic LOD groups; Unreal: import with Auto Generate LODs off and add these; three.js: THREE.LOD"
}
```

Exit code 0.

## printable

The park's game version made printable. In 0.2.0 this open terrain sheet needed `--hollow`; 0.2.1 gives the same watertight solid without it ([Errors and edge cases](Errors-and-Edge-Cases#a-terrain-sheet-in-020-fixed-in-021)).

```sh
python pw.py printable park/roblox.glb park/solid.stl --size-mm 60 --wall-mm 1.2
python pw.py check park/solid.stl --target print-fdm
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

and the check:

```text
{
 "ok": true,
 "target": "print-fdm",
 "status": "warn",
 "results": [
  {
   "rule": "max_tris",
   "status": "pass",
   "detail": "4610 tris (limit 1000000)"
  },
  {
   "rule": "require_watertight",
   "status": "pass",
   "detail": "boundary edges 0, non-manifold edges 0"
  },
  {
   "rule": "single_part",
   "status": "pass",
   "detail": "1 separate parts (loose pieces print as separate islands or fall off)"
  },
  {
   "rule": "max_dims",
   "status": "pass",
   "detail": "size [59.987, 60.0, 4.304] mm (largest allowed [256, 256, 256] mm; rotation is allowed)"
  },
  {
   "rule": "min_feature",
   "status": "warn",
   "detail": "96.4% of the surface is thinner than 0.9 mm (thinnest 0.0717, 5th percentile 0.5997; 18440 sample points): 0.072 mm at [11.55, 12.561, 3.901]; 0.413 mm at [29.992, -22.172, 0.0]; 0.498 mm at [-29.989, 9.491, 0.0]"
  }
 ],
 "advice": [
  "Walls at least 2 perimeters (about 0.9 mm), better 1.2 to 1.6 mm. Details under 0.5 mm vanish.",
  "Overhangs past about 45 degrees need support; chamfer rather than fillet bed-facing edges; 0.3 mm clearance for parts that move or slot together (Prusa guide).",
  "Too big for the bed: split with pins (3 mm, 0.2 mm clearance) or the slicer's Cut tool.",
  "Hand the slicer a 3MF when a printer-specific skill or the slicer CLI is available; the STL stays the verified artefact."
 ],
 "inspect": {
  "tris": 4610,
  "objects": 1,
  "dims": [
   59.98741,
   60.0,
   4.30415
  ],
  "watertight": true,
  "parts": 1,
  "materials": [],
  "max_image_px": 0,
  "backend": "blender",
  "blender": "5.2.1 LTS",
  "thickness": {
   "minimum": 0.9,
   "samples": 18440,
   "thin_fraction": 0.9638,
   "thinnest": 0.0717,
   "p05": 0.5997,
   "method": "inward rays from 18440 surface points, area-weighted",
   "thin_spots": [
    {
     "at": [
      11.55,
      12.561,
      3.901
     ],
     "thickness": 0.072
    },
    {
     "at": [
      29.992,
      -22.172,
      0.0
     ],
     "thickness": 0.413
    },
    {
     "at": [
      -29.989,
      9.491,
      0.0
     ],
     "thickness": 0.498
    },
    {
     "at": [
      -29.989,
      -11.254,
      0.0
     ],
     "thickness": 0.499
    },
    {
     "at": [
      29.986,
      19.336,
      0.0
     ],
     "thickness": 0.502
    }
   ]
  }
 }
}
```

Exit code 0.

The solid is the same as in 0.1.2, but the check now measures its walls. Most of its surface is the ground sheet, thinner than the 0.9 mm FDM rule, so it warns. For a terrain print, `place --print-mm` builds the tile on a base (`base_mm`, 3 mm by default) instead.

### Filling a hollow shell

Image-to-3D models (TRELLIS.2 among them) often arrive as thin double-walled shells: `printable` used to turn them into hollow solids with walls of 0.3 to 0.5 mm. Since 0.2.0 it seals openings up to `--seal-mm` (1 mm), floods the outside and fills whatever the outside cannot reach; `--hollow` keeps the old behaviour. Since 0.2.1 the fill leaves solid models and terrain slabs alone: 0.2.0 counted a solid's own inside as air and could leave it open. The test mesh is a 20 mm box with 0.3 mm walls and air inside, open to the outside through a 0.6 mm slot in its lid.

```sh
python pw.py printable shell.stl shell-filled.stl --size-mm 20 --base-cut-mm 0 --no-planar --voxel-mm 0.1
python pw.py printable shell.stl shell-hollow.stl --size-mm 20 --base-cut-mm 0 --no-planar --voxel-mm 0.1 --hollow
```

```text
{
 "out": {
  "path": "shell-filled.stl",
  "bytes": 20000084
 },
 "steps": [
  "scaled x1 to 20.0 mm (longest)",
  "open surface: solidified 1.00 mm inward",
  "voxel remesh 0.100 mm",
  "hollow shell: filled 7003 mm3 the outside cannot reach (seal 1.00 mm, 0.087 mm cells)"
 ],
 "tris": 400000,
 "dims_mm": [
  20.0,
  20.0,
  20.0
 ],
 "boundary_edges": 0,
 "non_manifold_edges": 0,
 "parts": 1,
 "volume_cm3": 7.997,
 "watertight": true,
 "ok": true,
 "action": "printable",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "next": "render it (pw.py render) and compare with the source; then check --target print-fdm; slicer last"
}
```

Exit code 0.

and with `--hollow`:

```text
{
 "out": {
  "path": "shell-hollow.stl",
  "bytes": 20000084
 },
 "steps": [
  "scaled x1 to 20.0 mm (longest)",
  "open surface: solidified 1.00 mm inward",
  "voxel remesh 0.100 mm"
 ],
 "tris": 400000,
 "dims_mm": [
  20.0,
  20.0,
  20.0
 ],
 "boundary_edges": 0,
 "non_manifold_edges": 0,
 "parts": 1,
 "volume_cm3": 0.696,
 "watertight": true,
 "ok": true,
 "action": "printable",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "next": "render it (pw.py render) and compare with the source; then check --target print-fdm; slicer last"
}
```

Exit code 0.

8.0 cm3 filled against 0.7 cm3 hollow: the 20 mm cube is solid. Grooves narrower than `--seal-mm` fill too.

## 3mf

Packs meshes in millimetres into one 3MF, one object per file, so a multi-colour printer can give each its own filament. Needs trimesh.

```sh
python pw.py 3mf park/print.stl park/solid.stl --out park/two-colours.3mf
```

```text
{
 "ok": true,
 "out": "park\\two-colours.3mf",
 "objects": [
  {
   "name": "print",
   "tris": 6742,
   "watertight": true,
   "dims_mm": [
    59.987,
    60.0,
    7.863
   ]
  },
  {
   "name": "solid",
   "tris": 4610,
   "watertight": true,
   "dims_mm": [
    59.987,
    60.0,
    4.304
   ]
  }
 ],
 "units": "millimetre",
 "note": "geometry only: the slicer applies its defaults; set printer, filament and process there"
}
```

Exit code 0.

## manifest

```sh
python pw.py manifest fountain --add-output park/solid.stl --target print-fdm
python pw.py manifest fountain --add-source https://example.com/ref.png --what "reference photo" --author "A. Person"
python pw.py manifest fountain --validate
```

```text
{
 "ok": true,
 "manifest": "fountain\\manifest.json",
 "status": "brief",
 "outputs": 1,
 "sources": 0,
 "problems": []
}
```

Exit code 0.

Adding a source without `--licence` is recorded, and reported as a problem until it has one:

```text
{
 "ok": false,
 "manifest": "fountain\\manifest.json",
 "status": "brief",
 "outputs": 1,
 "sources": 1,
 "problems": [
  "source without a licence: https://example.com/ref.png"
 ]
}
```

Exit code 1.

### Recording a review

`--review RENDER --verdict V` (new in 0.2.0) records a look at a render, with `--by` (agent or user, default agent). A relative `--review` or `--add-output` path written from inside the asset folder resolves there.

```sh
python pw.py new toy --name "Toy figure" --kind real --route generate --targets video-blockout
python pw.py manifest toy --review turn/sheet.png --verdict "good: front, three-quarter and back read"
```

```text
{
 "ok": true,
 "manifest": "toy\\manifest.json",
 "status": "brief",
 "outputs": 0,
 "sources": 0,
 "problems": []
}
```

Exit code 0.

The manifest's `reviews` afterwards:

```text
{
 "reviews": [
  {
   "render": "turn/sheet.png",
   "verdict": "good: front, three-quarter and back read",
   "by": "agent",
   "date": "2026-10-17"
  }
 ]
}
```

## bpy

Runs your own Blender script headless and returns its output without Blender's log noise. Arguments after `--` reach the script. `hello_bpy.py`:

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

A failing script returns the traceback; see [Errors and edge cases](Errors-and-Edge-Cases#a-bpy-script-fails).

### Options after the script name

Since 0.2.0, `pw.py`'s own options (`--blend`, `--timeout`) may come before or after the script name; in 0.1.2 options written after it went to the script. Everything after `--` still goes to the script.

```sh
python pw.py bpy hello_bpy.py --timeout 120 -- 2.5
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

## texture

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
 "convention": "opengl",
 "note": "luminance-derived approximations (the classic CrazyBump trick), fine for props and terrain, wrong for measured materials; OpenGL = glTF, Blender, Unity; DirectX = Unreal"
}
```

Exit code 0.

## crowd

New in 0.2.0: an army blockout for AI video. Two sides of low-poly soldiers (spear, shield, helmet) with offset walk cycles `march`, `advance`, `charge`, `clash` or `hold`. Per frame it renders inverse depth (one range for the whole shot), a side mask (side A red, side B blue), clay and OpenPose skeletons, then encodes one video per pass and writes `camera.json`, `joints.json` and a contact sheet. `--preview` renders only the first, middle and last frame. A small preview:

```sh
python pw.py crowd --out crowd --size 320x192 --frames 17 --ranks 2 --cols 4 --action clash --preview --pose-min-px 10
```

```text
{
 "out": "crowd",
 "figures": {
  "a": 8,
  "b": 8
 },
 "objects": 208,
 "frames_rendered": 3,
 "frames": 17,
 "fps": 16,
 "size": [
  320,
  192
 ],
 "near_m": 8.0,
 "far_m": 15.95,
 "camera": [
  0.0,
  -8.0,
  6.0
 ],
 "aim": [
  0.0,
  1.1,
  0.8
 ],
 "passes": [
  "depth",
  "mask",
  "clay",
  "pose"
 ],
 "render_seconds": "<s>",
 "ok": true,
 "action": "crowd",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "pose": {
  "frames": 3,
  "skeletons": 48
 },
 "sheet": "crowd\\sheet.png",
 "next": "Read sheet.png: both sides in frame, readable ranks, no figure crossing the camera. Then feed depth.mp4 (and pose.mp4 for the front ranks) to Wan VACE or Fun Control with a start frame repainted from clay frame 1 (polywright hub, 'Crowd and battle blockouts')"
}
```

Exit code 0.

Sizes and lengths a video model cannot take are refused unless `--any-size`:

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

The default shot is 832x480, 81 frames at 16 fps. The full-size numbers on the [Recipes](Recipes#an-army-blockout-for-ai-video) page come from the development log. Options: `--ranks`, `--cols`, `--view side|behind|high` or `--cam x,y,z --aim x,y,z`, `--lens`, `--move static|push|crane|truck`, `--passes`, `--save-blend`, `--gpu`. The skill's `references/crowd-blockouts.md` says which video model takes which pass.

## turnaround

New in 0.2.0: eye-level perspective views of a textured model on flat mid-grey, rendered with Cycles on the CPU, plus `sheet.png`. They are a video model's reference pictures, one figure per picture. The test figure is a box (a 0.3 by 0.2 by 0.8 m body with a 0.2 m head block), scaled to 13 cm.

```sh
python pw.py turnaround figure.stl --out turn --views front,3q,back --size 96x144 --samples 2 --height-m 0.13
```

```text
{
 "shots": [
  {
   "view": "front",
   "path": "turn\\view_front.png",
   "azimuth_deg": 0
  },
  {
   "view": "3q",
   "path": "turn\\view_3q.png",
   "azimuth_deg": 45
  },
  {
   "view": "back",
   "path": "turn\\view_back.png",
   "azimuth_deg": 180
  }
 ],
 "dims_m": [
  0.039,
  0.026,
  0.13
 ],
 "scale": 0.13,
 "lens": 85.0,
 "size": [
  96,
  144
 ],
 "sheet": {
  "path": "turn\\sheet.png",
  "layout": "3 columns, row-major in the order of shots"
 },
 "ok": true,
 "action": "turnaround",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "next": "Read sheet.png next to the source photo: markings, colour, nothing invented. The views are a video model's reference pictures (one figure per picture; H3 --ref)"
}
```

Exit code 0.

Views: front, 3q, side, 3q_back, back, 3q_left, left. Props take `--elev 20`. An unknown view fails inside Blender:

```sh
python pw.py turnaround figure.stl --out turn2 --views top
```

```text
{
 "ok": false,
 "error": "ValueError: unknown view top (known: front, 3q, side, 3q_back, back, 3q_left, left)",
 "trace": "Traceback (most recent call last):\n  File \"plugin\\skills\\polywright\\scripts\\pw_bpy.py\", line 1927, in main\n    res = ACTIONS[action](params)\n  File \"plugin\\skills\\polywright\\scripts\\pw_bpy.py\", line 1504, in act_turnaround\n    raise ValueError(\"unknown view %s (known: %s)\" % (v, \", \".join(TURN_AZ)))\nValueError: unknown view top (known: front, 3q, side, 3q_back, back, 3q_left, left)\n",
 "action": "turnaround",
 "blender": "5.2.1 LTS",
 "seconds": "<s>"
}
```

Exit code 1.

## mark

New in 0.2.0: fixes what image-to-3D bakes wrong on a figure. `--recolour H,S,V` moves the texture's colour to values measured on the photo, `--erase white|red` clears a smeared painted marking on the head's front faces only, `--text T --colour R,G,B` stands a thin text mesh on the head's front, and `--height-m` or `--longest-m` sets the real size. The fixed texture lands beside the output. On the box figure (which has no texture, so only the text and the size apply):

```sh
python pw.py mark figure.stl --out marked.glb --text 2 --colour 0.8,0.1,0.2 --height-m 0.13
```

```text
{
 "dims_m": [
  0.039,
  0.026,
  0.13
 ],
 "scale": 0.13,
 "mark": {
  "text": "2",
  "face_m": [
   0.02535,
   0.01563
  ],
  "letter_h_m": 0.01172,
  "ray_hits": 1080
 },
 "export": {
  "path": "marked.glb",
  "bytes": 17008
 },
 "ok": true,
 "action": "mark",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "next": "turnaround the output and compare it with the photo: the marking's size and place, the colour"
}
```

Exit code 0.

## lineup

New in 0.2.0: stands a few figures on a table with teams on fixed sides and writes colour, clay, inverse depth, a team mask, `lineup.json` with each figure's screen box and `left_to_right`, and looped control videos (`--frames 107,362 --card NAME`). `--preview` writes clay and depth only, at half size. The layout file (paths relative to it; `face` is +x, -x, +y, -y or a heading in degrees, 90 = +x):

```json
{
 "size": [192, 112],
 "lens": 35,
 "cam": [0, -0.6, 0.07],
 "aim": [0, 0, 0.065],
 "backdrop_m": 0.6,
 "figures": [
  {"name": "b1", "file": "marked.glb", "at": [0.12, 0], "face": "-60", "team": "b"},
  {"name": "a1", "file": "marked.glb", "at": [-0.12, 0], "face": "60", "team": "a"}
 ]
}
```

```sh
python pw.py lineup --layout layout.json --out lineup --preview
```

```text
{
 "size": [
  96,
  56
 ],
 "lens": 35.0,
 "cam": [
  0.0,
  -0.6,
  0.07
 ],
 "aim": [
  0,
  0,
  0.065
 ],
 "near_m": 0.2043,
 "far_m": 1.26,
 "depth": "inverse 1/z from 1/far (black) to 1/near (white)",
 "boxes_px": {
  "b1": [
   63,
   18,
   71,
   39
  ],
  "a1": [
   25,
   18,
   33,
   39
  ]
 },
 "passes": {
  "clay": "lineup\\clay.png",
  "depth": "lineup\\depth.png"
 },
 "ok": true,
 "action": "lineup",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "left_to_right": [
  "a1",
  "b1"
 ],
 "next": "Read colour.png: who stands where, every marking readable, nothing cut by the frame. colour.png is a guide frame at 0 (H3 guides). Do not run the looped depth video as a control over moving action: the figures freeze on their spots and double"
}
```

Exit code 0.

The closing hint is a finding from a real film test (2026-10-17): a looped still control over a moving fight freezes the figures on their spots and doubles them, so pass `colour.png` as a guide frame instead.

## match

New in 0.2.0: renders a model from an existing picture's camera, so a designed prop lands exactly where a stand-in was. The model's forward axis is +X and up is +Z. The anchor point (`--anchor-local`, default the origin: a grip) lands on `--anchor-px` at `--depth` metres, and the aim point (a tip) lands exactly on `--aim-px`. With `--still`, it also pastes the render into the picture and writes a blend mask. Write negative coordinates as `--aim-local=-0.8,0,0`. A 1 m spear into a 320 by 192 picture:

```sh
python pw.py match spear.stl --out spear.png --still street.png --anchor-px 120,120 --aim-px 260,80 --aim-local=1,0,0 --depth 2
```

```text
{
 "out": "spear.png",
 "aim_lands": [
  260.0,
  80.0
 ],
 "aim_px": [
  260.0,
  80.0
 ],
 "anchor_lands": [
  120.0,
  120.0
 ],
 "aim_depth_m": 2.269,
 "forward_pitch_deg": 15.28,
 "forward_yaw_deg": 79.27,
 "f_px": 311.1,
 "ok": true,
 "action": "match",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "paste": "spear_paste.png",
 "mask": "spear_mask.png",
 "mask_bbox": [
  109,
  67,
  272,
  133
 ],
 "next": "Read the paste crop at full size: shape, size in frame, aim; then blend inside the mask with a low-denoise image edit (polywright hub, 'Compose a model into a picture')"
}
```

Exit code 0.

`f_px` is the focal length in pixels: width in pixels = `f_px` x diameter / depth, so set `--depth` to match the stand-in's width. `--horizon ROW` sets the camera pitch, `--hide BOX` drops the part of the render in front of the model (a hand), `--mask-add BOX` adds an ellipse to the mask.

## gen

`gen` sends images to a ComfyUI host. The built-in graph is Hunyuan3D-2 (`--image` for one view, plus `--left`, `--back`, `--right` for multi-view); `--workflow FILE` runs any other workflow, in API format or as saved by ComfyUI's editor (a template file works as is). Every run writes `<out>.gen.json` with the host, model, seed and a licence note. The wiki's program cannot run it (it needs a GPU host); runs from the development log are described in [Recipes](Recipes#from-a-photo-to-a-game-prop-and-a-print), and its failure output is on [Errors and edge cases](Errors-and-Edge-Cases#no-comfyui-host).

## union and doctor

`union IN OUT` boolean-unions the closed parts of a file into one solid with Blender's Manifold solver, falling back to EXACT when Manifold drops a part; `place --print-mm` runs it for you (its `union` object above). `doctor` is described on [Getting started](Getting-Started#first-commands).
