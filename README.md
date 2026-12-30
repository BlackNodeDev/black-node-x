# Black Node X

Josh's own version of Godot: our editor shell, running in the browser, Godot underneath.

Live: https://blacknodedev.github.io/black-node-x/

- Built on Godot 4.7.2 (MIT). Engine files are in `engine/4.7.2.stable/` — stock Godot, untouched.
- `coi-serviceworker.js` (MIT, gzuidhof) gives the page cross-origin isolation, which the engine's threads need, since Pages can't set headers.
- Demo projects (Cookie Clicker, Crimson Keep, JS Bridge) are in `bundles/`.
- Edit `src-page.html`, then run `python3 build.py` to regenerate `index.html`.
- The original repo, `blacknode-engine`, is the untouched backup. Edits happen here.

First load downloads ~92 MB and caches it. Projects save in the browser.
