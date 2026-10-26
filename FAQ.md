## Do I need Blender?

For most commands, yes: `inspect` (in full), `render`, `convert`, `lods`, `printable`, `union` and `bpy` run Blender in the background, and so do the commands added in 0.2.0 (`crowd`, `turnaround`, `mark`, `lineup`, `match`) and `check`'s wall-thickness pass. Without it, `inspect` falls back to trimesh, or to a standard-library reader for GLB and binary STL that gives counts and size only. `new`, `manifest`, `check --list`, `place` (without its union step), `gen` and `texture` need no Blender. Blender 5.2.1 LTS was tested; `pw.py doctor` says what it found. See [Getting started](Getting-Started).

## Can it run without a GPU?

Blender's Workbench renders, conversions and remeshing run on the CPU, and so do the Cycles renders of `crowd`, `turnaround` and `match` unless you pass `--gpu`; GitHub's Linux runners have no GPU and run every Blender test with Mesa's software OpenGL ([Development](Development#ci)). Image-to-3D (`gen`) needs a ComfyUI host with a GPU, or a hosted service.

## Why not just use a Blender MCP server?

Both Blender MCP servers (Blender Lab's official one and the community mcp-for-blender) run any Python the model sends, with no sandbox, on port 9876. polywright runs scripts headless on copies and returns short JSON instead of screenshots, which costs fewer tokens and leaves the user's files alone. It points to an MCP server for live sessions the user is watching. Details: the polywright-blender skill's `references/mcp-bridges.md`.

## Does a generated model come out ready for a game or a printer?

No. Image-to-3D output is dense, often non-manifold, without UVs and at an arbitrary size. The fountain in [Recipes](Recipes#from-a-photo-to-a-game-prop-and-a-print) came out of Hunyuan3D-2 with 405,434 triangles and 3,048 non-manifold edges. `convert --size-m --max-tris --uv` makes a game version and `printable` a watertight solid; `check` says whether each meets its target. Since 0.2.0 `printable` also fills the hollow double-walled shells TRELLIS.2 makes, and `convert --level` stands a leaning Pixal3D model upright ([Recipes](Recipes#a-printable-figure-from-image-to-3d)).

## Which image-to-3D models does it support?

Hunyuan3D-2 (single and multi-view) is built into `pw.py gen`. Any other ComfyUI workflow runs with `--workflow`, including ComfyUI's own TRELLIS.2 and Pixal3D template file as it is ([Recipes](Recipes#trellis2-and-pixal3d-from-comfyuis-template)). Hosted services (Meshy, Tripo, Rodin) are described in the polywright-generate skill and are not wrapped by `pw.py`.

## Are the models I make free to use?

That depends on the inputs. Hunyuan3D's open weights use Tencent's community licence, which does not cover the EU, the UK or South Korea. TRELLIS.2 and Pixal3D are MIT. Found models carry their author's licence. Fab, Sketchfab, the Unity Asset Store, Steam and MakerWorld ask you to disclose AI-made content. polywright records sources, licences and AI models in each asset's `manifest.json` so you can answer those questions; it cannot decide them for you ([The asset contract](The-Asset-Contract)).

## Can I turn Google's 3D city tiles into a model?

No. Google's terms forbid exporting, caching or tracing Photorealistic 3D Tiles, and polywright never offers it. `pw.py place` builds places from OpenStreetMap and public elevation instead.

## Does `place` work outside the United States?

It does. In the US it reads USGS 3DEP 1 m lidar; elsewhere, or when that service fails, it falls back to the Mapzen terrain tiles on AWS (`--dem terrarium`), which are coarser. `--dem flat` skips elevation. OpenStreetMap coverage decides how much detail you get.

## Why did `place` fail with an Overpass error?

The public Overpass servers are shared and busy. They allow a few queries at a time per address and refuse generic user agents with HTTP 406. `place` sends a descriptive user agent, asks only for the tags it uses, tries three servers and waits between tries; a dense city box can still time out. Wait a minute and try again, or make the box smaller. The data is cached in `<out>/data/osm.json`, so a second run does not ask again.

## Does it work on macOS and Linux?

`pw.py` and the tests run on all three in CI. On Linux the Blender tests run through the `bpy` wheel, and a second job installs the real Blender app where users put it (the Homebrew cask in `/Applications` on macOS, the blender.org tarball in the home folder on Linux) and checks that `pw.py` finds it by its install-folder search and passes its tests with it. Snaps and distro packages are not tested; set `POLYWRIGHT_BLENDER` if `doctor` does not find yours.

## Which agents can use it?

Claude Code as a plugin, and any agent that reads Agent Skills folders (GitHub Copilot, Cursor, Codex, Gemini CLI) by linking the skill folders ([Getting started](Getting-Started)). Only Claude Code was tested.
