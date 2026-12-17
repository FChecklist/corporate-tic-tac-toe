# Corporate Tic Tac Toe: testing history, 18 Oct to 17 Dec 2026

Last updated 17 Dec 2026.

## 1. Scope and sources

- **Product:** Corporate Tic Tac Toe, a company-event knockout tournament (repository `FChecklist/corporate-tic-tac-toe`, default branch `master`, not archived).
- **Window:** 18 Oct 2026 to 17 Dec 2026. GitHub run dates are UTC dates. Registry dates are used as written.
- **Master note (source of truth for the group):** https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md (this game is in its section 6, "Games").
- **Registry:** `tests.csv` and `audits.csv` were searched for this repository name on 17 Dec 2026. No row names this repository.
- **CI source:** the GitHub Actions run list for this repository, collated on 17 Dec 2026. The run list was not re-fetched for this document.
- **Test commands:** section 6 lists them from `package.json` and `README.md`. No test was run to write this document.
- **Repository test layout:** `packages/ttt` (game rules, board, bracket, sealed seed), `apps/edge` (Worker, with `apps/edge/test/tournament.test.ts`), `tools/sim2` (simulations), `prototype/` (earlier three-board prototype, kept for reference).

## 2. Dated test and check runs

| Date (UTC) | Layer | What | Count or result | Commit | Source |
|---|---|---|---|---|---|
| 2 Nov 2026 to 3 Nov 2026 | CI, layer `unverified` | Workflow `suite` (4 runs, all in window) | 4 success, 0 failure, 0 cancelled. Test-case count `unverified` | Latest: `7556fb1a34c8fb2fa77a2e6020b639877fba83c7` | CI run list for this repo, workflow `suite` |
| 18 Oct 2026 to 17 Dec 2026 | Unit, integration, e2e, browser/UI, API, security, performance, audit, live smoke | No registry row, no audit row, no live check | 0 rows | n/a | `tests.csv`, `audits.csv` (search on repository name, 17 Dec 2026) |

Notes:

- No run for this repository is dated after 3 Nov 2026 in the run list used here.
- The `suite` workflow file is not on `master`. The runs came from a feature branch, so the layer each job covers is `unverified`.

## 3. CI run counts in window, per workflow

Four runs were fetched in total; all four fall in the window.

| Workflow | In window | Success | Failure | Cancelled or skipped | Oldest to newest (UTC) |
|---|---|---|---|---|---|
| suite | 4 | 4 | 0 | 0 | 2 Nov 2026 to 3 Nov 2026 |

## 4. Latest run per workflow

| Workflow | Date and time (UTC) | Commit | Branch | Result | URL |
|---|---|---|---|---|---|
| suite | 3 Nov 2026 00:34 | `7556fb1a34c8fb2fa77a2e6020b639877fba83c7` | `ci/tictactoe-d001ccf` | success | https://github.com/FChecklist/corporate-tic-tac-toe/actions/runs/41553833064 |

## 5. Known failures and flaky results

- **Known failures in window:** none recorded. All four `suite` runs succeeded.
- **Owner-named failures (master note, section 15):** none names this repository.
- **Flaky results:** none recorded in the registry or in the run list. GitHub re-run history is not exposed by the run list, so reruns are not counted.

## 6. How to run each suite (commands from the repository; not run for this document)

| Suite or check | Command | Source |
|---|---|---|
| All tests (packages, apps, control worker) | `bun test packages apps tools/control-worker` | `package.json` script `test` |
| Game rules and phone | `bun test packages/ttt` | `README.md` "Run the tests"; `package.json` script `test:ttt` |
| Tournament mailbox (Worker) | `bun test apps/edge/test/tournament.test.ts` | `README.md` "Run the tests" |
| Type check | `bun run typecheck` (runs `tsc --noEmit -p tsconfig.json`) | `package.json` script `typecheck` |
| Simulation smoke | `node tools/sim2/smoke.mjs` (or `bun run sim`) | `package.json` script `sim` |
| Full bracket with simulated phones | `bun tools/sim2/bracket-sim.ts` (or `bun run sim:bracket`) | `package.json` script `sim:bracket` |
| Life scenario | `node tools/sim2/scenarios/life/run.mjs --seed 7` (or `bun run sim:life`) | `package.json` script `sim:life` |
| Matrix scenario | `bun tools/sim2/scenarios/matrix/run.ts --seed 7` (or `bun run sim:matrix`) | `package.json` script `sim:matrix` |
| UI scenario | `node tools/sim2/scenarios/ui/run.mjs` (or `bun run sim:ui`) | `package.json` script `sim:ui` |
| Prototype simulation | `bun prototype/sim/komi.ts` (or `bun run sim:komi`) | `package.json` script `sim:komi` |

The README asks for one heavy command at a time, because the laptop has little free memory. More detail is in `docs/RUNNING.md`.

## 7. Gaps and open owner steps

- **Never tested in this window (as far as the sources show):**
  - No registry test row, live check or audit row names this repository.
  - No real-device phone test is recorded.
  - No security (static analysis or penetration test), performance or load record exists. Master note, section 20, says none exists for any product.
  - The layer and test count of the `suite` job are `unverified`, because its workflow file is not on `master`.
  - No CI run is recorded after 3 Nov 2026 in the run list used here.
- **Owner test steps still open (master note, section 19):** none names this repository. Items T1 to T5 belong to P09, P10 and P13. Items M1 to M7 are commercial. Items A1, A2 and A6 belong to other products.
- **Master note:** https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md
