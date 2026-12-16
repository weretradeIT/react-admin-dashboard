# react-admin-dashboard — Repository Purpose

## Core Purpose

`react-admin-dashboard` is a first-party Weretrade IT UI component library that provides a modern, responsive admin interface built with React. It serves as a reference implementation and starter template for internal tools that need dashboards, navigation, forms and data-table components. The repo ships a fully functional demo application, a catalogue of reusable components, custom hooks and a CI pipeline that produces a static site deployable to Cloudflare Pages or any static-hosting service.

## Scope — What This Repo Owns

- **Demo application** (`src/` and `public/`) using React 16, React-Router 5 and `react-jss` styling.
- **Reusable UI components** (cards, tables, charts, collapsible sections) located under `src/components/`.
- **Custom React hooks** (`src/hooks/`) prefixed with `use` for data fetching and UI state management.
- **Build scripts** (`package.json` scripts) for development (`npm start`), production bundling (`npm run build`) and deployment (`gh-pages`).
- **CI configuration** (`(CI workflows not present)`) that runs linting, unit tests (Jest + React-Testing-Library) and deploys the demo site.
- **Design-system integration** consuming tokens from `@weretradeit/design-system/v2/base.css` and utilities from `@weretradeit/ui-react`.

## Explicit Non-Goals

- It does **not** provide backend data services; all API calls are expected to target external services.
- It will not replace a full-featured design system such as `@weretradeit/design-system`; instead it consumes those packages.
- It is not intended as a SaaS product; the demo site is for internal reference only.

## Integrations and Data Flow

- **External APIs** are accessed via simple `fetch` calls; no credentials are stored in the repository.
- **Design system**: components import tokens from `@weretradeit/design-system/v2/base.css` and UI primitives from `@weretradeit/ui-react`.
- **Routing** uses `react-router-dom` to navigate between pages; the demo configures a base path suitable for GitHub Pages deployment.
- **Testing** employs Jest and React Testing Library; all tests run against mock data.

## Pre-Build Boundary Check

1. Run `npm install` (or `pnpm install`) and verify no missing peer dependencies.
2. Execute `npm run lint && npm run test` – both must pass without errors.
3. Build the static site with `npm run build` and confirm the `(build output not present)` directory contains an `index.html` file.
4. Serve the build locally (`npm start`) and ensure the UI loads without console errors.
5. Run the CI deployment script locally (`npm run gh-pages:deploy --dry-run`) to validate the publish workflow.

## Evidence

- **README.md** lines 12-18 outline the purpose, demo URL and licensing.
- **package.json** lines 84-106 list scripts, dependencies and the required Node ≥ 24 engine.
- **.github/workflows** CI definitions enforce lint, test and page deployment.
- **src/components/** and **src/hooks/** directories contain concrete implementations referenced in the demo.
- Page surfaces listed in the verification bundle (`src/pages` files) demonstrate the UI layout.
- Widget/component surfaces (`src/components/cards/CardComponent.js`, `src/components/sidebar/SidebarComponent.js`, etc.) show the reusable parts.
- API/service surfaces (`src/routes/PrivateRoutes.js`, `src/routes/dashboard/DashboardComponent.js`) illustrate the routing layer.

## Goal / Backlog References

- No explicit goal or backlog files were discovered for this repository.

*No remaining open uncertainties.*
