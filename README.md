# Orbital Fortress

An arcade flight game for Windows and Linux x86_64, built with Godot 4.8 Standard.
The interface supports English and German. Press Esc to change Language.
The gettext catalogs in Fortress/Localization use English source strings.
Keep format placeholders intact when translating. The [pilot guide](Fortress/Instructions.txt)
covers the controls, scoring, and all five sectors in English.

## Rendering in 0.7.1

Both chapters use Forward+ with a shadow-casting key light, cool fill and rim lights, and moderate SSAO. Check the Godot startup log for the active renderer. If Godot falls back to Compatibility, the SSAO pass is unavailable.

The six presses in The Foundry use HP37 V03. Keep the GLB and the three extracted textures with their import files under `Fortress/Gameplay/Obstacles`. Godot animates the Ram node and keeps its contact face aligned with the collider. Blender is not required to run the project.

## Run the game

1. Import `Fortress/project.godot` in Godot.
2. Wait for the asset import to finish and press F5.
3. Select Chapter I with Up/Down. Select a sector with Left/Right on the title screen. Press Enter or A to launch.

Chapter I (The Fortress) contains all five playable sectors. In release builds, earn Bronze or better in each sector with the same pilot to unlock Chapter II (The Armada). Choose The Armada and press Enter or A to launch a six-minute horizontal shooter demo. The first five seconds are automatic. Move with the left stick or WASD, fire with RT or Space and use boost or brake to reposition. Refuel at the amber pump icons and collect pink cells to restore weapon charge. Defeat Warden by 02:00, navigate the striped bulkheads and survive the Observatory flythrough to 04:00. Destroy the three rotating targets on The Oculus and shoot the iris. The clock stops during this fight. Thread the presses in The Refinery and choose a star trail at the 230 km/h fork. The final 250 km/h channel features S-bends and twin cannons. Demo scores are temporary.

Destroy marked couriers for upgrades. Avoid enemy hulls and red-and-white deck guns even with the shield active. Tow the optional purple crate to one of three increasingly valuable receivers before its 45-second timer expires. Hit Warden’s four marked modules to expose the reactor.

Under **Esc → Audio**, adjust flight music separately for each chapter. Chapter II starts at 15%. Set it to 0% for a silent soundtrack. Chapter I starts at 0%.

New pilots start in Gateway. Completing each sector unlocks the next one.
Records belong to the pilot who started the flight. Checkpoints last for one flight.

In the editor or a debug build, Chapter II is immediately playable without changing the pilot’s medals. Press F9 for unranked sector tests and Goliath practice. Switch chapters on the first row to test Chapter II at one of twenty time offsets with a selected weapon tier. F3 toggles performance statistics.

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
| `SyncVersion.gd` | Desktop export version synchronization |

## Export for Windows and Linux

Install matching Godot 4.8 export templates. Select **Project → Export** and choose **Windows Desktop** or **Linux**.
The executable contains the game data and appears in the repository root.

For a new release, edit `config/version` in `Fortress/project.godot`. Close the editor
and run the following commands in the repository root with Godot on your PATH.

```powershell
godot --headless --path Fortress --script ../SyncVersion.gd
godot --headless --path Fortress --import
godot --headless --path Fortress --export-release "Windows Desktop"
godot --headless --path Fortress --export-release "Linux"
```

On Linux, use `chmod +x fortress_0.7.1.x86_64` if a transfer removed the executable bit. New Linux installations use Godot’s per-user data directory for settings and pilots. See the pilot guide for details.

Commit the project version, export presets, updated pilot guide and [changelog](CHANGELOG.md)
together. Keep documentation and source comments in English. Track the Godot sidecar
files ending in `.uid` and `.import`. Git ignores the generated executable and `.godot/` cache.
