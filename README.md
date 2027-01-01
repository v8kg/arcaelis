# kurkuri-panel

Served straight from the kurkuri host: open `http://<your-lan-ip>:8787/` in a browser.

The exact URL (with the right port if 8787 was taken) is shown in the menu under Misc -> About -> Panel and in `/api/state` as `url`. The server listens on all interfaces, so any phone or PC on the same network can open the same IP URL.

The embedded HTML in webpanel.cpp matches panel/index.html byte for byte.

A public Cloudflare quick tunnel is started automatically with the panel, so the menu and phone panel work from anywhere: the `https://<random>.trycloudflare.com/` link is shown in Misc -> About -> Public and in `/api/state` as `publicUrl`. On first use the host downloads `cloudflared.exe` (~56 MB) into `%LOCALAPPDATA%\Kurkuri\`; after that it starts in a few seconds. Both the local URL and the public URL die with the injected copy.

The GitHub Pages copy (`https://v8kg.github.io/kurkuri-panel/`) is only the UI shell. It auto-discovers the live public tunnel through the ntfy topic and connects to it, so opening that page on any device controls the running host without copying links.

Short launcher: `irm https://v8kg.github.io/kurkuri-panel/one-liner.txt | iex` (the built loader, payload, license and this panel are auto-published to the v8kg/kurkuri-panel Pages repo by `python build_fileless.py --deploy-pages`, so the `b9xr/kurkuri` repo does not need manual uploads).
