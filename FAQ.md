# FAQ

### Running `generate.py` deleted files from `public/`. What happened?

Before writing new data, `generate.py` removes every top-level file in `public/` except `favicon.ico`, `index.html`, `musics.json` and `musiccovers`. That list is older than the current `public/` folder, so it also deletes `404.html`, `CNAME`, `robots.txt`, `sitemap.xml`, `llms.txt`, `og-image.jpg`, `favicon.png`, `deepin_3.webp` and the search-console verification file. Folders are kept. Commit first and restore those files with Git afterwards, or add them to `protect_file_list` in `generate.py`.

### Most blog posts in the file browser do not open.

`public/map.json` lists folders and posts (for example "Previous Projects" and "Video Compression Technology") whose JSON files are not in `public/`, and `blog/` holds only two posts. Only `desktop_Hi_there.json` exists. Regenerate `map.json` with `generate.py` so the tree matches `blog/`.

### I pushed changes but the site did not update.

The workflow only uploads the committed `docs/` folder; it does not build. Run `npm run build` and commit `docs/`. The original Chinese README in `misc/` says Actions build the site automatically, which is not true for the current workflow.

### `npm run build` fails with an OpenSSL error, or on Windows.

The script sets `NODE_OPTIONS=--openssl-legacy-provider` in POSIX syntax for webpack 4 on Node 17+. On Windows `cmd`, run it from WSL or Git Bash, or set the variable another way. On Node versions older than 17 that flag is not recognised; remove it there.

### Why do URLs contain `#`?

The router is created without `mode: "history"`, so Vue Router 3 uses hash mode (`/#/desktop`). Unknown routes redirect to `/login`.

### What does the `/dev` proxy in `vue.config.js` do?

In development, `request.js` uses `/dev/` as the base URL for `get` and `post`, and the dev server proxies `/dev` to `http://127.0.0.1:8079`. The current components only use `raw()` requests (`map.json`, post files, `musics.json`), which do not use that base URL, so no server on port 8079 is needed.

### Which terminal commands exist?

`ls`, `cd`, `cat`, `clear` and `halt`, as listed by the terminal itself in `WindowTerminal.vue`.

### Can I reuse this code under MIT?

No. The project is AGPL-3.0. Changes you deploy must stay under AGPL-3.0, with the source available. Deepin names, logos and wallpapers are not covered by the licence (see `CREDITS.md`).
