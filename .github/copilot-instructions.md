## Quick start

- Dev server: `npm run dev` (Vite). It serves at http://localhost:5173 by default; if the port is busy Vite will pick the next free port (5174, ...).
- Build: `npm run build` — runs `tsc -b` then `vite build`.
- Preview production build: `npm run preview`.

## Project layout (important files)

- `index.html` — root HTML; mounts the React app into `<div id="root">` and imports `/src/main.tsx`.
- `src/main.tsx` — app entry. Note imports explicitly reference file extensions (e.g. `import App from './App.tsx'`).
- `src/App.tsx` — top-level React component.
- `src/Components/` and `src/Pages/` — small, default-export functional components (PascalCase filenames).
- `src/Style.css` — global styles (import is commented in `App.tsx`).
- `vite.config.ts` — Vite config; uses `@vitejs/plugin-react`.
- `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json` — TypeScript settings used by Vite and tooling.
- `eslint.config.js` — ESLint setup; README contains examples for enabling type-aware linting.

## Architecture & conventions (why things look this way)

- Minimal single-page React app using Vite + TypeScript + React 19. Vite handles TS/JSX transforms; `@vitejs/plugin-react` enables Fast Refresh.
- Code is organized into presentational Components and Pages. Components are default exports and kept small.
- Imports sometimes include `.tsx` extensions (seen in `src/main.tsx`). The bundler accepts both styles; when adding new imports, follow local examples.

## Common issues and how to diagnose them

- Vite 500 / dev transform errors (example: "Cannot read properties of undefined (reading 'endsWith')")

  - Root cause in this repo is often a malformed `tsconfig.json` (project references incorrectly inlined). Vite inspects tsconfig to load compilers for files; an unexpected object structure causes internal errors.
  - Check `tsconfig.json` — `references` should be a simple array of `{ "path": "./tsconfig.app.json" }` entries or be omitted entirely for this small project. Do not inline another tsconfig object inside `references`.
  - If you hit such an error, edit `tsconfig.json` and restart Vite. Example fix applied here: remove nested tsconfig objects from `references` or remove `references` entirely.

- Type-checking / build differences
  - `npm run build` calls `tsc -b` (build mode). Project references require `composite: true` and emit-enabled projects; if you add references, ensure child tsconfigs set `composite: true` and allow emit, or change the build script.

## Debugging tips for contributors and agents

- Reproduce the error locally by running `npm run dev` and watching the terminal for stack traces. Vite will log the plugin and file that failed (example shows `Plugin: vite:esbuild` and the file path).
- When editing config files, touch/modify `tsconfig.json` and allow Vite to clear cache and full-reload: Vite prints a message when it detects tsconfig changes.
- When adding ESLint type-aware rules, update `eslint.config.js` and set `parserOptions.project` to include `./tsconfig.app.json` and `./tsconfig.node.json` (see README example).

## What an AI agent should know when editing code here

- Keep changes minimal and respect existing file naming and export patterns (default-export functional components in `src/Components` and `src/Pages`).
- Prefer editing `tsconfig.*.json` cautiously — changing references or composite settings affects both `vite` and `tsc -b` flows.
- If touching build scripts, ensure `tsc -b` behavior remains compatible with the tsconfig layout (either use project references with `composite: true` or change the script to a simpler `tsc --noEmit`/`tsc` invocation).
- When adding dependencies, update `package.json` and avoid upgrading major versions of Vite/React without verifying HMR and plugin compatibility.

## Files to check when things break

- `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json` — first stop for compilation/transform errors.
- `vite.config.ts` and `eslint.config.js` — plugin and linting config issues.
- `src/main.tsx` and `index.html` — mounting/entry problems.

If any section here is unclear or you'd like examples expanded (errors, quick-fix snippets, or CI hints), say which part and I'll iterate.
