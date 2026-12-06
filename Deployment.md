# Deployment

The site is static and is served by GitHub Pages at https://linux.dawidolko.pl. The domain is in `public/CNAME`, which the build copies to `docs/CNAME`.

## GitHub Actions: `Deploy static content to Pages`

File: [`.github/workflows/static.yml`](https://github.com/dawidolko/Linux-Simulaing-System-GUI/blob/main/.github/workflows/static.yml)

**Triggers**

- `push` to `main`
- `workflow_dispatch` (manual run)

**What it does** (one `deploy` job on ubuntu-latest):

1. Checkout.
2. `actions/configure-pages@v4`.
3. Upload the `docs` folder as the Pages artifact.
4. Publish with `actions/deploy-pages@v4` to the `github-pages` environment.

The workflow does **not** install dependencies, run `generate.py` or build. It publishes whatever is committed in `docs/`, so build locally and commit `docs/` before pushing.

Permissions: `contents: read`, `pages: write`, `id-token: write`. Concurrency group `pages`, runs are not cancelled.

## Release steps

```bash
python3 generate.py   # only if blog/ changed (see the FAQ warning)
npm run build         # writes docs/
git add docs public
git commit -m "Update site"
git push
```

`update.cmd` in the root is a Windows shortcut that runs `git add -A`, `git commit -m "Update"` and `git push`.

## Environment variables

| Name | Where | Purpose |
| --- | --- | --- |
| `NODE_ENV` | `.env`, `.env.production`, `src/network/request.js` | Selects the Axios base URL: `/dev/` in development, `/` in production |
| `VUE_APP_APIURL` | `.env`, `.env.production` | Defined in both files but not read anywhere in `src/` |
| `BASE_URL` | `src/router/index.js` | Router base, set by Vue CLI |
| `NODE_OPTIONS` | `build` script | `--openssl-legacy-provider` for webpack 4 on newer Node versions |

No secrets are used.
