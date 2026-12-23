polywright installs as a Claude Code plugin, or as plain skill folders for any agent that reads Agent Skills. The skills install nothing and spend nothing on their own: Blender, ComfyUI and its models, hosted generators and slicers are yours to install.

## Setup checklist

New to this? Do these in order, skipping any you already have. `python pw.py doctor` shows what is found at any point.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. Blender 4.5 or later, for most commands. See [Install Blender](Install-Blender).
3. Optional: trimesh, numpy and Pillow ([Optional packages](Install-Python#optional-packages)), ffmpeg ([Install ffmpeg](Install-Ffmpeg)), and ComfyUI with a 3D model for `gen` ([Install ComfyUI](Install-ComfyUI)).
4. The plugin, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## As a Claude Code plugin

<!-- outputs: skip (Claude Code slash commands, typed in the chat) -->
```text
/plugin marketplace add m4bwav/polywright
/plugin install polywright@polywright
```

Not run by the wiki's verification program; the plugin was installed from a local marketplace on the development machine.

## As plain skills

Download `polywright-1.3.2.zip` from the [release](https://github.com/m4bwav/polywright/releases/tag/v1.3.2), or clone the repository, and link every folder under `skills/` into your agent's skills folder: `~/.claude/skills` (Claude Code), `~/.agents/skills` (Copilot CLI and others), `~/.copilot/skills` (VS Code Copilot). Keep all seven together: the siblings run the hub's `skills/polywright/scripts/pw.py`. The README has the junction and symlink loops for Windows and for macOS and Linux. Only Claude Code was tested.

## What pw.py needs

| Need | For | Without it |
|---|---|---|
| Python 3.9 or newer | everything | nothing runs |
| Blender 4.5 or newer (5.2.1 LTS tested) | inspect in full (and `--topology`), render, convert, lods, printable, union, bpy, the union step of place, check's wall thickness and topology rows, crowd, duel, turnaround, mark, lineup, match, sprite, scene | inspect falls back to trimesh or a counts-only reader; `check` reports wall thickness as `unchecked`; the others report "Blender not found" |
| nothing beyond Python | new, manifest, `spritecam`, `framecam`, `duel --check` | |
| trimesh | `3mf`, inspect without Blender | `3mf` reports what to install |
| numpy and Pillow | `texture`, image padding in `gen`, the pose pass and contact sheet of `crowd` and `duel`, `match --still`, the line pass of `sprite` and `scene`, `scene --sky` | `texture` reports what to install |
| ffmpeg on `PATH` | the videos of `crowd`, `duel` and `lineup --frames` | since 0.4.0, `crowd` and `duel` encode through Blender's own FFmpeg; `lineup` writes the PNG frames and reports the videos as skipped |
| a ComfyUI host with 3D models | `gen` | `gen` reports which hosts it tried |

`pw.py` finds Blender through `POLYWRIGHT_BLENDER`, then `PATH`, then the usual install folders (Program Files on any drive and Steam on Windows, `/Applications` on macOS, snap, `/usr/bin` and `/opt` on Linux), newest first. Windows discovery was tested locally; CI tests the macOS Homebrew app and the Linux official tarball in the home folder. Snap and distro packages remain unverified. `POLYWRIGHT_BPY_PYTHON` points at a Python that can `import bpy` instead (the PyPI `bpy` wheel needs exactly Python 3.13 for Blender 5.2). `POLYWRIGHT_COMFYUI` lists ComfyUI hosts, comma-separated; the default is `http://127.0.0.1:8188`.

## First commands

`pw.py` lives at `skills/polywright/scripts/pw.py`; the commands on this wiki are written as `python pw.py ...`.

```sh
python pw.py --version
```

prints:

```text
1.3.2
```

Exit code 0.

`python pw.py doctor` reports Blender's path and version, which Python modules and command-line tools it found, each ComfyUI host and its 3D checkpoints, and a `can` object saying which commands will work. Its output depends on the machine, so it is not shown here.

Then scaffold an asset folder ([The asset contract](The-Asset-Contract)):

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

Paths in the output are relative to the folder `pw.py` ran in, with the operating system's separator (backslashes on Windows, as here).
