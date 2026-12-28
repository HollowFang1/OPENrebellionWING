# Plans

What is still open, in the order we want to do it. The numbers are those of our own list, so they jump. Done work is in [CHANGES.md](CHANGES.md).

## Rule for now

**No new features until the first list is empty.** A line only counts as done when somebody has played it and seen it work.

## 1. Finish what is there

| | What | Done when |
|---|---|---|
| #93 | Some 3D battles crash and are settled in 2D. | The cause is found and ten battles in a row run to their end. |
| #190 | Short stutters of 33 to 50 ms in the city. | The speed test shows no picture slower than 25 ms at high quality on the test PC. |
|  | The wet ground effect also covers ropes and droids. It belongs on the ground only. | No ground pattern on ropes, bridges, droids or people, in any storm. |
|  | Rain: runs off roofs and edges, follows the wind, and more drops on the eye when moving into it. | Seen from under a roof, on a roof and on a rope. |
|  | Memory test: two hours of play with battles, city and star map. | Memory stays level. The log shows it. |
| #413 | "Keep going: no" on a mission is forgotten when a save is loaded. | Saved, loaded, still no. |
| #61 | Closing the game must stop the Razer vibration. | Closed in the middle of a battle: silence. |
| #21 | After you are lost the small target model still shows. | Gone in the view from outside. |
| #38 | When the game is paused, the star map must stand still too. | Paused for a minute, nothing has moved. |
|  | The galaxy program has one source file of 32,000 lines. | Split into parts by window, with the tests still passing. |

## 2. First hands-on test

- [ ] Build of everything up to version 111
- [ ] Demo for two testers, with a speed test that writes a report
- [ ] Fix what they find
- [ ] Settle the licences of all bought and downloaded packs (see [CREDITS.md](CREDITS.md))
- [ ] Remove or replace whatever cannot be shared
- [ ] First public download

## 3. People and surfaces

- [ ] Better bodies and faces for the townspeople, with real skin and cloth
- [ ] Clothes for the crowd: hooded robes, ponchos, vests, coats, belts
- [ ] Longer motions: more walking frames, talking, working, dancing
- [ ] Bridge walls: a panel layout for each ship instead of one for seven
- [ ] Scratches, edges and wear on bare metal
- [ ] Sharper pictures for the fighter cockpits
- [ ] Desert town with domed houses, tents and a market

## 4. Everything else, by area

### Missions, spies and diplomacy

- [ ] **#342** Informants want something before they talk: win a game of sabacc against them, a payment or a favour. Lose, and they talk less or tell the enemy.
- [ ] **#337** Make the 20 new kinds of mission work, one after another.
- [ ] **#343** A place to put counter-spies on purpose, and a list of all networks and reports. The computer player does not yet use what its informants tell it.
- [ ] **#332** Shift and Ctrl to choose several people in the world window, and the turning globe there.
- [ ] **#230** Defend slot in the mission window: play the defence as that character.
- [ ] **#231** Teams on a mission can join up or split up later. The computer player too.
- [ ] **#232** Way of working for diplomacy and decoys: aggressive, sympathetic, generous, each with a good and a bad side.
- [ ] **#237** Demands from worlds before they join: a ship, resources, a mine, a shield.
- [ ] **#238** Exclusive rights: a world joins if a ship such as the X-wing is built only there.
- [ ] **#240** Prejudice on some worlds for or against the one you send.
- [ ] **#241** Slavery as a theme in diplomacy: worlds that want it ended, or want you to look away, with a price either way.
- [ ] **#325** Being seen by a patrol could warn the target or cost days. Now it is only a message.
- [ ] **#347** Prisoners get a use: question, exchange, win over. A prisoner on a planet cannot be moved to a fleet yet.
- [ ] **#269** Pods that got away bring officers back.

### Strategy game and windows

