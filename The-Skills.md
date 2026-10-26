polywright is seven agent skills that share one command-line tool. An agent loads a skill when a request matches its description; each description names the requests it owns and the sibling that owns nearby ones. This page says what each skill does, what it decides, and how often its description fired in tests.

## The seven skills

| Skill | Owns | Typical request |
|---|---|---|
| `polywright` | The brief, the route (find, capture, generate, code), the asset folder and its manifest, the inspect, render and check loop; since 0.2.0 also army blockouts for AI video, composing a model into a picture, and real figures as video references; since 0.3.0 two-fighter duels, since 0.4.0 game sprites from a model, since 0.5.0 scene illustrations from a model | "I need a 3D model of a medieval well for my Unity game, and a print of it" |
| `polywright-references` | Which reference images, views and textures to gather or generate before modelling (not flat graphic patterns such as wrapping paper, since 0.2.0) | "Make front, side and back views of a lantern so I can model it" |
| `polywright-capture` | Real places from OpenStreetMap and public elevation, photogrammetry, Gaussian splats, scanners, modelling from measurements | "Put the real park at the end of my street into a game level" |
| `polywright-generate` | Imagined models from a prompt, a drawing or photos: image-to-3D on ComfyUI or hosted, or code (bpy, build123d, CadQuery, OpenSCAD) | "Turn this concept art of a sci-fi crate into a 3D model" |
| `polywright-blender` | Blender scripts run headless, the Blender 5.x API traps (its description names the removed OBJ importer since 0.2.0), twenty tested recipes in three files since 0.4.0 (scenes and physics added), Blender 2.7x-era API traps, Blender MCP servers | "My Blender script says module bpy.ops.import_scene has no attribute obj" |
| `polywright-finish` | Making a mesh fit a game engine, the web or AR: triangles, LODs, UVs, bakes, normal maps, axes and units; since 0.4.0 topology (`references/topology.md`), Rigify and Smooth by Angle export rules | "This model has 400k triangles, make it work in Roblox" |
| `polywright-print` | Making a model printable: one watertight solid in millimetres, design rules, splitting, multi-colour 3MF, slicer CLIs | "Make this game model printable as a 100 mm figure" |

The hub (`polywright`) takes a request no sibling clearly owns and hands over. The siblings use the hub's `scripts/pw.py`, so install all seven together.

## Reference pages added in 0.2.1

Each is the 3D artist's side of a subject another plugin covers from its own side, and each skill's `SKILL.md` points at its page:

