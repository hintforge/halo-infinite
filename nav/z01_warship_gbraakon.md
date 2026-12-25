# Nav -- Warship Gbraakon (z01_warship_gbraakon)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P2 (deep-research cascade), ingested 2026-09-28

**Type:** main-story zone (interior mission, Banished ship in space)
**Linear?:** yes
**Chapter:** 1. Warship Gbraakon (campaign section "Ringfall")

_source: deep-research cascade 2026-09-28 · capture: web_fetch · category: mainline unless noted · confidence per claim_

## Entry

New campaign start -- this is the graph's entry node (`architecture.md` Zone Graph). The player wakes aboard a Banished warship. [spoiler: none · enemy-tier: 0 · puzzle-tier: 0 · confidence: high · Confirmed: 2 sources, 2 languages]

## Exit

To `z02_foundation` via edge `(z01_warship_gbraakon, z02_foundation)`.
**Type:** story-gate
**Point of no return:** permanent (pre-replay) -- after this mission the warship can never be reached from the ring surface; missed collectibles come back only through Mission Replay. [spoiler: none · enemy-tier: 0 · puzzle-tier: 0 · confidence: high · Confirmed: 2 sources, 1 language]

## Outgoing edges

- `(z01_warship_gbraakon, z02_foundation)` -- story-gate, finish the mission
- `(TacMap, z01_warship_gbraakon)` -- conditional (Mission Replay), only after completion -- see `architecture.md` Mission Replay row

## Entry tips (3 max)

1. This ship is a one-time visit: sweep it for its Skull and audio logs before leaving, or plan to come back through Mission Replay later. [spoiler: none · enemy-tier: 0 · puzzle-tier: 0 · confidence: high]
2. The Grappleshot is yours from the start of this mission and is the key to almost everything after -- including the Boom Skull perch on the freight lifts (see `../items/skulls.md`). [spoiler: none · enemy-tier: 0 · puzzle-tier: 0 · confidence: high]
3. For **Mix Things Up**, get a kill with every weapon and grenade type available on the ship (mission-scoped; Mission Replay can retry it). [spoiler: none · enemy-tier: 0 · puzzle-tier: 0 · confidence: medium · achievement: Mix Things Up · achievement-hidden: no · trigger_type: collection]

## Sequential gates

1. **Hangar to the lift** (rooms 1 to 8 below) -- fight and grapple through the ship to the lift. [spoiler: progression · enemy-tier: 0 · puzzle-tier: 1 · confidence: high · Confirmed: 4 sources, 1 language]
   - `point_of_no_return:` none
2. **Lift to the bridge** (rooms 9 to 13) -- past the freight-lift room and into the bridge. [spoiler: progression · enemy-tier: 0 · puzzle-tier: 1 · confidence: high · Confirmed: 4 sources, 1 language]
   - `point_of_no_return:` none
3. **Beam controls and two cooling manifolds** (rooms 13 and 14) -- the controls lock you out, so the beam cannot simply be switched off; the objective changes to destroying both manifolds. [spoiler: progression · enemy-tier: 0 · puzzle-tier: 1 · confidence: high · Confirmed: 5 sources, 2 languages]
   - `point_of_no_return:` none
4. **Engine lever, then the escape** (rooms 15 to 20) -- pulling the lever starts the run back through the ship. Take the Banished log on the bridge first. (what happens to the ship and who flies the Pelican are `story` beats -- see `../sections/z01_warship_gbraakon.md`) [spoiler: progression · enemy-tier: 0 · puzzle-tier: 1 · confidence: high · Confirmed: 6 sources, 2 languages]
   - `point_of_no_return:` chapter-bound -- the ship is gone after this
