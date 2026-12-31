# Changelog

## 0.7.4

- Raise Chapter II bonus speeds to 265 and 288 km/h. Each run has an extra bend and still lasts 30 seconds. Fuel supply times and star counts are unchanged.
- Increase fighter hull strength by up to 130% and shot damage by up to 85% over base values. Fighter shots travel 25–60% faster than in 0.7.3. The threat rating still resets on fighter loss.
- The Warden has 122 total HP, faster fire and faster shots. Remaining weapons accelerate when a gun is lost.
- The Oculus has three 24 HP modules and an 88 HP core. Each destroyed module increases rotation speed. Beam pauses are shorter.
- The Harvester has darker armour, two 70 HP joints and a 180 HP furnace. Its remaining arm accelerates. The jet deals 45 damage and the last 45 HP trigger Meltdown.
- Dodge spinning cutters and hot fragments after each arm breaks. Shoot large fragments for 250 points each. The furnace waits for debris to clear.

## 0.7.3

- Face HM-06, The Harvester, at the end of Chapter II's six-minute route. Destroy both cutter arms and dodge the furnace jet. The route clock and fuel consumption pause during the fight.
- Jump to the encounter at 06:00 from the F9 menu in debug builds.
- Striped Observatory walls now stop both hostile and friendly fire at the point of impact. Sparks are harmless.
- Ease into and out of both bonus runs while keeping the 230 and 250 km/h peak speeds.
- Redistribute seven repair drops across the route, down from nine. Fuel placements remain unchanged.

## 0.7.2

- Chapter II fighters gain up to 50% hull strength and 25% shot damage. Armour and lights change from green to red. Losing a fighter resets the difficulty for new arrivals.
- Change the rear attack warning to “GEGNER VON HINTEN!” in German and “ENEMIES BEHIND YOU!” in English.
- Press Pause to freeze or resume either chapter without opening a menu. F4 toggles the HUD, including while frozen.
- Enable the existing flight track in Chapter I. On upgrade, a previously silent Chapter I inherits the Chapter II volume once. Both sliders remain independent.

## 0.7.1

- Replace three boost cells with upgrades at 01:01, 02:22 and 03:31 in Chapter II. This brings the totals to 14 upgrades and 8 cells.
- Give tiers 1–4 the fastest pulse rate during a boost. Tiers 5–6 gain 50% pulse damage and a glowing orange trail. The effect follows the current tier and ends on fighter loss.
- Use the Chapter I impact sound for hits on the Chapter II fighter and keep controller vibration.

## 0.7.0

- Use Forward+ and a three-light studio rig with moderate SSAO across both chapters. Only the key light casts shadows. Keep the existing F9 tools without the lighting comparison controls.
- Replace all six Foundry press models with HP37 V03. Godot retains control of the ram, collision, warnings, impact effects and sound. The paired Refinery presses are unchanged.
- Preserve the 0.6.8 gameplay changes, including tier 6, shield pickups, both bonus routes and the voice settings.

## 0.6.8

- Localize the full Chapter II heading. Add tier 6 wing fire, two more upgrades, two fewer temporary boosts and three eight-second shields in place of three repairs.
- Fill early Warden victories with scout formations. Add banking and smooth the bonus track entrances, exits and rail edges. Set the two runs to 230 and 250 km/h.
- Silence the Chapter II intro and both chapters’ return-of-control speech. Retain the recordings and visual cues.

## 0.6.7

- Rework the 04:30 fork for 210 km/h and the 05:30 single channel for 240 km/h. Add vertical camera anticipation, illuminated chevrons and the original carrier turrets.
- Award a collection bonus at 90% or 100% of the selected route. Keep the separate clean-run bonus.
- Keep the overhead supports and shadows at full strength when the fighter passes underneath.

## 0.6.6

- Extend The Armada to six minutes of flight. Keep Warden at the end of the first two minutes. Add The Oculus at 04:00 and pause fuel use and the route clock during its fight.
- Add The Refinery, seven double presses, a third freight contract and two branching bonus runs. The second run has fixed gun emplacements.
- Frame the Observatory glass with overhead arches. Reduce Hunter contact grace to one second and check shielded hull contact. Reduce early repair drops. Distinguish the pink weapon boost from purple cargo.
- Add six debug entry points. Update both interface languages and the pilot guide.

## 0.6.5

