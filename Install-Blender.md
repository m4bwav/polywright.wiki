You need **Blender 4.5 or later** for most polywright commands (5.2 LTS is the tested version). `pw.py` starts Blender in the background, with no window, to render, convert, repair and measure models. Without it, `inspect` falls back to a simpler reader and the other commands report "Blender not found".

## Do you already have it?

Blender is often installed without being on the PATH, so ask polywright where it looks. Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and, from the folder with `pw.py`, run:

```sh
python pw.py doctor
```

If the `blender` entry shows a `version` of 4.5 or later, skip to [Getting started](Getting-Started). If it shows nothing, or an older version, install it below.

## Windows

1. Go to the official download page, <https://www.blender.org/download/>, and click **Download Blender** (the Windows installer). For the long-term support release, use <https://www.blender.org/download/lts/> instead.
2. Run the installer and click through it. The default folder, `C:\Program Files\Blender Foundation\`, is one `pw.py` searches.

Or with winget:

```sh
winget install --id BlenderFoundation.Blender --exact
```

The Steam version works too; `pw.py` looks in Steam's folder.

## macOS

Not tested by hand on macOS; CI tests that `pw.py` finds the app in Applications. Written from <https://www.blender.org/download/>, read 2026-12-06.

1. Download the `.dmg` for your Mac (Apple Silicon or Intel) from that page.
2. Open it and drag **Blender** into Applications.

## Linux

Not tested by hand on Linux; CI tests that `pw.py` finds the official archive unpacked in the home folder.

1. Download the Linux `.tar.xz` from <https://www.blender.org/download/>.
2. Unpack it into your home folder: `tar -xf blender-*.tar.xz -C ~`.

Snap and distribution packages (`apt install blender`) are not verified, and the distribution's version is often older than 4.5.

## Blender somewhere else

If Blender lives in a folder `pw.py` does not search, set the `POLYWRIGHT_BLENDER` environment variable to the full path of the Blender program:

```sh
# Windows (PowerShell), for this terminal only
$env:POLYWRIGHT_BLENDER = "D:\Apps\Blender\blender.exe"
# macOS and Linux
export POLYWRIGHT_BLENDER=~/blender-5.2.1-linux-x64/blender
```

## Check the install

```sh
python pw.py doctor
```

The part to look for, from Windows 11 on 2026-12-06:

```text
 "blender": {
  "backend": "blender",
  "path": "D:\\Program Files\\Blender Foundation\\Blender 5.2\\blender.exe",
  "version": "5.2.1"
 },
```

## If something goes wrong

- `Blender not found. Install Blender (blender.org) or set POLYWRIGHT_BLENDER`: install it as above, or set the variable to the full path.
- `doctor` picks an old Blender when you have several. It takes the newest it finds, and `POLYWRIGHT_BLENDER` always wins.
- More in [Troubleshooting](Troubleshooting).
