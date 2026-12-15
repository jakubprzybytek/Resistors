# Resistors

Resistor network calculator: a static React site (Vite, SST) plus a CLI; no API, no data, no login. What it is and the layout: [README.md](README.md).

- Read [docs/development.md](docs/development.md) before running, testing or shipping anything: stages, commands and the deviations (no `sst dev`, no integration tests).
- A change to the search or ranking (`src/network.ts`, `src/resultRanking.ts`) also changes what the app's "How it works" page (`src/pages/HowItWorksPage.tsx`) explains: keep them in step.