- Enable Chapter II in the editor and debug builds using the F9 build check. Release builds still require five qualifying medals on one pilot.
- Add a Linux x86_64 preset, native user data storage and desktop version synchronization.
- Give rear Hunters two seconds of nonlethal contact after entering view. Their bullets and vulnerability to player fire are unchanged.
- Replace repeated life icons with a counter in Chapter II. Remove the bottom control strip. Play the Shipyard rapid-fire sound during the pink weapon reserve.
- Detail the Observatory bulkheads and keep canopy reflections inside the glass section.

## 0.6.4

- Extend The Armada to four minutes with faster flight after Warden, twelve indestructible passages, a second cargo run and the Observatory canopy.
- Raise Warden's total health from 72 to 87, increase firing frequency and add intermittent reactor volleys. Freeze fuel use and fuel warnings during the fight.
- Add two early repair couriers, separate the fighter's HUD rows and reduce hull impact gain by 20%.
- Add six debug entry points and update both language catalogs.

## 0.6.3

- Improve the opening fleet depth in The Armada. Mark lethal batteries and make collisions with hostile ships fatal.
- Move supplies onto couriers, limit upgrade drops to three and let surviving tankers release fuel.
- Tow optional cargo for up to 45 seconds. Choose a guarded receiver for 2,500, 5,000 or 10,000 points and an extra life pickup at the last stop.
- Give Warden two guns, two cooling units and a shielded reactor with individual damage indicators.
- Add a heavier hull impact in Chapter II. Add independent flight music controls for both chapters using Orbital Dawn, with a quieter mix during speech and pause.

## 0.6.2

- Extend The Armada to two minutes, with frontal formations, flank attacks, rear hunters, shield escorts and two launch bays.
- Add Warden, a timed intermediate boss, and a salvage bonus for early victories.
- Add fuel depletion, faster weapon drain, energy cells and an optional cargo delivery.
- Refine drone models and install all six carrier guns before the hull enters view.
- Add a debug-only horizontal stick speed setting and eight flight entry points.

## 0.6.1

- Add First Contact, a one-minute playable Chapter II demo. The fighter turns into a top-down side-scrolling encounter with two fighter classes and six tracking deck guns.
- Add parallax fleet and orbital scenery, pickups, four special actions, local demo results and debug starting points.
- Use the same Title screen menu label in both chapters and keep the selected chapter when returning.
- Keep the five original sector definitions and medal records independent of demo flights.

## 0.6.0

- Add chapter selection and a new title background for The Armada.
- Read existing medal records per pilot. Five Bronze medals or better unlock Chapter II.
- Separate common bindings from chapter controls while retaining pilot settings.
- Add debug-only Chapter II preview settings and English and German menu text.
- Chapter II flights are planned for a later version.

## 0.5.8

- Extended the standard Shipyard deck and centre line along the flight path. Both sides now open onto space throughout departure.
- Added per-pilot controller vibration for damage, fighter losses and major explosions. Toggle it under Controls.
- Flight timing, difficulty and scoring are unchanged.

## 0.5.7

- Kept the Shipyard runway lights in place during departure and recessed the surrounding dock floor. Extended the centre markings to the final deck section.
- No changes to gameplay, timing or difficulty.

## 0.5.6

- Removed overlapping hull surfaces on the supply ships and the Leviathan bow in The Void.
- Adjusted the camera depth range and shadow distance throughout the Shipyard boss transitions to keep the deck and cruiser in view.
- Replaced the parallel exit decks with a continuous apron and a single pair of outer rails. Restarting restores the regular runway.
- Gameplay and difficulty are unchanged.

## 0.5.5

- Standardized floating pickup artwork and pulse charge across all five sectors. Added a localized first-use recharge hint to Gateway.
- Added six enemies in Sentinel and ten in The Foundry. Updated the medal table and score ceilings.
- Moved The Void's two fuel carriers to 3,600 and 5,260 m and increased each transfer to 40%. The two sprint fields now use indestructible metallic rocks.
- Replaced Leviathan's independent turrets with three armed engine modules. Added escalating salvos, a stronger jump drive, variable waves, paired waves, slow tracking missiles and replenishing repair slots.

## 0.5.4

- Extended The Void to 6,000 m with 93 medal targets. Added a second asteroid sprint, two late Hunters, a bomber and interceptor encounter, and a final pair of fighter formations. Kept the cargo totals and opening encounters.
- Limited a full brake charge to two seconds during the two high-speed sections. Kept boost, braking strength and the stored charge fraction intact.
- Added yellow twin fuel tanks with connecting pipes and a service frame.
- Increased Leviathan module durability, moved the guns outboard, increased gun cadence by 50% and doubled the jump drive attack cadence. Added per-module health bars, damage sparks and an early wave.
- Suppressed the low-fuel pulse and interrupted fuel speech while fuel consumption is paused. Energy warnings remain active.

