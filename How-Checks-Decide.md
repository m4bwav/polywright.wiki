`pw.py check FILE --target T` inspects the file and compares it with the rules of one target. The rules live in `skills/polywright/references/targets.json`, each target with advice lines that say where its numbers come from (checked 2026-10-11).

```sh
python pw.py check --list
```

```text
{
 "targets": {
  "game-roblox": "Roblox MeshPart through the 3D Importer (FBX, OBJ or glTF)",
  "game-unity": "Unity prop or character (GLB through glTFast or FBX)",
  "game-unreal": "Unreal Engine 5 static mesh (FBX, glTF or USD)",
  "web-threejs": "three.js, model-viewer or Babylon page (GLB)",
  "ar-usdz": "Apple AR Quick Look (USDZ)",
  "commerce-gltf": "Product model for e-commerce viewers (Khronos 3D Commerce guidelines)",
  "print-fdm": "FDM print, 0.4 mm nozzle, 256 mm cube bed (Bambu P1S, X1, A1 class)",
  "print-resin": "Resin (MSLA) print: miniatures and fine detail",
  "video-blockout": "Blockout or proxy for AI video and previs (structure guides, depth and normal passes)",
  "cad-step": "Engineering interchange (STEP from code CAD), with a mesh preview"
 },
 "checked": "2026-10-11"
}
```

Exit code 0.

## Rules

| Rule | Fails or warns when | Targets that use it |
|---|---|---|
| `max_tris` | the file has more triangles than the limit (game-roblox and the advisory budgets warn; others fail) | roblox, unity, web, ar, print, video |
| `max_tris_per_object` | one object is over the limit | roblox (20,000) |
| `max_objects` | more objects than the limit (warn) | none by default |
| `max_materials` | more materials than the limit (warn) | roblox (1), unity (4) |
| `max_image_px` | the largest texture side is over the limit (warn) | roblox 1024, web and ar 2048, unity 4096, unreal 8192, commerce 2048 |
| `require_uvs` | an object has no UV map | roblox, unity, unreal, web, ar, commerce |
| `require_watertight` | there are boundary or non-manifold edges | print-fdm, print-resin, cad-step |
| `single_part` | more than one separate part (warn) | print-fdm |
| `forbid_unapplied_scale` | an object still has a scale other than 1 (warn) | roblox, unity, unreal, commerce |
| `max_dims` | the size does not fit the box in any rotation | print-fdm (256 mm cube), print-resin |
| `min_feature` | over 0.5% of the surface is thinner than the limit (warn); `unchecked` without Blender or with `--no-thickness` | print-fdm 0.9 mm, print-resin 0.3 mm |
| `max_file_mb` | the file is bigger than the limit (warn) | web 10, ar 25, commerce 5 |
| `real_scale` | with `--real-size-m X`: the longest side is more than 10%% off X | any |
| `max_winding_mismatch` | since 0.4.0: an edge where two faces wind against each other, a flipped face (warn) | roblox, unity, unreal, web, ar, commerce (limit 0) |
| `max_duplicate_faces` | since 0.4.0: faces that share all corners with another face (warn) | roblox, unity, unreal, web, ar, commerce (limit 0) |
| `max_ngons` | since 0.4.0: faces with more than four sides (warn) | roblox, unity, unreal (limit 0) |
| `max_uv_spread` | since 0.4.0: texel density p95/p5 over the limit (warn; "no UVs to judge" passes) | roblox, unity, unreal, web, ar, commerce (limit 2.5) |

The status is `fail` when any rule fails, `warn` when any warns, `pass` otherwise; the exit code is 1 only for `fail`. `ok` is false only on `fail`.

## Reading a result

The park scene from [Commands](Commands#check) against Roblox: under the triangle limits and the right size, but six materials (Roblox takes one per mesh: a warning) and no UVs (a failure). The four topology rows (since 0.4.0) pass: no flipped or stacked faces, no n-gons, and no UVs to judge for texel spread:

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

Fix by finishing for the target ([Commands](Commands#convert): `--join --uv`), or split the scene into one MeshPart per material. A generated fountain went from this failure to `pass` after `convert --size-m 1.0 --ground --center --max-tris 15000 --uv` (2026-10-11).

## Wall thickness

Since 0.2.0, targets with a `min_feature` rule (the two print targets) measure wall thickness when Blender is found. The method is the one Blender's 3D-Print Toolbox uses, written afresh. Points are spread over the surface by area. From each one a ray goes along the inward normal until it leaves the solid: the first hit on a face pointing the same way, stepping past up to eight faces that point back. The distance is the local wall thickness.

- Points: `--thickness-samples` (20,000 by default), but at most four per triangle, so a 12-triangle block gets 48. On a 400,000-triangle figure the pass took about 6 seconds (development log, 2026-10-17).
- Reach: a ray that finds no exit within four times the minimum counts as thick. When no ray finds one, `thinnest` and `p05` are `null`.
- Verdict: `warn` when more than 0.5% of the surface (`thin_fraction` over 0.005) is thinner than the minimum, `pass` otherwise. A thin wall never fails a check.
- `inspect.thickness` in the result holds `thin_fraction`, `thinnest`, `p05` (the 5th percentile), the point count and up to five `thin_spots`, each at least five minimums apart, with the position in the file's units.
- Without Blender, or with `--no-thickness`, the row is `unchecked`: render the model and look for thin parts.

A 20 mm block passes; the same block with a 0.5 mm fin beside it warns with 24% of the surface thin and the spots on the fin ([Commands](Commands#wall-thickness) has both outputs).

## Topology

Since 0.4.0, the game, web and AR targets run `inspect --topology` (Blender) and add four rows. All four only warn: the fix is a modelling call. The row text says what each costs: a flipped face shows as a hole where the renderer culls back faces, and `pw.py convert --fix-winding` flips it back ([Commands](Commands#flipped-faces-and-topology)); stacked faces z-fight and cost twice; importers triangulate n-gons each their own way. The texel-spread limit of 2.5 is marked uncalibrated in its row: 3 of 10 real UV-mapped meshes went over it. The targets' advice adds that flipped faces were in 9 of 13 AI-generated meshes of 22 real ones, and recalculating normals cleared every one. `pw.py` also has a `max_pole_valence` rule, judged only on meshes of at least half quads; no target uses it in 0.5.0.

## Where the numbers come from

| Target | Key number | Source (checked 2026-10-11) |
|---|---|---|
| game-roblox | 20,000 triangles per mesh, one material | Roblox's specifications page; vendors quote 21,000 |
| game-unity | 50,000 triangles (warn) | a project choice for desktop hero props, not a Unity limit |
| game-unreal | no triangle limit | Nanite takes dense opaque meshes (UE 5.8 docs) |
| web-threejs | 150,000 triangles, 10 MB (warn) | a page-weight choice, not a spec |
| ar-usdz | about 100,000 polygons, 2048 px textures | Apple's guidance (secondary source, 2021) |
| commerce-gltf | 5 MB, 2048 px | the Khronos 3D Commerce v1.0 figures (the current text gives none) |
| print-fdm | 0.9 mm walls, 256 mm bed | two perimeters at 0.4 mm (Prusa); the Bambu P1S class bed |
