# Three.js Example Demo

[中文](./README.md) | English

A collection of 3D visualization demos built with **React 18 + TypeScript + Three.js**, managed with **pnpm**. Multiple Three.js scenes are wrapped into a single page, with support for switching demos and toggling dark/light themes.

## Links

- Repository: <https://github.com/JacksonGao188/three-js-example-demo.git>

## Demos

| Demo | Description | Key techniques |
| --- | --- | --- |
| Visual Sorting Algorithms | Visualizes bubble, quick, selection, insertion and shell sort as 3D bars | `WebGLRenderer`, `OrbitControls`, `GridHelper`, `AxesHelper`, animation loop |
| Three Cute Brothers | Loads a GLB model and renders the rotating characters with shadows and lighting | `GLTFLoader`, `DRACOLoader` (Draco-compressed model), `OrthographicCamera`, shadows, `lil-gui` controls |
| Periodic Table | Renders chemical elements in 3D with four layouts (table, sphere, helix, grid) and smooth transitions | `CSS3DRenderer`, `CSS3DObject`, `OrbitControls`, `@tweenjs/tween.js` |
| Glowing Ball | A glowing sphere scene with bloom post-processing and mouse interaction | `EffectComposer`, `UnrealBloomPass`, `ShaderPass`, custom shaders, `lil-gui` controls |

## Features

- **Demo switching**: Switch demos via the top radio group; the selected demo is persisted in `localStorage`
- **Theme toggle**: Dark/light theme switch at the top right, persisted in `localStorage`
- **Custom hooks**: `useTheme` for theming and `useLilGui` for managing the lil-gui lifecycle
- **Path aliases**: `@/*`, `@styles/*`, `@hooks`, `@components`, etc.
- **pnpm support**: `yarn.lock` has been removed; dependency versions are locked by `pnpm-lock.yaml`

## Tech Stack

- React 18 + TypeScript 4
- Three.js 0.151
- Ant Design 5, @ant-design/icons
- @tweenjs/tween.js, lil-gui
- Webpack 5 + webpack-dev-server (customized from Create React App config)
- pnpm 10

## Requirements

- Node.js (18+ recommended)
- pnpm 10+ (locked to `pnpm@10.25.0` via the `packageManager` field in `package.json`)
- If pnpm is not installed:

```bash
npm install -g pnpm
# or with corepack
corepack enable
```

## Getting Started

```bash
# Install dependencies
pnpm install

# Start the dev server (default: http://localhost:3000)
pnpm start

# Build for production into the build directory
pnpm build

# Run tests
pnpm test
```

> Note: The project uses a custom Webpack config that requires hoisted dependencies, so `.npmrc` sets `shamefully-hoist=true`. Please keep it.

## Scripts

| Command | Description |
| --- | --- |
| `pnpm start` | Start the dev server on port `3000` (override with the `PORT` env variable) |
| `pnpm build` | Build the production bundle into `build/` |
| `pnpm test` | Run Jest in watch mode; runs once in CI or with `--watchAll=false` |

## Project Structure

```text
.
├── config/                 # Webpack, Jest and env build config
├── public/                 # Static assets (models, textures, fonts, Draco decoder, etc.)
│   ├── draco/              # Draco decoder for compressed models
│   ├── glb/                # GLB model assets
│   └── textures/           # Texture/video assets
├── scripts/                # start / build / test scripts
├── src/
│   ├── components/         # Shared components (Periodic, etc.)
│   ├── hooks/              # Custom hooks (useTheme, useLilGui)
│   ├── pages/              # Demo pages
│   │   ├── layout/                 # Overall layout and demo switching
│   │   ├── visualSortingAlgorithm/ # Visual sorting algorithms
│   │   ├── threeCuteBrothers/      # Three Cute Brothers
│   │   ├── periodicTable/          # Periodic table
│   │   └── glowingBall/            # Glowing ball
│   ├── styles/             # Global styles
│   ├── types/              # Type declarations
│   └── index.tsx           # App entry
├── .npmrc                  # pnpm config (shamefully-hoist=true)
├── pnpm-lock.yaml          # pnpm lockfile
└── tsconfig.json           # TypeScript config
```

## Notes

- Models, textures and other static assets under `public/` are loaded via absolute paths (e.g. `/glb/threeCuteBrothers.glb`, `/draco/`). Deploy the site at the root path or adjust the asset paths accordingly.
- The app imports Ant Design's global stylesheet (`antd/dist/antd`).
- On first install, pnpm may warn about ignored build scripts (`core-js`, `core-js-pure`); this does not affect development or building.

## Browser Support

- Development: last 1 version of Chrome / Firefox / Safari
- Production: `>0.2%`, not dead, excluding `op_mini all` (see `browserslist` in `package.json`)
