# Simana (सिमाना): Bhairahawa stories

A 3D open-world story game that runs in the browser, set in a life-size copy of Bhairahawa (Siddharthanagar), Nepal. You play Sujal, who comes home from Qatar to find that a man called Seth has taken his father's grain shop.

- About 16,800 buildings and 260 km of roads placed from the real map
- Five story missions, with a choice at the end that changes how the town treats you
- 36 story characters, plus locals who live around wherever you are. They have needs, jobs, friends, memories and gossip
- Motorbikes, cars, e-rickshaws, trucks, buses, police and cows

## Run it

The game loads its map from `data.json`, so opening `index.html` by double-clicking will not work. Serve the folder instead, in any of these ways:

- **VS Code:** install the Live Server extension, right-click `index.html` and choose "Open with Live Server"
- **Terminal:** run `python -m http.server 8000` in this folder, then open http://localhost:8000
- **GitHub Pages:** in the repository's settings, turn on Pages for the `main` branch

It needs a browser with WebGL2.

## Controls

| | Phone | Keyboard |
|---|---|---|
| Move or drive | Drag on the left side | WASD or arrow keys |
| Look around | Drag on the right side | Drag the mouse |
| Talk, ride, start a mission | Big round button | E |
| Punch or honk | Punch / Horn | Space |
| Run or brake | Run / Brake | Shift |
| People, map and help | Phone button | P |

Progress is saved in the browser on the device you play on.

## Files

- `index.html`: the whole game, including the code, 3D engine, story and styles
- `data.json`: the map data, covering streets, building outlines, rivers and land use

## Credits

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/). `data.json` is derived from OpenStreetMap and is shared under the same licence. Please keep the credit shown on the title screen and the map.

The story and characters are fictional. Building heights, colours and most shop names are invented. Bhatbhateni and Nischal Pharmacy are real businesses shown as landmarks, and neither is affiliated with this game.
