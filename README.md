# Orbital Fortress

An isometric arcade shooter for Windows x64, built with Godot 4.8 Standard.
The interface supports English and German. Press Esc to change Language.
The gettext catalogs in Fortress/Localization use English source strings.
Keep format placeholders intact when translating. The [pilot guide](Fortress/Instructions.txt)
covers the controls, scoring, and all five sectors in English.

## Run the game

1. Import `Fortress/project.godot` in Godot.
2. Wait for the asset import to finish and press F5.
3. Select a sector with Left/Right on the title screen. Press Enter or A to launch.

New pilots start in Gateway. Completing each sector unlocks the next one.
Records belong to the pilot who started the flight. Checkpoints last for one flight.

In the editor or a debug build, press F9 for unranked sector tests and Goliath practice. F3 toggles performance statistics.

## Project layout

| Path | Contents |
| --- | --- |
| `Fortress/Main.tscn`, `Fortress/Main.gd` | Entry point and flight loop |
| `Fortress/Core/` | Input, pilot profiles and audio |
| `Fortress/Gameplay/` | Fighter, enemies, obstacles and boss weapons |
| `Fortress/Levels/` | Routes and encounters in Gateway, Sentinel, The Foundry, The Shipyard and The Void |
| `Fortress/Rendering/` | Models, scenery, effects and shaders |
| `Fortress/UI/` | HUD and menus |
| `Fortress/Assets/` | Sounds, graphics and icons |
| `SyncVersion.gd` | Windows export version synchronization |

## Export for Windows

Install matching Godot 4.8 export templates. Select **Project → Export → Windows Desktop**.
The executable contains the game data and appears in the repository root.

For a new release, edit `config/version` in `Fortress/project.godot`. Close the editor
and run the following commands in the repository root with Godot on your PATH.

```powershell
godot --headless --path Fortress --script ../SyncVersion.gd
godot --headless --path Fortress --import
godot --headless --path Fortress --export-release "Windows Desktop"
```

Commit the project version, export preset, updated pilot guide and [changelog](CHANGELOG.md)
together. Keep documentation and source comments in English. Track the Godot sidecar
files ending in `.uid` and `.import`. Git ignores the generated executable and `.godot/` cache.