- [ ] **#234** Ship window: resize, sections that open and close, and weapon arcs shown on the 3D ship.
- [ ] **#235** Power: switch systems off, send their power elsewhere, with presets. Must count in the 3D battle too.
- [ ] **#236** Crew, gunners and special people in the ship window, with levels. Every bonus has a bad side.
- [ ] **#239** Space stations with levels, perks and a crew.
- [ ] **#259** Facility window: how well it works, its damage, and a switch to turn it off.
- [ ] **#244** Join up to six sector windows into one long scrolling window.
- [ ] **#246** Fleet window: the world turns, with the fleet as small 3D ships.
- [ ] **#247** A quick look from the bridge of a ship, with almost no loading.
- [ ] **#255** C-3PO's menu: Build Ships, Troops and Facilities, Galaxy Overview, Objectives.
- [ ] **#256** Message windows can stay open and be moved aside.
- [ ] **#258** Moving backgrounds in message windows, first the cheering crowd.
- [ ] **#245** A mouse droid that runs across the galaxy screen and annoys R2.
- [ ] **#51** The top and left bars fold away.
- [ ] **#33** Encyclopedia: turning planets with the new facts, and the 3D ships.
- [ ] **#46** A tooltip on every button, icon, column and number.
- [ ] **#34** A guide for new players to all the new features.
- [ ] **#45** Right-click a ship: View bridge.
- [ ] **#53** Player profiles for a family, each with own pilot and saves.
- [ ] **#85** Look settings: colours of mouse, menu, lights and tooltips; see-through windows.
- [ ] **#348** Economy: maintenance tools, pilot training and research, makeshift ships, taking weapons off wrecks.
- [ ] **#349** Civilian traffic, smugglers and pirates, blockade runs.
- [ ] **#350** Sabotage on a ship as an event that you see, with a damaged ship that limps home.
- [ ] **#401** New icons and lore pictures for Rebellion, photographed from the turning 3D ships.

### Star map

- [ ] **#35** A notification brings its world to the front.
- [ ] **#43** Right-click on a planet opens its window.
- [ ] **#141** Colours of the suns on the star map.
- [ ] **#351** Rings and strange features of the planets.
- [ ] **#352** Turning the map all the way round and looking from below.
- [ ] **#140** Your real ships in orbit, seen from the city.

### Space battles

- [ ] **#248** Faster loading of the battle. Measure first.
- [ ] **#59** Check every ship and fighter: name, 3D model and picture against the lore.
- [ ] **#353** Shield hits on big ships: flash, ripple and sound where the shot lands.
- [ ] **#354** Laser hits on fighters need a real knock, sparks and sound.
- [ ] **#355** A better mouse for flying.
- [ ] **#356** New light for the battles instead of the old one (last).
- [ ] **#357** Planets in battle: turning, with clouds, weather and air at the edge.
- [ ] **#62** Our options pages instead of the old XWA ones.
- [ ] **#63** Button pad: its keys cannot be assigned yet.
- [ ] **#64** Razer: hits left and right, a low engine hum, richer effects.
- [ ] **#358** SignalRGB and Razer lights: still to try on the real keyboard.
- [ ] **#359** Pilots seen in their cockpits, and what they shout before the end.
- [ ] **#393** Corvette that breaks apart (CorvetteExplode) and the damaged Nebulon-B still use the old models.
- [ ] **#399** Big ships break into real parts that spew air, gear and crew, mostly with effects and light sprites. The new ships are already split into parts for this.
- [ ] **#407** Same light treatment for the big ships (Star Destroyers, Super Star Destroyer, Mon Calamari): flat hull, detail as a picture.
- [ ] **#408** Lengths to check against the books: bulk freighter, Action IV, bulk cruiser, escort carrier, Quasar, Interceptor, Defender, Lambda shuttle, and all ships still on the 1999 models.

### Bridges and cockpits

