The `pw.py` commands with output from the published [1.3.0 release zip](https://github.com/m4bwav/polywright/releases/tag/v1.3.0), rerun on 2026-12-23 on Windows 11 with Blender 5.2.1 (the [verification program](https://github.com/m4bwav/polywright/blob/main/ai-docs/notes/2026-10-26-wiki-verify.py) and its [saved output](https://github.com/m4bwav/polywright/blob/main/ai-docs/notes/2026-12-23-wiki-verify-1.3.0.out.txt)). Each command prints one JSON object. Timings are replaced with `"<s>"`. The examples build on each other: `place` makes `park/`, which the later commands read. The test meshes in the later sections (a block, a leaning box, a box figure, a spear, a box with a flipped face) are small files the program writes first, and the sprite and scene examples build their `.blend` files with `pw.py bpy`.

Exit codes: 0 when the command did what it was asked, 1 when it failed or a check failed, 2 for a usage error (a bad argument, an unknown target). `ok: false` always comes with an `error` or a list of `problems`.

Not every command has a section here. The [command list](Command-List) has all 38 with their options, among them `contacts`, `compare`, `critique`, `specs`, `normalize`, `camplan`, `exposure`, `uvpad`, `light`, `snap`, `skin-fix` and `overlaps`.

New in 1.3.0: [partdiff](#partdiff). Since 1.3.0 `overlaps`, `lods`, `crowd`, `duel` and `lineup` exit with code 1 when a check failed or a file they were asked for was not written. Since 1.3.1 `printable --size-axis height` gives the height you ask for after the base is cut flat. Since 1.3.2 `critique` refuses to count a round for other reference pictures in a folder that already has rounds; give each asset its own `--out`.

New in 0.4.0: [spritecam](#spritecam) and [sprite](#sprite) (game sprites from a model), [inspect --topology](#flipped-faces-and-topology) with its `check` rows and `convert --fix-winding`, crowd's [Mist pass](#mist-beside-depth) and [reserves](#reserves-behind-the-lines). New in 0.3.0: [duel](#duel). 0.3.0 was never tagged; its changes first shipped in the 0.4.0 zip.

New in 0.2.0: [crowd](#crowd), [turnaround](#turnaround), [mark](#mark), [lineup](#lineup), [match](#match). Changed in 0.2.0: [place](#roofs-and-building-parts) builds roofs and building parts, [check](#wall-thickness) measures wall thickness, [convert](#levelling-a-leaning-model) levels leaning models, [printable](#filling-a-hollow-shell) fills hollow shells, [manifest](#recording-a-review) records reviews, and [bpy](#options-after-the-script-name) takes its own options after the script name.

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
   "tris": 453884,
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
 "bones": [],
 "fps": 24.0,
 "clips": {},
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

### Flipped faces and topology

New in 0.4.0: `--topology` (Blender) adds face sides (tris, quads, n-gons), poles by edge count, flipped faces (`winding_mismatch`: edges where two faces wind against each other), faces stacked on the same corners, zero-area faces, loose edges and vertices, and the UV texel spread when the mesh has UVs, for the whole file and per object. The test mesh is a 1 m box written as a GLB with one of its twelve triangles wound backwards:

```sh
python pw.py inspect flipped.glb --topology
```

```text
{
 "file": "flipped.glb",
 "objects": 1,
 "tris": 12,
 "verts": 8,
 "bbox_min": [
  0.0,
  0.0,
  0.0
 ],
 "bbox_max": [
  1.0,
  1.0,
  1.0
 ],
 "dims": [
  1.0,
  1.0,
  1.0
 ],
 "units_note": "Blender units; metres unless the source used other units (an STL in mm reads as 1000x too big)",
 "materials": [
  "box"
 ],
 "images": [],
 "max_image_px": 0,
 "uv_missing": [
  "box"
 ],
 "armatures": 0,
 "actions": 0,
 "bones": [],
 "fps": 24.0,
 "clips": {},
 "cameras": 0,
 "lights": 0,
 "unapplied_scale": [],
 "seconds": "<s>",
 "boundary_edges": 0,
 "non_manifold_edges": 0,
 "parts": 1,
 "watertight": true,
 "volume": 1.0,
 "inside_out": [],
 "object_rows": [
  {
   "name": "box",
   "tris": 12,
   "verts": 8,
   "faces": 12,
   "materials": [
    "box"
   ],
   "uv_layers": [],
   "color_attributes": [],
   "modifiers": [],
   "scale": [
    1.0,
    1.0,
    1.0
   ],
   "shape_keys": 0,
   "boundary_edges": 0,
   "non_manifold_edges": 0,
   "parts": 1,
   "volume": 1.0,
   "inside_out": false,
   "topology": {
    "tris": 12,
    "quads": 0,
    "ngons": 0,
    "quad_share": 0.0,
    "poles": {
     "5": 4
    },
    "max_pole_valence": 5,
    "winding_mismatch": 3,
    "duplicate_faces": 0,
    "zero_area_faces": 0,
    "loose_edges": 0,
    "loose_verts": 0
   }
  }
 ],
 "topology": {
  "tris": 12,
  "quads": 0,
  "ngons": 0,
  "winding_mismatch": 3,
  "duplicate_faces": 0,
  "zero_area_faces": 0,
  "loose_edges": 0,
  "loose_verts": 0,
  "quad_share": 0.0,
  "poles": {
   "5": 4
  },
  "max_pole_valence": 5
 },
 "ok": true,
 "action": "inspect",
 "blender": "5.2.1 LTS",
 "backend": "blender",
 "file_bytes": 956
}
```

Exit code 0.

The one flipped triangle shows as 3 mismatched edges. The box still reads `watertight: true` with a volume of 1.0: winding is not part of the watertight test. `check` against a game, web or AR target turns it into a warning row (here the check fails anyway, on the missing UVs):

```sh
python pw.py check flipped.glb --target web-threejs
```

```text
{
 "ok": false,
 "target": "web-threejs",
 "status": "fail",
 "results": [
  {
   "rule": "max_tris",
   "status": "pass",
   "detail": "12 tris (limit 150000)"
  },
  {
   "rule": "max_image_px",
   "status": "pass",
   "detail": "largest texture 0 px (limit 2048)"
  },
  {
   "rule": "require_uvs",
   "status": "fail",
   "detail": "objects without UVs: box"
  },
  {
   "rule": "max_winding_mismatch",
   "status": "warn",
   "detail": "3 edges where two faces wind against each other (flipped faces: a renderer that culls back faces shows holes there); pw.py convert --fix-winding flips them back"
  },
  {
   "rule": "max_duplicate_faces",
   "status": "pass",
   "detail": "0 faces share all corners with another face (double-sided copies or stacked faces: they z-fight and cost twice)"
  },
  {
   "rule": "max_uv_spread",
   "status": "pass",
   "detail": "no UVs to judge"
  },
  {
   "rule": "max_file_mb",
   "status": "pass",
   "detail": "0.00 MB (limit 10 MB)"
  }
 ],
 "advice": [
  "GLB with meshopt or Draco geometry and KTX2 textures: `gltf-transform optimize in.glb out.glb --compress meshopt --texture-compress ktx2 --join-named false`, then gltf_validator. optimize joins named meshes and flattens the scene by default, which merges the parts code needs (gltf-transform 4.5.1 `optimize -h`: --join-named and --flatten default true, checked 2026-10-17).",
  "1 unit = 1 m, +Y up, front faces +Z (glTF spec). Origin at the bottom centre for product models.",
  "The 10 MB and 150k triangle figures are a page-weight choice, not a spec; the threewright plugin checks the page itself.",
  "Topology warnings (pw.py inspect --topology, added 2026-10-22): flipped faces (edges two faces wind the same way) show as holes where the renderer culls back faces (Conlan, The Blender Python API, ch. 4); faces with identical corners z-fight (Procedural 3D Modeling Using Geometry Nodes, troubleshooting); on 22 real meshes, flipped faces were in 9 of 13 AI-generated ones and recalculating normals cleared every one.",
  "UV texel spread: p95/p5 of each face's texel density against the mesh mean, area-weighted; even density unless a part deliberately gets more (Squeaky Clean Topology in Blender, UV chapter). The 2.5 line is uncalibrated: 3 of 10 real UV-mapped meshes went over it (a UV sphere's poles, Suzanne, one car part)."
 ],
 "inspect": {
  "tris": 12,
  "objects": 1,
  "dims": [
   1.0,
   1.0,
   1.0
  ],
  "watertight": true,
  "parts": 1,
  "materials": [
   "box"
  ],
  "max_image_px": 0,
  "backend": "blender",
  "blender": "5.2.1 LTS",
  "topology": {
   "tris": 12,
   "quads": 0,
   "ngons": 0,
   "winding_mismatch": 3,
   "duplicate_faces": 0,
   "zero_area_faces": 0,
   "loose_edges": 0,
   "loose_verts": 0,
   "quad_share": 0.0,
   "poles": {
    "5": 4
   },
   "max_pole_valence": 5
  }
 }
}
```

Exit code 1.

`convert --fix-winding` flips the faces that wind against their neighbours (per connected part the larger surface wins), keeping vertices, UVs and normals, and reports `faces_flipped`:

```sh
python pw.py convert flipped.glb fixed.glb --fix-winding
python pw.py inspect fixed.glb --topology
```

```text
{
 "path": "fixed.glb",
 "bytes": 1516,
 "tris": 12,
 "dims": [
  1.0,
  1.0,
  1.0
 ],
 "notes": [
  "hierarchy flattened, transforms applied, non-mesh objects removed",
  "1 face(s) flipped to agree with their neighbours"
 ],
 "faces_flipped": 1,
 "ok": true,
 "action": "convert",
 "blender": "5.2.1 LTS",
 "seconds": "<s>"
}
```

Exit code 0.

```text
{
 "file": "fixed.glb",
 "objects": 1,
 "tris": 12,
 "verts": 24,
 "bbox_min": [
  0.0,
  0.0,
  0.0
 ],
 "bbox_max": [
  1.0,
  1.0,
  1.0
 ],
 "dims": [
  1.0,
  1.0,
  1.0
 ],
 "units_note": "Blender units; metres unless the source used other units (an STL in mm reads as 1000x too big)",
 "materials": [
  "box"
 ],
 "images": [],
 "max_image_px": 0,
 "uv_missing": [
  "box"
 ],
 "armatures": 0,
 "actions": 0,
 "cameras": 0,
 "lights": 0,
 "unapplied_scale": [],
 "seconds": "<s>",
 "boundary_edges": 0,
 "non_manifold_edges": 0,
 "parts": 1,
 "watertight": true,
 "volume": 1.0,
 "inside_out": [],
 "object_rows": [
  {
   "name": "box",
   "tris": 12,
   "verts": 24,
   "faces": 12,
   "materials": [
    "box"
   ],
   "uv_layers": [],
   "color_attributes": [],
   "modifiers": [],
   "scale": [
    1.0,
    1.0,
    1.0
   ],
   "shape_keys": 0,
   "boundary_edges": 0,
   "non_manifold_edges": 0,
   "parts": 1,
   "volume": 1.0,
   "inside_out": false,
   "topology": {
    "tris": 12,
    "quads": 0,
    "ngons": 0,
    "quad_share": 0.0,
    "poles": {
     "5": 4
    },
    "max_pole_valence": 5,
    "winding_mismatch": 0,
    "duplicate_faces": 0,
    "zero_area_faces": 0,
    "loose_edges": 0,
    "loose_verts": 0
   }
  }
 ],
 "topology": {
  "tris": 12,
  "quads": 0,
  "ngons": 0,
  "winding_mismatch": 0,
  "duplicate_faces": 0,
  "zero_area_faces": 0,
  "loose_edges": 0,
  "loose_verts": 0,
  "quad_share": 0.0,
  "poles": {
   "5": 4
  },
  "max_pole_valence": 5
 },
 "ok": true,
 "action": "inspect",
 "blender": "5.2.1 LTS",
 "backend": "blender",
 "file_bytes": 1516
}
```

Exit code 0. `winding_mismatch` is 0 again. The fixed file has 24 vertices where the source had 8; `inspect` counts edges on welded positions, so the two topology reports still compare.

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
   "rule": "max_winding_mismatch",
   "status": "pass",
   "detail": "0 edges where two faces wind against each other (flipped faces: a renderer that culls back faces shows holes there); pw.py convert --fix-winding flips them back"
  },
  {
   "rule": "max_duplicate_faces",
   "status": "pass",
   "detail": "0 faces share all corners with another face (double-sided copies or stacked faces: they z-fight and cost twice)"
  },
  {
   "rule": "max_ngons",
   "status": "pass",
   "detail": "0 faces with more than four sides (importers triangulate them their own way)"
  },
  {
   "rule": "max_uv_spread",
   "status": "pass",
   "detail": "no UVs to judge"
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
  "At most 4 bone influences per vertex, root joint at the origin, no zero-thickness surfaces. CollisionFidelity Box or Hull for props.",
  "Topology warnings (pw.py inspect --topology, added 2026-10-22): flipped faces (edges two faces wind the same way) show as holes where the renderer culls back faces (Conlan, The Blender Python API, ch. 4); faces with identical corners z-fight (Procedural 3D Modeling Using Geometry Nodes, troubleshooting); on 22 real meshes, flipped faces were in 9 of 13 AI-generated ones and recalculating normals cleared every one. N-gons: engine importers triangulate them each their own way, so triangulate or quad them before export.",
  "UV texel spread: p95/p5 of each face's texel density against the mesh mean, area-weighted; even density unless a part deliberately gets more (Squeaky Clean Topology in Blender, UV chapter). The 2.5 line is uncalibrated: 3 of 10 real UV-mapped meshes went over it (a UV sphere's poles, Suzanne, one car part)."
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
  "topology": {
   "tris": 6196,
   "quads": 0,
   "ngons": 0,
   "winding_mismatch": 0,
   "duplicate_faces": 0,
   "zero_area_faces": 0,
   "loose_edges": 0,
   "loose_verts": 0,
   "quad_share": 0.0,
   "poles": {
    "5": 8,
    "6": 2732
   },
   "max_pole_valence": 6
  }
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
  "blender": "5.2.1 LTS"
 }
}
```

Exit code 0.

Since 0.2.1 the detail says the pass was skipped; 0.2.0 printed "not measured (needs Blender)" here although Blender was found.

## convert

`--fix-winding` (0.4.0) is shown under [Flipped faces and topology](#flipped-faces-and-topology).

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
 "topology": {
  "before": {
   "faces": 6196,
   "boundary_edges": 332,
   "non_manifold_edges": 0,
   "components": 5
  },
  "after": {
   "faces": 5000,
   "boundary_edges": 358,
   "non_manifold_edges": 0,
   "components": 5
  }
 },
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
   "date": "2026-12-23"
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

### Taking out baked light

`--delight` divides out broad light baked into a photo before the other maps: a blur of 1/8 the image in linear light, rescaled to the median. It writes `<name>_albedo.png`, which the height, normal and roughness maps then use. It shipped in 0.5.0; the 0.5.1 CHANGELOG correction records that history. The test image is a checker lit from dark at the left to bright at the right:

```sh
python pw.py texture lit.png --out lit --delight
```

```text
{
 "ok": true,
 "maps": {
  "albedo_delit": "lit\\lit_albedo.png",
  "height": "lit\\lit_height.png",
  "normal": "lit\\lit_normal_opengl.png",
  "roughness": "lit\\lit_roughness.png"
 },
 "seam_rank": {
  "h": 93.8,
  "v": 93.8,
  "warning": "the wrap edge is among the sharpest jumps in the image: it will show a seam when tiled; try --seamless"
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
 "next": "Read sheet.png: both sides in frame, readable ranks, no figure crossing the camera. Then feed depth.mp4 (and pose.mp4 for the front ranks) to the video model's control (Wan VACE, Fun Control, H3) with a start frame repainted from clay frame 1 (polywright hub, 'Crowd and battle blockouts')"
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

The default shot is 832x480, 81 frames at 16 fps. The full-size numbers on the [Recipes](Recipes#an-army-blockout-for-ai-video) page come from the development log. Options: `--ranks`, `--cols`, `--view side|behind|high` or `--cam x,y,z --aim x,y,z`, `--lens`, `--move static|push|crane|truck`, `--passes`, `--save-blend`, `--gpu`. The skill's `references/crowd-blockouts.md` says which video model takes which pass. Since 0.4.0 the videos are encoded through Blender's own FFmpeg when no `ffmpeg` is on `PATH`.

### Mist beside depth

New in 0.4.0: `--passes depth,mist` adds Blender's Mist pass from the same render, over the same range, inverted to near white and written as 16-bit grey PNGs in `mist/` plus `mist.mp4`. The depth frames do not change when Mist rides along (the repository's tests compare them pixel for pixel). Since 0.5.0 the `next` hint names only the passes the run wrote:

```sh
python pw.py crowd --out mist --size 320x192 --frames 17 --ranks 2 --cols 4 --passes depth,mist --preview
```

```text
{
 "out": "mist",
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
 "near_m": 15.8,
 "far_m": 43.43,
 "camera": [
  0.0,
  -29.67,
  6.0
 ],
 "aim": [
  0.0,
  1.1,
  0.8
 ],
 "passes": [
  "depth",
  "mist"
 ],
 "render_seconds": "<s>",
 "ok": true,
 "action": "crowd",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "sheet": "mist\\sheet.png",
 "next": "Read sheet.png: both sides in frame, readable ranks, no figure crossing the camera. Then feed depth.mp4 or mist.mp4 to the video model's control (Wan VACE, Fun Control, H3) with a start frame repainted from clay frame 1 (polywright hub, 'Crowd and battle blockouts')"
}
```

Exit code 0. The program then read the folder and the first frame's PNG header:

```text
mist/: 0001.png, 0009.png, 0017.png
mist/0001.png bit depth 16, colour type 0 (0 = grey)
```

Mist maps plain distance, not 1/z, so near ranks get fewer tones than in the depth pass. In one blind test on a local MiniMax H3 graph (a crowd push-in, two seeds) Mist was picked over inverse depth both times; on a two-figure duel the two held the blockout about equally (development log, 2026-10-23 and 2026-10-25). Render both for wide crowds and keep the better take.

### Reserves behind the lines

New in 0.4.0: `--scatter N` stands about N figures per side behind its last rank, scattered by Geometry Nodes with at least `--scatter-gap` (1.2 m) between them over `--scatter-depth` (25 m). They are instances, so they add no render time, carry their side's colour in mask and clay, and get no skeletons. With `--view behind` the camera stands in side A's rear, so only side B gets them:

```sh
python pw.py crowd --out reserves --size 320x192 --frames 17 --ranks 2 --cols 6 --view behind --passes mask --scatter 60 --preview
```

```text
{
 "out": "reserves",
 "figures": {
  "a": 12,
  "b": 12
 },
 "objects": 312,
 "frames_rendered": 3,
 "frames": 17,
 "fps": 16,
 "size": [
  320,
  192
 ],
 "near_m": 15.57,
 "far_m": 64.04,
 "camera": [
  -32.63,
  3.3,
  6.0
 ],
 "aim": [
  0.0,
  3.3,
  1.0
 ],
 "passes": [
  "mask"
 ],
 "render_seconds": "<s>",
 "scatter": {
  "b": 42
 },
 "scatter_skipped": "side a: the camera stands in its rear",
 "ok": true,
 "action": "crowd",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "sheet": "reserves\\sheet.png",
 "next": "Read sheet.png: both sides in frame, readable ranks, no figure crossing the camera. Then feed a control pass to the video model's control (Wan VACE, Fun Control, H3) with a start frame repainted from clay frame 1 (polywright hub, 'Crowd and battle blockouts')"
}
```

Exit code 0. Asked for 60, side B got 42: the minimum gap drops points.

### Two different sides

New in 0.5.0: side B can differ from side A. `--jitter-b` gives it its own placement jitter (1.5 m or more breaks its ranks into a loose swarm that runs right up to the line instead of halting rank by rank), `--kit-b ""` leaves its figures bare, `--scale-b 0.8` makes them shoulder-high to side A, and `--stagger-b` spreads its charge start (seconds of random delay per figure). Each figure carries only its own side's kit. A loose, bare, shorter horde charging a spear line:

```sh
python pw.py crowd --out horde --size 320x192 --frames 17 --ranks 2 --cols 5 --action charge --jitter-b 1.5 --kit-b "" --scale-b 0.8 --stagger-b 0.4 --passes depth,mask --preview
```

```text
{
 "out": "horde",
 "figures": {
  "a": 10,
  "b": 10
 },
 "objects": 230,
 "frames_rendered": 3,
 "frames": 17,
 "fps": 16,
 "size": [
  320,
  192
 ],
 "near_m": 10.02,
 "far_m": 20.54,
 "camera": [
  0.0,
  -10.51,
  6.0
 ],
 "aim": [
  0.0,
  1.38,
  0.8
 ],
 "passes": [
  "depth",
  "mask"
 ],
 "render_seconds": "<s>",
 "ok": true,
 "action": "crowd",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "sheet": "horde\\sheet.png",
 "next": "Read sheet.png: both sides in frame, readable ranks, no figure crossing the camera. Then feed depth.mp4 to the video model's control (Wan VACE, Fun Control, H3) with a start frame repainted from clay frame 1 (polywright hub, 'Crowd and battle blockouts')"
}
```

Exit code 0. In a video test on 10 spearmen against 10 creatures (the skill's `references/crowd-blockouts.md`, 2026-10-25) the swarm read as no formation and the video model kept it at 0.6 and 0.8 strength, but the smaller height did not carry into the render: say the height in words in the prompt as well.

### Two figures

For a two-figure clash (`--ranks 1 --cols 1`) the default starting gap is too wide and the default far plane stops just past the farthest figure, which turns the field behind the pair black like the sky. The skill's `references/crowd-blockouts.md` (0.5.0) gives a smaller `--gap` and a `--far` past the ground in view:

```sh
python pw.py crowd --out pair --size 320x192 --frames 17 --ranks 1 --cols 1 --action clash --gap 5 --far 40 --passes depth,mist --preview
```

```text
{
 "out": "pair",
 "figures": {
  "a": 1,
  "b": 1
 },
 "objects": 26,
 "frames_rendered": 3,
 "frames": 17,
 "fps": 16,
 "size": [
  320,
  192
 ],
 "near_m": 6.65,
 "far_m": 40.0,
 "camera": [
  0.0,
  -6.5,
  6.0
 ],
 "aim": [
  0.0,
  0.28,
  0.8
 ],
 "passes": [
  "depth",
  "mist"
 ],
 "render_seconds": "<s>",
 "ok": true,
 "action": "crowd",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "sheet": "pair\\sheet.png",
 "next": "Read sheet.png: both sides in frame, readable ranks, no figure crossing the camera. Then feed depth.mp4 or mist.mp4 to the video model's control (Wan VACE, Fun Control, H3) with a start frame repainted from clay frame 1 (polywright hub, 'Crowd and battle blockouts')"
}
```

Exit code 0. `far_m` is the 40 m asked for.

### Mask colours

The mask frames hold exactly three colours: side A red, side B blue, black elsewhere. The program counted the colours of the first mask frame of the preview above:

```text
crowd/mask/0001.png: 3 colours: [0, 0, 0] x49320, [255, 0, 0] x6072, [0, 0, 255] x6048
```

The mask pass has rendered with Workbench anti-aliasing and dither off since 0.5.0. Before, a 9-frame test had 110,089 off-colour pixels on the edges (CHANGELOG).

## duel

New in 0.3.0: a two-fighter previs for AI video controls. A JSON file names the set (a `.blend`, a room script or a floor), the shot's camera, two fighters with marks, facing and poses keyed in seconds (a built-in pose library plus your own, a base plus overrides), blades on the wrists and thrown props. Each frame it renders clay (at twice the size), a Canny of the clay, inverse depth with real and with thick blades, and COCO-18 skeletons with the face points turned from the lens left out. Then it writes one `<name>_<pass>.mp4` per pass, `joints.json`, `camera.json` and a contact sheet at the file's `check_s` seconds. The example ships in the plugin as `skills/polywright/examples/duel.json` with its room script `duel_room.py`: over A's shoulder, B lunges, A parries and ripostes, and B's blade is knocked out of his hand, 73 frames at 24 fps (MiniMax H3's 17k+5).

`--check` validates the file and prints the schedule without Blender:

```sh
python pw.py duel duel.json --check
```

```text
{
 "ok": true,
 "name": "duel_example",
 "out": "duel_example",
 "size": [
  864,
  480
 ],
 "frames": 73,
 "fps": 24,
 "seconds": 3.04,
 "frames_to_render": 73,
 "sheet_frames": [
  1,
  20,
  32,
  47,
  59,
  73
 ],
 "fighters": {
  "A": {
   "mark": [
    0,
    0
   ],
   "facing": 84.3,
   "keys": 5
  },
  "B": {
   "mark": [
    2.0,
    0.2
   ],
   "facing": 264.3,
   "keys": 6
  }
 },
 "check": "valid; nothing rendered"
}
```

Exit code 0. `seconds` here is the clip's length (73 frames at 24 fps), not a timing. A successful `duel` result has no `action` or `blender` fields, including with `--check`. These fields remain unchanged in 0.5.1. A file that does not exist exits 2.

`--preview` renders frame 1, the `check_s` frames and the last frame:

```sh
python pw.py duel duel.json --preview --out duel
```

```text
{
 "ok": true,
 "name": "duel_example",
 "out": "duel",
 "size": [
  864,
  480
 ],
 "frames": 73,
 "fps": 24,
 "seconds": 3.04,
 "frames_to_render": 6,
 "sheet_frames": [
  1,
  20,
  32,
  47,
  59,
  73
 ],
 "fighters": {
  "A": {
   "mark": [
    0,
    0
   ],
   "facing": 84.3,
   "keys": 5
  },
  "B": {
   "mark": [
    2.0,
    0.2
   ],
   "facing": 264.3,
   "keys": 6
  }
 },
 "in_frame": {
  "A": {
   "first": 0.83,
   "last": 0.83
  },
  "B": {
   "first": 1.0,
   "last": 1.0
  }
 },
 "near_m": 1.0,
 "far_m": 12.0,
 "render_seconds": "<s>",
 "pose": {
  "frames": 6,
  "skeletons": 12
 },
 "sheet": "duel\\sheet.png",
 "warnings": [],
 "next": "Read sheet.png: each fighter's facing and the blades at every check time, both ends in frame. Then give the video model one control: depth_thick (holds a back to the camera; try 0.8 strength ending at 0.6), canny (start and end states), or pose (nose and eyes left out when turned away)"
}
```

Exit code 0. `in_frame` is the share of each fighter's 18 joints inside the frame at the first and last frame: A, seen over the shoulder, has 0.83 (15 of 18). `warnings` lists any fighter under half its joints in frame at either end. The skill's lesson L-008: the duel passes hold where the fighters stand and which way they face, but not a kneeling or lying pose; pin those with a guide still. `--save-blend`, `--gpu`, `--samples` and `--any-size` work as in `crowd`.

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
 "trace": "Traceback (most recent call last):\n  File \"plugin\\skills\\polywright\\scripts\\pw_bpy.py\", line 3642, in main\n    res = ACTIONS[action](params)\n  File \"plugin\\skills\\polywright\\scripts\\pw_bpy.py\", line 2663, in act_turnaround\n    raise ValueError(\"unknown view %s (known: %s)\" % (v, \", \".join(TURN_AZ)))\nValueError: unknown view top (known: front, 3q, side, 3q_back, back, 3q_left, left)\n",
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

## spritecam

New in 0.4.0, standard library only: fits a game's orthographic sprite camera (yaw, elevation, pixels per tile) from the ground diamonds already in its data. It reads every `groundBase` with `front`, `left` and `right` corners (image pixels, y down) anywhere in a JSON file, such as a building registry, fits each sprite of the chosen footprint, drops the ones that fit worse than `--max-rms` (4 px), and takes the median. `--like NAME` takes one sprite's footprint centre and scale for the new one. The test registry has five 2x2 sprites drawn by one camera to within 0.8 px, a skewed one, and a 3x3 hall:

```json
{"buildings": [
 {"buildingId": "sawmill", "size": {"x": 2, "y": 2}, "groundBase": {"front": {"x": 48, "y": 66}, "left": {"x": 3.3, "y": 45.0}, "right": {"x": 87.2, "y": 41.0}}},
 {"buildingId": "granary", "size": {"x": 2, "y": 2}, "groundBase": {"front": {"x": 48, "y": 66}, "left": {"x": 2.8, "y": 45.0}, "right": {"x": 88.6, "y": 41.7}}},
 {"buildingId": "smithy", "size": {"x": 2, "y": 2}, "groundBase": {"front": {"x": 48, "y": 66}, "left": {"x": 4.8, "y": 44.1}, "right": {"x": 88.2, "y": 41.1}}},
 {"buildingId": "bakery", "size": {"x": 2, "y": 2}, "groundBase": {"front": {"x": 48, "y": 66}, "left": {"x": 3.0, "y": 44.2}, "right": {"x": 87.9, "y": 41.9}}},
 {"buildingId": "well", "size": {"x": 2, "y": 2}, "groundBase": {"front": {"x": 48, "y": 66}, "left": {"x": 3.0, "y": 43.5}, "right": {"x": 88.0, "y": 41.2}}},
 {"buildingId": "tower", "size": {"x": 2, "y": 2}, "groundBase": {"front": {"x": 50, "y": 90}, "left": {"x": 0, "y": 89}, "right": {"x": 60, "y": 20}}},
 {"buildingId": "hall", "size": {"x": 3, "y": 3}, "groundBase": {"front": {"x": 48, "y": 66}, "left": {"x": -18.9, "y": 33.2}, "right": {"x": 108.2, "y": 29.6}}}
]}
```

```sh
python pw.py spritecam registry.json --out camera.json --tiles 2 --tile-px 48 --tile-m 5 --like sawmill
```

```text
{
 "source": "pw.py spritecam over 5 of 6 2x2 ground diamonds in registry.json (rms <= 4.0 px)",
 "projection": "orthographic",
 "yaw_deg": 41.69,
 "elevation_deg": 33.3,
 "px_per_tile": 30.07,
 "yaw_meaning": "angle of the front-left ground edge from screen-left; front corner at world origin, footprint along +X (to the right corner) and +Y (to the left corner)",
 "canvas_px": [
  96,
  96
 ],
 "render_scale": 8,
 "tile_m": 5.0,
 "footprint_tiles": [
  2,
  2
 ],
 "footprint_centre_px": [
  45.2,
  43.0
 ],
 "sun_dir": [
  -0.75,
  -0.35,
  0.85
 ],
 "spread": {
  "yaw_deg": [
   40.97,
   42.55
  ],
  "elevation_deg": [
   31.91,
   34.18
  ],
  "px_per_tile": [
   29.51,
   30.38
  ]
 },
 "px_per_tile_like": 29.73,
 "ok": true,
 "action": "spritecam",
 "out": "camera.json",
 "next": "pw.py sprite <model.blend> --camera camera.json --out <dir>: renders through this camera"
}
```

Exit code 0. Five of the six 2x2 diamonds fit; the hall has another footprint and is not counted. `camera.json` adds every sprite's own fit, where the skewed tower shows why it was dropped (an rms of 7.75 px):

```text
{
  "source": "pw.py spritecam over 5 of 6 2x2 ground diamonds in registry.json (rms <= 4.0 px)",
  "projection": "orthographic",
  "yaw_deg": 41.69,
  "elevation_deg": 33.3,
  "px_per_tile": 30.07,
  "yaw_meaning": "angle of the front-left ground edge from screen-left; front corner at world origin, footprint along +X (to the right corner) and +Y (to the left corner)",
  "canvas_px": [
    96,
    96
  ],
  "render_scale": 8,
  "tile_m": 5.0,
  "footprint_tiles": [
    2,
    2
  ],
  "footprint_centre_px": [
    45.2,
    43.0
  ],
  "sun_dir": [
    -0.75,
    -0.35,
    0.85
  ],
  "spread": {
    "yaw_deg": [
      40.97,
      42.55
    ],
    "elevation_deg": [
      31.91,
      34.18
    ],
    "px_per_tile": [
      29.51,
      30.38
    ]
  },
  "per_sprite": {
    "sawmill": {
      "px_per_tile": 29.73,
      "yaw_deg": 40.97,
      "elevation_deg": 33.3,
      "rms_px": 0.3
    },
    "granary": {
      "px_per_tile": 30.38,
      "yaw_deg": 41.69,
      "elevation_deg": 31.91,
      "rms_px": 0.27
    },
    "smithy": {
      "px_per_tile": 29.51,
      "yaw_deg": 42.55,
      "elevation_deg": 34.18,
      "rms_px": 0.41
    },
    "bakery": {
      "px_per_tile": 30.07,
      "yaw_deg": 41.69,
      "elevation_deg": 32.71,
      "rms_px": 0.14
    },
    "well": {
      "px_per_tile": 30.1,
      "yaw_deg": 41.77,
      "elevation_deg": 33.79,
      "rms_px": 0.15
    },
    "tower": {
      "px_per_tile": 30.13,
      "yaw_deg": 5.24,
      "elevation_deg": 90.0,
      "rms_px": 7.75
    }
  },
  "px_per_tile_like": 29.73
}
```

## sprite

New in 0.4.0: renders a model through that camera at the sprite's canvas size times a scale (`render_scale` in `camera.json`, 8 here; `--scale` overrides it): lit beauty, clay, depth, a camera-space normal, a flat ID colour per part, a 16-bit object-position pass (`pos.tif`), line art from the data passes, loop frames for the scene's pivots, and `sprite.json` with the footprint's projected `groundBase`, each ring's rim in pixels and the ID colours. A `.blend` carries what the passes need as scene properties: `sprite_parts` (part name to object-name prefix), `footprint_m`, `rings` and `loop`. The test scene is a small mill built with `pw.py bpy`: a box building and a six-armed wheel on a pivot that turns one arm interval (60 degrees) per loop.

```python
import bpy, bmesh, json, math, os, sys
from mathutils import Matrix
out = os.path.abspath(sys.argv[sys.argv.index("--") + 1])
bpy.ops.wm.read_factory_settings(use_empty=True)
sc = bpy.context.scene
def box(name, lo, hi, parent=None, m=None):
    bm = bmesh.new(); bmesh.ops.create_cube(bm, size=1.0)
    bmesh.ops.scale(bm, vec=[b - a for a, b in zip(lo, hi)], verts=bm.verts)
    bmesh.ops.translate(bm, vec=[(a + b) / 2 for a, b in zip(lo, hi)], verts=bm.verts)
    if m is not None:
        bmesh.ops.transform(bm, matrix=m, verts=bm.verts)
    me = bpy.data.meshes.new(name); bm.to_mesh(me); bm.free()
    ob = bpy.data.objects.new(name, me); sc.collection.objects.link(ob)
    if parent: ob.parent = parent
    return ob
box("bldg_box", (2, 4, 0), (8, 9, 4))
piv = bpy.data.objects.new("pivot_wheel", None); piv.location = (5, 2, 1.6); sc.collection.objects.link(piv)
for k in range(6):
    box("wheel_arm_%d" % k, (0, -0.3, -0.1), (1.5, 0.3, 0.1), piv, Matrix.Rotation(2 * math.pi * k / 6, 4, "Y"))
sc["sprite_parts"] = json.dumps({"wheel": "wheel_", "building": "bldg_"})
sc["footprint_m"] = json.dumps([10, 10])
sc["rings"] = json.dumps({"wheel": {"centre": [5, 2, 1.6], "radius": 1.5, "axis": "Y", "arms": 6, "faces": [1.7, 2.3]}})
sc["loop"] = json.dumps([{"object": "pivot_wheel", "rotate_axis": "Y", "degrees": 60}])
bpy.ops.wm.save_as_mainfile(filepath=out)
```

```sh
python pw.py bpy sawmill_scene.py -- sawmill.blend
python pw.py sprite sawmill.blend --camera camera.json --out sprite --samples 2 --passes beauty,clay,depth,id --frames 2 --frame-passes id --no-line
```

```text
{
 "ok": true,
 "exit_code": 0,
 "seconds": "<s>",
 "blender": "5.2.1",
 "output": [],
 "errors": []
}
```

Exit code 0.

```text
{
 "out": "sprite",
 "groundBase": {
  "front": {
   "x": 47.7,
   "y": 66.3
  },
  "left": {
   "x": 2.7,
   "y": 44.3
  },
  "right": {
   "x": 87.7,
   "y": 41.7
  },
  "back": {
   "x": 42.7,
   "y": 19.7
  }
 },
 "passes": {
  "beauty": 1,
  "clay": 1,
  "depth": 1,
  "id": 3
 },
 "parts": [
  "wheel",
  "building"
 ],
 "rings": [
  "wheel"
 ],
 "frames": 2,
 "ok": true,
 "action": "sprite",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "next": "Read the passes at 1x and the beauty at canvas size beside the game's real sprites; paint over beauty with Canny of clay as control (an image model with a ControlNet); sprite.json carries groundBase, ring rims and ID colours for a geometry check of the painting"
}
```

Exit code 0. The projected `groundBase` lands within 0.7 px of the sawmill's own diamond in the registry (front 48, 66; left 3.3, 45.0; right 87.2, 41.0). The files it wrote:

```text
beauty.png
clay.png
depth.png
frames/id_000.png
frames/id_001.png
id.png
sprite.json
```

`--hide PREFIX` leaves parts out (a plate without the moving part), `--frame-passes` adds `pos` for model-driven animation, and `--no-line` skips the line pass (which needs numpy and Pillow).

## framecam

New in 0.5.0, standard library only: grid-searches perspective cameras for a scene illustration. A problem file names world points, screen boxes they must land in (`x` and `y` fraction ranges, y down), points to keep in frame, the UI's text bands and the points to keep out of them, and a `size_measure` (two points whose screen distance should be as large as possible). Under `search` each of position, aim and lens is a number or `[low, high, step]`. The test problem: a hero 4 m tall framed right of centre, a far landmark in frame, and centred title and caption bands kept clear:

```json
{
 "size": [1920, 1080],
 "points": {"hero": [0, 0, 2], "hero_top": [0, 0, 4], "hero_bottom": [0, 0, 0], "far": [30, 20, 0]},
 "boxes": {"hero": {"x": [0.6, 0.75], "y": [0.4, 0.6]}},
 "keep_in_frame": ["far", "hero_top", "hero_bottom"],
 "bands": [{"x": [0.25, 0.75], "y": [0, 0.15]}, {"x": [0.25, 0.75], "y": [0.85, 1]}],
 "keep_out_of_bands": ["hero_top", "hero_bottom"],
 "size_measure": ["hero_top", "hero_bottom"],
 "search": {"pos": [[-8, 8, 2], [-30, -10, 2], [1, 5, 1]], "target": [[-4, 4, 1], 0, 2], "lens_mm": [20, 60, 5]}
}
```

```sh
python pw.py framecam problem.json --out cameras.json --top 3
```

```text
{
 "ok": true,
 "action": "framecam",
 "out": "cameras.json",
 "cameras": {
  "framecam_1": {
   "pos": [
    -8.0,
    -10.0,
    2.0
   ],
   "target": [
    -2.0,
    0.0,
    2.0
   ],
   "lens_mm": 40.0,
   "size_px": 672.4,
   "points_frac": {
    "far": [
     0.9209,
     0.5873
    ],
    "hero": [
     0.6502,
     0.5
    ],
    "hero_bottom": [
     0.6502,
     0.8113
    ],
    "hero_top": [
     0.6502,
     0.1887
    ]
   }
  },
  "framecam_2": {
   "pos": [
    -8.0,
    -12.0,
    5.0
   ],
   "target": [
    -2.0,
    0.0,
    2.0
   ],
   "lens_mm": 40.0,
   "size_px": 572.0,
   "points_frac": {
    "far": [
     0.9794,
     0.2802
    ],
    "hero": [
     0.6359,
     0.4736
    ],
    "hero_bottom": [
     0.632,
     0.7304
    ],
    "hero_top": [
     0.6401,
     0.201
    ]
   }
  },
  "framecam_3": {
   "pos": [
    -8.0,
    -14.0,
    2.0
   ],
   "target": [
    -2.0,
    0.0,
    2.0
   ],
   "lens_mm": 35.0,
   "size_px": 466.1,
   "points_frac": {
    "far": [
     0.953,
     0.5748
    ],
    "hero": [
     0.6116,
     0.5
    ],
    "hero_bottom": [
     0.6116,
     0.7158
    ],
    "hero_top": [
     0.6116,
     0.2842
    ]
   }
  }
 },
 "searched": 40095,
 "passed": 345,
 "passed_alone": {
  "front": 40095,
  "box:hero": 8149,
  "in_frame:far": 10631,
  "in_frame:hero_top": 39407,
  "in_frame:hero_bottom": 39396,
  "out_of_bands:hero_top": 38162,
  "out_of_bands:hero_bottom": 38129
 },
 "best_at_search_edge": [
  "pos.x",
  "pos.y"
 ],
 "hint": "the best camera sits on the edge of the search in pos.x, pos.y: widen it there",
 "next": "pw.py scene <scene.blend> --cameras cameras.json --camera framecam_1 --out <dir> --passes clay: read the clay of each before the full passes"
}
```

Exit code 0. The presets are merged into `--out` (existing cameras and the `sun` stay), at least 1.5 position steps apart. `passed_alone` says how many cameras met each rule on its own, which shows the rule that binds (here the hero's box). `best_at_search_edge` and the hint say the best camera sits on the search's edge, so a wider search may find a bigger hero. When no camera meets every rule, it fails and names the rule; aimed straight at the hero, the hero is always at the centre and never right of it:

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

Exit code 1. `aimed.json` is the problem above with `"target": [0, 0, 2]`. An unknown point name and a search bigger than `--max-evals` (3,000,000) also exit 1.

## scene

New in 0.5.0: renders a scene through one perspective preset: clay (Workbench), beauty (Cycles), depth (inverse distance, near white, its range measured from the scene by a ray grid unless the preset sets `depth_near_m` and `depth_far_m`), a camera-space normal, an id pass (a flat colour per part of the scene property `scene_parts`, the sky transparent), line art, with `--sky TOP:HORIZON` a `beauty_sky.png` with the sky repainted through the id alpha, and `scene.json`. A preset is `pos`, `target` and `lens_mm` (optionally `sensor_mm`); `sun` and `sky` sit beside `cameras`, and without them a default sun is used (azimuth 200, elevation 14 degrees in this run; `--keep-lights` keeps the file's own lights and world). Scripts that build scenes can import `sweep` (a 2D profile swept along a polyline: a bank, a race) and `ribbon` (a strip either side of a polyline, its height a function along the path: a road) from `skills/polywright/scripts/pw_scene.py`. The test scene, built with `pw.py bpy` (the second argument is the plugin's scripts folder):

```python
import bpy, bmesh, json, os, sys
from mathutils import Matrix
blend, scripts = sys.argv[sys.argv.index("--") + 1:][:2]
sys.path.insert(0, os.path.abspath(scripts))
from pw_scene import sweep, ribbon
bpy.ops.wm.read_factory_settings(use_empty=True)
sc = bpy.context.scene
def mesh(name, build):
    bm = bmesh.new(); build(bm)
    me = bpy.data.meshes.new(name); bm.to_mesh(me); bm.free()
    ob = bpy.data.objects.new(name, me); sc.collection.objects.link(ob)
    return ob
mesh("ground_plane", lambda bm: bmesh.ops.create_grid(bm, x_segments=1, y_segments=1, size=60))
def house(bm):
    bmesh.ops.create_cube(bm, size=4.0)
    bmesh.ops.translate(bm, vec=(-3, 6, 2), verts=bm.verts)
mesh("house_body", house)
def wheel(bm):
    bmesh.ops.create_cone(bm, cap_ends=True, segments=24, radius1=1.5, radius2=1.5, depth=0.4)
    bmesh.ops.rotate(bm, cent=(0, 0, 0), matrix=Matrix.Rotation(1.5708, 3, "X"), verts=bm.verts)
    bmesh.ops.translate(bm, vec=(3, 4, 1.8), verts=bm.verts)
mesh("wheel_disc", wheel)
sweep("bank_south", [(-20, -2), (0, -3), (20, -2)], [(-1.5, 0), (0, 0.8), (1.5, 0)])
ribbon("road_track", [(-20, 12), (20, 12)], 1.5, lambda t, p: 0.02)
sc["scene_parts"] = json.dumps({"house": "house_", "wheel": "wheel_", "ground": ["ground_", "bank_", "road_"]})
sc["rings"] = json.dumps({"wheel": {"centre": [3, 4, 1.8], "radius": 1.5, "axis": "Y", "faces": [3.8, 4.2], "arms": 0, "hub_r": 0.3}})
sc["scene_points"] = json.dumps({"door": [-3, 4, 1], "road": [[-10, 12, 0], [10, 12, 0]]})
bpy.ops.wm.save_as_mainfile(filepath=os.path.abspath(blend))
```

```json
{"cameras": {"low": {"pos": [6, -14, 3], "target": [0, 4, 2], "lens_mm": 30}}}
```

```sh
python pw.py bpy build_scene.py -- scene.blend ../plugin/skills/polywright/scripts
python pw.py scene scene.blend --cameras scene_cameras.json --camera low --out scene --size 192x108 --samples 2 --sky 90,140,210:220,230,240
```

```text
{
 "ok": true,
 "exit_code": 0,
 "seconds": "<s>",
 "blender": "5.2.1",
 "output": [],
 "errors": []
}
```

Exit code 0.

```text
{
 "out": "scene",
 "passes": {
  "clay": "scene\\clay.png",
  "beauty": "scene\\beauty.png",
  "depth": "scene\\depth.png",
  "normal": "scene\\normal.png",
  "id": "scene\\id.png"
 },
 "size": [
  192,
  108
 ],
 "depth_range_m": [
  7.158,
  59.85
 ],
 "depth_range_from": "measured: nearest and farthest surface over a 48x27 ray grid",
 "parts": [
  "house",
  "wheel",
  "ground"
 ],
 "rings": [
  "wheel"
 ],
 "points": [
  "door",
  "road"
 ],
 "ok": true,
 "action": "scene",
 "blender": "5.2.1 LTS",
 "seconds": "<s>",
 "line": "scene\\line.png",
 "sky": "scene\\beauty_sky.png",
 "next": "Read clay and depth first: is the hero where framecam put it, does the depth pass have contrast near the hero? Then paint beauty (or clay) with depth or line as control at this size, and gate the painting against scene.json (ring rims, points, id colours)"
}
```

Exit code 0. `scene.json` projects each ring's rim and hub (72 points each) and every named point to pixels, the same pinhole projection `framecam` uses; the program shortens the point lists:

```text
{
 "size": [
  192,
  108
 ],
 "camera_name": "low",
 "camera": {
  "pos": [
   6,
   -14,
   3
  ],
  "target": [
   0,
   4,
   2
  ],
  "lens_mm": 30
 },
 "f_px": 160.0,
 "sun": {
  "azimuth_deg": 200,
  "elevation_deg": 14,
  "energy": 4.0,
  "colour": [
   1.0,
   0.82,
   0.6
  ]
 },
 "depth_range_m": [
  7.158,
  59.85
 ],
 "depth_range_from": "measured: nearest and farthest surface over a 48x27 ray grid",
 "depth_encoding": "inverse distance mapped from 1/far (black) to 1/near (white), clamped",
 "id_colours": {
  "house": [
   1,
   0,
   0
  ],
  "wheel": [
   0,
   1,
   0
  ],
  "ground": [
   0,
   0,
   1
  ]
 },
 "id_colours_srgb": {
  "house": [
   255,
   0,
   0
  ],
  "wheel": [
   0,
   255,
   0
  ],
  "ground": [
   0,
   0,
   255
  ]
 },
 "id_other_srgb": [
  124,
  124,
  124
 ],
 "id_sky": "transparent (alpha 0)",
 "rings": {
  "wheel": {
   "rim_px": "72 points, first [134.67, 56.62]",
   "centre_px": [
    120.91,
    56.32
   ],
   "arms": 0,
   "angles": 72,
   "axis": "Y",
   "radius_m": 1.5,
   "hub_px": "72 points, first [123.6, 56.38]"
  }
 },
 "points": {
  "door": {
   "px": [
    73.23,
    61.59
   ],
   "depth_m": 20.0,
   "in_frame": true
  },
  "road": [
   {
    "px": [
     58.7,
     61.67
    ],
    "depth_m": 29.842,
    "in_frame": true
   },
   {
    "px": [
     177.72,
     66.0
    ],
    "depth_m": 23.526,
    "in_frame": true
   }
  ]
 }
}
```

A preset name that is not in the file exits 2 before Blender starts, listing the known ones:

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

Exit code 2.

## gen

`gen` sends images to a ComfyUI host. The built-in graph is Hunyuan3D-2 (`--image` for one view, plus `--left`, `--back`, `--right` for multi-view). `--workflow FILE` runs any other workflow, in API format or as ComfyUI's editor saved it, when it has no subgraph. `--set NODE.input=value` changes a value, and `--unset NODE.input` (1.3.0) takes an optional input away, such as a view you have no picture of. Before 1.3.0 some values of an editor file were lost or landed on the wrong input (593 of 5,062 in 34 public templates), so a model made from such a file with an older version may have used other settings than the file shows.

The background is cut out when rembg is installed, since 1.3.0 with BiRefNet lite (MIT) or U2-Net (Apache-2.0). Before, `gen` took rembg's own default, which is licensed for non-commercial use only since rembg 2.0.80.

Every run writes `<out>.gen.json` with the host, the models, the seed, the steps, the values you set and a licence note. The wiki's program cannot run it (it needs a GPU host); runs from the development log are described in [Recipes](Recipes#from-a-photo-to-a-game-prop-and-a-print), and its failure output is on [Errors and edge cases](Errors-and-Edge-Cases#no-comfyui-host).

## partdiff

New in 1.3.0. `partdiff OLD NEW` lists what changed between two versions of a model, part by part. It is for the moment after an agent fixed one part by rerunning its build script: did anything else move? Name the parts that may change with `--allow-change` (a name or a pattern like `leg_*`, repeatable); any other change exits 1, and so does a removed part unless `--allow-remove` names it. `.glb` and `.gltf` files need no Blender.

Here one leg of a stool was to be shortened. The script moved the seat too:

```sh
python pw.py partdiff stool_v1.glb stool_v2.glb --allow-change "leg_*"
```

prints:

```json
{
 "ok": false,
 "read_with": "stdlib",
 "tol": 1.9600000381469727e-06,
 "scope": [
  "leg_*"
 ],
 "parts": [
  5,
  5
 ],
 "unchanged": 3,
 "changed": [
  {
   "part": "leg_1",
   "what": [
    "geometry"
   ],
   "max": [
    [
     -0.13,
     0.45,
     -0.13
    ],
    [
     -0.13,
     0.4,
     -0.13
    ]
   ]
  },
  {
   "part": "seat",
   "what": [
    "geometry"
   ],
   "min": [
    [
     -0.2,
     0.43,
     -0.2
    ],
    [
     -0.2,
     0.45,
     -0.2
    ]
   ],
   "max": [
    [
     0.2,
     0.47,
     0.2
    ],
    [
     0.2,
     0.49,
     0.2
    ]
   ]
  }
 ],
 "added": [],
 "removed": [],
 "errors": [
  {
   "part": "seat",
   "code": "outside_scope",
   "what": [
    "geometry"
   ]
  }
 ],
 "warnings": [
  {
   "part": "leg_2",
   "code": "allowed_but_unchanged"
  },
  {
   "part": "leg_3",
   "code": "allowed_but_unchanged"
  },
  {
   "part": "leg_4",
   "code": "allowed_but_unchanged"
  }
 ],
 "next": "restore the listed parts from the previous version, or name them with --allow-change / --allow-remove if the change was meant"
}
```

Exit code 1.

Parts are named by their glTF nodes (objects in Blender). Vertex order, split seams and a new export do not count as changes. It does not compare skin weights, animation or morph targets, and it cannot say whether a change is good.

## union and doctor

`union IN OUT` boolean-unions the closed parts of a file into one solid with Blender's Manifold solver, falling back to EXACT when Manifold drops a part; `place --print-mm` runs it for you (its `union` object above). `doctor` is described on [Getting started](Getting-Started#first-commands).
