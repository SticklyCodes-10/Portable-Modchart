# Portable Modchart

A Polymod mod for the official Friday Night Funkin' game. It adds a lightweight in-game modchart editor and a runtime modifier player without requiring a custom game build or edits to Funkin source.

This is a **native-game reimplementation** inspired by [FNF Modcharting Tools](https://github.com/TheZoroForce240/FNF-Modcharting-Tools). The original project includes an engine-integrated playfield renderer and a larger modifier framework; the stock game's supported mod API does not expose that renderer injection point. This mod therefore uses the official game's scripted-module and note events, and transforms the stock note, sustain and receptor sprites. It does not claim to be a byte-for-byte or feature-for-feature port of the original renderer.

## Install

1. Start Funkin once so it creates its `mods` folder.
2. Download this repository as a ZIP and extract it.
3. Rename the extracted folder to **`Portable-Modchart`** (the folder must contain `_polymod_meta.json` directly).
4. Move that folder directly into the game's `mods` folder:
   ```text
   Funkin/
   └── mods/
       └── Portable-Modchart/
           ├── _polymod_meta.json
           └── data/
               ├── scripts/
               └── modcharts/
   ```
5. Enable **Portable Modchart** in the game's Mods menu, then restart the game.

No Haxe, HaxeFlixel, source build, or manual changes to Funkin are required. This uses the official game's Polymod HScript module support. The official mod installation guide is in the [Funkin repository](https://github.com/FunkinCrew/Funkin/blob/main/docs/INSTALLING_MODS.md).

> The stock game's HTML5 build does not support the normal mods folder. File-based chart saving also requires a native build with filesystem access.

## Open the editor

Start a song and press **F7**. The editor pauses the instrumental and vocals and temporarily disables gameplay key input while it is open. Press **F7** again to close it, restore the previous input setting, and resume playback.

| Key | Action |
|---|---|
| `F7` | Open / close editor |
| `A` | Add an event at the current beat |
| `Tab` | Cycle property: X, Y, angle, scale X, scale Y, alpha |
| `F1` / `F2` | Select previous / next event |
| `Page Up` / `Page Down` | Increase / decrease selected value |
| `Shift + Page Up/Down` | Increase / decrease selected event duration |
| `,` / `.` | Move selected event earlier / later by ¼ beat |
| `T` | Cycle target: both, player, opponent |
| `Q` | Cycle lane: all, 0, 1, 2, 3 |
| `H` | Cycle easing function |
| `Delete` | Delete selected event |
| `S` | Save current song's modchart |
| `L` | Reload current song's saved modchart |

The four lanes use the base game's direction order: **0 = left, 1 = down, 2 = up, 3 = right**. Lane **all** applies the event to all four lanes on its selected side.

## Supported modifier tracks

- **X / Y:** pixel offsets applied to notes, sustain trails and receptors.
- **Angle:** rotation in degrees.
- **Scale X / Scale Y:** additive scale multipliers (a value of `0.25` means 125% of the original size).
- **Alpha:** additive opacity (a value of `-0.5` means 50% opacity).
- **Target:** both sides, player only, or opponent only.
- **Lane:** all lanes or an individual lane.
- **Easing:** linear, quad-in, quad-out, quad-in-out, cube-out, or sine-out.
- **Events:** each event eases from the previous value on the same property/target/lane track to its target value over its duration in beats. Add another event with a value of zero to return a track to its baseline.

Charts are saved to:

```text
mods/Portable-Modchart/data/modcharts/<song-id>.json
```

The JSON file is portable: keep it with this mod and share it with the mod folder. A starter schema is provided at `data/modcharts/template.json`.

## Compatibility and boundaries

- Metadata targets the current official Funkin Polymod API line `>=0.8.0 <0.9.0` (declared as `0.8.0` in the mod manifest).
- The mod uses the official `Module`, `onNoteIncoming`, and `onUpdate` hooks.
- The portable editor is a compact keyboard-driven panel, not a pixel-identical recreation of the original timeline UI. It currently exposes six transform tracks: X, Y, angle, scale X, scale Y, and alpha.
- The chart editor runs during gameplay; it is not a replacement for the official song chart editor.
- It transforms the stock game's note sprites, sustain sprites and receptors. It does **not** add the original tool's independent 3D playfields, custom sustain mesh renderer, or arbitrary HScript modifier class loader. Those require engine-level renderer changes that a folder-only Polymod mod cannot inject into the stock game.
- The code has been written against the public source API, but it has not been built or executed inside a Funkin binary in this environment. Treat the first run as a compatibility test and check the game's mod/script log if your build is on a different API revision.

## Credits

- Modchart concept and feature inspiration: [FNF Modcharting Tools](https://github.com/TheZoroForce240/FNF-Modcharting-Tools) by TheZoroForce240 (Apache-2.0).
- Game and mod API: [FunkinCrew/Funkin](https://github.com/FunkinCrew/Funkin).

This repository's implementation is a separate HScript reimplementation for the official game's Polymod module API; it does not bundle the original project's engine source files.
