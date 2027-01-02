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
- Real body models for everyone in the street, moving with recorded human movement: walking, running, waiting, talking, sitting, getting in and out
- Buildings with set-in windows, grilles, rooms behind the glass, balconies, sunshades, shutters, water tanks, pipes and weathering
- Motorbikes that lean, cars that roll and dip on their springs, a handbrake, lamps, indicators and passengers, at believable speeds
- Riders who really hold the handlebars, steer with them, and put a foot down when they stop
- Third-person and first-person views, on foot and at the wheel
- A smartphone held in the hand, with a map, GPS, contacts, people, bag, online play and settings
- Cows, buffaloes, goats and dogs at their true size
- Skies worked out from how sunlight scatters in the air, with clouds you can see the light move through
- Street talk in a recorded Nepali voice, with the English underneath, and a namaste or a sorry when you owe one
- Jump, climb walls and cars, and run across the rooftops of the bazaar
- Online play: see friends in the same streets, ride in each other's vehicles, chat and race
- Living streets: worn roads, puddles that mirror the town, rain showers and umbrellas, shop clutter, dogs, pigeons, litter that swirls as you pass, and a full day and night
- Courier runs between shops, street sprints and foot races, with your best times saved
- Engines, horns, skids, knocks, footsteps, bells, dogs and the hum of the bazaar, heard from where they happen
- Motorbikes, scooters, hatchbacks, SUVs, vans, microbuses, e-rickshaws, trucks and buses

## Run it

The game loads its map from `data.json`, so opening `index.html` by double-clicking will not work. Serve the folder instead, in any of these ways:

- **VS Code:** install the Live Server extension, right-click `index.html` and choose "Open with Live Server"
- **Terminal:** run `python -m http.server 8000` in this folder, then open http://localhost:8000
- **GitHub Pages:** in your copy's settings, turn on Pages for the `main` branch

It needs a browser with WebGL2.

## Controls

You walk unless you hold Run.

| | Phone | Keyboard and mouse |
|---|---|---|
| Move or drive | Drag on the left side | W A S D or the arrow keys |
| Look around | Drag on the right side | Move the mouse. Click the game once to start, Esc to let go |
| Run | Run | Shift |
| Jump or climb | Jump | Space |
| Get in, get out, talk, use | Big round button | E |
| Handbrake | Brake | Space, while driving |
| First or third person | Eye button | V |
| Smartphone | Phone button | P |
| Full map | Tap the small map | M |
| Pause | Pause button | Esc |
| Horn | Horn | H |
| Punch | Punch | F |
| Namaste, or sorry to someone you bumped | Big round button after a bump | N |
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

The voices were recorded beforehand with a neural Nepali voice and come with the game, so they sound the same on every device and nothing is sent anywhere. At most two people speak at once, and each is heard from where they stand.

Open **Settings** from the main menu, the pause menu or the phone to change the sound, voices, picture quality, mouse speed, shadows and view. Light picture quality suits older phones. On Auto, the game also lowers its own quality, one step at a time, if it runs slowly.

### Adding your own sounds

`sounds/list.json` names the recordings in the `sounds` folder. To add one, put an MP3 in the folder and a line in the list. These names are used: `engine`, `moto`, `skid`, `hit`, `steps`, `air`, `horn`, `bighorn`, `tempo`, `shutter`, `dog` and `bell`. Anything that is not in the list is made by the game instead.

## Saving

Progress is saved in the browser on the device you play on.

## Playing online

Choose **Multiplayer** on the main menu. Type your name, pick a character, then either create a room or join one:

1. **Create a room** gives you a five-letter code. Send it to your friends.
2. **Join a room** asks for that code.
3. Everyone meets in the waiting room, then enters the town when they like.

You see each other walk, run, ride and drive, and you can chat, share a vehicle, race or send money. Players who are near each other share the same traffic and people. Each player keeps their own money, story and police trouble.

There are two ways to connect, and the game picks the right one by itself:

