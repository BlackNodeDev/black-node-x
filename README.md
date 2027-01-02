# Black Node X

Our own game editor, running in the browser. Black Node brand on the shell
and inside the editor: BNX logo, pink/cyan on black, no Donate button.

Live: https://blacknodedev.github.io/black-node-x/

- Latest rebranded editor build (source-built, Eve Black, 2026-12-31) is
  served from `black-node-x-v2` Pages:
  https://blacknodedev.github.io/black-node-x-v2/engine/4.7.2.stable/
  The ~91 MB wasm is not copied into this repo because it cannot be pushed
  through the GitHub connector (16 MiB UTF-8 snapshot limit, no binaries).
  The stock engine copy under `engine/` here is superseded and unused.
- Engine base is Godot 4.7.2-stable (MIT). Licence and copyright notices are
  in `LICENSE-GODOT.txt` and `COPYRIGHT-GODOT.txt` in this repo; there is no
  on-screen upstream credit. `.godot` project compatibility is preserved.
- `coi-serviceworker.js` (MIT, gzuidhof) gives the page cross-origin
  isolation, which the engine's threads need, since Pages can't set headers.
- Demo projects (Cookie Clicker, Crimson Keep, JS Bridge) are in `bundles/`.
- Edit `src-page.html`, then run `python3 build.py` to regenerate `index.html`.
- The original repo, `blacknode-engine`, is the untouched backup. Edits happen here.

First load of the rebranded engine downloads ~91 MB and caches it (new engine
URL, so it re-downloads once even if the old stock engine was cached).
Projects save in the browser, tied to this page's origin, so existing projects
carry over.
