# Starships (working title)

Version 0.15.8

A squadron-scale starship combat game for iPhone and iPad, played in simultaneous turns.

**Play:** https://jdc001.github.io/Starships/

On iPhone, open the link in Safari and choose Share > Add to Home Screen to play it full screen.

## How it plays

You take up to four ships on each mission, within 10 command points. Each turn you give every ship a course and one action (or hand it to an AUTO captain), then tap ENGAGE. Every ship on both sides carries out its orders together for six seconds. The enemy chooses in secret.

- **Course:** tap or drag in space (+ WAYPOINT adds up to five stops; tap the last one to brake to a stop there facing the target), or pick a tactical order (Strafe, Orbit, Lance, Evade, About, Stop). The dotted line shows exactly where you will go.
- **Orders by department:** HELM (Strafe, Orbit, Lance, Evade, About, Stop, Flank, Jump), TACTICAL (Hold to bank weapon charge, Fire to release it; a cloak adds Strike and Ambush), OPERATIONS (Scan, Cloak, Tractor) and FLEET (Leave, plus the ship switcher, AUTO, RETREAT and ENGAGE). Ships fire by default, and one-off actions drop back to Fire the next turn.
- **Map:** pinch to zoom, drag with two fingers to pan (one finger while a turn plays), tap MAP to see the whole battlefield, or CENTRE to snap back after panning. The first turn frames your whole squadron, known enemies and the objective.
- **Power:** tap or drag a column to set ENG, WPN or SHLD to that level (the bottom edge is zero), tap its label to zero or fill it, or pick a preset (Balanced, Attack, Defend, Run, All stop) under POWER or with a long press.
- **Keyboard:** 1 to 9 select ships, Space or Enter engages.
- **New contacts:** if a new enemy appears within reach of one of your ships mid-turn, the turn pauses and the map pulls back to show your ships and every enemy in sight, with letter tags and ranges; tap an enemy to make it the selected ship's target, tap one of your ships to switch, then RESUME (Options › New-contact pause turns it off).
- **Squadron:** tap a ship or its button in the fleet bar to select it. Tap an enemy, or use ◀ ▶ on the target card, to set its target; FOCUS keeps its guns on that target, FREE lets them fire at anything in reach. Your ships share sensors.
- **Jump, mines, drones:** Jump opens an aperture and brings the ship out anywhere you tap, but takes its weapons offline for two turns. Aft mines drop on top of any action every three turns. The Drone Swarm module is passive: four point-defence drones fly with the ship all battle (except while cloaked) and shoot down torpedoes.
- **Railguns:** reach nearly across the battlefield (2,900). Slugs fly straight, so fast, jinking ships can dodge them, and you still need to see the target (your own sensors, a spotter or a scan).
- **Torpedoes:** Fusion (yellow, the cheap starter), Antimatter (red, heavy), Singularity (violet, pulls and damages ships around the hit). Each mount upgrades Mk I to III.
- **Weapons and ranges:** tap a weapon to arm and select it, tap again to hold it. Each armed weapon shows its range inside its firing arc on the map, with the shortest drawn solid. With a weapon selected, tap an enemy to give that weapon its own target.
- **Capacitors:** weapons store up to three charges. A full bank fires a much bigger volley. Hitting a ship that has not spotted you is an ambush for 50% extra damage.
- **Sensors:** you only see the enemy within sensor range, or when they fire, scan or run at flank speed. Otherwise you see their last contact and a circle of where they could be. Nebulae hide ships but blind their sensors and stop shield recharge.

## Ships and roles

There are seven classes, and every empire builds its own version of each. The Concord line (Terran) is the baseline; the other five apply their own way of war:

| Class | Command points | Concord | Kesh | Orrun | Vael | Thane | Sylari |
|---|---|---|---|---|---|---|---|
| Escort | 2 | Kestrel | Skiff | Brute | Mote | Cutter | Chime |
| Skirmisher | 2 | Wasp | Needle | Gorer | Spore | Corsair | Glimmer |
| Transport | 0 | Lander | Shadowdrop | Siege Barge | Seedship | Boarder | Pilgrim |
| Gunship | 3 | Warhound | Fang | Maul | Thorn | Buccaneer | Cantor |
| Line ship | 3 | Halberd | Raider | Ironclad | Bloomguard | Privateer | Choir |
| Artillery | 3 | Longbow | Whisper | Mortar | Lancewood | Longshot | Psalm |
| Capital ship | 5 | Leviathan | Dreadnought | Hegemon | Hive | Freeholder | Cathedral |

- **Kesh:** lighter and quicker, with a cloak fitted free.
- **Orrun:** heavy armour and antimatter warheads, slow to turn; big hulls swap swarms for siege bombs.
- **Vael:** nanites fitted free, sharp sensors, railguns in place of torpedoes on big hulls.
- **Thane:** fast, cheap and missile-heavy, with thin armour.
- **Sylari:** strong shields, long sensors, wide torpedo arcs and singularity warheads, light hulls.

