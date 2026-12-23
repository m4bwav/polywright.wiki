**ComfyUI is optional.** polywright uses it for one command, `gen`, which turns a picture into a 3D model with an image-to-3D model such as TRELLIS.2, Pixal3D or Hunyuan3D-2. ComfyUI is a free program that runs AI image and 3D models on your own graphics card. Every other command works without it.

## Hardware

Image-to-3D models need an NVIDIA graphics card with plenty of memory. On a 16 GB RTX 5060 Ti, TRELLIS.2 took 377 s and Pixal3D 329 s for one model. Smaller cards may fail or need lighter settings (not tested here). Plan on tens of gigabytes of disk for the models. Without such a card, use a hosted generator instead; [The skills](The-Skills) lists them.

## Do you already have it?

If ComfyUI is running, open <http://127.0.0.1:8188> in a browser; you should see its node editor. From a terminal you can ask its API:

```sh
curl http://127.0.0.1:8188/system_stats
```

If it prints a JSON reply with `"comfyui_version"`, skip to [the 3D model steps](#get-a-3d-model). If it says it could not connect, ComfyUI is not running or not installed.

## Windows

The official desktop app is the simplest route.

1. Go to <https://www.comfy.org/download> and click the Windows download (it needs an NVIDIA card).
2. Run the installer. It asks where to keep models and files; pick a drive with room.
3. When the window opens, ComfyUI is running.

Or with winget:

```sh
winget install --id Comfy.ComfyUI-Desktop --exact
```

The portable build from <https://github.com/Comfy-Org/ComfyUI/releases> works as well: unpack it and run `run_nvidia_gpu.bat`.

## macOS

Not tested on macOS; written from <https://docs.comfy.org/installation/desktop/overview>, read 2026-12-06. The desktop app needs an Apple Silicon Mac. The image-to-3D models polywright uses were only run on NVIDIA cards.

## Linux

Not tested on Linux; follow the manual install at <https://docs.comfy.org/installation/manual_install>, read 2026-12-06 (a git clone, then `pip install -r requirements.txt` in a virtual environment).

## Get a 3D model

1. In ComfyUI, open **Templates** (the menu, or the template browser on the left) and pick the 3D category.
2. Choose TRELLIS.2 or Pixal3D. ComfyUI lists the model files the template needs and offers to download them.
3. Save the workflow, in the editor's format or in API format (**Export (API)**), and pass it to `pw.py gen --workflow`. A workflow with subgraphs has to be exported in API format.

That is how both models were run for polywright. `pw.py gen` without `--workflow` uses Hunyuan3D-2's nodes.

## Point polywright at it

`pw.py` tries `http://127.0.0.1:8188` unless you set `POLYWRIGHT_COMFYUI` to a comma-separated list of hosts, for example a second PC:

```sh
# Windows (PowerShell), for this terminal only
$env:POLYWRIGHT_COMFYUI = "http://127.0.0.1:8188,http://192.168.1.20:8188"
# macOS and Linux
export POLYWRIGHT_COMFYUI=http://127.0.0.1:8188,http://192.168.1.20:8188
```

## Check the install

```sh
curl http://127.0.0.1:8188/system_stats
```

The start of the reply, from Windows 11 on 2026-12-06:

```text
{"system": {"os": "win32", "ram_total": 65939009536, "ram_free": 12087214080, "comfyui_version": "0.44.2", ...
```

## If something goes wrong

- `gen` reports every host with `"up": false`: ComfyUI is not running, or runs on another port. Start it, or set `POLYWRIGHT_COMFYUI`.
- `gen` reports a host with `missing_nodes`: that ComfyUI lacks the 3D model's nodes. Open the template once, as in [the 3D model steps](#get-a-3d-model), or install the nodes it names.
- Out of memory partway through: the card is too small for that model. Try another model or a hosted generator.
- More in [Troubleshooting](Troubleshooting).