## 0.5.3

- Added three breakable rocks after launch and a fighter formation near the first checkpoint in The Void. Adjusted medal counts for 84 targets.
- Reduced Hunter health from ten to seven and separated pursuit speed from player braking. Hunters commit to a passing lane.
- Added pickup altitude markers and increased collection tolerances across sectors with floating pickups.
- Added a 25% repair at 2,930 m and moved both Leviathan repairs inwards.
- Added localized climb and dive cues for the jump drive wave, with a charging pulse and a safe altitude indicator.
- Increased vertical shot tolerance and reduced lethal grazing contacts with enemy craft in The Void.

## 0.5.2

- Replaced all five sector HUDs with a shared mission strip and fighter instruments. Kept tutorials, alerts and boss information separate.
- Added a shield countdown ring, tier bolts and a pink boost timer. Weapon boosts restore charge and suspend drain for their duration.
- Fixed repeated escort creation on the final 20 m of the Leviathan approach. Trailing enemies now leave the view before removal. Added projections for drones and mines.
- Added breakable asteroids with glowing cracks, debris and bonus points. Replaced the final tanker with a repair carrier.

## 0.5.1

- Render the starfield in the opaque pass so the original pulse bolts, exhaust, wing trails, navigation lights and explosion clouds stay visible over empty space.
- Keep a fine holographic grid across The Void, project nearby targets onto it and remove the decorative fleet.
- Check banked wings and fuselage against opposing ships, satellite panels and rotating asteroids. Hull impacts cost a life. Mines damage energy even with a shield.
- Lock each Hunter's passing lane before it overtakes the fighter.

## 0.5.0

- Added The Void, a 5,000 m flight from the launch deck into open space with a high-speed asteroid run and a timed pursuit of Leviathan.
- Added overtaking hunters, mine layers, orbital defenses, fuel carriers, level 4 rear fire and altitude projections.
- Extended the Shipyard departure deck and increased the final reactor attack rate.
- Restricted flight tests to the editor and debug builds. Added English and German sector text.

## 0.4.6

- Added English and German interface text for all four sectors, menus, controls, tutorials and results.
- Added a global language selector to the Esc menu. Automatic follows German system locales and otherwise uses English.
- Kept voice calls, sector names and in-world signs in English.

## 0.4.5

- Reworked the Shipyard battleship laser with a charging muzzle, a white-hot beam, pulsing edges, light spill and a brief camera kick.
- Shortened laser firing intervals to 3.2 seconds during the turret fight and 1.9 seconds when the laser is exposed. Warning time and damage are unchanged.
- Restored the isometric view as the fighter banks away from the exploding battleship and accelerates out of the shipyard.

## 0.4.4

- Added a low perspective camera and a banked 180-degree autopilot turn between the two Shipyard capital ships.
- Kept strafing screen-relative on both sides. Range is automatic, height uses existing bindings and Boost accelerates lateral movement.
- Moved the blocked turret ahead of the freight platform to 1,998 m and shifted the nearby restart to 2,210 m.
- Redistributed four fuel depots and adjusted mid-flight refuelling on respawn in The Shipyard. Updated medal thresholds for 74 targets.

## 0.4.3

- Widened strafing travel from 48 to 76.8 m across both Shipyard fights and adjusted camera tracking.
- Added a one-second glow and a five-shot spread to exposed reactors. Reset the beam cycle when the laser becomes the active target.
- Added a repair supply at 2,404 m and persistent pickups on both flanks of the boss arena. The cruiser offers one repair and the battleship offers two.
- Raised Shipyard fuel consumption by 30% and depot yield to 40 units. Other sectors retain their previous fuel balance.
- Moved two freight platforms clear of enemy paths. The Shipyard now has 77 targets.

## 0.4.2

- Added four enemies to The Shipyard. Five missile batteries can briefly track the fighter. Gun and rail turrets can fire back after a flyby when the path is clear.
- Added a missile lock cue, rear threat indicators and a spoken countdown for control handovers.
- Aligned alternating volleys with individual barrels and added recoil. Increased salvo frequency by 25% on the cruiser and 35% on the battleship.
- Enabled sustained full-rate pulse fire in both broadside fights. Separate strafing from range control and lock the laser direction 0.8 seconds before firing.