An empire sells you its escorts at reputation 0, skirmishers and transports at +10, gunships at +20, line ships at +25, artillery at +30 and capital ships at +45. Ships cost up to 20% less the better you stand with their builder, plus 3% per friendly shipyard. Any transport can carry out a capture.

**Crew training:** the shipyard's Crew tab trains each ship's crew in Gunnery (+5% damage per rank, tighter railgun spread), Engineering (+4% speed, acceleration and turn) and Damage Control (−4% hull damage taken, +6% shield recharge), five ranks each, each rank costing twice the last.

**Prototypes:** Mk IV weapon upgrades are sold while any allied empire (+50) has tech level 2 or more. Each empire also sells one prototype module at +50 when its tech level is 2+: Aegis Shields (Concord), Ghost Shroud (Kesh), Reactive Armour (Orrun), Living Hull (Vael), Overdrive (Thane) and Choir Targeting (Sylari).

**Mercenaries:** the briefing offers up to three ships for hire for that mission only. They fly themselves and use no command points.

**Command points:** each mission takes up to four ships within 10 command points (transports free, capital ships 5), so two capital ships fill the squadron on their own.

Damage stays with a ship after a mission and costs credits to repair. A destroyed ship becomes a wreck until you pay to salvage it. You can own five ships, rename them, and move fitted weapons and modules between them in the shipyard for a refit fee (so tech you can no longer buy stays in service).

## Weapons

- **Beam:** all-round energy weapon, instant hits inside its arc, best at close to medium range.
- **Torpedo:** cheap guided weapon (600 cr). Warheads: Fusion (starter, light), Antimatter (heavy hitter), Singularity (a solid hit, then pulls every enemy ship nearby toward the blast and damages them all).
- **Swarm:** ten small missiles in any direction; good against shields and drones.
- **Siege Bomb:** slow, shootable area blast: 2.5× damage to starbases and batteries, 1.8× to capital ships, much less to small fast ships.
- **Railgun:** huge reach (2,900) and very fast slugs (4,200). The gunner allows for the target's turn; ships flying straight are hit nearly every time, while hard turns and Evade can still dodge some. Needs the target in sight.

## Missions

- **Territory:** Strike (destroy the squadron), Capture Planet (destroy three defence batteries, then hold a Lander in low orbit through the end of two turns), Capture Starbase (disable it, then hold a Lander alongside).
- **Pay only:** Raid Planet (destroy the batteries), Escort Convoy (get at least two of your client's three freighters across the map), Intercept Convoy (destroy escorted freighters before they cross the map, paid per kill), Assault Starbase (destroy it outright), Bounty Hunt (destroy a named captain's ship), Recon Sweep (fly through three survey points), Rescue (get alongside a crippled ship at the end of a turn) and Blockade (keep a ship in the zone at the end of four turns).
- **Offers fit the system:** each client offers three jobs: a territory job plus two that suit the kind of world (shipyards and fortresses want starbase assaults and blockades, trade hubs want convoy work, outposts and ruins want recon and rescues, and so on).
- **Salvage:** every enemy warship you destroy pays 4% of its value, capped at 15% of the contract's pay, or half that if you lose the field.
- **Defence:** Defend Planet and Defend Starbase are offered by a sector's owner when a neighbour threatens it. Lose and the sector falls.

## The galaxy

Six empires share a spiral galaxy: the Terran Concord (capital Sol), the Kesh Dominion (Khessaru), the Orrun Hegemony (Grul Anvil), the Vael Collective (The Bloom), the Thane Free Worlds (Freeport) and the Sylari Choir (Choirhold). The map has 96 named star systems strung along the spiral arms and joined by hyperlanes, and each empire's territory grows out from its capital, so borders follow the stars. Every system has a type (shipyard, trade hub, forge world, fortress world, ocean world, ancient ruins, nebula haven, frontier outpost and more), a population and a description, and battles there are fought over that kind of world. Core systems are worth three times a rim system and are defended by much stronger ships.

- **Special systems:** shipyards (ships 3% cheaper each), trade hubs (patronage +10% each) and forge worlds (repairs 10% cheaper each, up to 40%) help you while an empire friendly to you (+25) holds them. They show as gold-ringed stars. Every empire starts with exactly one of each inside its borders.

