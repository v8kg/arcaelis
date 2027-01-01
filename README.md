# arcaelis

The site is the control panel. Open `https://v8kg.github.io/arcaelis/` on any device and it drives the live host directly.

- On the host PC the page talks to `http://127.0.0.1:8787` straight away.
- Anywhere else it discovers the host's public Cloudflare quick tunnel from the relay topic and connects through it.
- The loader (`irm https://v8kg.github.io/arcaelis/one-liner.txt | iex`) pulls `arcaelis.ps1`, `payload.enc` and `lic.json` from this repo.

No in-game menu. Everything (combat, movement, visuals, interface, keybinds, panic) lives on the page: `/api/state` for live state, `/api/set` to change settings, `/api/panic` to eject.

`index.html` here is embedded into the core DLL byte for byte by `python build_fileless.py --deploy-pages`.

Triggerbot: the site switch turns it on in `Always` mode; picking `Hold` or `Toggle` with a key (default Mouse4 Hold) lets the keybind drive it instead.
