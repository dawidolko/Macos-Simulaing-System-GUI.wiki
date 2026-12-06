# FAQ

### The CI build fails on Node 16. Why?

The workflow sets `NODE_VERSION: 16`, but the project uses Vite 5, which needs Node 18 or newer (the README also asks for Node 18+). Raise `NODE_VERSION` in `.github/workflows/deploy.yaml` if the build fails there.

### npm or pnpm?

`packageManager` is `pnpm@8.15.4`, and CI runs `pnpm install --frozen-lockfile` against `pnpm-lock.yaml`. A `package-lock.json` is committed too, and the README uses npm. If you add a dependency, update `pnpm-lock.yaml`, or CI will fail on the frozen lockfile.

### Does dark mode follow my system setting?

No. The README says it does, but the `dark` flag in `src/stores/slices/system.ts` starts as `false` and changes only through the Control Center toggle. Dark mode also switches the wallpaper to the night version.

### Is there a login password?

`src/configs/user.ts` has `password: ""`, so any input (or none) logs in. Set a value there to require it.

### Why do Bear notes not load offline?

`Bear.tsx` fetches note content at runtime: local notes from `markdown/*.md`, others from `raw.githubusercontent.com`. Two entries in `src/configs/bear.tsx` (and the GitHub app link in `src/configs/apps.tsx`) still point at the old repository name `Simulaing-Macos-System-GUI`.

### Why does a commit run ESLint?

husky's pre-commit hook runs `lint-staged`: `eslint --fix` on staged JS/TS files and `sort-package-json` on `package.json`.

### Where do I change apps, wallpapers or the terminal?

In `src/configs/`: `apps.tsx`, `wallpapers.ts`, `terminal.tsx`, `launchpad.ts`, `websites.ts` (Safari), `music.ts` and `bear.tsx`.

### FaceTime asks for camera access. Is anything uploaded?

The FaceTime app uses `react-webcam` to show the local camera stream. Snapshots are kept in the Zustand store in memory (`faceTimeImages`) and are not sent anywhere; they are lost on reload.