## 0.4.1

- Extended The Shipyard to 4,500 m with two banked autopilot turns at up to 150 km/h, more hull detail and 72 targets.
- Aligned the 2,200 m checkpoint with the laser opening and raised the 3,410 m restart above the cargo lane.
- Replaced the single broadside encounter with a cruiser and a heavier battleship on opposite flanks. Added a camera transition, armoured reactors, persistent wrecks, repair pickups and a telegraphed laser.
- Expanded pickup reach by 30% laterally, 50% vertically and 25% along the flight path in sectors 03 and 04.
- Added three English cockpit recordings for fuel, energy and autopilot, a separate volume setting and gentle effects ducking.

## 0.4.0

- Added The Shipyard, a 4,000 m flight with a banked autopilot turn, a countdown and clear approaches on both sides.
- Added moving cranes, cargo platforms, arc welders, Wasp interceptors, Hammer missile launchers and a battleship engagement.
- Added five sound effects, a third Pulse Laser tier, weapon charge, boost pickups and two temporary status bars. Weapon tuning applies to sector 04.
- Added sector 04 to pilot progression and F9 flight tests.
- In The Foundry, moved the pickup opportunity before the reactor to a repair at 1,540 m and reduced piston reflections.

## 0.3.4

- The checkpoint after the fourth press now restarts the fighter above the guns at 2,492 m. The nearby defenders delay their opening shots on respawn.
- Foundry missile batteries acquire their first target sooner. Subsequent fire intervals are unchanged.
- The ammunition store at 3,170 m drops a collectible extra fighter. Medal and record calculations track actual losses separately from remaining lives.
- Replaced the hydraulic strike with a lower, more heavily damped impact.

## 0.3.3

- Show Pulse Laser level 1 or 2 in the flight HUD. Stack fuel and energy warnings with distinct icons at 20% or below.
- Reworked hydraulic press motion, collars, feed lines and seals. The rod reflects visible geometry using screen-space ray marching.
- Added a dedicated press impact sound, heavier sparks, steam, contact lighting and distance-dependent camera shake.
- Each production core module takes nine individual pulse hits. The 30-second timer and flight controls are unchanged.

## 0.3.2

- The six Foundry presses decelerate at the top and strike reinforced floor plates at full speed. Polished pistons, steam and sparks mark each impact.
- Steer up to 20 degrees to either side during the orbit. Both pulse guns fire independently against six modules with eight hit points each.
- The Foundry now has 41 enemies and 70 targets. Enemies engage sooner and fire 25% more often. The high-speed slalom has tighter turns and an extra wall.
- Fuel consumption in The Foundry increased by 20%. A fifth depot supplies fuel for the escape.
- Foundry medals now require 90%, 75% or 60% of targets for gold, silver or bronze. Loss limits are unchanged.
- Translated the repository documentation and renamed the pilot guide to Instructions.txt.

## 0.3.1

- The title screen shows the pilot, unlocked sectors and personal records. New pilots start in Gateway. Existing shared records migrate once to the active pilot.
- Checkpoints expire on leaving a flight. F9 flights leave records and unlocks untouched.
- Six independently timed presses use warning lights, steam and impacts. Shields protect against enemy fire only.
- Added a 30-second orbit around the production core, six modules, a moving camera, a chain reaction and an automatic departure after the escape.

## 0.3.0

- Added The Foundry with hydraulic presses, moving turrets, generator fields and an escape after the production core explodes.
- Added weapon, repair and shield pickups. Four depots each supplied 25% fuel.
- Extended sector selection and progression across the title screen, flight tests, checkpoints and results.
- Offset the opening at 2,000 m in Sentinel, aligned an earlier respawn and tightened gate A timing.
- Destroyed depots leave no frames behind. Enemy rounds disappear on impact or expiry.

## 0.2.5

- Goliath carries four staggered cannons with 24 hit points each and a protected plasma cannon with 63 hit points.
- The fighter climbs through the explosion on victory. The scene and effects fade out before results and title music fade in.
- Sentinel has 49 targets and two optional repair stations.
- Grouped sources and assets by function, kept the project file in place and versioned Sentinel checkpoints and records separately.

## 0.2.4

- Added directional boost, two repair stations and a multi-stage explosion to the boss arena.
- Allowed more reaction time at the first moving gate in Sentinel.
