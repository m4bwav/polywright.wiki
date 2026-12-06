**ffmpeg is optional.** polywright uses it for the videos of `crowd`, `duel` and `lineup --frames`. `crowd` and `duel` fall back to Blender's own FFmpeg when it is missing; `lineup` then writes the PNG frames only.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
ffmpeg -version
```

If the first line starts `ffmpeg version`, any version works; skip to [Getting started](Getting-Started). If it prints `'ffmpeg' is not recognized` or `command not found`, install it below.

## Windows

The ffmpeg project does not publish Windows installers itself; its download page, <https://ffmpeg.org/download.html>, links to builds by gyan.dev, which is what winget installs:

```sh
winget install --id Gyan.FFmpeg --exact
```

Then close the terminal and open a new one, so it sees the new PATH.

## macOS

Not tested on macOS; written from <https://ffmpeg.org/download.html>, read 2026-12-06. With [Homebrew](https://brew.sh) installed:

```sh
brew install ffmpeg
```

## Linux

These steps are for Debian and Ubuntu.

```sh
sudo apt update
sudo apt install ffmpeg
```

## Check the install

```sh
ffmpeg -version
```

```text
ffmpeg version 9.0.1-full_build-www.gyan.dev Copyright (c) 2000-2026 the FFmpeg developers
```

That is the first line on Windows 11 on 2026-12-06. Then `python pw.py doctor` lists its path under `clis`.

## If something goes wrong

- `'ffmpeg' is not recognized` right after installing: open a new terminal. If it persists, sign out of Windows and back in.
- `doctor` still lists ffmpeg under `clis_missing`: the agent was started before the install. Restart the agent.
- More in [Troubleshooting](Troubleshooting).
