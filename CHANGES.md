# What has changed

[Back to the front page](README.md)

New things are on top. **Next build** means written and checked by automatic tests, but not played yet.

## Version 123 (29 December 2026)

Built, and tested by letting the game fight battles on its own.

**Fixed**
- 3D battles fell back to the 2D window. An earlier repair of dark faces had left 22 ship models without valid collision data. All of them were written again and checked. A damaged model no longer ends a battle.
- A battle with only fighters defending a planet now starts in 3D, with the climb from the ground.
- Fighters in the 2D battle were only dots. They are small 3D ships now.

**New**
- 2D battle in two looks: Classic and Advanced, with gas clouds and stars.
- 2D battles get the way there too: hyperspace, climb from the planet, or leaving orbit.
- A new options page turns each of these ways on or off, and also the travel lines, the shuttle picture and the mission hologram.
- A light runs along the travel lines on the star map.

**Not tested in play yet**
- The planet in the mission window as a blue hologram.
- The shuttle over the picture in the fleet window.

## Next build (versions 103 to 112)

**People**
- Guests in the cantina sit on stools, talk, lift their cups and drink. One sleeps against the wall. A shot makes them run.
- Soft motion for bodies, with a text file for all strengths.
- NPC Maker: bodies, clothes, soft spots, chains of springs for head-tails, export for the game.
- Clothes find the angle of the arms by themselves, and skin no longer shows through.
- Holes at shoulders and collars closed on all bodies.
- Things with states: shoot a box and it opens.

**Galaxy**
- People and ships on their way are shown: a shuttle with a timer between planet and ship, moving stars and the days left in hyperspace.
- A travelling fleet or person can be told to stop at the next world on the way. Nobody in hyperspace can be reached otherwise.
- Characters answer with their voices.
- Missions can be cancelled, kept going or tried again.
- Fonts put right, and the side tray no longer moves the galaxy.

**Ground**
- One camera, one display and one set of effects for city, pit and missions.
- Speed test that writes a report.
- Fixed before anyone saw it: two people with the same body and pose, and only one was drawn.

## Version 90 to 102

- 3D people, droids and beasts in place of flat pictures. The old ones stay as an option.
- The rancor in the pit, with its own walk, blows and fall.
- 22 new ship models, lighter and closer to the lore, in three steps of quality.
- Lengths of ships put right, and ships that cut through each other in formation.
- Cables, hoses and canisters in the missions.

## City

- Walkable spaceport with plaza, market, old town, canals, roofs and docking bay.
- Eleven storms with shelter, warnings and marks left behind.
- Seven liquids, ice, swimming and what lives in the water.
- Cloth on lamps, roofs and doors that hangs still, stirs before a storm and streams in it.
- Repair droids that go round the blocks and plug into wall sockets.
- A real cantina, sabacc by the old rules, droids at the doors of the rich.
- Windows far away are lit at night, with people in some rooms.

## Missions on foot

- Eighteen missions under roofs, ten of them the story *Operation Starfall*.
- The pit on Ylesia.
- Stealth with light, sound and guards who look for you.

## Escape pod

- The loss of your last ship, seen from the pod.
- Instruments built into the wall, life support, beacon, lights for the other pods.
- Hull sounds made anew. The first ones rang like wind chimes.
- Fall, crash, distress call, rescue.

## Galaxy

- 3D star map with a black hole, routes around it, filters and more room between the worlds.
- New mission window on one screen, several people on one mission, rescue, abduction and assassination.
- Agents, informants, counter-spies and patrols.
- Windows roll up, dock, move and come back when something happens there.
- Options in the look of the game, widescreen, sharp cockpit art.
- Mission reports with their pictures.

## Space battles

- Bridges, clickable X-wing cockpit, openings and endings, withdrawal, change of ship.
- Alien script on screens and messages that turns into English.
- Fly-by sounds: each fighter has its own, three passes for a formation.
- After a loss the view stays outside every ship.

## Speed and memory

- Music gives its memory back. Before, every track stayed: about 40 MB in two minutes.
- Pictures of all worlds were held three times. In our test 514 MB became 376 MB.
- Large maps and pictures are let go when nobody has looked at them for a while.
- The log no longer repeats one line in every frame.
- About 28 GB of old files cleared out of the project.
