linux.dawidolko.pl
A Vue-powered blog and desktop simulator that looks just like Deepin Linux

About:
Open-source portfolio and blogging platform that perfectly imitates the Deepin Linux desktop inside the browser. Windows can be opened, moved, resized and layered just like on the real OS. It has a toy terminal, music player, recursive file system and markdown-powered blog built-in. All pages are pre-rendered to static files so the whole site can be hosted for free on GitHub Pages.

Tech stack:
Vue 2 + Vuetify UI
Tailwind CSS & PostCSS
Vue Router + Vuex + Axios
Markdown-it for article rendering
Fully static /docs output for easy deployment

Quick Start:
git clone repo
npm install
npm run serve

Build for Production:
python3 generate.py
npm run build

Blog & Content Management:
Add/edit articles - Place .md files anywhere under /blog
Update playlist - Edit public/musics.json and store album art in public/musiccovers/
Customize terminal commands - Look inside src/components/Terminal/commands.js
Static rebuild - After changes run: python3 generate.py && npm run build

Feature Highlights:
Deepin-inspired window system - drag, resize, minimise, z-index management
Markdown-driven blog - write posts in plain .md, no CMS required
Mini music player - powered by vue-aplayer; playlist is JSON-based
Theming - Tailwind utility classes + Vuetify make style tweaks trivial
Zero-backend deployment - everything compiles to static files for GitHub Pages

License: GNU AGPL v3
Author: Dawid Olko

Built in three caffeine-fuelled nights with Vue, Tailwind and tons of penguin love.