# Implementation Plan — Web App Initialization

Status: done (2026-07-06). Story: [1-web-app-init.md](1-web-app-init.md).

## Target architecture
- **Frontend**: Vite + React + TypeScript (Vite is the natural fit for a StaticSite build and keeps builds fast).
- **Styling**: Sass (`.scss` modules per component).
- **Logic**: existing `network.ts` (resistor network search) is reused as-is, imported by a React component.
- **Infra**: SST v4 `sst.config.ts` using `sst.aws.StaticSite`.
- **CI/CD**: GitHub Actions workflow deploying to the `int` stage from merges to `main`.

## Proposed file structure
```
src/
  main.tsx              // React entry point
  App.tsx                // top-level component
  App.scss
  network.ts             // moved from root, unchanged logic
  __tests__/
    network.test.ts        // Vitest unit tests for network.ts
  components/
    ResistorForm.tsx      // textarea + target input + button
    ResistorForm.scss
    ResultCard.tsx         // shows calculated network + deviation
    ResultCard.scss
    __tests__/
      ResistorForm.test.tsx // Vitest + Testing Library component tests
index.html                // Vite entry HTML
sst.config.ts
.github/workflows/deploy.yml
vite.config.ts
vitest.config.ts
playwright.config.ts
tests/
  e2e/
    resistor-calculator.spec.ts // Playwright end-to-end test
tsconfig.json (updated)
package.json (updated)
```
`main.ts` (CLI script) is kept so the same functionality can still be run from CLI while UI uses shared logic in `network.ts`.

## Phase 1 — Tooling & project restructuring
1. Update `package.json`: add `react`, `react-dom`, dev deps `vite`, `@vitejs/plugin-react`, `sass`, `@types/react`, `@types/react-dom`; add scripts `dev`, `build`, `preview`.
2. Add dev deps for testing: `vitest`, `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`, `jsdom`, `@playwright/test`; add scripts `test` (vitest run), `test:watch` (vitest), `test:e2e` (playwright test).
3. Add `vite.config.ts` with the React plugin.
3. Update `tsconfig.json` for a bundler-based React setup (`"jsx": "react-jsx"`, `"lib": ["ES2022", "DOM"]`, `"moduleResolution": "Bundler"`).
4. Create `index.html` + `src/main.tsx` entry point.
5. Move `network.ts` into `src/`; keep root `main.ts` for CLI usage and update imports if needed.

## Phase 2 — React UI
1. `ResistorForm`: textarea for available values (parse comma **or** newline separated into `number[]`), text input for target value, "Calculate" button.
2. On submit, call `findResistorNetworkUnlimited(values, target, { relTolerance: 0.01 })` from `network.ts`.
3. `ResultCard`: renders `found/closest`, achieved value, resistor count, deviation %, and the `description` string (series/parallel expression).
4. Basic input validation (empty/invalid numbers, target <= 0) with inline error messaging.

## Phase 3 — Styling
1. Convert component styles to `.scss`, use a shared `_variables.scss` for colors/spacing.
2. Keep layout simple: form on top, result card below.

## Phase 4 — Testing
1. **Unit tests (Vitest)**: co-located with the source under `__tests__` folders (not a top-level `tests/unit` folder).
   - `vitest.config.ts` configured with `jsdom` environment, React plugin, and test file glob matching `**/__tests__/**/*.test.{ts,tsx}`.
   - `src/__tests__/network.test.ts`: cover `findResistorNetworkUnlimited` (exact matches, closest-match fallback, tolerance handling, series/parallel combinations, edge cases like empty set or non-positive target).
   - `src/components/__tests__/ResistorForm.test.tsx`: cover parsing of comma/newline-separated values, input validation errors, and that calculating renders a result via Testing Library.
2. **E2E tests (Playwright)**:
   - `playwright.config.ts` pointing at the Vite dev/preview server (`webServer` config to auto-start `npm run preview`).
   - `tests/e2e/resistor-calculator.spec.ts`: fill in the resistor values textarea and target input, click calculate, assert the result card displays the expected resistance/description.
3. Add both `npm test` (Vitest) and `npm run test:e2e` (Playwright) as required checks; consider wiring them into CI (see Phase 6) as a job that runs before deploy.

## Phase 5 — SST setup (v4)
1. Add `sst.config.ts` defining the app and a single `sst.aws.StaticSite` resource pointing at the Vite build output (`dist`), with `build: { command: "npm run build", output: "dist" }`.
2. Define stages, ensure `int` stage config resolves (region, any env vars).
3. Add `sst` as a dev dependency; add `sst dev`/`sst deploy` scripts.

## Phase 6 — GitHub Actions workflow
1. `.github/workflows/deploy.yml`, triggered on push to `main` (deploy `int` on each merge).
2. Steps: checkout → `bahmutov/npm-install@v1` → run `npm test` (Vitest) → install Playwright browsers (`npx playwright install --with-deps`) → run `npm run test:e2e` → `aws-actions/configure-aws-credentials@v6` with OIDC (`role-to-assume` from GitHub variable) → `npx sst deploy --stage int`.
3. Node version pinned via `actions/setup-node` (or rely on `npm-install` action's built-in Node handling — confirm during implementation).
4. Deploy step only runs if the test steps pass (default sequential job behavior).

## Phase 7 — Validation
1. `npm run build` succeeds locally.
2. `npm test` (Vitest) passes locally.
3. `npm run test:e2e` (Playwright) passes locally against the built/preview app.
4. `npm run dev` manual smoke test of the calculator UI.
5. `npx sst deploy --stage int` dry-run (or `sst diff`) if AWS credentials are available locally.

## Questions and decisions
1. **SST version** — use **SST v4**.
2. **AWS auth for workflow** — use **OIDC** with `configure-aws-credentials@v6`; exact role ARN/name will be provided as a GitHub variable.
3. **Trigger branch** — deploy `int` stage from **`main` on each merge**.
4. **Package manager** — use **npm**.
5. **CLI support** — **keep** root CLI capability (`main.ts`) alongside the web UI.
6. **Testing** — unit tests with **Vitest** (+ Testing Library for components), e2e UI tests with **Playwright**; both run in CI before the deploy step.
