# Getting Started

## Prerequisites

- Node.js 18 or newer (README; Vite 5 also requires Node 18+). There is no `engines` field.
- pnpm 8: `package.json` sets `"packageManager": "pnpm@8.15.4"` and the deploy workflow uses `pnpm install --frozen-lockfile`. The README uses npm, and a `package-lock.json` is also committed, so npm works too.

## Clone and install

```bash
git clone https://github.com/dawidolko/Macos-Simulaing-System-GUI.git
cd Macos-Simulaing-System-GUI
pnpm install    # or: npm install
```

Installing runs the `prepare` script, which sets up husky Git hooks.

## Scripts

From [`package.json`](https://github.com/dawidolko/Macos-Simulaing-System-GUI/blob/main/package.json):

```bash
pnpm dev      # vite --host (dev server, reachable on your network)
pnpm build    # vite build -> dist/
pnpm serve    # vite preview --host
pnpm lint     # eslint --ext .js,.ts,.tsx ./
```

(`npm run <script>` works the same way.) There is no test script.

<img src="https://raw.githubusercontent.com/dawidolko/Macos-Simulaing-System-GUI/main/docs/readme/mobile.webp" alt="macOS Desktop Portfolio on a phone" width="300">

## Pre-commit hook

`.husky/pre-commit` runs `pnpm lint-staged`, which runs `eslint --fix` on staged `.js/.ts/.tsx` files and `sort-package-json` on `package.json`.
