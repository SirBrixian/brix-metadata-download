# BRIX Metadata for Sony

Free plugin for DaVinci Resolve Studio. Drop it on a clip on the Edit page, and the Inspector shows the settings the Sony camera wrote in the file.

**[Download BRIX Metadata for Sony 0.4 for Mac](https://github.com/SirBrixian/brix-metadata-download/releases/download/v0.4/BRIX_Metadata_for_Sony_v0.4_MAC.dmg)**

## Why you need it

You are in the edit and need to know how a clip was shot. What was the white balance? Was it 800 or 12800 ISO? Which lens?

The camera wrote most of it in the file. DaVinci Resolve only shows some of it, and for many MP4 clips it shows none of it. So you end up guessing, or opening another program to look it up.

BRIX Metadata for Sony is a small helper for that. Drop it on the clip, and the camera's own settings are in the Inspector, right where you work. It reads the original file, so nothing you do in color changes the numbers.

| | Resolve on its own | With the plugin |
|---|---|---|
| MP4 from FX3, A7 V and A9 III | No white balance, ISO, lens or shutter | White balance, ISO, EI, focal length, iris and shutter. Lens if the camera wrote it |
| FX6 (MXF) | White balance, ISO, lens and shutter. No focal length. EI is only in Camera Raw on the Color page. Iris as a code, such as F53343 | All of it in one place, iris as f/2.8 |
| FX5 (X-OCN) | White balance, ISO, lens and shutter. No focal length. EI is only in Camera Raw on the Color page. Iris as a code, such as F45151 | All of it in one place, iris as f/5.6 |

It is a small tool, and showing you the numbers is its main job. If the camera did not write a value, it says "Not in file". It never guesses.

Compared with the clip metadata in DaVinci Resolve Studio 21.2.2, on our own test clips.

## What it shows

Camera, white balance in kelvin, tint, ISO, Exposure Index and how far it is from ISO in stops, lens, focal length, iris, shutter and gamma.

The values come from the original file, not from the picture after color. If the camera did not write a value, the plugin says "Not in file". It never guesses. If a file has no Sony XML inside, camera, lens or gamma can say "Not read". The values are read from the first picture of the clip, so a zoom or an iris change later in the clip is not shown.

## What it can change

Nothing, until you ask it to. Everything here is off or at 0 when you put the plugin on a clip.

- **Match White Balance.** Pick a kelvin, for example 5600, and copy the plugin to your other clips. They all end there, each counted from what its own camera wrote. It is for clips shot in the same light with different settings. It does not look at the picture.
- **Temp and Tint.** Small trims on top of that. Chromatic adaptation (CAT02) in linear light.
- **Apply Camera EI.** For MP4 files shot in Cine EI. It brightens or darkens the clip to the EI you exposed for.
- **Exposure.** In stops, for all files.

Resolve already applies the EI to X-OCN from the FX5 and to MXF from the FX6. There, Apply Camera EI does nothing and the panel says "by Resolve", so the exposure is not counted twice. This was measured with Decode Using set to Project in a new project. If you have set a fixed ISO in Camera Raw, use Exposure instead.

Canon and other brands are not read. The plugin expects the timeline to be DaVinci Wide Gamut Intermediate. If yours is not, choose the right color space under Input. For RAW clips, make big changes in Camera Raw.

## What you need

- A Mac with Apple silicon. Tested on macOS 15
- DaVinci Resolve Studio. Tested in version 21

## Tested cameras

| Camera | File | Tested |
|---|---|---|
| FX5 | X-OCN (MXF) | In Resolve |
| FX3 | XAVC (MP4) | In Resolve |
| FX6 | XAVC (MXF) | In Resolve |
| A7 V | XAVC (MP4) | In Resolve |
| A9 III | XAVC (MP4) | In Resolve |
| FX30 | XAVC (MP4) | In Resolve |
| ZV-E1 | XAVC (MP4) | File reading only, not in Resolve |

FX5 in XAVC is not tested yet. Proxies are only lightly tested. A compound clip has no camera file of its own, so put the plugin on the clip inside it.

## Install

1. Save your project and quit Resolve.
2. Open the dmg and double-click the installer.
3. If your Mac blocks it, click Done. Then open System Settings, Privacy & Security, scroll down, click Open Anyway and enter your Mac password. The button is only there for about an hour after you tried. This happens because the plugin is not notarized by Apple.
4. Open Resolve. On the Edit page, choose Effects, Open FX, BRIX, and drag BRIX Metadata for Sony onto a clip.

To uninstall, quit Resolve and delete `/Library/OFX/Plugins/BRIX_Metadata_for_Sony.ofx.bundle`. Your Mac asks for your password.

---

Built with the OpenFX headers. Their license is inside the plugin and in [OpenFX_LICENSE.md](OpenFX_LICENSE.md). This repository only holds the download. Made by [Brix Visual Studio](https://brixvisual.dk). Not affiliated with or endorsed by Sony.
