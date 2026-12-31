# Orbital Fortress

**Single-player arcade shooter · Windows and Linux x64 · Gamepad or keyboard · English and German**

![Orbital Fortress title screen with the red and white fighter banking over a planet](screenshots/ch0_title.png)

Dive under a gate, line up a shot at a fuel depot and pull up before the next wall. Survive five isometric sectors and the camera swings overhead for a second chapter. Now the same fighter can fire in four directions, and enemies can come from all of them.

**[What’s new in 0.7.8](CHANGELOG.md)** · [Download and play](#download-and-play) · [Chapter I](#chapter-i--the-fortress) · [Chapter II](#chapter-ii--the-armada) · [Controls](#controls)

## Download and play

Open **Releases** and choose **Orbital Fortress 0.7.8**. Under **Assets**, download the game archive for your system. The two *Source code* archives contain the public repository files only.

| Platform | Download | Launch |
| --- | --- | --- |
| Windows x64 | Windows ZIP | Extract the archive and run `fortress_0.7.8.exe`. |
| Linux x86_64 | Linux `.tar.gz` | Extract the archive, open a terminal in the game folder and run the `.x86_64` file. |

For example, to launch version 0.7.8 on Linux, run these commands from the extracted folder. Adjust the filename for other versions.

```sh
chmod +x fortress_0.7.8.x86_64
./fortress_0.7.8.x86_64
```

No Godot installation is required. The game uses Godot’s Forward+ renderer. A Vulkan-capable graphics card with current drivers is recommended.

Press **Enter** or **A** to start. Your first pilot begins in **Gateway**. Each pilot keeps separate progress, medals and high scores. You can switch between English and German in the menu. Cockpit voice alerts are in English. Each chapter has its own flight music slider under **Audio**.

## Chapter I — The Fortress

**Full campaign · 5 sectors · 21 km**

![The fighter flies between a docked ship and yellow assembly cranes in The Shipyard](screenshots/ch1_shipyard.png)

| Sector | Distance | Flight plan |
| --- | ---: | --- |
| 01 · Gateway | 3,000 m | Learn the gates, time your boosts and try to hit all 32 targets in one flight. |
| 02 · Sentinel | 3,500 m | Fight through defended fuel depots and take on Goliath. |
| 03 · The Foundry | 4,000 m | Slip under hydraulic presses and escape the production core. |
| 04 · The Shipyard | 4,500 m | Dodge welding arcs and moving cargo as two turns change your approach to the fleet. |
| 05 · The Void | 6,000 m | Evade mines, shake off Hunters and catch Leviathan before it jumps. |

| The asteroid run | Pursuit of Leviathan |
| :---: | :---: |
| ![The fighter threads a gap in an asteroid field](screenshots/ch1_asteroids.png) | ![The fighter closes on Leviathan’s engines](screenshots/ch1_leviathan.png) |

**First flight tip** — The diamond below your fighter marks its position on the flight plane. Match your altitude to the range above the target. Shoot yellow fuel tanks to refuel and release the trigger between targets to recharge your pulse laser.

## Chapter II — The Armada

**Playable demo · 6 minutes of flight · 3 bosses**

Earn **Bronze or better in all five Chapter I sectors with the same pilot**. Return to the title screen and select Chapter II with Up or Down.

![The fighter launches from a carrier deck in The Armada](screenshots/ch2_armada.png)

- **The Armada** — Take control as the camera settles overhead. Hunt upgrade couriers and watch your six. A well-timed brake can send a pursuing Hunter flying past you. Destroy The Warden’s guns and cooling units, then hit its reactor before 02:00.
- **The Observatory** — Weave between striped bulkheads and fly beneath a glass canopy. Break the three rotating targets around The Oculus to expose its iris.
- **The Refinery** — Cross the lit steel bridge and time your run between hydraulic presses. Watch for Hunters waiting on the far side. They can still fire while the press is closed.

| Under the glass canopy | The Oculus |
| :---: | :---: |
| ![Fighters pass beneath the curved supports of the Observatory](screenshots/ch2_observatory.png) | ![The fighter faces the glowing iris of The Oculus](screenshots/ch2_the_oculus.png) |

![Opposing hydraulic presses line the flight path through The Refinery](screenshots/ch2_the_refinery.png)

### Pick your line

At **04:30**, the track splits. Look for the speeds, star values and extra fighter painted on the deck. Your fighter accelerates once you pass the divider.

| Lane | Speed | Stars | Reward for all 69 stars before bonuses |
| --- | ---: | --- | ---: |
| Upper · wider turns | 285 km/h | Silver | 17,250 points |
| Lower · tighter turns | 310 km/h | Gold | 69,000 points and a chance at an extra fighter |

At **05:30**, both routes lead to the same **350 km/h** sprint. The guns along the walls stay silent. Look ahead to the next bend as you chase 80 gold stars.

**Plan your fuel stops.** A full tank lasts 25 seconds at cruise. Each of the 23 pumps restores up to 60 percentage points. Fuel use pauses during boss fights and both bonus runs. Missing a pump between runs can leave you short of the next stop.

**Missed a turn?** If you lose a fighter during a bonus run, your next fighter rejoins beyond the course with temporary protection. You keep the points already collected, but lose the completion bonus. Push the stick fully to make sharper turns in the final sprint.

**How far will you carry the cargo?** The first receiver pays 2,500 points. The second pays 5,000. Reach the last one for 10,000 points and a chance to collect an extra fighter. You have 45 seconds. Lose the fighter or miss the deadline and the cargo is gone.

### HM-06 · The Harvester

At **06:00**, the last machine in The Refinery comes after you. When the cutters close, aim for the exposed shoulder joints. A broken arm sends its spinning cutter hurtling across the arena. Dodge the blade and shoot the large fragments for **250 points each**. Once both arms are gone and the debris clears, the furnace opens.

The route clock and fuel consumption pause during The Oculus and The Harvester. Defeat The Harvester to finish the demo. Demo scores do not count towards pilot records.

**After each boss**, fly through the green cross to restore up to 25 energy or earn 1,000 points at full health. After The Harvester, you have four seconds to reach it before autopilot takes over.

**Watch the enemy colours.** The longer you survive and the more fighters you bring down, the closer new arrivals shift from green to red. Red fighters can take more hits and fire faster, harder-hitting shots. After a loss, new arrivals ease off, but the minimum threat rises at 02:00 and again at 04:00.

## Controls

| Action | Gamepad | Keyboard |
| --- | --- | --- |
| Move left or right | Left stick | A / D |
| Chapter I · Climb or descend | Right stick back / forward | S / W |
| Chapter II · Move up or down | Left stick up / down | W / S |
| Fire | RT | Space |
| Boost | A | Shift |
| Brake | B | Ctrl |
| Pause and open menu | Menu / Start | Esc |
| Freeze or resume without opening the menu | — | Pause |
| Hide or restore the information panels, even while frozen | — | F4 |
| Toggle full screen | — | F11 |

In Chapter II, press **E** for a tracking shot, **Q** for a short shield, **X** to switch between focused and spread fire, and **B** for a smart bomb. Check **Controls** for your pilot’s gamepad assignments, remapping and vibration options.

## Credits and notices

Built with [Godot Engine](https://godotengine.org/) 4.8. Soundtrack — *Orbital Dawn*.

This repository hosts public releases and documentation. The game source is maintained separately. [Godot and third-party notices](GODOT_NOTICES.txt) cover the engine and its components. They do not license the game or its artwork, music and recordings.
