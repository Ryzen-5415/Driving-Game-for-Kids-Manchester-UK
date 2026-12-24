# Manchester driving game

A gentle 3D driving game for young children, set around Piccadilly in Manchester, UK. It runs in the browser.

![Driving past Piccadilly Gardens](pictures/2-piccadilly-gardens.jpg)

You drive a 2 km loop based on real streets: past Piccadilly station, along the Gardens, down Portland Street and back between the brick warehouses. There are yellow double-decker buses, black cabs, cyclists, people crossing, traffic lights and rain. Kid mode, on by default, helps with the steering and keeps the car from bumping into traffic.

The streets and building outlines are real, but the loop is made for the game. It ignores one-way streets and bus-only sections, so don't use it to find your way.

## Play it

1. Choose **Code**, then **Download ZIP**, and unpack it.
2. Open `index.html` in a recent browser on a computer with a keyboard. Nothing needs installing.

The game files are about 127 MB, so loading can take a while.

| Key | What it does |
| --- | --- |
| 1 | Start or stop the engine |
| Arrow keys | Drive |
| 2, 3 | Left and right indicators. Left also turns into the next side street |
| 4 | Horn: traffic moves aside |
| 5, 6, 7, 8 | Lights, wipers, rain, music |
| C | Look from inside or outside |
| R | Back onto the road |
| V | Change the paint |
| M | Sound on or off |

![Looking out from the driver's seat](pictures/4-drivers-seat.jpg)

![Between the brick warehouses](pictures/5-brick-warehouses.jpg)

## How it was made

Claude Code wrote the code from plain-language requests, followed by rounds of testing and corrections. The game uses [Three.js](https://threejs.org). `index.html` holds the game, and `data/` holds the packed models, textures and library.

## Credits

See [CREDITS.md](CREDITS.md). The models, people and map data belong to their makers and keep their own licences.
