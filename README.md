<h1 align="center">Chamsys Magicq - Lighting Control and Pixel Mapping on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6f42c1?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Chamsys Magicq - lighting console software, cue stack programming, pixel mapping, DMX playback</i></p>

<p align="center"><img src="./assets/cover.png" alt="Chamsys Magicq on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Download Button</h2>

<p align="center">
  <a href="https://hubab10.github.io/chamsys-magicq/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Chamsys Magicq

Chamsys Magicq is a lighting control application from ChamSys Ltd. It runs shows through cue stacks, palettes, and pixel mapping, sending DMX and Art-Net output from a Windows PC or with connected hardware.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | 1366x768 display, wired Ethernet | Dedicated GPU, Gigabit Ethernet for Art-Net |
| Storage | 500 MB free | SSD with 2 GB free for show files and logs |
| Output | MagicDMX or Art-Net node | ChamSys USB-DMX interface or networked nodes |

## Recipes

### Recipe 1: Patch a moving head fixture

Add a new fixture to the patch so it responds to DMX addresses.

1. Open the Patch window with the Patch button on the toolbar.
2. Click an empty row and press Choose Fixture.
3. Pick the manufacturer and model, then set the start DMX address and universe.
4. Press Patch to confirm and verify the channel count fills correctly.

**Gotcha:** Overlapping addresses on the same universe silently conflict, so check the occupied range column before patching.
​
### Recipe 2: Record a cue stack from scratch

Capture a sequence of looks into a playable cue list.

1. Select the target Playback fader and press Record.
2. Set intensities and positions on the programmer, then press the Go or Record button to store Cue 1.
3. Adjust fixtures for the next look and record again to append Cue 2.
4. Press Clear to release the programmer, then raise the playback fader to test.

**Gotcha:** Recording with the programmer still active can carry stale values into the next cue unless you press Clear between looks.

### Recipe 3: Build a pixel map over a matrix

Map fixture pixels to a video or image source for effects.

1. Open the Pixel Map window from the toolbar.
2. Set the grid width and height to match your LED matrix layout.
3. Drag fixtures into cells, or use Auto Layout to place them in order.
4. Load an image or media source and assign it to the map layer.
​
**Gotcha:** Fixture order in the patch must match physical wiring, or the map will appear mirrored or scrambled on the wall.

### Recipe 4: Save and back up a show file

Store the current show so it can be reloaded later.

1. Press Setup and open the Save Show dialog.
2. Choose a filename and target folder on the local drive.
3. Confirm the save and check the show name appears in the title bar.
4. Copy the .shw file to a USB drive or network share as a backup.

**Gotcha:** Show files saved under a different MagicQ version may not open cleanly, so keep a copy matching the console build.
​
### Recipe 5: Configure Art-Net output to a node

Send DMX over Ethernet to a networked node.

1. Open Setup and go to the Network or DMX I/O tab.
2. Enable Art-Net output and set the local IP to match your network subnet.
3. Assign universes to the node's Art-Net port addresses.
4. Patch a fixture on that universe and confirm the node's activity LED blinks.

**Gotcha:** Windows firewall often blocks Art-Net until the MagicQ executable is allowed through on the private network profile.

### Recipe 6: Create and recall palettes

Store reusable position and color looks for fast programming.
​
1. Select the fixtures you want to include.
2. Set the attribute values you want, such as pan, tilt, or color.
3. Press Record, then tap the Palettes button and choose a palette number.
4. Recall it later by pressing the palette button or entering its number.

**Gotcha:** Palettes only apply to fixtures already in the selection, so record palettes with the full fixture group selected.

## FAQ

### How do I connect a MagicDMX interface to MagicQ?

Plug the interface into a USB port, open Setup, and confirm it appears under DMX I/O. Install the driver from the ChamSys download page first if Windows does not detect it.

### Can MagicQ run without any hardware attached?

Yes. MagicQ runs in demo or offline mode with no DMX output, which is useful for programming and rehearsing cues before connecting a node or interface.

### Where are show files stored by default?

Show files use the .shw extension and save to the show folder set in Setup. You can change the path or save to a USB drive from the Save Show dialog.

### How do I update the fixture library?

Open Setup and use the fixture library update option, or download the latest library from the ChamSys site and import it through the Patch window.

## Notes

ChamSys, MagicQ, and MagicDMX are trademarks of ChamSys Ltd. This page is an independent guide and is not affiliated with or endorsed by ChamSys. Feature names and menu paths follow current MagicQ releases and may change between versions.

<!-- m:bfa9666cee -->

