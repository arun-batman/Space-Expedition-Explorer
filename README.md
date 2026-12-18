# Space Expedition

Walk aboard, choose the Moon or Mars, float in space and bring your crew home. Pico points out 34 places to explore. Open a patch to reread its card and follow its NASA link.

This separate edition adapts [Space Expedition](https://github.com/arun-batman/Space-Expedition) with first-approach cards, science revisions, NASA references and a standalone build. The ship is fictional. Travel times, braking and distances between landmarks are compressed for play.

## Play

Open index.html in a WebGL 2 browser. For GitHub Pages, serve the root of main. The game is self-contained. NASA links require internet access.

On a phone, drag on the left to move and on the right to look. Tap a marker label to walk over. On a computer, walk with WASD or arrow keys and drag to look. E interacts and Space jumps on the surface. Sound starts after the first tap. Use the pause menu for narration.

## Build and test

Run npm ci and npm run build. This creates site/game.js and embeds it, the fonts and styles into index.html. Card text and NASA links are in src/content.js and src/sources.js.

For the automated trips, install Python Playwright and Chromium, serve this directory with python3 -m http.server 8124 and run python3 tests/trip.py moon and python3 tests/trip.py mars in another terminal. Set CHROME to use a local Chromium executable. Tests tap controls and advance the game clock between decisions. They check for all 18 shared patches, eight surface patches and a return home.

Three.js and font licenses are included.
