<p align="left"><img src="assets/icon.png" width="96" alt="siteforge icon"></p>

# Lattice — Visual Site Builder

Visual site builder for rebuilding existing websites from URLs or uploaded files, editing visually, exporting clean framework code, and deploying to popular hosting platforms. This repository (`siteforge`) contains the React/TypeScript app plus its Express server (`server.ts`).

## Features

- Visual canvas with section library, starter templates, and section templates
- Left sidebar, right inspector, and live code pane
- Import/rebuild flow for existing sites
- Code generation (`src/lib/codeGenerator.ts`) with export/deploy modal
- Server-side Gemini API capability (see `metadata.json`)

## Run

```sh
npm install
npm run dev   # tsx server.ts
```

Copy `.env.example` to `.env` and fill in the keys you use — it lists `GEMINI_API_KEY`, `APP_URL`, and optional Vercel/Netlify/Cloudflare deploy tokens.

## Build

```sh
npm run build
npm run lint  # tsc --noEmit
```

**Mirrors:** [GitHub](https://github.com/testednation/siteforge) · [GitLab](https://gitlab.com/ibay770/siteforge) · [GitFlic](https://gitflic.ru/project/ibay770/siteforge)
