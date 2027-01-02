# Orbital Fortress · 0.9.4

**Single-player arcade shooter · Windows x64 and Linux x86_64 · English and German**

Fly five isometric sectors in **The Fortress**, then take the same fighter into a top-down battle in **The Armada**. You can play with a keyboard or a gamepad.

## Start the game

Extract the entire archive before launching. The game data is built into the executable. You do not need to install Godot.

**Windows** — Open the extracted folder and double-click `fortress_0.9.4.exe`.

**Linux** — Open a terminal in the extracted folder and run the following commands. The first command restores execute permission if it was lost during extraction.

```sh
chmod +x ./fortress_0.9.4.x86_64
./fortress_0.9.4.x86_64
```

At the title screen, use **Left / Right** to select a sector. Press **Enter** or **A** to launch. A new pilot starts in **Gateway** with three fighters, full energy and a full tank.

## Your first flight

In Chapter I, the fighter moves forward automatically. Steer sideways and change altitude to line up your shots. The diamond below your fighter shows where you are over the flight path. Match the altitude next to the diamond to the height range shown above a target.

Watch the three bars beside your fighter.

| Bar | What it shows | What to do |
| --- | --- | --- |
| Mint | Hull energy | Collect green crosses to repair damage. |
| Amber | Fuel | Shoot yellow fuel tanks in Chapter I. Fly through fuel pickups in Chapter II. |
| Cyan | Weapon charge | Release the trigger between targets to recharge your weapon. |

The lightning bolts show your weapon tier. A pink bar replaces the cyan bar during a temporary weapon boost and counts down the remaining time.

## Controls

These are the default bindings. Open **Esc → Controls** to check your pilot’s current assignments, remap actions or toggle gamepad vibration.

| Action | Keyboard or mouse | Gamepad |
| --- | --- | --- |
| Steer left or right | A / D | Left stick left / right |
| Chapter I · Climb / descend | S / W | Right stick back / forward |
| Chapter II · Move up / down | W / S | Left stick up / down |
| Fire continuously | Hold Space or left mouse button | Hold RT |
| Boost | Shift | A |
| Brake | Ctrl | B |
| Pause and open the menu | Esc | Menu / Start |
| Confirm / go back | Enter / Esc | A / B |

### Chapter II actions

| Key | Action |
| --- | --- |
| E | Fire a tracking pulse at the nearest enemy. |
| Q | Activate a short defensive shield. |
| X | Switch between focused fire and spread fire. |
| B | Trigger the smart bomb once per flight. |

Chapter II uses available gamepad buttons for these actions. Check **Controls** to see how they fit around your existing boost and brake bindings.

### Display and screenshots

| Key | Action |
| --- | --- |
| F11 | Switch between full screen and windowed mode. |
| F3 | Show or hide performance information. |
| Pause | Freeze or resume the flight and audio without opening a menu. |
| F4 | Hide or restore the information panels, even while frozen. |

For a clean screenshot, press **Pause**, then **F4**. Shots, pickups and the gauges beside your fighter remain visible. Capture the image with your usual screenshot tool. Press **F4** again to restore the information panels and **Pause** to resume.

## Progress and unlocks

### Chapter I · The Fortress

Complete **Gateway**, **Sentinel**, **The Foundry**, **The Shipyard** and **The Void** in order. Finishing a sector unlocks the next one, even if you earned no medal. Checkpoints last for the current flight only.

**To unlock Chapter II, earn Bronze or better in all five sectors with the same pilot.** The title screen shows which sectors qualify. Use **Up / Down** to switch chapters, select **The Armada** and press **Enter** or **A**.

**The Void** — Shoot the satellite at 2,170 m for a 25% repair before the first asteroid sprint. You have 90 seconds to stop Leviathan. Break all three engines, then fire into the exposed jump drive. You get three seconds before it fires back. If you lose a fighter, the damage you dealt carries over and you get up to 10 seconds back. If Leviathan jumps, the fight starts over.

### Chapter II · The Armada

Chapter II has four bosses. The final approach begins at 08:25 on the route clock. Allow extra time for boss fights and automatic turns.