5. **Mission end** -- the mission ends and Foundation begins (the ship's fate is a `story` beat -- see `../sections/z01_warship_gbraakon.md`). [spoiler: progression · enemy-tier: 0 · puzzle-tier: 1 · confidence: medium · Single source -- verify · class:community-wiki]
   - `point_of_no_return:` permanent (pre-replay)

## Room by room

Rooms are counted from the start point; no guide or game screen numbers them. Rooms 1 to 13 lead to the bridge, 14 and 15 are the bridge fight, 16 to 20 are the way out. So the Boom Skull room (11) is the last big room but one before the bridge, and it comes after the only lift ride.

| # | Room | How to tell it | Way on | Read in |
|---|---|---|---|---|
| 1 | Hangar (start) | broken deck, loose platforms, the Pelican behind you | up to the upper level with the Grappleshot; the first turn is given as right through a tunnel (Samurai Gamers) or left over a centre platform and under a half-open door (Item Level, Selphie1999Gaming) | SG, IL, SE, HP |
| 2 | Hangar control room | a console and weapon racks | the only other door | SG, GG, IL, HP |
| 3 | Dark corridor | a short cutscene starts as you enter | through the door it opens | SG, IL, HP |
| 4 | Hologram room | one very large hologram with a voice | door on the left | SG, GG, IL, SE, HP |
| 5 | Ammo room | kinetic ammo crates, a second hologram | straight on | SG, SE, HP |
| 6 | Room with cover | a third hologram; Fusion Coils at the far end | far door, then a straight passage | SG, HP |
| 7 | Deployment bay | a huge open bay with drop-bases hanging in rows | grapple across the gap (right of the door in Samurai Gamers, left in Item Level) and follow the platforms | SG, IL, SE, HP |
| 8 | Lift | door on the right at the end of the bay | ride it up; you look out over the drop-bases | SG, GG, IL, SE, HP |
| 9 | Top of the lift | **UNSC audio log on the floor in front of you as you step out** (U3) | door on the left | GG, SE, SG |
| 10 | Two or three rooms in a row | grenades and an ammo crate on the way | next door is again on the left | SG, SE |
| 11 | Freight-lift room, two floors | platforms moving up and down on the right; **Boom Skull** (K3) | upper floor, far end: of the two doors take the right one | SG, GG, SE |
| 12 | Room before the bridge | two large holograms beside one door; ammo crates on the lower level | that door, then a red and white one | SG, SE, IL |
| 13 | Bridge, upper level | a cutscene, then a large window with the beam controls in front of it; **Banished audio log** (B2) on the right side | use the beam controls once the room is clear | all seven |
| 14 | Under the bridge | one cooling manifold on the left side, one on the right, both yellow and marked by a scan | shoot both, then grapple back up | SG, GG, GP, PPE, HP |
| 15 | Bridge again | a lever next to the broken beam controls | clear the bridge, then pull it; a cutscene plays and the escape starts | SG, GG, GP, SE, HP |
| 16 | Corridor from the bridge | leave by the door at the back of the bridge; right at the fork; slide under a door that is closing | keep running | SG |
| 17 | Top of the lift, flooded | a blue liquid covers the floor and hurts you | grapple across, or use the ledges on the left | GP, SE, PPE, HP |
| 18 | Lift shaft | the lift hangs lower down on the right | jump down; it drops further and sticks between two floors; leave through the gap | SG, SE, PPE, HP |
| 19 | Deployment bay, breaking up | drifting platforms and containers | downwards from one to the next with the Grappleshot; a fall is deadly, and one platform drops if you wait on it | SG, GP, SE, PPE, HP |
| 20 | Last hall | the hangar door at its end | run past everything to the door; the mission ends there | SG, SE, HP |

_source: Samurai Gamers, Gamer Guides, Selphie1999Gaming, Item Level, Gamepressure, ppe.pl (translated from Polish) and Halopedia's level transcript, all read 2026-12-24 (links under Sources) · capture: web_fetch · confidence: high for the order, medium for left and right · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_

Read in: SG Samurai Gamers, GG Gamer Guides, SE Selphie1999Gaming, IL Item Level, GP Gamepressure, PPE ppe.pl, HP Halopedia.

- **No countdown on the escape.** Gamepressure says there is no time limit; Gamer Guides tells you to run as fast as you can. Nobody describes failing it by being slow.
- **The Grappleshot.** Four of the guides use it in the first hangar and none describes picking it up, so you most likely own it from the first step.

_source: Samurai Gamers, Gamer Guides, Selphie1999Gaming, Item Level, Gamepressure, ppe.pl (translated from Polish) and Halopedia's level transcript, all read 2026-12-24 (links under Sources) · capture: web_fetch · confidence: high for the order, medium for left and right · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: progression_

### Who is in which room

| Rooms | Enemies |
|---|---|
| 1 and 2 | a few sleeping Grunts, then about six awake at the console |
| 3 | one Berserker Brute; a thrown Fusion Coil ends it quickly |
| 5 and 6 | Grunts, then a group of Brutes |
| 7 | Jackals with shields, then Brutes at the right-hand door |
| 10 | Grunts and Jackals, then Brutes |
| 11 | Brutes and Grunts on the upper floor |
| 12 | Brutes and Jackals below; a Plasma Cannon stands behind the crate in front of you |
| 14 and 15 | Grunts and Jackals below, Brutes on the bridge when you come back up |

_source: Samurai Gamers, Gamer Guides and Halopedia's level transcript, read 2026-12-24 (links under Sources) · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

In room 13 one Brute flies with a jetpack and fires a Ravager. Gamer Guides and Gamepressure say to take him out quickly; ppe.pl says to watch him first and not let him get close. Gamepressure: keep moving, his shots reach behind cover. His Ravager is worth taking afterwards.

_source: Gamer Guides, Gamepressure and ppe.pl, read 2026-12-24 (links under Sources) · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 1 · category: mainline · spoiler: progression_

## Optional branches / shortcuts

- **Collectibles aboard:** two UNSC audio logs (one granted automatically by the story), one Banished audio log, and the Boom Skull (GamesRadar+, PC Gamer). Container detail: `../items/skulls.md`, `../items/collectibles.md`. Recoverable via Mission Replay. [spoiler: none · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · confidence: medium]

- **Where the Boom Skull room sits (web research 2026-10-24):** once your objective is to reach the bridge: a long room with a floor above and three moving freight lifts on the right. GG Recon: go to the back of the room, before the slope on your left, grapple onto one of the blocks and ride it to the top. PC Gamer: grapple up through the gap in the ceiling, jump onto the middle lift, the Skull sits on a container to your right if you face the wall. It is room 11 of the list above: after the lift, last big room but one before the bridge (placed 2026-12-24). [spoiler: progression · enemy-tier: 0 · puzzle-tier: 1 · confidence: medium (two guide articles agree on the room, differ on the exact step) · _source: WebFetch pcgamer.com/halo-infinite-skull-locations-guide + ggrecon.com 2026-10-24]
- **TacMap tallies in Mission Replay (observed 2026-10-24):** the mission panel reads skull 01/01 and logs 02/02 (one canister 00/01), while the "Area Collectibles" box beside it reads skull 01/02, logs 04/04 and canisters 02/03, so the area box counts more than this mission. The extra Skull is most likely Cowbell in Foundation (inference from the counts; the screen does not name it). [spoiler: none · enemy-tier: 0 · puzzle-tier: 0 · confidence: low (inference) · _source: in-game TacMap 2026-10-24]
- **Banished log B2, Escharum's Testimony 1/9 (confirmed in play 2026-10-24):** on the bridge, to the right after you enter it, on the second level: a small orange-lit tablet standing on the floor against the wall beside a dark pillar, a rack of three Banished weapons just to its left and a low crate to its right. Guides disagree on its timing (Nightly Gaming Binge: on the bridge before the stasis-beam switch; Pro Game Guides: by a door during the escape); Halopedia's "top level of the bridge, next to the door you use to escape" matches the confirmed spot. [spoiler: none · enemy-tier: 0 · puzzle-tier: 0 · confidence: high (confirmed in play with a screenshot) · _source: player report and screenshot + halopedia.org/HINF:Audio_log 2026-10-24]

## Common confusions

- "I left something on the ship -- can I fly back?" -- No. After this mission the warship is unreachable from the ring; use Mission Replay from the TacMap (Winter Update 2022+). Anything you pick up in a replay saves to your current file. [spoiler: none · enemy-tier: 0 · puzzle-tier: 0 · confidence: high · Confirmed: 2 sources, 1 language]

## Sources

- https://samurai-gamers.com/halo-infinite/mission-1-warship-gbraakon-walkthrough/ (EN, 2021-12-28, read 2026-12-24)
- https://www.gamerguides.com/halo-infinite/guide/walkthrough/campaign-missions/warship-gbraakon (EN, updated 2022-02-23, read 2026-12-24)
- https://selphie1999gaming.com/game-guides/halo-infinite-mission-warship-gbraakon-walkthrough-guide/ (EN, read 2026-12-24)
- https://itemlevel.net/halo-infinite-locate-the-bridge-deactivate-the-stasis-beam-guide/ (EN, 2021-12-10, read 2026-12-24)
- https://www.gamepressure.com/halo-infinite/warship-gbraakon/z2f2c7 (EN, 2021-12-08, read 2026-12-24)
- https://www.ppe.pl/poradniki/212012/halo-infinite--okret-bojowy-gbraakon.html (PL, read 2026-12-24)
- https://halopedia.org/Warship_Gbraakon (EN, level transcript, read 2026-12-24)
- https://www.halopedia.org/Foundation_(Halo_Infinite) (EN, accessed 2026-09-28)
- https://es.moyens.net/gaming/guia-halo-infinite-desde-coleccionables-campana-hasta-consejos-multijugador-todo/ (ES, n.d.)
- https://vandal.elespanol.com/guias/guia-halo-infinite-trucos-consejos-y-secretos/historia (ES, 2025-12-26)
- https://www.theloadout.com/halo-infinite/gear-equipment-locations (EN, n.d.)
- https://support.halowaypoint.com/hc/en-us/articles/26608497528596-Equipment-in-Halo-Infinite (EN, official)
- https://kotaku.com/you-can-t-replay-campaign-missions-in-halo-infinite-1848169253 (EN, Dec 2021)
- https://support.halowaypoint.com/hc/en-us/articles/10581554050324-Halo-Infinite-Winter-Update-November-8-2022 (EN, 2022-11-10)

## Cross-system dependencies

> **Cross-system dependency** -- see `../dependencies.md` PON-003: Leaving Warship Gbraakon or Foundation makes their Skulls, logs and mission achievements reachable only through Mission Replay. [spoiler: progression · enemy-tier: 0 · puzzle-tier: 1]
