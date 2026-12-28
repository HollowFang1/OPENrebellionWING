# How each system works

[Back to the front page](README.md)

**State:** *in testing* = it is in the last build. *next build* = written and checked by our automatic tests, not played yet.

## The three programs

| Program | What it does | Made with | Base |
|---|---|---|---|
| Galaxy | Star map, windows, missions, economy, escape pod | Rust, macroquad | Open Rebellion (MIT) |
| Battle | 3D battles, bridges, cockpits | C, Vulkan | OpenXWA (GPL v3) |
| Ground | City, storms, missions on foot | Rust, macroquad | our own |

The galaxy hands a battle over with its ships, loads it in the background and takes the result back. The ground game still runs on its own.

## Galaxy

| System | How it works | State |
|---|---|---|
| Star map | Worlds, clouds and routes in 3D. Routes bend around the black hole, which hides what is behind it. | in testing |
| Sector windows | Show only their own worlds and their own sky. Roll up with a double click, dock into slots at the side. | in testing |
| Mission window | Three boxes: also here, front, decoys. An icon is lit when the skills of the front team are enough. | in testing |
| Agents | People with 30 or more in espionage and diplomacy work undercover, grade I to III by the weaker skill. | in testing |
| Informants | A good espionage mission leaves some behind. They report numbers every 10 to 19 days. | in testing |
| Counter-spies | Look for enemy informants on their world. The best can turn a network, which then sends false numbers. | in testing |
| Patrols | Travellers may be spotted at guarded worlds of the other side, by the original game's own tables. | in testing |
| Cancel, keep going, try again | Three buttons for a running or failed mission. | next build |
| Voices | Characters answer when they get an order. | next build |

## Space battles

| System | How it works | State |
|---|---|---|
| Openings and endings | Fleets jump in, fighters leave through the real hangar, the screen shakes with the big ships. | in testing |
| Bridges | 13 bridges. Consoles show the real state of the ship; not every key works yet. | in testing |
| Clickable cockpit | Middle click frees the mouse, left click presses. X-wing first, 21 cockpits to go. | in testing |
| Change of ship | Lose yours and take over the next one, a fighter you watch, or let the rest be worked out. | in testing |
| Withdrawal | The fleet can leave a battle, and the galaxy knows about it. | in testing |
| New ship models | 22 models, made light in several steps for near and far. | in testing |

## Escape pod

| System | How it works | State |
|---|---|---|
| The end of your ship | Seen from the pod: it burns, breaks and throws wreckage that shakes you. | in testing |
| The fall | Fire, clouds and weather fit the world below. Sound of the hull gets worse on the way down. | in testing |
| Instruments | Attitude, needle to the planet, height, speed, hull stress, heat, life support, kind of world. | in testing |
| Beacon | Sending brings help sooner and enemies too. Silent is safer and slower. | in testing |

## City

| System | How it works | State |
|---|---|---|
| Building rules | Streets, houses, signs, dirt and wear come from numbers. Change the climate and the same street looks like another world. | in testing |
| Storms | Eleven kinds: sand, snow, wind, gas, rain, acid, smog, ash, pods, shells, webs. Three strengths. | in testing |
| Shelter | Rain and wind come from one side. Walls and roofs keep them off, best close behind the wall. | in testing |
| Water | Waves, foam, depth, silt and ice in one system. Seven liquids are seven rows of numbers. | in testing |
| Dirt | Gathers in corners and under edges. Oil spreads in rain, footprints stay. | in testing, with a bug: it also covers ropes and droids |
| Day and night | The clock runs. Lamps, windows and searchlights follow it. | in testing |
| Climbing and swimming | Ledges, ladders, ropes, stamina, air. | in testing |
| Cantina | A real room with a bar, a stage, a card table and guests. | guests: next build |

## People

| System | How it works | State |
|---|---|---|
| 3D bodies | Eleven bodies. Their poses are baked and two are mixed on the graphics card, so a person costs little more than a wall. | in testing |
| Soft motion | Up to eight soft spots for each body, each with a spring. Speed, turning and stairs move them. | next build |
| Sitting | A round of 17 seconds: sit, talk, lift, drink, rest. Everybody starts at another moment. | next build |
| NPC Maker | Finds the joints of a model, fits clothes, finds the angle of the arms from the sleeves, leaves out skin under cloth. | works in the browser |
| Things with states | A small text file says what happens: *when the player shoots the box, go from closed to open*. | next build |

## The alien script

Two fonts lie over each other. Each letter changes at its own moment with a blue glow. The places of the letters are those of the English word, so nothing jumps. A sign waits until you look at it; a message starts by itself. In battles it takes about half a second.

## Shaders

Our own, in the ground game. The clips are in the [shader gallery](docs/shaders/index.html).

| Shader | What it draws |
|---|---|
| `SOLID` | Every wall, machine and roof: plaster, concrete, metal and stone, with grime, rust, cracks, wet runs, sand, snow and webs on top. |
| `GROUND_FN` | Slabs in three sizes with joints and cracks that do not repeat, with real depth close by. |
| `MARK` | Spills, oil with a rainbow skin, scorch marks, moss, litter, eight kinds of footprints. |
| `WINDOW_FN` | A lit room behind each window without a model. |
| `PERSON` | People as pictures, lit by sun and lamps. The light choice for slower PCs. |
| `HOLO` | Advertising holograms with scan lines. Storms tear at them. |
| `BEAM` | Light in the air under a lamp, with dust and grain. Searchlights too. |
| `BRIGHT` | Glow around whatever is very bright. |
| `SKY` | Sun, moons, stars, three layers of clouds, eight kinds of air, and the shield around a world. |
| `FLY` | Rain, sand, snow, ash and seeds, thousands at a time, each with its own size and speed. |
| `FINISH` | Drops on the eye, ice from the edges, darkness when the air runs out. |
| `RINGS_FN` | Rings where drops fall into anything wet. |
| `WATER` and `UNDER` | The surface of all liquids, and what it is like below. |
| `GROWTH` | Slime, moss and vines on walls. |
| `LAND` and `BLADES` | Open land that shows no pattern from afar, and grass that bends. |
| `FAR` | Turns far houses into flat pictures, to keep the speed up. |

The galaxy has about ten more: the black hole, sector edges, hyperspace, the fall of the pod. The 3D battles use 169 shaders of OpenXWA, which are not ours.

## Tools

| Tool | What it is for |
|---|---|
| NPC Maker | Townspeople and things, in the browser |
| Speed test | Flies the camera to seven places and writes frames per second, the slowest pictures and memory into a text file |
| Test list in the game | F1 shows what to test, takes a picture and keeps the words of the tester with the exact place |
| Demo packer | Builds a demo without any file of the two original games |
