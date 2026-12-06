# Architecture

## Folder structure

```text
Linux-Simulaing-System-GUI/
├── blog/                     # markdown posts and folders (the virtual file system)
├── generate.py               # blog/ -> public/map.json + one JSON file per post
├── public/                   # index.html, map.json, musics.json, post JSON, music, covers, fonts, a11y, CNAME, robots, sitemap
├── docs/                     # committed production build (served by GitHub Pages)
├── misc/                     # original author's notes: development guidelines, Chinese README
├── vue.config.js             # outputDir ./docs, dev server on 0.0.0.0 with a /dev proxy to 127.0.0.1:8079
└── src/
    ├── main.js               # Vue, Vuetify, Vuex, router; $axios = src/network/request.js
    ├── App.vue
    ├── router/index.js       # /login, /desktop, /desktop/post/:postfilename, /terminated, * -> /login
    ├── store/index.js        # Vuex: file map, open windows, z-order, focus, context menu
    ├── network/request.js    # Axios wrapper (get, post, raw) with a 10 s timeout
    └── components/
        ├── LoginPage/        # login screen
        ├── Desktop/          # Desktop, BottomBar, SideBar, file icons, messages
        ├── WindowBasic/      # Window frame, header buttons, side panel
        ├── WindowChildren/   # Folder, Text, Terminal, Music, Setting, Browser, VSCode
        ├── ContextMenu/      # right-click menus
        ├── Keyboard/         # on-screen keyboard
        └── Down.vue, Interlude.vue, Blank.vue
```

## How the blog data works

`generate.py` walks `blog/`. For each `.md` file it reads the first `# ` heading as the title and the first plain line after it as the abstract (cut at 120 characters), then writes the file content to `public/<path>.json` as `{"data": "..."}`. The file name is `desktop_` plus the folder path and file name with spaces replaced by underscores. It also writes the whole tree (names, paths, modification times, sizes, children) to `public/map.json`.

At runtime:

- `Desktop.vue` loads `map.json` into the Vuex store when the desktop opens.
- `WindowText.vue` loads the post JSON for the file you open and renders it with `markdown-it-vue`.
- `WindowMusic.vue` loads `musics.json` for the player.

Window movement and resizing are handled inside each window; opening, closing, minimising, stacking order and focus go through the Vuex store (see `misc/Guidelines for further development.md`).

## Flow

```mermaid
flowchart LR
  A[blog/*.md] -->|python3 generate.py| B[public/map.json + desktop_*.json]
  B -->|npm run build| C[docs/]
  C -->|commit + push to main| D[GitHub Actions uploads docs/]
  D --> E[GitHub Pages]
  E -->|browser| F[Desktop.vue fetches map.json]
  F --> G[WindowText fetches post JSON]
```
