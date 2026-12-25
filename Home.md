# polywright

polywright lets an AI agent make 3D models of real and imagined things for games, 3D printing, AI video and AR, and prove each step with numbers and a picture. It is seven agent skills plus one command-line tool, `pw.py`, which drives Blender in the background and prints one JSON object per command. It is not a modelling program and not an MCP server: the agent writes and runs the steps, and `pw.py` measures, converts and checks them.

The smallest real example builds a place from an OpenStreetMap extract (here an invented one, offline, on flat ground) into a game scene and a 60 mm print tile:

```sh
python pw.py place --bbox 40.0000,-75.0000,40.0010,-74.9987 --dem flat --res 2 --out park --print-mm 60
```

The scene, the counts and a watertight print tile come back in one object (abridged on [Commands](Commands#place); the full output is there): 1 building with its OSM height, 1 road, 1 tree, park and default ground, and a 6,742-triangle tile unioned by Blender's Manifold solver.

## Pages

- [Getting started](Getting-Started): install the plugin or the skills, what `pw.py` needs, the first commands.
- [The skills](The-Skills): what each of the seven skills owns and how often each fired in tests.
- [Commands](Commands): the `pw.py` commands in use, with real output, including the AI-video commands (`crowd`, `duel`, `turnaround`, `mark`, `lineup`, `match`), game sprites (`spritecam`, `sprite`), scene illustrations (`framecam`, `scene`) and topology checks.
- [Command list](Command-List): every command of `pw.py` 1.5.0 with its options, from the tool's own help.
- [How checks decide](How-Checks-Decide): the targets, their budgets and sources, pass, warn and fail.
- [The asset contract](The-Asset-Contract): the folder and `manifest.json` other plugins read.
- [Errors and edge cases](Errors-and-Edge-Cases): every error a run showed, exit codes, known limits.
- [Recipes](Recipes): a park into a game and a print, a photo into a game prop and a print, TRELLIS.2 and Pixal3D, levelling Pixal3D output, a printable figure from image-to-3D, an army blockout for AI video, a horde against a line, a duel previs, a game sprite and a scene illustration from a model, flipped faces in a generated mesh, a bpy script, textures.
- [Versions and upgrading](Versions-and-Upgrading): the releases and what changed.
- [FAQ](FAQ): Blender, GPUs, MCP servers, licences, Google tiles, other operating systems.
- [Development](Development): tests, CI, how a release is made.

Elsewhere: the [README](https://github.com/m4bwav/polywright#readme), the [CHANGELOG](https://github.com/m4bwav/polywright/blob/main/CHANGELOG.md), the [releases](https://github.com/m4bwav/polywright/releases) and the [issues](https://github.com/m4bwav/polywright/issues). The current release is 1.3.2 (2026-12-23). New since 1.3.0: `partdiff` shows what changed between two versions of a model, and `gen --workflow` puts every value of an editor file on its own input ([versions](Versions-and-Upgrading)).

## Works with other plugins

artwright, threewright, cinewright, historywright, grindwright: see [Works with](Works-with) for what each pairing does.
