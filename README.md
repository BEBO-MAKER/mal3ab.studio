# How to add a game
1. Create `games/my-game/` and put your game's web build in it (it needs an `index.html`).
2. Open `games.js` and add the game's details (remove the `//` from the example).
3. Upload the whole folder to Netlify, Cloudflare Pages or GitHub Pages.

- Unity: build for WebGL. If your host doesn't support compressed files, turn Compression off in Player Settings.
- Godot: export for Web and name the file `index.html`.
- To test locally: `python -m http.server`, then open `localhost:8000`.

## Download games
Add the game to `games.js` with `download` instead of `url`. Zip the game first.
Host large files elsewhere (for example GitHub Releases) and paste the direct link, because many static hosts limit file size.
