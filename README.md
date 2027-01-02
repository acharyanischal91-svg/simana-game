# Simana (सिमाना): Bhairahawa stories

**[Play it in your browser](https://acharyanischal91-svg.github.io/simana-game/)**, on a phone or a computer. The link always runs the newest version on the `main` branch.

A 3D open-world story game that runs in the browser, set in a life-size copy of Bhairahawa (Siddharthanagar), Nepal. You play Sujal, who comes home from Qatar to find that a man called Seth has taken his father's grain shop.

- About 38,500 buildings standing on their real outlines, at their measured heights, along 470 km of real roads, lanes and footpaths
- About 3,600 real shops, banks, schools, clinics, hotels and temples with their own names over the door
- Five story missions, with a choice at the end that changes how the town treats you
- 36 story characters, plus locals who live around wherever you are. They have needs, jobs, friends, memories and gossip
- About 20,000 shopfronts with their own keeper, goods and opening hours, plus a Bhatbhateni supermarket and Nischal Pharmacy you can walk into
- People with their own build, clothes, face and way of walking. They wait at kerbs, step around you, look up as you pass, stand talking in twos and threes, and complain when you run into them
- An endless hill country north of town: the Siddhartha Highway climbs past a lake, villages and forests up to the snow, and never runs out
- Riders who really hold the handlebars, steer with them, and put a foot down when they stop
- Car paint with a clear coat, chrome, leather seats behind see-through glass, photographed road, wall, soil, rock and cloth surfaces, and trees made of leaves
- Evening skies worked out from how sunlight scatters in the air, with clouds you can see the light move through
- Street talk in Nepali, with the English underneath, and a namaste or a sorry when you owe one
- Jump, climb walls and cars, and run across the rooftops of the bazaar
- Online play: see friends in the same streets, ride in each other's vehicles, chat and race
- Living streets: worn roads, puddles that mirror the town, rain showers and umbrellas, shop clutter, dogs, pigeons, litter that swirls as you pass, and a full day and night
- Courier runs between shops, street sprints and foot races, with your best times saved
- Recorded engines, skids, knocks and footsteps, with the rest of the town's sound made in the browser
- Motorbikes, scooters, cars, vans, e-rickshaws, trucks, buses, police and cows

## Run it

The game loads its map from `data.json`, so opening `index.html` by double-clicking will not work. Serve the folder instead, in any of these ways:

- **VS Code:** install the Live Server extension, right-click `index.html` and choose "Open with Live Server"
- **Terminal:** run `python -m http.server 8000` in this folder, then open http://localhost:8000
- **GitHub Pages:** in your copy's settings, turn on Pages for the `main` branch

It needs a browser with WebGL2.

## Controls

| | Phone | Keyboard |
|---|---|---|
| Move or drive | Drag on the left side | WASD or arrow keys |
| Look around | Drag on the right side | Drag the mouse |
| Talk, ride, start a mission | Big round button | E |
| Jump or climb | Jump | Space |
| Punch | Punch | F |
| Honk | Horn | Space, while driving |
| Namaste, or sorry to someone you bumped | Big round button after a bump | N |
| Run or brake | Run / Brake | Shift |
| People, bag, map, online and help | Phone button | P |
| Chat (online) | Chat button | T |

## Jumping and climbing

Press Jump while facing a parked car, a wall or a one-storey house to pull yourself up. Roofs in the bazaar sit close together, so a running jump will often reach the next one. Long drops hurt.

## The hills

Ride north from Buddha Chowk on the Siddhartha Highway and keep going, or take a bus to **Lakeside, in the hills**. The town is the real map, but the hills, villages and lakes are invented, and their distances and heights are squeezed to suit a short ride.

| What you see | How it is made |
|---|---|
| Hills and mountains | Layers of Perlin noise. Everyone online gets the same land |
| The road | A spline through points that look for low ground |
| Riders holding on | Inverse kinematics, from hand and foot back to elbow and knee |
| Grass, bare earth, rock and snow | Splat mapping, chosen by slope and height |
| Lakes | A water shader with depth, ripples, foam and a mirror of the far shore |
| Trees and boulders | Poisson scatter, so no two stand too close |
| Grass moving in the wind | A wind shader. The same gusts bend the trees |
| Clouds | Volumetric, drawn by stepping through a block of noise |
| Evening sky | Atmospheric scattering |
| Land that never ends | Chunk streaming: tiles are built ahead of you and dropped behind you |

## How it is drawn

| | |
|---|---|
| Materials | Physically based: each surface has its own colour, bumps, roughness and metalness |
| Paint | Two layers, a metallic base with tiny flakes and a smooth clear coat on top |
| Surfaces | Twelve photographed textures with normal maps, fetched after the game has started |
| Leaves | Alpha-mapped pictures on small cards, which also cast leaf-shaped shadows |
| Shadows | Two sun maps, a sharp one near you and a wide one for far houses, trees and ridges |
| Reflections | A small picture of the street around you lights paint, chrome and glass. Puddles, lakes, polished floors and wet roads use a mirror picture |
| Windows | Each pane shows a room that is worked out in the shader. At night the lit ones glow |
| Light in the air | Sun, lamps and headlights make visible beams where the shadow maps let them through |
| Particles | Dust, leaves, fireflies, snow, sparks and water drops run on the graphics chip |

## Shops

Stand in front of an open shop and press the big button. Food heals you, gifts win people over, and workshops repair, tune and paint your vehicle. Ask for a better price once a day, and come back often for a regular's discount.

Boards with a name of their own belong to real places. Their goods, prices, hours and keepers are made up, and there is no stealing or fighting in them. Every other front just says what it sells. Steal there, and the keeper remembers you. What you carry is on the phone's **Bag** page.

At Bhatbhateni, go through the gate, fill a basket from the shelves and pay at the till.

## Sound and graphics

People speak through your device's own Nepali voice, or its Hindi voice if there is no Nepali one. If it has neither, the game sounds the words out with a simple built-in voice. Voices can be turned off on their own.

Open the phone and choose **Help** to turn the sound off or switch graphics to light. Light mode suits older phones. In full mode the game also lowers its own quality, one step at a time, if it runs slowly.

### Adding your own sounds

`sounds/list.json` names the recordings in the `sounds` folder. To add one, put an MP3 in the folder and a line in the list. These names are used: `engine`, `moto`, `skid`, `hit`, `steps`, `air`, `horn`, `bighorn`, `tempo`, `shutter`, `dog` and `bell`. Anything that is not in the list is made by the game instead.

## Saving

Progress is saved in the browser on the device you play on.

## Playing online

Open the phone and choose **Online**, pick a name, then press Join. Players who are near each other share the same traffic and people. Each player keeps their own money, story and police trouble.

There are two ways to connect, and the game picks the right one by itself:

- **On claude.ai:** friends need an invitation to the game and a Claude account. An optional room code keeps a group separate.
- **Anywhere else, such as GitHub Pages:** everyone opens the same link and types the same room code. Browsers then connect directly to each other through the free PeerJS service. Players in a room can see each other's internet address, so share codes only with people you know.

## Tuning the crowd

Search `index.html` for `const CROWD`. The numbers there set how the street feels: `pace` (walking speed), `spread` (how different people's speeds are), `busy` (how many people are out), `room` (how much space they keep) and `aware` (how close you are before heads turn). Each line says what it does.

## Files

- `index.html`: the whole game, including the code, 3D engine, story and styles
- `data.json`: the map data, covering streets, building outlines, rivers and land use
- `img/`: the photographed surfaces, colour in one picture, bumps and roughness in the other
- `sounds/`: the recordings and the list that names them

## Credits

The town is built from open map data, the same data as the "Bhairahawa in 3D" map:

| | Source |
|---|---|
| Roads, land and water | © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [Open Database License](https://opendatacommons.org/licenses/odbl/) |
| Building outlines | OpenStreetMap, [Google Open Buildings](https://sites.research.google/gr/open-buildings/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) and Microsoft building footprints (ODbL) |
| Building heights | Google Open Buildings 2.5D Temporal (CC BY 4.0). About three in four are measured, the rest are estimated from similar houses nearby |
| Names of places | OpenStreetMap, and Meta (CDLA Permissive 2.0) and Foursquare (Apache 2.0) through the [Overture Maps Foundation](https://overturemaps.org) |

`data.json` is derived from these and is shared under the Open Database License. Please keep the credit shown on the title screen, the map and the help page.

The people, buildings, vehicles, plants and sky are made by the game's own code. The surfaces and recordings come from these sources, and were resized, recoloured and packed together for the game:

- Grass, rock, boulders, leaf litter, sand and stone: [ambientCG](https://ambientcg.com), CC0
- Asphalt: [Poly Haven](https://polyhaven.com), CC0
- Soil and wood: [cgbookcase](https://www.cgbookcase.com), CC0
- Cloth: the Toy Car model in the [Khronos glTF sample assets](https://github.com/KhronosGroup/glTF-Sample-Assets), CC0
- Leather: the Sheen Wood Leather Sofa model in the same collection, © 2024 Darmstadt Graphics Group GmbH, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), based on a Poly Haven model (CC0). Changed: resized, and bumps strengthened
- Brick: [MaterialX](https://github.com/AcademySoftwareFoundation/MaterialX), [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Changed: resized and coloured
- Engines, knock, footsteps and outdoor air: [Kenney](https://kenney.nl) starter kits, CC0. Skid: [Landeplage](https://github.com/Landeplage), CC0

The story and characters are fictional, and so are the hill villages and lakes. The story's own places, such as Seth Traders, Raju Garage and Maya's Chiya, are made up and never stand on a building that has a real business in it. Every other name on a board comes from the map data and may be out of date. The storefronts themselves are drawn by the game. Bhatbhateni and Nischal Pharmacy are modelled by eye from street views. None of the businesses shown is affiliated with this game.
