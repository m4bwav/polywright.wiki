Errors a missing or wrong prerequisite gives, and their fixes. For errors from `pw.py` itself, see [Errors and edge cases](Errors-and-Edge-Cases).

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`texture` or `3mf` says a package is missing.** Run `python -m pip install trimesh numpy pillow` with the same `python` the agent uses ([Optional packages](Install-Python#optional-packages)).

## Blender

- **`Blender not found. Install Blender (blender.org) or set POLYWRIGHT_BLENDER`.** See [Install Blender](Install-Blender). If it is installed in an unusual folder, set `POLYWRIGHT_BLENDER` to the full path of the program.
- **A Blender command fails on an old Blender.** polywright needs 4.5 or later. `doctor` shows the version it picked; set `POLYWRIGHT_BLENDER` to choose a newer one.

## ComfyUI

- **`gen` reports every host with `"up": false`.** ComfyUI is not running, or runs on another address. Start it, or set `POLYWRIGHT_COMFYUI` ([Install ComfyUI](Install-ComfyUI)).
- **`gen` reports `missing_nodes`.** That ComfyUI lacks the 3D model's nodes or weights. See [the 3D model steps](Install-ComfyUI#get-a-3d-model).

## ffmpeg

- **`lineup` reports its videos as skipped.** ffmpeg is not on the PATH. See [Install ffmpeg](Install-Ffmpeg), then open a new terminal.
