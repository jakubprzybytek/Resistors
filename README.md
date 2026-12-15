# Resistor Network Calculator

Finds a combination of resistors, in series and parallel, from a set of available values that comes as close as possible to a target resistance. A React web app at https://resistors.albedoonline.com, plus a CLI script.

## How it works

Everything runs in the browser: there is no API, no data and no login. The search (`src/network.ts`) builds networks of up to 5 resistors from the chosen series (E3, E6, E12, E24) or custom values, keeps those within ±5 % of the target, and ranks them (`src/resultRanking.ts`): the page opens on a balanced result, with simpler (fewer resistors) and more accurate alternatives on either side. The app's own "How it works" page explains the algorithm. Deployed as a static site (`sst.aws.StaticSite`, S3 and CloudFront).

## Layout

| Folder | What it holds |
|---|---|
| `src/` | The app: search and ranking (`network.ts`, `resultRanking.ts`, `resistorSeries.ts`), React components and pages, unit tests in `__tests__/` |
| `tests/` | Playwright E2E tests |
| `main.ts` | The CLI version (`npm start -- <ohms>`) |
| `infra/`, `sst.config.ts` | The SST stack: the static site and its domains |
| `design-mockups/` | Early visual mockups (HTML) |
| `docs/` | Development and stories |

## Documentation

- [docs/development.md](docs/development.md): stages, running locally, tests, delivery, deviations
- [docs/stories/](docs/stories/): the work items, each with its plan: [1 web app](docs/stories/1-web-app-init.md), [2 resistor series](docs/stories/2-resistor-series.md), [3 more results](docs/stories/3-more-results.md), [4 better ranking](docs/stories/4-better-ranking.md)
- [infra/github/README.md](infra/github/README.md): the deploy role and its policies

## Status

Live at https://resistors.albedoonline.com; every push to `main` goes through `int` to `prod`. No open items.
