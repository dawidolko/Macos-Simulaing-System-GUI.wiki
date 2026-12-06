# Architecture

## Folder structure

```text
Macos-Simulaing-System-GUI/
├── index.html               # Vite entry: meta tags, CSP, a11y panel, /src/index.tsx, /analytics.js
├── vite.config.ts           # React, UnoCSS, auto-import (React, hooks, stores, components), alias ~/ -> src/
├── unocss.config.ts
├── public/                  # img, music, markdown, manifest.json, analytics.js, a11y, robots.txt, sitemap.xml, 404.html
├── markdown/                # about-me.md, about-site.md, github-stats.md (copies also in public/markdown)
└── src/
    ├── index.tsx            # App: switches between Boot, Login and Desktop (lazy-loaded)
    ├── pages/               # Boot.tsx, Login.tsx, Desktop.tsx
    ├── components/
    │   ├── AppWindow.tsx    # window frame (react-rnd)
    │   ├── Launchpad.tsx, Spotlight.tsx
    │   ├── dock/            # Dock, DockItem
    │   ├── menus/           # TopBar, AppleMenu, WifiMenu, Battery, ControlCenterMenu
    │   └── apps/            # Bear, Typora, Safari, VSCode, FaceTime, Terminal
    ├── configs/             # apps, bear, launchpad, music, terminal, user, wallpapers, websites
    ├── stores/              # Zustand store built from dock, system and user slices
    ├── hooks/               # useAudio, useBattery, useClickOutside, useInterval, useWindowSize
    ├── types/, utils/
    └── styles/              # CSS and the Nunito Sans font
```

The root also has `img/`, `logo/` and `manifest.json`. Vite serves static files from `public/` only, so those root folders are not part of the build.

## Main modules

- **`src/index.tsx`** holds `booting`, `login`, `restart` and `sleep` flags and renders `Boot`, `Login` or `Desktop`.
- **`src/configs/apps.tsx`** is the app registry: `id`, `title`, `desktop` flag, window size and the component, or a `link` for apps that open a URL (GitHub).
- **`src/stores`** combines three Zustand slices into one `useStore`:
  - `dock`: dock size and magnification
  - `system`: dark mode, volume, brightness, Wi-Fi, Bluetooth, AirDrop, full screen
  - `user`: the Typora document text and FaceTime snapshots (in memory only)
- **`src/pages/Desktop.tsx`** keeps the open, minimised and maximised windows and their z-order, and renders the top bar, dock, Launchpad, Spotlight and windows.
- **`Bear.tsx`** loads its notes with `fetch()`, from `markdown/*.md` on the site or from `raw.githubusercontent.com`, as listed in `src/configs/bear.tsx`.

## Flow

```mermaid
flowchart LR
  A[index.tsx] -->|booting| B[Boot]
  A -->|not logged in| C[Login]
  C -->|password ok| D[Desktop]
  D --> E[TopBar / Control Center]
  D --> F[Dock / Launchpad / Spotlight]
  F -->|open| G[AppWindow + app from configs/apps.tsx]
  E <--> H[(Zustand store)]
  G -->|Bear| I[markdown files / raw GitHub URLs]
```