- **The Armada** — Destroy couriers to collect upgrades. Red fighters are tougher and hit harder than green ones. Destroy The Warden’s four outer modules and its reactor before 02:00.
- **The Observatory** — Striped walls block shots from both sides. At 04:00, destroy the three rotating targets around The Oculus to expose its iris.
- **The Refinery** — Dodge the hydraulic presses. Hunters may wait for the presses to open and then fly through in pairs. Your weapons are offline during both bonus runs.
- **The Harvester** — At 06:00, shoot the shoulder joints when the cutters close. Dodge detached blades, even with a shield. Shoot large fragments for 250 points each. When the furnace opens, move clear of the warning line before the molten iron erupts.

**Boss rewards** — Collect the green cross after each of the first three bosses for up to 25 hull energy or 1,000 points at full health. The Harvester’s reward is inside the Supply Station, just beyond the first hatch.

- **The Citadel** — Choose a shield, a weapon upgrade or a second repair at the Supply Station. The pump fills your tank. Watch for attacks from behind as you leave.
- **The Reactor** — The first turn reverses your flight direction. Steer in screen directions. The presses stay open during the blackout. Watch the warning lamps when power returns.
- **The Abyss** — After the next turn, take the upper lane for the last fuel depot. Pick up a repair and a permanent weapon upgrade before the arena.
- **The Sovereign** — The fighter faces the centre of a fixed orbit. Use the left stick or WASD to move in screen directions. Release to stop. Boost and brake change your speed. Break four armour nodes, three generators and the core. Your latest victory is saved in your pilot profile.

**Fuel** — Aim for all 23 pumps before The Harvester. Each restores up to 60 percentage points. A full tank lasts 25 seconds at cruise and less under boost. Fuel use pauses during boss fights and both bonus runs.

**Bonus runs** — Read the painted speeds and rewards on the deck. At 04:30, choose the wider upper lane at 285 km/h for silver stars or the tighter lower lane at 310 km/h for gold stars and a chance at an extra fighter. Acceleration starts after the divider. At 05:30, look ahead through the 350 km/h bends. The twin cannons are silent and a full brake charge lasts 0.8 seconds.

**Missed a turn?** If you lose a fighter during a bonus run, your next fighter rejoins beyond the course with temporary protection. You keep the points already collected, but lose the completion bonus. Push the stick fully to make sharper turns in the final sprint.

**Cargo tip** — Fly over a purple crate to pick it up and over a receiver to deliver it. You have 45 seconds. The three receivers pay 2,500, 5,000 and 10,000 points respectively. The last one also releases an extra fighter. Losing your fighter costs you the cargo.

## Settings and pilot profiles

Press **Esc** or **Menu / Start** to open the menu. Use **Left / Right** to change a setting.

- **Language / Sprache** — Automatic selects German on German-language systems and English otherwise. Cockpit voice alerts remain in English.
- **Graphics** — Choose your resolution and display mode. The game uses Godot’s Forward+ renderer. A Vulkan-capable GPU with current drivers is recommended.
- **Audio** — Select an output device and adjust flight music separately for each chapter. Set the relevant music slider to zero to turn off flight music.
- **Pilot profiles** — Each pilot keeps separate progress, medals, high scores and controls. Graphics, audio and language settings are shared.

## Updates and notices

The game works offline. By default it checks [GitHub Releases](https://github.com/armin-rc/orbital_fortress_release/releases) for a newer stable version at most once every 24 hours. Turn off **Check for updates on GitHub** in the Esc menu to disable the check. If an update appears on the title screen, click the notice or press **U** or gamepad **Y** to open GitHub. Downloads are manual.

You can also set `ORBITAL_FORTRESS_OFFLINE=1` before launch. The check sends no pilot information or game results. GitHub receives the usual connection metadata.

See [CHANGELOG.md](CHANGELOG.md) for the version history. [GODOT_NOTICES.txt](GODOT_NOTICES.txt) contains the Godot Engine and third-party notices.

Built with Godot Engine 4.8 · Soundtrack *Orbital Dawn*
