# CLAUDE.md

## What this is

`@shiftbloom-studio/circadian-ui`: a published npm library for accessible, time-aware theming in React / Next.js.
It shifts design tokens across dawn/day/dusk/night from local time, optional sunrise/sunset data, system
preferences and user overrides, and nudges colors to meet WCAG contrast. MIT licensed.
Live demo: https://circadian.shiftbloom.studio

## Stack

TypeScript, React >=18 (peer), `tsup` build (ESM + CJS), Jest (jsdom, ts-jest), ESLint flat config, Prettier,
Changesets for releases. Node >=26 (`engines`, `.node-version`, CI).

## Layout

- `src/` library. Entry points in `package.json`: `.` (`index.ts`) and `./server` (`server.ts`).
  - `core/`: framework-free logic (`schedule`, `sun`, `tokens`, `contrast`, `storage`, `systemPrefs`, `resolve`, `script`, `types`)
  - `react/`: `CircadianProvider`, `CircadianScript`, hooks
  - `tailwind/`: `preset.ts`, `plugin.ts`
- `tests/` Jest tests per core module, setup in `tests/setupTests.ts`
- `scripts/clean.mjs` removes build output (`npm run clean`)
- `demo/` separate Vite + React app with its own `package.json`, imports `../src`; served by a Cloudflare Worker (`demo/worker/`, `demo/wrangler.jsonc`)
- `.changeset/` pending release notes

## Commands

```bash
npm ci
npm run lint          # eslint --max-warnings=0
npm run typecheck     # tsc --noEmit
npm test              # jest (CI: npm run test:ci)
npm run build         # tsup
npm run dev           # tsup --watch
npm run changeset     # for user-facing changes
```

Demo (in `demo/`): `npm ci`, `npm run dev`, `npm run typecheck`, `npm run preview`, `npm run deploy`
(build + `wrangler deploy`).

## Conventions

- Conventional Commits; squash merge; English for code, docs and PRs; Node 26.
- Run lint, typecheck, test and build before a PR; user-facing changes need a changeset.
- Keep `core/` free of React and DOM-only assumptions where possible (it is shared with `server.ts` and the inline script).
- See `CONTRIBUTING.md` for the issue-assignment flow.

## Gotchas

- `CircadianScript` / `createInlineScript` must stay self-contained and tiny: it runs before hydration to avoid theme flash.
- The demo has no workers.dev or preview URLs on purpose (`wrangler.jsonc`); the imprint/privacy pages only exist when the `LEGAL` var is set. Never commit operator details.
- CI installs with `npm ci --ignore-scripts`.
- `typescript` is aliased to `@typescript/typescript6`; `@typescript/native` provides TS 7.
