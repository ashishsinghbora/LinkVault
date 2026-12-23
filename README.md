<div align="center">

<img src="./public/favicon.svg" alt="LinkVault Logo" width="72" />

# LinkVault

**Privacy-first, static personal identity and link management platform with a local-only visual Studio.**

[![License: MIT](https://img.shields.io/badge/License-MIT-00f59b.svg?style=flat-square)](LICENSE)
[![CI Checks](https://github.com/ashishsinghbora/LinkVault/actions/workflows/checks.yml/badge.svg)](https://github.com/ashishsinghbora/LinkVault/actions/workflows/checks.yml)
[![Deploy Pages](https://github.com/ashishsinghbora/LinkVault/actions/workflows/deploy.yml/badge.svg)](https://github.com/ashishsinghbora/LinkVault/actions/workflows/deploy.yml)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-18.3-61dafb?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6.4.6-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)

[Live Demo](https://ashishsinghbora.github.io/LinkVault) • [Architecture](docs/ARCHITECTURE.md) • [Configuration](docs/CONFIGURATION.md) • [Deployment](docs/DEPLOYMENT.md) • [Security](SECURITY.md) • [Contributing](CONTRIBUTING.md)

</div>

---

## Overview

Most link-in-bio tools rely on hosted databases, tracking scripts, and paywalled customization. **LinkVault** replaces them with a static React + TypeScript site backed by a single Zod-validated JSON file (`src/data/profile.json`), deployable directly to GitHub Pages with zero runtime backend.

To edit content without touching raw JSON, LinkVault ships a **local-only visual Studio** (`studio.html`) powered by a Vite dev-server middleware plugin (`scripts/vite-studio-plugin.ts`). Production builds (`vite build`) explicitly compile only `index.html` so Studio code and disk-write endpoints are excluded from deployed artifacts.

---

## Key Features

### Public Site (`index.html` → `dist/`)
- **Profile Hero & Contact Channels:** Verified identity display, social links, availability status, QR share modal, and privacy modal.
- **Featured Links & Directory Collections:** Grouped links with search filtering, command palette (`CommandPalette.tsx`), and accent/theme switching (`useTheme.ts`).
- **Project, Certification, Education & Media Sections:** Structured sections driven directly by `profile.json`.
- **Interactive 3D Scene & Skills Constellation:** Optional Three.js WebGL scene (`src/scenes/IdentityScene.tsx`) with reduced-motion, visibility, and quality hooks (`useReducedMotion`, `useSceneVisibility`, `useSceneQuality`) plus a fallback (`SceneFallback.tsx`).
- **Static GitHub Activity Snapshot:** Displays data fetched offline via `npm run fetch:github` into `src/data/github-activity.json` (no runtime tracking or third-party beacons).

### Local Visual Studio (`studio.html` — dev only)
- **11 Editing Tabs:** Overview, Identity, Socials, Collections, Projects, Credentials, Media, Appearance, SEO, Export, and Raw JSON.
- **Live Device Preview:** Side-by-side preview (`DevicePreview.tsx`).
- **Atomic Disk Writes & Backups:** Local Vite middleware validates against `src/lib/schema.ts` before writing `src/data/profile.json` and maintaining backups.

> **Status:** Core public site, Studio middleware, Zod schema validator, unit tests, and GitHub Pages workflows are **implemented and tested** (`npm run validate`, `npm run typecheck`, `npm test`, `npm run build`).

---

## Architecture

```mermaid
flowchart LR
    subgraph LocalDev["Local Development Only (127.0.0.1:5173)"]
        StudioUI["Studio UI\n(studio.html / 11 Tabs)"]
        Plugin["Vite Studio Plugin\n(scripts/vite-studio-plugin.ts)"]
        StudioUI -->|"Validated Save Request"| Plugin
        Plugin -->|"Atomic Write"| ProfileJSON["src/data/profile.json"]
    end

    subgraph Build["Build Pipeline (vite.config.ts)"]
        GHScript["scripts/fetch-github-activity.js"] --> GHData["src/data/github-activity.json"]
        ProfileJSON --> Validator["scripts/validate-profile.js\n(Zod Schema)"]
        Validator --> ViteBuild["vite build\n(index.html ONLY)"]
        GHData --> ViteBuild
        ViteBuild --> Dist["dist/\n(Pure Static Assets)"]
    end

    subgraph Deploy["Hosting"]
        Dist --> GHPages["GitHub Pages\n(.github/workflows/deploy.yml)"]
        GHPages --> Visitor["Visitor Browser\n(Zero Tracking / No Admin Surface)"]
    end
```

### Build-Time Security Boundary
`vite.config.ts` sets `rollupOptions.input` exclusively to `index.html` and only registers `studioPlugin()` when `command === 'serve'`, binding the dev server to `127.0.0.1`. Neither `studio.html` nor any write handler enters `dist/`.

---

## Technology Stack

| Layer | Technology | Implementation |
| :--- | :--- | :--- |
| Language | TypeScript `^5.7.3` | Strict typechecking (`npm run typecheck`) |
| UI Framework | React `^18.3.1` | Public deck (`src/`) and Studio (`studio/`) |
| Styling | Tailwind CSS `^3.4.17` | Design tokens, responsive layouts, themes |
| 3D / Visuals | Three.js `^0.187.0`, Lucide React `^1.16.0`, QRCode `^1.5.4` | WebGL core scene, icons, QR sharing |
| Validation | Zod `^3.24.2` | Shared profile schema (`src/lib/schema.ts`) |
| Build & Dev | Vite `^6.4.6`, `@vitejs/plugin-react` `^4.3.4` | Dual dev entrypoints; single prod entrypoint |
| Testing | Vitest `^4.1.12`, Testing Library, jsdom `^26.0.0`, Playwright `^1.50.1` | Unit tests (`tests/unit/`) & E2E (`tests/e2e/`) |
| CI / Deploy | GitHub Actions (`checks.yml`, `deploy.yml`) | Validation, typecheck, tests, GitHub Pages |

---

## Project Structure

```text
LinkVault/
├── .github/workflows/
│   ├── checks.yml                  # PR/branch CI (validate, typecheck, test, build)
│   └── deploy.yml                  # GitHub Pages deployment
├── docs/
│   ├── ARCHITECTURE.md             # Technical architecture guide
│   ├── CONFIGURATION.md            # profile.json schema reference
│   └── DEPLOYMENT.md               # GitHub Pages & custom domain guide
├── public/                         # favicon.svg, og-image.svg, robots.txt, sitemap.xml
├── scripts/
│   ├── fetch-github-activity.js    # Populates src/data/github-activity.json
│   ├── validate-profile.js         # Standalone Zod CLI validator
│   └── vite-studio-plugin.ts       # Local-only dev middleware API
├── src/
│   ├── components/                 # github/, layout/, links/, media/, profile/, projects/, shared/, skills/
│   ├── data/                       # profile.json, github-activity.json
│   ├── hooks/                      # useReducedMotion, useSceneQuality, useSceneVisibility, useTheme
│   ├── lib/schema.ts               # Zod schema definitions & defaults
│   ├── scenes/                     # IdentityScene, DynamicIdentityScene, SceneFallback, spatialNodes
│   ├── styles/index.css            # Tailwind styles and CSS variables
│   ├── types/profile.ts            # TypeScript interfaces
│   ├── App.tsx                     # Public deck root
│   └── main.tsx                    # Public entrypoint
├── studio/
│   ├── components/                 # DevicePreview, StudioSidebar
│   ├── pages/                      # 11 tab views (Overview..RawJson)
│   ├── StudioApp.tsx               # Local Studio root
│   └── main.tsx                    # Studio entrypoint
├── tests/
│   ├── unit/                       # schema, components, observatory, studio-api tests
│   └── e2e/                        # Playwright responsive tests
├── index.html                      # Production HTML entry
├── studio.html                     # Local-only Studio HTML entry
├── vite.config.ts                  # Build & dev server config (host: 127.0.0.1)
└── package.json
```

---

## Installation & Quick Start

### Prerequisites
- Node.js 20+ (matches `.github/workflows/checks.yml`)
- npm

### Commands

```bash
# 1. Clone and install
git clone https://github.com/ashishsinghbora/LinkVault.git
cd LinkVault
npm ci

# 2. Start public site in dev mode (http://127.0.0.1:5173)
npm run dev

# 3. Open the local visual Studio (http://127.0.0.1:5173/studio.html)
npm run studio

# 4. Run full verification suite
npm run validate
npm run typecheck
npm test

# 5. Build production static bundle into dist/
npm run build
```

### Scripts Reference

| Script | Purpose |
| :--- | :--- |
| `npm run dev` | Start Vite dev server bound to `127.0.0.1:5173` |
| `npm run studio` | Start Vite dev server and open `/studio.html` |
| `npm run validate` | Validate `src/data/profile.json` via `scripts/validate-profile.js` |
| `npm run typecheck` | Run `tsc --noEmit` |
| `npm test` | Run Vitest unit suite (`tests/unit/`) |
| `npm run test:coverage` | Run Vitest with coverage |
| `npm run test:e2e` | Run Playwright E2E suite (`tests/e2e/`) |
| `npm run fetch:github` | Refresh `src/data/github-activity.json` |
| `npm run build` | Typecheck and compile `index.html` into `dist/` |
| `npm run preview` | Preview built `dist/` bundle locally |

---

## Deployment

GitHub Pages deployment is automated via `.github/workflows/deploy.yml`:
1. Push or fork the repository to GitHub.
2. Go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main`. `vite.config.ts` computes `base` automatically from `GITHUB_REPOSITORY` (or `VITE_BASE_PATH` if overridden).

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for custom domain setup.

---

## Security & Privacy

- **Zero runtime analytics:** No tracking cookies or third-party telemetry scripts in `dist/`.
- **Admin isolation:** `studioPlugin()` only mounts under `command === 'serve'`, and `studio.html` is excluded from `rollupOptions.input`.
- **Loopback dev binding:** `server.host` is pinned to `'127.0.0.1'`.
- **Schema validation:** Both CLI validation and Studio writes validate data against `src/lib/schema.ts`.
- Report security issues following [SECURITY.md](SECURITY.md).

---

## Contributing & Governance

- [Contributing Guide](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Changelog](CHANGELOG.md)
- [Security Policy](SECURITY.md)

## License

Licensed under the [MIT License](LICENSE).
