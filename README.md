# CubeMaster 3D — Offline Edition

A mobile-friendly Rubik's Cube practice web app built with plain HTML, CSS, and JavaScript. The cube is drawn with the browser's Canvas API, so there are no CDN or external JavaScript dependencies.

## Features
- 2×2, 3×3, and 4×4 cube models
- Drag-to-rotate view and face-turn controls
- Scramble, undo, and move-history reversal
- CFOP, Roux, and ZZ method tutorials
- Starter OLL, PLL, and F2L algorithm collection
- Speedcubing timer, solve history, best, average, and Ao5
- Pattern move-sequence demonstrations
- Camera preview and image capture (requires HTTPS or localhost)

## Run offline
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. The cube, tutorials, timer, algorithms, patterns, and locally stored statistics work without internet.

Camera access is restricted by browsers to secure contexts. For camera use, run the page from `localhost` or publish it over HTTPS, then grant camera permission.

## GitHub Pages
Upload `index.html`, `README.md`, and `.gitignore` to the root of a GitHub repository. Enable **Settings → Pages → Deploy from a branch → main → /(root)**.

GitHub Pages requires internet for the initial website visit. After it has loaded, the app's core features do not need external libraries or network requests.

## Current limitations
- The solver reverses moves recorded in the current session; it does not solve arbitrary cube states.
- Camera capture is provided, but automatic sticker-color recognition is not implemented.
- The algorithm library is a starter selection; verify algorithms and notation before use.