| Skill | Page | Covers |
|---|---|---|
| `polywright-finish` | [references/web-threejs.md](https://github.com/m4bwav/polywright/blob/main/skills/polywright-finish/references/web-threejs.md) | Building, texturing, baking and compressing a GLB for a web page; the runtime side is [threewright](https://github.com/m4bwav/threewright)'s |
| `polywright-finish` | [references/roblox.md](https://github.com/m4bwav/polywright/blob/main/skills/polywright-finish/references/roblox.md) | Style, texture sizes, the emissive mask, studs and the importer's Scale Unit; placing the model in a game is [roblox-agent](https://github.com/m4bwav/roblox-agent)'s |
| `polywright-finish` | [references/unity.md](https://github.com/m4bwav/polywright/blob/main/skills/polywright-finish/references/unity.md) | Formats, export from Blender, LOD Groups; the editor side is [unity-agent](https://github.com/m4bwav/unity-agent)'s |
| `polywright` | [references/film-and-video.md](https://github.com/m4bwav/polywright/blob/main/skills/polywright/references/film-and-video.md) | Models and blockouts built from the shot's cameras, with passes a video model can read; the director's side is [cinewright](https://github.com/m4bwav/cinewright)'s |
| `polywright-references` | [references/images-for-3d.md](https://github.com/m4bwav/polywright/blob/main/skills/polywright-references/references/images-for-3d.md) | What each image-to-3D generator needs from a picture, and what to fix in the picture rather than the mesh |
| `polywright-print` | [references/supports-and-slicing.md](https://github.com/m4bwav/polywright/blob/main/skills/polywright-print/references/supports-and-slicing.md) | Orientation, supports, splitting and slicing from the modeller's side |

## What every skill does the same way

- It reads its `evergreen.json` first. When the research is past its due date, the skill says so, does the task, then refreshes its research from dated sources.
- It proves a step with numbers (`pw.py inspect`, `pw.py check`) and one picture (`pw.py render` writes `sheet.png`), never with a generator's or a script's own claim.
- It records every outside input with its licence, and every AI model that made a part, in the asset's `manifest.json` ([The asset contract](The-Asset-Contract)).
- It writes lessons to its `LEARNINGS.md` when something goes wrong.

## Companion files in each skill folder

| File | Holds |
|---|---|
| `SKILL.md` | The instructions the agent reads |
| `references/` | Detail the skill loads only when needed (the CLI reference, target budgets, Blender recipes, generator table) |
| `RESEARCH.md` | Dated findings with sources, open questions, and a search plan in four tracks (subject, tooling, practice, testing) |
| `CHANGELOG.md` | Every change to the skill, with its reason |
| `LEARNINGS.md` | Lessons, each with a trigger, a hypothesis and a rule |
| `TESTS.md`, `evals/evals.json` | Test cases (triggers, decoys, an action case, an outcome case) and every run |
| `MAINTENANCE.md`, `evergreen.json` | The upkeep rules and state: tier, interval, next due date |

## How often each skill fires

### 2026-10-22, two new action cases (released in 0.4.0)

Run with `tests/run_evals.py`, three runs each with the checkout loaded and one baseline each without polywright (the skills' `TESTS.md`, T-20261022-1). The trigger and decoy cases were not rerun for 0.3.0 to 0.5.0.

| Case | Runs passed | Baseline |
|---|---|---|
| polywright `action-scatter` (an army with reserves behind the lines) | 3 of 3: every run called `pw.py crowd ... --scatter` and read the sheet | 1 of 1: the baseline found `--scatter` in the copy of the repository, so the case does not tell the two apart |
| polywright-finish `action-topology` (a flipped-face fixture) | 2 of 3: two runs ran `inspect --topology` and `convert --fix-winding`; one loaded no skill and fixed the 12-triangle fixture by hand, correctly | 0 of 1 |

The 2026-10-17 action and outcome cases (T-20261017-2) passed 42 of 42 with the skills; their baselines passed 20 of 21, so the outcome cases do not discriminate either.

### 2026-10-17, release 0.2.0

Run with `tests/run_evals.py` ([Development](Development#testing-the-skills-themselves)): every trigger and decoy case three times, each in a fresh headless Claude Code session with the repository's checkout loaded and any installed copy switched off, graded on Skill calls in the trace.

| Skill | Runs passed | After the fixes |
|---|---|---|
| polywright | 15 of 15 | |
| polywright-references | 11 of 12 | a decoy (a seamless wrapping-paper pattern) loaded it once; the description now excludes flat patterns, 6 of 6 |
| polywright-capture | 12 of 12 | |
| polywright-generate | 9 of 12 | the trigger case named a drawing that did not exist; it now names `tests/fixtures/dragon.png`, 6 of 6 |
| polywright-blender | 10 of 12 | two runs answered the removed-importer error from memory; the description now names it, 6 of 6 |
| polywright-finish | 11 of 12 | one run loaded the hub, which routes to finish; 3 of 3 on a rerun |
| polywright-print | 12 of 12 | |

80 of 87 on the first pass, and 24 of 24 for the four weak cases after the fixes. The action and outcome cases ran later that day (above).

### 2026-10-11, release 0.1.1

Measured on 2026-10-11 with version 0.1.1: each case's prompt went to a fresh headless Claude Code session (`claude -p`) with the plugin installed, and the evidence was a call to the skill in the session's trace. Each case ran once.

| Skill | Trigger and decoy cases passed |
|---|---|
| polywright | 3 of 4 |
| polywright-references | 4 of 4 |
| polywright-capture | 4 of 4 |
| polywright-generate | 3 of 4 |
| polywright-blender | 2 of 4 |
| polywright-finish | 3 of 4 |
| polywright-print | 4 of 4 |

All 14 decoys passed: no skill fired on a request it does not own. Of the five misses, two went to a sibling that arguably owns the request: a real park fountain went to capture, and a Roblox request went to the hub, which hands over to finish. Three were requests the model handled without loading a skill: a Blender traceback, a batch-export script, and a drawing that was not attached. The runs are logged in each skill's `TESTS.md`.

Two action cases ran the same way. The print case invoked polywright-print and ran `pw.py printable` and `pw.py check`. The capture case ran `pw.py place` correctly without loading its skill, because the prompt spelled out the command; that prompt was rewritten.
