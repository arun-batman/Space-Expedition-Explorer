# Space Expedition · Starling

[Play the game](https://arun-batman.github.io/Space-Expedition-Explorer/)

Take a first-person flight to the Moon or Mars. Kip can guide your walk, or you can take over and explore. Collect three sparks in free fall, brake on descent, suit up and visit three landmarks on each world. Both trips together fill a 13-entry field journal. Every discovery links to NASA.

## Controls
 
[Drive the Moon buggy](https://arun-batman.github.io/Space-Expedition-Explorer/#buggy) or choose **Drive buggy** at Lunar Wheels. Hold GO and steer through six gates. Use R to reverse and Brake to stop. On a keyboard use WASD or arrows, Space to brake, C to change view and Escape to park. Parking returns you to the buggy stop during a mission.

- Phone or tablet — drag on the left to move and on the right to look. Walk with Kip keeps guiding you between cards, through all three sparks and back from the surface. Move or tap Pause Kip to take over. Tap Follow Kip or the gold star to resume.
- Computer — use WASD or the arrow keys, drag to look, E to follow and Space to jump or brake.
- In free fall, look up or down while moving to change height. On the surface, visit the landmarks in any order.
- Pause to open the journal. Progress is saved in this browser when storage is available.

Starling is fictional. The game compresses travel time, gravity transitions, distance and scale for exploration.
 
The exterior camera tracks liftoff and the climb to orbit. The gauges show simulated values for this fictional rocket. The Moon route uses the [average Earth–Moon distance](https://science.nasa.gov/moon/by-the-numbers/). The Mars route takes its length and duration from [Perseverance’s flight](https://www.jpl.nasa.gov/news/press_kits/mars_2020/landing/mission/). See also NASA’s [guide to orbital flight](https://science.nasa.gov/learn/basics-of-space-flight/chapter14-1/).

## Source and development

This edition has its own interface, illustrations, 3D models, sound and gameplay code. It uses Three.js r160 and Outfit. The two font notices for Lexend and Unbounded are from the previous edition. Starling uses neither font.

The root index.html contains the full game, including the font and renderer. GitHub Pages serves this file. Open it in a browser with WebGL 2. No backend or package manager is required.

The [source ZIP](./Space-Expedition-Explorer.zip) includes the individual files. Extract it and run `python3 build.py` to rebuild index.html.

| File | Purpose |
| --- | --- |
| screen.html | Responsive interface and accessibility labels |
| vista.js | Title illustration, guide portrait and icons |
| models.js | Procedural 3D environments and objects |
| flight.js | Launch camera, orbital flight and instruments |
| buggy.js | Moon buggy controls, cameras and gate course |
| play.js | Game loop, input, journal, audio and mission flow |
| refs.js | NASA sources for the 13 entries |
| trip_test.py | UI playthrough for each route |

To run the browser tests, install Python Playwright and its Chromium browser, then run `python3 trip_test.py Moon` and `python3 trip_test.py Mars`. Pass the published URL as the second argument to test a deployment.
