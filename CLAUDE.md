# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `yarn install` — install dependencies (yarn is the canonical package manager; `yarn.lock` is committed)
- `npm run dev` — start Nuxt dev server at http://localhost:3000
- `npm run build` — production build
- `npm run generate` — static site generation
- `npm run preview` — preview production build locally

No test, lint, or typecheck scripts are configured.

## Architecture

Onelink is a Nuxt 3 link-in-bio app whose **entire user data lives in the URL** as a base64-encoded JSON query parameter (`?data=...`). There is no backend, no database, and no auth — the URL *is* the storage.

Key consequences to keep in mind when editing:

- **JSON keys are deliberately single/double letters** (`n`=name, `d`=desc, `i`=image, `f`=facebook, `ig`=instagram, `ls`=links, etc.) to keep encoded URLs short. Never rename these keys without understanding that it breaks every existing published link. The canonical mapping is visible in `pages/index.vue` via `v-model:` bindings and in the demo payload decoded in `README.md`.
- **Encoding pipeline**: `utils/transformer.js` exposes `encodeData` / `decodeData` — a thin JSON→base64 wrapper around `js-base64`. All persistence flows through this file.
- **Two-page structure**:
  - `pages/index.vue` — the editor. Left pane is the form (`components/AppForm/*`), right pane is a live preview. "Publish" encodes the reactive `data` object and navigates to a template route.
  - `pages/1.vue` — template `1` (Simple). Reads `?data=` from the query, decodes it, and renders `components/Templates/Simple.vue`. The `/1` path segment is the template id; adding new templates means adding `pages/N.vue` + a matching `components/Templates/*.vue` per the README roadmap.
- **Form components** (`components/AppForm/`) are split by section (Profile, SocialLinks, Links, Preview) and communicate with the parent via `v-model:xxx` per short-key field. `Links.vue` uses `vuedraggable` for reorderable custom links (`data.ls`).
- **Icons** come from `nuxt-icon` (Iconify); icon names are user-editable strings stored in link entries, so treat them as data, not code.
- **Styling**: Tailwind via `@nuxtjs/tailwindcss`, with `@nuxtjs/color-mode` and `@tailwindcss/forms`. Headless UI (`@headlessui/vue`) and `floating-vue` provide interactive primitives.

### When adding fields

Adding a new profile/social field requires touching: (1) the short-key contract in `pages/index.vue`'s `data` object, (2) the relevant `AppForm/*` component's props/emits, (3) every template under `components/Templates/` that should render it. Old URLs won't contain the new key — always guard with optional chaining / defaults on the decode side.