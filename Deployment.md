# Deployment

The site is static and is published to GitHub Pages at https://macos.dawidolko.pl.

## GitHub Actions: `build-and-deploy`

File: [`.github/workflows/deploy.yaml`](https://github.com/dawidolko/Macos-Simulaing-System-GUI/blob/main/.github/workflows/deploy.yaml)

**Triggers**

- `push` to `main`
- `pull_request` targeting `main`

**Steps** (one job on ubuntu-latest, `contents: write`):

1. Checkout with full history.
2. Install pnpm (`pnpm/action-setup@v2`, version from `packageManager`).
3. Set up Node from the workflow env `NODE_VERSION: 16`, with pnpm cache.
4. `pnpm install --frozen-lockfile`
5. `pnpm build` (outputs `dist/`)
6. Publish `dist/` with `peaceiris/actions-gh-pages@v3` using `secrets.GITHUB_TOKEN`, setting the custom domain `macos.dawidolko.pl` (also in [`CNAME`](https://github.com/dawidolko/Macos-Simulaing-System-GUI/blob/main/CNAME)).

The deploy step has no branch condition, so a pull_request run also tries to publish.

## Environment variables and secrets

| Name | Where | Purpose |
| --- | --- | --- |
| `NODE_VERSION` | workflow `env` | Node version for CI (set to 16) |
| `secrets.GITHUB_TOKEN` | workflow | Token used to push the build to the Pages branch |

The app reads no `import.meta.env` values. Google Analytics is loaded by `public/analytics.js`, which has its measurement ID hard-coded and loads the gtag script 2.5 seconds after the page `load` event.