- [ ] **#285** Corellian Corvette: gunner seats at her turrets.
- [ ] **#360** Consoles that really work on every bridge: guns, shields, engines, damage lights.
- [ ] **#25** Bridge keys move, light up and click when pressed.
- [ ] **#18** Centre console with messages and the state of the mission.
- [ ] **#361** Crew on the bridges who move and work.
- [ ] **#76** Inside lighting for the other 14 bridges.
- [ ] **#17** Targeting brackets show through the hull of the bridge.
- [ ] **#82** Ships lean and sway with turns and hits.
- [ ] **#83** Engine power by engine, and power to the shields.
- [ ] **#362** Clickable buttons for the other 21 fighter cockpits.
- [ ] **#363** R2 units and mouse droids that come and go on the bridge.

### Battle openings and escape pod

- [ ] **#364** 12 to 13 openings and endings, with turrets that lock like a drum.
- [ ] **#365** Special openings when Vader, the Emperor, Luke or Mon Mothma is aboard.
- [ ] **#366** The deep Star Destroyer alarm, and far more ambience.
- [ ] **#367** Ships leave hyperspace without the lag-like blur, picture and sound in step.
- [ ] **#368** New sun, stars and lens flare.
- [ ] **#369** The Star Destroyer's hangar must not look like a hole.
- [ ] **#109** Abandon ship on the bridge for the Empire, 16 seconds with your sound.
- [ ] **#114** Escape pod bay with a hatch, a second kind of pod, more crash sites.

### Ground city

- [ ] **#409** Conversations on the ground: a menu with answers to pick, for cantinas, contacts and informants (goes with 342).
- [ ] **#416** NPCs from the NPC Maker in cantinas, with jobs and talk.
- [ ] **#417** States for people too (talks, sits, dances), and what one thing does to another: shoot the switch, the door opens.
- [ ] **#411** Springs for what hangs loose on 3D people: hair, skirts, sleeves, straps.
- [ ] **#415** A 3D Hutt: needs a model. Belly, jowls and tail can already swing.
- [ ] **#389** A grey alien for the streets: a Columi or a Bith, both in the reference books.
- [ ] **#129** More city styles: Naboo, Duros, Hutt, Bothan, Ithorian, and desert, mountain and forest towns.
- [ ] **#149** Storms start by themselves on the right worlds. Masks to wear.
- [ ] **#202** Bombarded worlds keep ruins and craters.
- [ ] **#297** More droids that break and townsfolk who fall.
- [ ] **#298** Music and voices in the cantina, a guard who answers, more houses to walk into.
- [ ] **#181** Ride in a boat. More ropes, ladders and vines to climb.
- [ ] **#196** Vagrants, papers, wanted posters, news from the campaign on the screens.
- [ ] **#200** Bushes, trees and rocks outside the city.
- [ ] **#160** Goo on roofs too, and shadows without saw edges on medium.
- [ ] **#328** The crawling bugs of the storms need a better look.

### Ground missions and story

- [ ] **#311** Guards in Imperial bases, music, and missions that start from the strategy game.
- [ ] **#310** Starfall, still missing: pipes to hang from, more grenades, codes to type, magma, crushers, low gravity, the last fight.
- [ ] **#299** The pit: the rest of the assassin droid's story, with Bossk and the Hutts.
- [ ] **#305** Moff Rebus lost the blueprints: a mission in the sewers of Anoat City.
- [ ] **#315** Sabacc for a ship or for information, cheats with a skifter, Hutts at the table.
- [ ] **#78** A level for each of the 25 kinds of mission on foot.
- [ ] **#111** 79 characters of the game have no picture of their own yet.
- [ ] **#402** Planet invasion on the ground, 3D or 2D.

### Whole game

- [ ] **#394** NEW DIRECTION: everything in 3D. On the ground: real 3D people, beasts and droids, first the rancor. The 2D ones we made stay as the alternative.
- [ ] **#400** Two modes: 3D and 2D. The 2D pictures are taken from the 3D models: ground people, low-quality land, the old 2D space battle and the icons.
- [ ] **#221** Memory: look for the next big saving.

## Later

- Multiplayer. Galaxy, battles and ground missions each keep their own time today, so this comes after they are linked.
- Generated planets to walk on.
