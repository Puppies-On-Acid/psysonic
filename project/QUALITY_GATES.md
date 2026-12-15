# Psysonic engineering quality and verification gates

**Purpose:** precise evaluation criteria for a high-quality owner-approved change. These extend, but must never weaken or contradict, the current [upstream contributing guide](https://github.com/Psysonic/psysonic/blob/main/CONTRIBUTING.md), [frontend tests guidance](https://github.com/Psysonic/psysonic/blob/main/src/test/README.md) and [upstream CI](https://github.com/Psysonic/psysonic/tree/main/.github/workflows). Verify the live versions every time.

## What a great result requires (check against the actual change)

1. **Scope / reviewability:** one coherent user problem, owner-approved behavior, explicit inclusions/exclusions, safe rollback, minimal unrelated diffs.
2. **Correctness / regression:** positive/negative cases, malformed/missing data, paginated search, mixed-server and large-library behavior; preserve canonical Navidrome tags, backwards compatibility and per-device queue isolation.
3. **Architecture / maintainability:** obey React feature-folder layering, dependency-cruiser guard, no new cycles, localized strings (English baseline), Rust/TypeScript Tauri command/event/payload contracts, additive API changes where possible. No undocumented settings or SQLite migration breakage.
4. **End-user quality of life:** stable album/track sorting and navigation, no lost scroll/selection, accessible interactions and keyboard usage, clear error/failure behavior, consistent themes, no jank or unnecessary data churn. Prefer evolutionary UX; describe the user-visible before/after flow.
5. **Measured performance:** classify the runtime benchmark; for required benchmarks compare same machine/library/scenario/profile and same cold/warm run count on **base SHA** vs **candidate SHA**. Include query plans/lock behavior where SQLite paths change, and show variance rather than claiming every small delta is real.
6. **Tests / CI:** run applicable checks locally, report exact results and gaps, use latest-head CI for actual PR readiness; don't transfer green status from an old SHA or a different operating system.
7. **Independent adversarial review:** significant checkpoints get a **read-only** Claude Code review through the owner's PowerShell CLI workflow, pinned to exact SHA with security, UX, performance, negative cases, findings and decisions. Any code change after review requires assessing/repeating exact-head review.
8. **Documentation / handoff:** describe functionality, API/settings/migration consequences, manual reproduction, benchmark evidence, open risks and next action; update the project hub truthfully.
9. **Owner gates:** obtain owner approval for significant choices, work expansion, PR creation, merge/release or destructive/privileged effects; passing tests does not provide any of those authorizations.

**Past example to emulate:** [#1712 mood-state reconciliation](https://github.com/Psysonic/psysonic/pull/1712) combined semantic correctness (native/canonical fallback across sparse tags), regression tests, SQLite consistency, and perf-minded implementation changes. For Explorer, the analogous evidence includes AND/OR truth tables, pagination and track/album parity, playlist actions, cache invalidation, large-library SQL plans, UI scroll/session behavior, and stable runtime benchmarks.

## Additional upstream rules to check on every PR candidate

Verified against upstream main `4236e4e4` (2026-12-15); re-read upstream [CONTRIBUTING](https://github.com/Psysonic/psysonic/blob/main/CONTRIBUTING.md) each time.

- **Commit messages:** a short, human-readable summary of what changed and why. **No references to assistants, IDEs, tools or how the message was produced**, in commit messages, PR titles or PR descriptions. Check every commit on a branch before the owner submits it; history that fails this needs the owner's decision to rewrite.
- **License / NOTICE:** new code must stay GPLv3-compatible. Opening a PR also agrees that the contribution is covered by the additional app-distribution permission in upstream `NOTICE.md`. This is the owner's decision when the owner opens a PR; the assistant never opens one.
- **Toolchain:** building needs Rust 1.98 or newer (`rust-version` in `src-tauri/Cargo.toml`) and Node as required by upstream `package.json`.
- **Targets:** PRs target `main` only. `next` and `release` are maintainer-driven promotion branches.
- **Hot-path coverage gates are required in CI.** Frontend: `npm run test:coverage` then `bash scripts/check-frontend-hot-path-coverage.sh` (files listed in `.github/frontend-hot-path-files.txt`). Rust: `cargo llvm-cov` as in `rust-tests.yml`, then `bash scripts/check-hot-path-coverage.sh` (`.github/hot-path-files.txt`). On Windows, an equivalent PowerShell check against `coverage/coverage-summary.json` is acceptable local evidence, but say that the Bash script was not run.
- **PR description:** what changed, who will notice, how to verify manually, Tauri boundary changes (or an explicit statement that there are none), persisted-settings impact, and the single `Runtime benchmark:` line.
- **`ci-ok`** in `ci-main.yml` is the merge gate; check the job list on the exact head.

## Applicability-driven local checks

**Frontend from repository root** (after setup; consult current package.json and CONTRIBUTING):

~~~powershell
npm run prebuild:release-notes
npx tsc --noEmit
npm run lint
npm run dep:check
npm test
npm run test:coverage
npm run build
~~~

Use npm ci for reproducibility as needed; upstream CI has its own defined commands. prebuild generates settingsSearchIndex and release metadata; do not misdiagnose a missing generated module as a feature regression without checking generation first. Other frontend checks such as npm run check:css-imports and npm run dep:check:barrels are embedded in current npm test. Check test/coverage and bundling workflows when relevant.

**Rust / Tauri** from src-tauri (and relevant local build setup):

~~~powershell
cargo test --workspace --all-targets
cargo clippy --workspace --all-targets -- -D warnings
~~~

For changes touching both layers, run both sets and update Tauri mocks/TS callers. CI is path-filtered; upstream ci-ok aggregates the required jobs. Check the real workflow and **exact head**, not an assumed static set. A Windows WSL/bash absence during Flatpak shell validation is an environment problem to document and verify on Linux CI, **not** a waiver of the test.

**Manual smoke, targeted by change:** connect to test server(s), use large and small collections, browse/search/filter/sort, navigate back/forward retaining scroll/selection, exercise keyboard/context menu, playlist updates, re-login/resync, library/server capability absence, cold/warm load and unexpected network failure. Explicitly run independent queue startup-order regression if playback synchronization is affected.

## Runtime benchmarking rule (taken from upstream guidance)

**Authoritative text:** the "Runtime benchmarks" section of upstream [CONTRIBUTING](https://github.com/Psysonic/psysonic/blob/main/CONTRIBUTING.md#runtime-benchmarks). If this summary and upstream differ, upstream wins and this section should be corrected. Upstream's PR minimum is `--runs 2` (one first visit, one warm visit) with the same machine, library, scenario, profile and run count for base and head; on Linux a running `npm run tauri:dev` can be driven through the debug binary instead of the `cargo run` form below.

Every intended upstream PR says exactly one of: **Runtime benchmark: required**, **Runtime benchmark: smoke**, or **Runtime benchmark: not applicable — reason**. For Explorer/query/navigation changes the correct default is **required**. Minimum upstream run count is 2 (first/warm); for Explorer experiments the owner has previously discussed 5 realistic runs and 2/5/10-tag OR/AND Albums/Tracks scenarios. Do not claim those scenarios are finished until exact outputs are captured.

Upstream Windows/macOS dev recipe: close the desktop application; start only the frontend development server in one terminal and run the CLI from another:

~~~powershell
npm run dev
~~~

~~~powershell
cargo run --manifest-path src-tauri/Cargo.toml --bin psysonic -- benchmark run --scenario all-pages --runs 5 --profile realistic --json
~~~

Confirm the CLI and scenario exist on the **chosen commit**. The upstream minimum example is core-pages, 2 runs; choose all-pages when broad Explorer routes or neighboring areas are affected. Capture separate base/head JSON and use matching controls; maintain a local copy of detailed library-dependent results and summarize sanitized values in a PR. Do not commit server addresses, track identifiers, personal library names or private benchmark data.

An isolated **read-only disposable-DB diagnostic probe** (Slice 0B) helps identify hotspots; it is **not a substitute** for a genuine user-facing base-vs-head runtime benchmark.

## Mandatory reviewer and PR-ready report

The report must contain: **goal and approved spec; exact repo/base/head SHAs; changed paths; UI and API contract impacts; test commands/results and missing checks; measured before/after performance or reason N/A; independent review SHA/verdict/findings/dispositions; user smoke results; compatibility risks; rollback; open owner decisions**.

If anything relevant remains unverified, mark the state **NOT READY / pending** rather than silently lowering criteria. For governance/doc-only updates, source-link validation, branch isolation, link checks and owner policy ratification replace code/test/benchmark gates.
