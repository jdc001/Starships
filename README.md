# Starships (working title)

Version 0.12.4

A squadron-scale starship combat game for iPhone and iPad, played in simultaneous turns.

**Play:** https://jdc001.github.io/Starships/

On iPhone, open the link in Safari and choose Share > Add to Home Screen to play it full screen.

## How it plays

You take up to three ships on each mission. Each turn you give every ship a course and one action (or hand it to an AUTO captain), then tap ENGAGE. Every ship on both sides carries out its orders together for six seconds. The enemy chooses in secret.

- **Course:** tap or drag in space (+ WAYPOINT adds up to five stops; tap the last one to brake to a stop there facing the target), or pick a tactical order (Strafe, Orbit, Lance, Evade, About, Stop). The dotted line shows exactly where you will go.
- **Orders by department:** HELM (Strafe, Orbit, Lance, Evade, About, Stop, Flank, Jump), TACTICAL (Hold to bank weapon charge, Fire to release it; a cloak adds Strike and Ambush), OPERATIONS (Scan, Cloak, Tractor) and FLEET (Leave, plus the ship switcher, AUTO, RETREAT and ENGAGE). Ships fire by default, and one-off actions drop back to Fire the next turn.
- **Map:** pinch to zoom, drag with two fingers to pan (one finger while a turn plays), tap MAP to see the whole battlefield, or CENTRE to snap back after panning. The first turn frames your whole squadron, known enemies and the objective.
- **Power:** tap or drag a column to set ENG, WPN or SHLD to that level (the bottom edge is zero), tap its label to zero or fill it, or pick a preset (Balanced, Attack, Defend, Run, All stop) under POWER or with a long press.
- **Keyboard:** 1 to 9 select ships, Space or Enter engages.
- **New contacts:** if a new enemy appears within reach of one of your ships mid-turn, the turn pauses so you can retarget each ship (Options › New-contact pause turns it off).
- **Squadron:** tap a ship or its button in the fleet bar to select it. Tap an enemy, or use ◀ ▶ on the target card, to set its target; FOCUS keeps its guns on that target, FREE lets them fire at anything in reach. Your ships share sensors.
- **Jump, mines, drones:** Jump opens an aperture and brings the ship out anywhere you tap, but takes its weapons offline for two turns. Aft mines drop on top of any action every three turns. The Drone Swarm module is passive: four point-defence drones fly with the ship all battle (except while cloaked) and shoot down torpedoes.
- **Railguns:** reach nearly across the battlefield (2,900). Slugs fly straight, so fast, jinking ships can dodge them, and you still need to see the target (your own sensors, a spotter or a scan).
- **Torpedoes:** Fusion (yellow, balanced), Antimatter (red, heavy but slow and short-ranged), Gravitational (blue, light but knocks the target off course and toward planets). Each mount upgrades Mk I to III.
- **Weapons and ranges:** tap a weapon to arm and select it, tap again to hold it. Each armed weapon shows its range inside its firing arc on the map, with the shortest drawn solid. With a weapon selected, tap an enemy to give that weapon its own target.
- **Capacitors:** weapons store up to three charges. A full bank fires a much bigger volley. Hitting a ship that has not spotted you is an ambush for 50% extra damage.
- **Sensors:** you only see the enemy within sensor range, or when they fire, scan or run at flank speed. Otherwise you see their last contact and a circle of where they could be. Nebulae hide ships but blind their sensors and stop shield recharge.

## Ships and roles

| Hull | Role | Strengths and weaknesses |
|---|---|---|
| Kestrel | Escort | Cheap all-rounder you start with |
| Wasp | Skirmisher | Very fast, fragile; empties its swarm and torpedo racks and runs |
| Lander | Assault transport | Tough and slow; needed to capture planets and starbases |
| Warhound | Gunship | Fast, heavily armoured, every gun forward |
| Halberd | Line ship | Balanced, beams cover almost every angle |
| Longbow | Artillery | Twin railguns and the best sensors; lethal at range, helpless up close, so it jumps or cloaks when caught |
| Leviathan | Capital ship | Slow and enormous, guns in every direction, most modules |

Damage stays with a ship after a mission and costs credits to repair. A destroyed ship becomes a wreck until you pay to salvage it. You can own five ships, rename them, and move fitted weapons and modules between them in the shipyard for a refit fee (so tech you can no longer buy stays in service).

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
- **What reputation buys:** each empire unlocks its own hulls, modules and torpedo warheads. Friendly empires pay patronage after every win, scaled by their size, and allies give shipyard discounts.
- **The galaxy moves without you:** border clashes happen between missions. Any empire above 40% faces a coalition.
- **Winning:** Conquest (an allied empire holds two thirds of the galaxy) or Balance of Power (two or more allied empires each hold at least 25%, together 75%).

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