- **Contracts:** tap any border system to see the missions on offer from each neighbouring empire, and the defence contract from its owner. Then pick your squadron in the briefing.
- **Difficulty comes from the map:** how deep the sector is, how big the defending empire is, and how far into the campaign you are. Contracts also keep pace with your three best ships. Building a stronger squadron is how you push into the core.
- **Reputation:** working for an empire raises your standing with it and lowers it with the one you hit. Below -40 an empire refuses to hire you; below -60 it sends its best against you.
- **Diplomacy:** from Standings you can send an envoy with a gift to any empire that dislikes you: +15 reputation (never above 0), once per contract. It costs (400 + 40 per point below zero) cr, plus 5% per contract played, so buying your way back from -60 late in a campaign is expensive but possible.
- **Holdings:** every system you capture for a client becomes your holding. It pays 80 to 160 cr after every contract (more for core systems) while that client holds it and doesn't dislike you, and its shipyard, trade hub or forge perk counts for you. Lose the system and the holding goes with it. Gold diamonds on the galaxy map mark them.
- **Size is strength:** an empire's share of the galaxy sets its tech level (0 to 3). Bigger empires field stronger fleets and build cheaper ships (up to 14% off at level 3, 10% dearer at level 0); below 10% an empire can't build artillery or capital ships, and a fallen empire builds nothing.
- **Allies and reinforcements:** a client you stand at +10 with sends one of its own ships to fight beside you (two at +25 if it holds 15% of the galaxy). Deep in hostile space (most neighbouring systems held by the enemy), the enemy calls in a reinforcement mid-battle.
- **Fund an offensive:** tap a system on the galaxy map to pay a neighbouring empire to attack it between contracts (one per contract; not capitals or your own holdings). The odds depend on the two empires' sizes and how much the attacker likes you. If it wins, the system becomes your holding.
- **Holdings screen:** HOLDINGS on the galaxy map (or MANAGE HOLDINGS in Standings) lists every holding with its income, why a paused one isn't paying, its upgrades and a button to find it on the map.
- **Develop holdings:** Garrison (up to 2: each makes it 30% less likely to fall between contracts), Trade Post (up to 2: +40% income each) and Defence Station (halves the chance it falls; defence contracts there are fought at its starbase).
- **Upkeep:** after each contract you pay 1.2% of your working fleet's value.
- **What reputation buys:** each empire unlocks its own hulls, modules and torpedo warheads. Friendly empires pay patronage after every win, scaled by their size, and allies give shipyard discounts.
- **The galaxy moves without you:** border clashes happen between missions. Any empire above 48% faces a coalition.
- **Winning:** Conquest (an empire allied with you, at +50, holds 45% of the galaxy) or Balance of Power (after 10 contracts, two or more allied empires each hold at least 20%, together 55%).

Progress saves in the browser after every mission. The title screen adds three save slots, a save code you can copy to another device, options (sound, music, screen shake, turn length, watch speed, tips) and the privacy policy.

## Files

- `version.json`: the current version number. The game checks it on start and offers to update when it's newer than the copy the device has cached. Bump it together with `VERSION` in `index.html` on every release.

- `index.html`: the whole game in one file (HTML, CSS and JavaScript, no build step).

- `music/`: the two recorded music tracks (AAC).

## Music

- `music/title_theme.m4a` plays on the title and galaxy screens, `music/battle_mix.m4a` in battle. Both loop and crossfade, and the generative score fades out under them (it still plays the victory and defeat stingers). Turn music off in Options.

## What changed in 0.12.0

Built on the 0.11.0 presentation build, with: the recorded score; department-grouped battle orders; quick power controls; Fire as the default action; first-turn framing and map panning; number-key ship selection; a retarget pause for new contacts; ship-to-ship collision avoidance; salvage pay; one shipyard, trade hub and forge world per empire; system-specific offers and four new mission types; moving weapons and modules between ships; renaming ships.

## What changed in 0.11.0 (presentation only)

No rule, number, AI, mission, economy or save definition was changed. Every simulation function and data table is identical to 0.10.2 (machine-compared), and 24 seeded battles plus a campaign play out turn for turn the same as 0.10.2. Saves from 0.10.2 load as they are.

- **Ships and space:** plated hull art, lit planets and nebulae, new weapon, shield, impact and destruction effects.
- **Battle console:** rebuilt HUD for iPhone and iPad, with order rows above ENGAGE on phones, side rails on tablets and a first-turn coach strip (follows the Tips option).
- **Galaxy map:** redrawn strategic plot with territories, fronts and campaign replay.
- **Screens:** new title, shipyard, briefing, debrief, standings, saves and options.
- **Sound:** re-synthesised effects and a generative score (still WebAudio, no audio files).
- **Cinematics:** mission arrival card, engage commit, kill call-outs, victory and defeat banners, camera framing while a turn plays.
- **Type:** Michroma, B612 and B612 Mono, embedded in the file (SIL Open Font License).

Still one `index.html` with no build step. The file is larger (about 710 KB) because the fonts and new art code are inside it.

Display fix: the torpedo range label is rounded (it could read "TORP 880.0000000000001").

To put back the shield widget hiding 0.10.2 used on tablets in landscape, add `#hud #shw{display:none}` to the end of the last style block.