- **On claude.ai:** friends need an invitation to the game and a Claude account. There is also an open town that needs no code.
- **Anywhere else, such as GitHub Pages:** everyone opens the same link and uses the same room code. Browsers then connect directly to each other through the free PeerJS service. Players in a room can see each other's internet address, so share codes only with people you know.

## Tuning the crowd

Search `index.html` for `const CROWD`. The numbers there set how the street feels: `pace` (walking speed), `spread` (how different people's speeds are), `busy` (how many people are out), `room` (how much space they keep) and `aware` (how close you are before heads turn). Each line says what it does.

## Files

- `index.html`: the whole game, including the code, 3D engine, story and styles
- `data.json`: the map data, covering streets, building outlines, rivers and land use
- `models/`: people, vehicles and animals
- `people/`: skin and clothes for the people and animals
- `img/`: the photographed surfaces, the menu picture and the character portraits
- `sounds/`: the recordings, the Nepali voices and the lists that name them

## Credits

The town is built from open map data, the same data as the "Bhairahawa in 3D" map:

| | Source |
|---|---|
| Roads, land and water | © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [Open Database License](https://opendatacommons.org/licenses/odbl/) |
| Building outlines | OpenStreetMap, [Google Open Buildings](https://sites.research.google/gr/open-buildings/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) and Microsoft building footprints (ODbL) |
| Building heights | Google Open Buildings 2.5D Temporal (CC BY 4.0). About three in four are measured, the rest are estimated from similar houses nearby |
| Names of places | OpenStreetMap, and Meta (CDLA Permissive 2.0) and Foursquare (Apache 2.0) through the [Overture Maps Foundation](https://overturemaps.org) |

`data.json` is derived from these and is shared under the Open Database License. Please keep the credit shown on the title screen, the map and the About page.

The buildings, plants, water and sky are made by the game's own code. Models and voices come from these sources and were simplified, recoloured and packed for the game:

| | Source |
|---|---|
| People, their recorded movement, and animals | [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox), MIT licence |
| Vehicles, except the e-rickshaw | "[Asia 3D Assets](https://github.com/PandhuWibowo/asia-3d-assets)" by Pandhu Wibowo, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Nepali voices | Made with [Piper](https://github.com/rhasspy/piper) and its ne_NP Google voice, trained on [OpenSLR 43](https://openslr.org/43/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The recordings in `sounds/voice-*.mp3` are shared under the same licence |

The surfaces and recordings come from these sources, and were resized, recoloured and packed together for the game:

- Grass, rock, boulders, leaf litter, sand and stone: [ambientCG](https://ambientcg.com), CC0
- Asphalt: [Poly Haven](https://polyhaven.com), CC0
- Soil and wood: [cgbookcase](https://www.cgbookcase.com), CC0
- Cloth: the Toy Car model in the [Khronos glTF sample assets](https://github.com/KhronosGroup/glTF-Sample-Assets), CC0
- Leather: the Sheen Wood Leather Sofa model in the same collection, © 2024 Darmstadt Graphics Group GmbH, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), based on a Poly Haven model (CC0). Changed: resized, and bumps strengthened
- Brick: [MaterialX](https://github.com/AcademySoftwareFoundation/MaterialX), [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Changed: resized and coloured
- Engines, knock, footsteps and outdoor air: [Kenney](https://kenney.nl) starter kits, CC0. Horns, bells, shutters, dogs, the rickshaw's motor and the bazaar crowd were made for this game. Skid: [Landeplage](https://github.com/Landeplage), CC0

The story and characters are fictional, and so are the hill villages and lakes. The story's own places, such as Seth Traders, Raju Garage and Maya's Chiya, are made up and never stand on a building that has a real business in it. Every other name on a board comes from the map data and may be out of date. The storefronts themselves are drawn by the game. Bhatbhateni and Nischal Pharmacy are modelled by eye from street views. None of the businesses shown is affiliated with this game.
