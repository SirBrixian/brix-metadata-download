# BRIX Metadata for Sony

Free plugin for DaVinci Resolve Studio. Drop it on a clip on the Edit page, and the Inspector shows the settings the Sony camera wrote in the file.

**[Download BRIX Metadata for Sony 0.2 for Mac](https://github.com/SirBrixian/brix-metadata-download/releases/download/v0.2/BRIX_Metadata_for_Sony_v0.2_MAC.dmg)** (379 KB)

## What it shows

Camera, white balance in kelvin, tint, ISO, Exposure Index, lens, focal length, iris, shutter and gamma.

The values come from the original file, not from the picture after color. If the camera did not write a value, the plugin says "Not in file". It never guesses. The values are read from the first picture of the clip, so a zoom or an iris change later in the clip is not shown.

There is also a small Temp and Tint trim that starts from the camera's own white balance. It is off at 0. For RAW clips, make big changes in Camera Raw.

## What you need

- A Mac with Apple silicon and macOS 12 or later
- DaVinci Resolve Studio. Tested in version 21

## Tested cameras

| Camera | File | Tested |
|---|---|---|
| FX5 | X-OCN (MXF) | In Resolve |
| FX3 | XAVC (MP4) | In Resolve |
| FX6 | XAVC (MXF) | In Resolve |
| A7 V | XAVC (MP4) | In Resolve |
| A9 III | XAVC (MP4) | In Resolve |
| FX30, ZV-E1 | XAVC (MP4) | File reading only, not in Resolve |

FX5 in XAVC is not tested yet. Proxies are not tested yet. A compound clip has no camera file of its own, so put the plugin on the clip inside it.

## Install

1. Save your project and quit Resolve.
2. Open the dmg and double-click the installer.
3. If your Mac blocks it, click Done. Then open System Settings, Privacy & Security, scroll down and click Open Anyway. This happens because the plugin is not notarized by Apple.
4. Open Resolve. On the Edit page, choose Effects, Open FX, BRIX, and drag BRIX Metadata for Sony onto a clip.

To uninstall, quit Resolve and delete `/Library/OFX/Plugins/BRIX_Metadata_for_Sony.ofx.bundle`.

---

This repository only holds the download. Made by [Brix Visual Studio](https://brixvisual.dk). Not affiliated with or endorsed by Sony.
