# Deepin Desktop Portfolio

![Deepin Desktop Portfolio: a picture of the project above a band with its logo, its name and linux.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Linux-Simulaing-System-GUI/images/banner.jpg)

A portfolio and blog shaped like the Deepin Linux desktop, built with Vue 2, Vuetify and Tailwind CSS. After a login screen, the desktop opens windows that can be moved, resized, minimised and stacked. The apps include a folder browser over a virtual file system, a text viewer that renders markdown blog posts, a toy terminal, a music player, settings, a browser window and a VS Code window.

The site is fully static: blog posts are converted to JSON files by a Python script, and the Vue build is written to `docs/`, which GitHub Pages serves. It is not affiliated with Deepin.

**Live demo:** https://linux.dawidolko.pl

## Credits and licence

This repository is a modified version of [GoodManWEN.github.io](https://github.com/GoodManWEN/GoodManWEN.github.io) by [GoodManWEN](https://github.com/GoodManWEN), Copyright (C) 2021 GoodManWEN. The whole work is under the **GNU Affero General Public License v3.0** ([LICENSE](https://github.com/dawidolko/Linux-Simulaing-System-GUI/blob/main/LICENSE), `"license": "AGPL-3.0-only"` in `package.json`). The README states that most of the application code is the original author's, and that the blog posts and the terminal prompt are still his.

The README section [Changes from the original](https://github.com/dawidolko/Linux-Simulaing-System-GUI#-changes-from-the-original) lists what Dawid Olko changed since March 2024, including:

- refactored the window, folder, text, sidebar and store code and fixed window dragging
- added an accessibility panel, reduced-motion support, labels and a page heading
- added canonical and social tags, `robots.txt`, a sitemap, `llms.txt` and a 404 page
- self-hosted fonts and icons, converted images to WebP
- replaced the music playlist with public-domain Chopin recordings
- replaced the original author's profile in the About window and added a credits page and licence notices

Fonts, icons and music have their own licences, listed in [`CREDITS.md`](https://github.com/dawidolko/Linux-Simulaing-System-GUI/blob/main/CREDITS.md).

## Features

- Login page, shutdown screen and an on-screen keyboard component
- Desktop icons, bottom taskbar, side bar and right-click context menus
- Windows that move, resize, minimise, close and keep a stacking order (managed in Vuex)
- Folder window over a virtual file tree loaded from `map.json`
- Text window that renders markdown posts with `markdown-it-vue`
- Toy terminal with `ls`, `cd`, `cat`, `clear` and `halt`
- Music player (`vue-aplayer`) with a playlist from `musics.json`
- Direct links to posts via `/desktop/post/:postfilename`

![Deepin Desktop Portfolio on a desktop screen](https://raw.githubusercontent.com/dawidolko/Linux-Simulaing-System-GUI/main/docs/readme/desktop.webp)

## Tech stack

From [`package.json`](https://github.com/dawidolko/Linux-Simulaing-System-GUI/blob/main/package.json):

| Area | Packages |
| --- | --- |
| Framework | Vue 2.6.12, Vue Router 3, Vuex 3 |
| UI | Vuetify 2, Tailwind CSS 2 (PostCSS 7 compat build), Sass |
| Data | Axios 0.21, `vue-axios` |
| Content | `markdown-it-vue`, `vue-aplayer`, `vue-wechat-title` |
| Build | Vue CLI 4.5, Babel, ESLint 6 |
| Blog generator | Python 3 (`generate.py`, standard library only) |

## Related projects

Four desktop-simulator portfolios share this idea: [Windows](https://github.com/dawidolko/Windows-Simulaing-System-GUI), [Ubuntu](https://github.com/dawidolko/Ubuntu-Simulaing-System-GUI), [macOS](https://github.com/dawidolko/Macos-Simulaing-System-GUI) and Deepin Linux (this repo).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
