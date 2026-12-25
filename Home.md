# macOS Desktop Portfolio

![macOS Desktop Portfolio: a picture of the project above a band with its logo, its name and macos.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Macos-Simulaing-System-GUI/images/banner.jpg)

A portfolio site that simulates a macOS desktop in the browser, built with React, TypeScript, Vite and UnoCSS. It starts with a boot and login screen, then shows a desktop with a menu bar, a magnifying dock, Launchpad, Spotlight, a Control Center and draggable, resizable windows. Some windows are real tools, such as a Milkdown markdown editor and a webcam view.

It is not affiliated with Apple.

**Live demo:** https://macos.dawidolko.pl

## Credits

This repository is an adaptation of [playground-macos](https://github.com/Renovamen/playground-macos) by Xiaohan Zou ([Renovamen](https://github.com/Renovamen)), released under the MIT licence. The [LICENSE](https://github.com/dawidolko/Macos-Simulaing-System-GUI/blob/main/LICENSE) keeps both notices (Copyright (c) 2021 Xiaoha Zou (@Renovamen), Copyright (c) 2024 dawidolko). The package is still named `playground-macos` in `package.json`.

According to [`CREDITS.md`](https://github.com/dawidolko/Macos-Simulaing-System-GUI/blob/main/CREDITS.md), Dawid Olko adapted the content, styling and applications. The files also show his own profile (`src/configs/user.ts`, `markdown/`), new CC0 wallpapers and music, an accessibility panel and SEO files (`sitemap.xml`, `robots.txt`, JSON-LD in `index.html`).

## Features

- Boot, login (optional password from `src/configs/user.ts`), sleep, restart and shut down
- Menu bar with Apple menu, Wi-Fi, battery (Battery Status API) and Control Center (Wi-Fi, Bluetooth, AirDrop, dark mode, full screen, brightness, volume, music player)
- Dock with magnification (Framer Motion) and Launchpad
- Spotlight search over the apps
- Draggable, resizable windows (`react-rnd`)
- Apps: Bear (markdown notes), Typora (Milkdown editor), Safari, VSCode, FaceTime (`react-webcam`), Terminal, and a GitHub link
- Day and night wallpapers that switch with dark mode

![macOS Desktop Portfolio on a desktop screen](https://raw.githubusercontent.com/dawidolko/Macos-Simulaing-System-GUI/main/docs/readme/desktop.webp)

## Tech stack

From [`package.json`](https://github.com/dawidolko/Macos-Simulaing-System-GUI/blob/main/package.json):

| Area | Packages |
| --- | --- |
| Framework | React 18, TypeScript 5, Vite 5 |
| State | Zustand 4 |
| Styling | UnoCSS, `@unocss/reset`, Iconify icons |
| Animation | Framer Motion 11, `@rooks/use-raf` |
| Windows | `react-rnd` |
| Editors / content | Milkdown 7 (CommonMark, GFM, history, listener), `react-markdown`, remark-gfm, remark-math, rehype-katex, KaTeX, `react-syntax-highlighter` |
| Other | `date-fns` 3, `react-webcam`, `react-rangeslider` |
| Tooling | ESLint 8, Prettier 3, husky 9, lint-staged, `unplugin-auto-import`, pnpm 8 |

## Related projects

Four desktop-simulator portfolios share this idea: [Windows](https://github.com/dawidolko/Windows-Simulaing-System-GUI), [Ubuntu](https://github.com/dawidolko/Ubuntu-Simulaing-System-GUI), macOS (this repo) and [Deepin Linux](https://github.com/dawidolko/Linux-Simulaing-System-GUI).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
