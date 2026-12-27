# Patch and Button

A relaxing, ad-free block puzzle with a quilting theme. Play it at https://conmorcodes.github.io/patch-and-button-app/

Plain HTML, CSS and JavaScript with no build step. GitHub Pages serves the `main` branch, so a push updates the game.

- `index.html`: the whole game
- `manifest.webmanifest`, `icon-*.png`: what phones need to install it
- `sw.js`: offline play

Run it locally with `python3 -m http.server 8765 --bind 127.0.0.1`, then open http://127.0.0.1:8765.

Progress is saved in the player's browser under the `patchbutton1` localStorage key. Keep that key, its format and the site address the same, or players lose their progress.
