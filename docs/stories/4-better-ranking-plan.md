# Implementation Plan — Better Ranking (balanced anchor + two-way spine)

Status: done (2026-07-09). Story: [4-better-ranking.md](4-better-ranking.md).

## Summary
Replace the flat, paginated result list and the `accuracy` / `resistorCount` toggle with a **spine-based navigation model**. On `Calculate` we compute the same ±5% / 5-resistor result set as today, deduplicate it by a canonical network form, group results into **complexity tiers** (one per resistor count), and reduce those tiers to the **Pareto frontier** (the "spine"). The user starts at a **balanced anchor** (the knee of the spine) and moves **more accurate** (up, more resistors) or **simpler** (down, fewer resistors), revealing adjacent tier cards. Each tier card is a **carousel** over that tier's alternative configurations, ordered by ascending `absError` and bounded so it never becomes worse than the next simpler tier's best.

Decisions locked in from story review: knee heuristic for the anchor (#1), similar ordering is `absError` only (#2), no reset control (#3). Search completeness stays deferred — the model is built on whatever set the search returns.

## Target architecture
- **`src/network.ts`** (updated): add a pure `canonicalKey(node)` helper that produces a structural normal form (flatten associative series/parallel chains, sort operands, round leaf values) so duplicates like `A + (B ∥ C)` and `(C ∥ B) + A` collapse. `findAllResistorNetworks` is otherwise unchanged; it still returns the pruned ±5% set.
- **`src/resultRanking.ts`** (rewritten, pure module): drop `RankingMode` / `sortResults`. Export the new model types and builders:
  - `TierCard` (a spine tier: `count`, `bestError`, and its bounded, error-sorted `results: NetworkResult[]`).
  - `RankingModel` (`tiers: TierCard[]` ordered most-accurate → simplest, plus `anchorIndex`).
  - `buildRankingModel(results, opts)` — dedup, tier, Pareto-filter, bound the similar sets, and select the knee.
  - `selectKnee(tiers)` — knee/elbow detection returning the anchor index.
- **`src/App.tsx`** (updated): on `Calculate`, run the search, log count/time (unchanged), call `buildRankingModel`, store the model plus a `calcId` that increments each calculation (used to remount the view so navigation state resets on recalculation — the only reset, per decision #3).
- **`src/components/RankingView.tsx`** (new, replaces `ResultsList`): owns the reveal window (`topIndex`/`bottomIndex`, both initialised to `anchorIndex`) and per-tier carousel positions. Renders a "Show more accurate" control above the column and a "Show simpler" control below it, with the revealed `TierCard`s stacked between them. Handles the empty state.
- **`src/components/TierCard.tsx`** (new): renders one spine tier — header (resistor count + current deviation), the current configuration via `ResultCard`, left/right carousel arrows, and a `n / m` position indicator.
- **`src/components/ResultCard.tsx`** (unchanged or minimally touched): still renders a single `NetworkResult`.

## Proposed file structure
```
src/
  network.ts                              // updated: add canonicalKey(node)
  resultRanking.ts                        // rewritten: RankingModel, TierCard, buildRankingModel, selectKnee
  __tests__/
    network.test.ts                       // updated: canonicalKey dedup cases
    resultRanking.test.ts                 // rewritten: tiering, Pareto spine, bounds, knee
  components/
    RankingView.tsx                       // new: reveal window + column + empty state
    RankingView.scss                      // new
    TierCard.tsx                          // new: carousel over a tier's configs
    TierCard.scss                         // new
    ResultCard.tsx                        // unchanged
    __tests__/
      RankingView.test.tsx                // new (replaces ResultsList.test.tsx)
      TierCard.test.tsx                   // new
  App.tsx                                 // updated: build model, calcId remount key
tests/
  e2e/
    resistor-calculator.spec.ts           // updated: anchor card renders below Calculate
    better-ranking.spec.ts                // new: spine + carousel navigation, dedup, empty state
    more-results.spec.ts                  // removed (replaced by better-ranking.spec.ts)
```

## Phase 1 — Canonical dedup (`network.ts`)
1. Add `export function canonicalKey(node: Node): string`:
   - Leaf → `L<roundedValue>` (round to a shared precision constant to absorb FP noise).
   - Series/parallel → flatten same-kind children into a flat operand list (`(A + B) + C`, `A + (B + C)`, `A + B + C` all become one series group of `{A, B, C}`), recurse `canonicalKey` on each operand, sort the keys, and wrap: `S(<sorted keys>)` / `P(<sorted keys>)`.
2. Export a single precision constant reused by dedup, tier-best selection, and the similar bound (Phase 2).
3. Do **not** change `findAllResistorNetworks` search behaviour; it still returns the pruned ±5% set (completeness deferred).

## Phase 2 — Ranking model (`resultRanking.ts`, rewrite)
1. Remove `RankingMode` and `sortResults`.
2. Types:
   - `interface TierCard { count: number; bestError: number; results: NetworkResult[] }` — `results` sorted ascending by `absError`, already bounded.
   - `interface RankingModel { tiers: TierCard[]; anchorIndex: number }` — `tiers[0]` is the most accurate (highest count), last is the simplest (lowest count).
3. `buildRankingModel(results: NetworkResult[], opts: { relTolerance?: number; target: number }): RankingModel`:
   1. **Dedup** by `canonicalKey(result.node)`, keeping one representative per key.
   2. **Group** the deduped results by `count`.
   3. **Tier best** = min `absError` per count.
   4. **Pareto spine**: iterate counts ascending; keep a count only if its tier-best is strictly lower than the best tier-best kept so far (drop dominated tiers entirely).
   5. **Order** the kept tiers most-accurate → simplest (descending count).
   6. **Bound the similar set** for each kept tier at count `C`: keep configs with `absError` in `[tierBest(C), min(E_next, tolEdge))`, where `E_next` is the next simpler kept tier's `bestError` and `tolEdge = relTolerance * target`; if there is no simpler tier, use `tolEdge`. Sort each tier's kept configs ascending by `absError` (decision #2: `absError` only, no secondary key).
   7. `anchorIndex = selectKnee(tiers)`.
4. `selectKnee(tiers: TierCard[]): number`:
   - `tiers.length <= 1` → `0`.
   - `tiers.length === 2` → the more accurate endpoint (index `0`).
   - Otherwise: normalise each tier's `(count, bestError)` to the unit square, take the straight line between the two endpoints, and return the index with the greatest perpendicular distance from that line (Kneedle-style elbow). Break ties toward the more accurate tier (lower index).

## Phase 3 — `App.tsx` wiring
1. State: `model: RankingModel | null`, `target: number`, `hasCalculated: boolean`, `calcId: number`.
2. `handleCalculate(values, target)`:
   - `performance.now()` around `findAllResistorNetworks(values, target, { relTolerance: 0.05, maxResistors: 5 })`.
   - Keep the two existing `console.log` lines (found count, computation time).
   - `setModel(buildRankingModel(found, { relTolerance: 0.05, target }))`, `setTarget(target)`, `setHasCalculated(true)`, `setCalcId(id => id + 1)`.
3. Render `{hasCalculated && <RankingView key={calcId} model={model} target={target} />}` directly below `ResistorForm` (remounting via `key` resets navigation on each new calculation — the only reset, per decision #3).

## Phase 4 — `RankingView` component
1. Props: `model: RankingModel | null`, `target: number`.
2. Empty state: if `model` is null or `model.tiers.length === 0`, render the existing empty-state block (`role="status"`) with the "no results could be determined…" copy.
3. Navigation state (local `useState`, reset by remount): `topIndex` and `bottomIndex`, both initialised to `model.anchorIndex`; `positions: number[]` of length `tiers.length`, initialised to `0`.
4. Layout, top to bottom:
   - **"Show more accurate"** button — visible/enabled only when `topIndex > 0`; click → `topIndex--`.
   - The revealed tiers `tiers[topIndex..bottomIndex]` (most accurate first), each rendered as `<TierCard>` with its carousel `position` and prev/next handlers that update `positions[i]`.
   - **"Show simpler"** button — visible/enabled only when `bottomIndex < tiers.length - 1`; click → `bottomIndex++`.
5. Only the anchor card shows initially (both indices equal `anchorIndex`); revealed cards persist as the user navigates.

## Phase 5 — `TierCard` component
1. Props: `tier: TierCard`, `position: number`, `onPrev`, `onNext`, `target`.
2. Renders: a header with resistor count and the current config's deviation; `<ResultCard result={tier.results[position]} target={target} />`; **left arrow** (disabled at `position === 0`) → `onPrev`; **right arrow** (disabled at `position === tier.results.length - 1`) → `onNext`; a `position + 1 / tier.results.length` indicator.
3. Left = next non-worse (lower `absError`), right = next not-better (higher `absError`), per rule 5a.

## Phase 6 — Styling
1. `RankingView.scss`: `.ranking-view` vertical stack; `.ranking-view__nav` buttons reusing the existing button look; `.ranking-view__empty` reusing `.result-card--empty`.
2. `TierCard.scss`: `.tier-card` container, `.tier-card__carousel` row (arrows + card), `.tier-card__position` indicator, disabled-arrow styling.

## Phase 7 — Testing
1. **Unit tests (Vitest)**:
   - `src/__tests__/network.test.ts`: `canonicalKey` collapses `A + (B ∥ C)` and `(C ∥ B) + A` to the same key; flattens associativity (`(A + B) + C` == `A + B + C`); distinct topologies with the same value produce **different** keys; leaf rounding absorbs FP noise.
   - `src/__tests__/resultRanking.test.ts` (rewritten): `buildRankingModel` on the worked example (5 @ 0.5%, 4 @ 1.5%, 3 @ 1.0%, 2 @ 2.0%, 1 @ 6%) produces the spine `[5, 3, 2]` (4 dropped as dominated, 1 dropped as out of tolerance); tiers ordered most-accurate first; each tier's similar set is bounded to `[tierBest, min(nextSimplerBest, tolEdge))` and sorted by `absError`; the smallest tier uses `tolEdge`; duplicates removed before tiering. `selectKnee`: length-1 → 0, length-2 → 0 (more accurate endpoint), and a multi-tier case returns the expected elbow index.
   - `src/components/__tests__/RankingView.test.tsx`: renders only the anchor card initially; "Show more accurate" reveals the tier above and is hidden at the top of the spine; "Show simpler" reveals the tier below and is hidden at the bottom; revealed cards persist; empty model renders the `role="status"` message and no navigation controls.
   - `src/components/__tests__/TierCard.test.tsx`: starts at the tier best (position `1 / m`); right arrow advances to a higher-error config and is disabled at the end; left arrow returns to a lower-error config and is disabled at the start; the position indicator updates.
2. **E2E tests (Playwright)**:
   - Update `tests/e2e/resistor-calculator.spec.ts`: after `Calculate`, the balanced anchor card renders below the `Calculate` button, and the count/time console logs still appear.
   - New `tests/e2e/better-ranking.spec.ts`: with a crafted input, click **Show simpler** and assert a lower-resistor-count tier appears below while a dominated count is skipped; click **Show more accurate** and assert a higher-count tier appears above; use the tier carousel arrows and assert the displayed configuration/deviation changes and arrows disable at the ends; assert no duplicate configuration appears; use a no-result input and assert the empty-state message with no navigation controls.
   - Remove `tests/e2e/more-results.spec.ts` (its pagination/toggle behaviour no longer exists).

## Phase 8 — Validation
1. `npm test` (Vitest) passes, including the new `network` (`canonicalKey`), `resultRanking`, `RankingView`, and `TierCard` tests.
2. `npm run test:e2e` (Playwright) passes, including the updated calculator spec and the new `better-ranking` spec.
3. Manual smoke test via `npm run dev`: `Calculate`, confirm the balanced anchor shows first; click **Show simpler** / **Show more accurate** and confirm dominated tiers are skipped and revealed cards persist; browse a tier carousel with the arrows and confirm it stops at both ends; confirm the console count/time logs; try a no-match input for the empty state.

## Migration notes
- `RankingMode` / `sortResults` and their tests are removed; `ResultsList.tsx`/`.scss` and `ResultsList.test.tsx` are replaced by `RankingView` + `TierCard`; `more-results.spec.ts` is removed. Update any imports in `App.tsx` accordingly.

## Resolved decisions
1. Anchor = **knee** of the spine (Kneedle-style elbow); length-1/2 spines use the more accurate endpoint. (Story open question 1.)
2. Similar ordering within a tier = ascending `absError` only, no secondary tie-break. (Story open question 3.)
3. No reset/collapse control; navigation state resets only when a new `Calculate` remounts the view via `calcId`. (Story open question 6.)
4. Dominated tiers are dropped entirely (rule 2).
5. Similar set bounded to `[tierBest, min(nextSimplerBest, ±5% edge))`; smallest tier falls back to the ±5% edge (rule 3).
6. Search completeness stays deferred — the model is built on the current pruned result set.

## Open questions (non-blocking)
1. Exact copy/labels for "Show more accurate", "Show simpler", the tier-card header, and the position indicator (placeholders proposed above).
2. Precision constant for `canonicalKey` leaf rounding and the similar-bound comparison (a single shared value; concrete number to be picked during implementation).
3. Knee tie-break direction (toward more accurate) — confirm once the heuristic is seen on real spines.
