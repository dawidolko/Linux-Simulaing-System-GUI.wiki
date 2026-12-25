# Getting Started

## Prerequisites

- Node.js and npm. The README asks for Node.js 14 or newer. The `build` script sets `NODE_OPTIONS=--openssl-legacy-provider`, which is needed on Node 17+ for this webpack 4 based Vue CLI 4 setup. There is no `engines` field.
- Python 3, only if you change the blog posts (for `generate.py`).
- A POSIX shell (macOS, Linux, WSL or Git Bash) for `npm run build`, because the script sets `NODE_OPTIONS` inline.

## Clone and install

```bash
git clone https://github.com/dawidolko/Linux-Simulaing-System-GUI.git
cd Linux-Simulaing-System-GUI
npm install
```

## Scripts

From [`package.json`](https://github.com/dawidolko/Linux-Simulaing-System-GUI/blob/main/package.json):

```bash
npm run serve   # Vue CLI dev server, listens on 0.0.0.0 (default port 8080)
npm run build   # production build into docs/ (outputDir in vue.config.js)
npm run lint    # vue-cli-service lint
```

There is no test script.

<img src="https://raw.githubusercontent.com/dawidolko/Linux-Simulaing-System-GUI/main/docs/readme/mobile.webp" alt="Deepin Desktop Portfolio on a phone" width="300">

## Updating blog posts

Posts are markdown files under `blog/`. After changing them, regenerate the static data and rebuild:

```bash
python3 generate.py
npm run build
```

Read the warning in [[FAQ]] before running `generate.py`: it deletes files in `public/`.
