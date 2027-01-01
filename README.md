# Simana (सिमाना): Bhairahawa stories

**[Play it in your browser](https://acharyanischal91-svg.github.io/simana-game/)**, on a phone or a computer. The link always runs the newest version on the `main` branch.

A 3D open-world story game that runs in the browser, set in a life-size copy of Bhairahawa (Siddharthanagar), Nepal. You play Sujal, who comes home from Qatar to find that a man called Seth has taken his father's grain shop.

- About 16,800 buildings and 260 km of roads placed from the real map
- Five story missions, with a choice at the end that changes how the town treats you
- 36 story characters, plus locals who live around wherever you are. They have needs, jobs, friends, memories and gossip
- About 11,000 shopfronts with their own keeper, goods and opening hours, plus a Bhatbhateni supermarket and Nischal Pharmacy you can walk into
- Online play: see friends in the same streets, ride in each other's vehicles, chat and race
- Living streets: worn roads and puddles, shop clutter, dogs, pigeons, litter that swirls as you pass, and a full day and night
- Courier runs between shops, street sprints and foot races, with your best times saved
- Sound made in the browser: a city bed, shop sounds, and footsteps that change with the ground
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
| Punch or honk | Punch / Horn | Space |
| Run or brake | Run / Brake | Shift |
| People, bag, map, online and help | Phone button | P |
| Chat (online) | Chat button | T |

## Shops

Stand in front of an open shop and press the big button. Food heals you, gifts win people over, and workshops repair, tune and paint your vehicle. Ask for a better price once a day, and come back often for a regular's discount. Steal, and the keeper remembers you. What you carry is on the phone's **Bag** page.

At Bhatbhateni, go through the gate, fill a basket from the shelves and pay at the till.

## Sound and graphics

Open the phone and choose **Help** to turn the sound off or switch graphics to light. Light mode suits older phones. In full mode the game also lowers its own quality if it runs slowly.

## Saving

Progress is saved in the browser on the device you play on.

## Playing online

Open the phone and choose **Online**, pick a name, then press Join. Players who are near each other share the same traffic and people. Each player keeps their own money, story and police trouble.

There are two ways to connect, and the game picks the right one by itself:

- **On claude.ai:** friends need an invitation to the game and a Claude account. An optional room code keeps a group separate.
- **Anywhere else, such as GitHub Pages:** everyone opens the same link and types the same room code. Browsers then connect directly to each other through the free PeerJS service. Players in a room can see each other's internet address, so share codes only with people you know.

## Files

- `index.html`: the whole game, including the code, 3D engine, story and styles
- `data.json`: the map data, covering streets, building outlines, rivers and land use

## Credits

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/). `data.json` is derived from OpenStreetMap and is shared under the same licence. Please keep the credit shown on the title screen and the map.

The story and characters are fictional. Building heights, colours and most shop names are invented. The two storefronts below are modelled by eye from street views. Bhatbhateni and Nischal Pharmacy are real businesses shown as landmarks, and neither is affiliated with this game.
