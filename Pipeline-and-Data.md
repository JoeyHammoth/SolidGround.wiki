# Pipeline and data

How evidence moves from npm and GitHub to the dataset the site publishes.
Canonical reference: [`docs/ARCHITECTURE.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/docs/ARCHITECTURE.md).

## How the pipeline fits together

```mermaid
flowchart LR
  registry["Registry and rules"] --> collector["Collector: npm packuments and downloads"]
  collector --> engine["Pure engine"]
  engine --> dataset["fixtures/dataset"]
  dataset --> site["Astro site and /api/v1"]
```

Implemented:

- **Registry and rules** — curated scope, categories, families, versioned policy.
- **Collector** — full packuments with ETag support, retained-version selection,
  repository normalisation, provenance-friendly records.
- **Engine** — seven statuses, six evidence levels, deterministic reasons.
- **Dataset** — `index.json`, `meta.json`, `solid.json`, `packages/*.json`.
- **Site and API** — static Astro output, JSON endpoints, badge JSON.
- **Scanner** — parses published tarballs against the generated Solid 2 export
  surface, covers ESM, shipped JSX and CJS builds. Accuracy is measured, not
  asserted: 25 pinned packages, 320/320 agreement with an independent detector
  (METHODOLOGY §5, reproduce with `pnpm eval:scanner`).
- **Sentinel, collect and watchdog** — the hourly sentinel dispatches collection
  when a Solid dist-tag, release or migration page changes; `collect.yml` scans
  and publishes to `data`; `watchdog.yml` opens a `pipeline-stale` issue when
  `meta.json` is older than 72 hours and closes it again when a fresh collect
  lands (runbook: `docs/runbooks/watchdog.md`).
- **Rules drift** — `rules-drift.yml` rebuilds the Solid 2 export surface from
  the published packages daily and compares it with `rules/solid2-surface.json`.
  A moved version or export set opens one `rules: …` issue naming the added and
  removed names. Rules are never rewritten automatically: a maintainer updates
  the hints, regenerates the surface and commits it, and the issue closes when
  the comparison matches again (runbook: `docs/runbooks/rules-drift.md`).
- **Canary** — `canary.yml` runs daily (05:40 UTC) against the `solid-js@next`
  tag only, with no controls, and writes `smoke/canary.json` on `data`.
  `/api/v1/canary.json` publishes the latest cell per package, `/health/` shows
  the pass count and channel age, and each package page shows its own cell under
  "Next channel". It is advisory: it never changes a status or withdraws
  `verified`. A channel or cell older than 48 hours is marked stale, because the
  channel keeps the previous result when a batch loses an artifact; an old cell
  must not read as a pass. A `next` tag that is not newer than stable plans no
  cells, so npm leaving `2.0.0-rc.23` on `next` beside `2.0.5` cannot publish
  old prerelease failures as news; the first dispatch planned zero cells for
  that reason (runbook: `docs/runbooks/canary.md`).
- **Needs help** — `/needs-help/` lists the blocked and in-progress packages by
  weekly downloads, with the reason, upstream work, attestation state and a
  migration-guide link, so a contributor can pick the highest-impact package.
  The order is blast radius, not a quality ranking.
- **Change events** — each collect diffs every record against the edition already
  published on `data`, and `meta.json` against the previous edition, then appends
  to `events.ndjson`: a new package, a status change, a Solid 2 version change,
  an override that crossed its expiry, a Solid stable or `next` release, a rules
  version change, or an anomaly hold appearing, changing or clearing. Every line
  is validated against `change-event.schema.json`, so a malformed event fails the
  run that produced it instead of vanishing from the feed. Events older than
  twelve months are compacted into one `summary` per month. They are published as
  `/changes/` (filters by transition and category), `/feed.xml` (Atom) and
  `/api/v1/events.json`.
- **Deploy from live data** — `deploy.yml` checks out `data` and builds from it,
  falling back to `fixtures/dataset` with a warning when the branch is
  unreadable. A collect that changes the dataset dispatches a redeploy. The
  daily `Fixture drift` workflow compares that fixture with the `data` edition
  and keeps one issue open while statuses, `verified` flags or counts differ.

Sandboxed import/build/types verification
([#4](https://github.com/JoeyHammoth/SolidGround/issues/4)):

- `verify.yml` plans a batch from the published edition (three packages plus the
  controls), runs one cell per job with Harden-Runner in `block` mode, and
  `smoke:report` validates every artifact. Three control fixtures run in every
  batch, including one with no root export that must pass through its subpath;
  if any control answers wrongly, the batch is discarded and no record changes.
  The block-mode allowlist is exercised by `harden-egress-trial.yml` against a
  full install/build/types cell before either workflow changes. A plan is capped
  at 256 cells, and both dispatch forms accept an optional `shard`
  (`<index>/<count>`) for parallel slices.

  The write path exists but is manual: dispatch `Verify` with `publish: true`
  and `smoke:publish` folds the batch into the records it names — `smoke`,
  `smokeAt`, `verified`, `confidence`, the matching index rows and
  `meta.lastSuccessfulVerify` — after re-checking the controls and refusing
  until the log holds fourteen clean days. A nightly run cannot publish, and a
  pass only adds evidence: a failed build withholds
  `verified` but never downgrades `status`. A pass stamps `smokeAt`, so
  verification ages out with the policy's `smokeDays` window even when Solid
  stands still.

  A package that exports no root entry is probed through its first real
  subpath instead: the runner expands a directory-shaped `exports` pattern
  against the installed package and records the specifier in the artifact's
  `target` field, and the folded record keeps it as `smokeTarget` so a package
  page can show what was actually imported. `@kobalte/core@2.0.0-alpha.5` passes
  through `@kobalte/core/accordion`; the root import fails on the alpha's
  packaging. Once a pass is published, the package page lists the import, build
  and types verdicts, when the cell finished, and the probed specifier; the home
  table's "Probed" column and the `smokeTarget` and `smokeAt` fields on
  `index.json` rows show the same thing without opening the package.

  Control verdicts are durable. `smoke:report` writes them even when it discards
  a batch, a `history` job appends them to `data/smoke/controls.jsonl` on every
  run, and `smoke:status` plus the home page and
  [/health/](https://joeyhammoth.github.io/SolidGround/health/) report the
  clean-day streak and how many days remain against the two-week gate. Every
  page header carries a `Smoke gate 0/14` badge linking to that trail, amber
  while waiting and green once the gate is met. Both the batch verdicts
  and the fourteen-day trail are written to the workflow run's step summary. The
  log keeps 180 days of raw verdicts; the history job then runs
  `smoke:compact`, which replaces older results with one summary per month, so
  the file stays bounded without forgetting which months were clean. Every line
  of the log is schema-validated, and the audit job runs `pnpm validate data` on
  each scheduled run so drift cannot sit between publishes.
  `smoke:publish` itself refuses under fourteen clean days, so the gate is in
  the write path rather than in a comment.
  Plan: [`docs/design/smoke-verification-matrix.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/docs/design/smoke-verification-matrix.md).
  Why each blocked package is blocked is generated from the dataset by
  `pnpm audit:blocked --data data` and checked for staleness by verify:
  [`docs/research/2026-11-blocked-packages.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/docs/research/2026-11-blocked-packages.md).
  The check runs in its own `audit` job: when the note drifts it opens or updates
  an issue titled `docs: the blocked-package audit is stale`, fails itself, and
  closes the issue once the note matches again. Keeping it out of `plan` means a
  stale document cannot stop the control runs the gate depends on.

## Data layout

| Path on `data` | Contents |
|---|---|
| `index.json` | Compact rows for the table, CLI and search; schema-validated |
| `meta.json` | Counts, versions, freshness and anomaly state; schema-validated |
| `solid.json` | Dist-tags and surface hashes; schema-validated |
| `events.ndjson` | One change per line, oldest compacted to monthly summaries |
| `smoke/controls.jsonl` | Control verdicts: 180 days raw, then monthly summaries |
| `packages/<name>.json` | Full record; scoped names use `__`, e.g. `@kobalte__core.json` |

Every record has `schemaVersion`, `checkedAt`, `tested` (Solid stable, next,
rules version, tool version) and links to npm, repository and the migration
guide. Breaking schema changes bump both `schemaVersion` and the API path
(`/api/v2/`), keeping `v1` live during a deprecation window.

## Provenance

Every fact can be traced to a source, a package version, a fetch time, a
fingerprint and a tool version. In v0.1 the record carries the tool and rules
versions; the full per-fact envelope is not in the record yet.

## Freshness

| Check | Window |
|---|---|
| Metadata | 48 hours |
| Static scan | 7 days |
| Smoke | 21 days |
| Attestation | 90 days |

Past its window, a `verified` record is downgraded to `declared`. After 72 hours
without a successful pipeline run, the site shows a banner. A failed fetch keeps
the last good value and marks the record stale; it never deletes or downgrades a
record on its own.

## Security model

- Static scanning **parses**, never executes.
- Smoke tests are one package per ephemeral runner, `permissions: contents: read`,
  no secrets, `--ignore-scripts`, hard timeouts, JSON-only artifacts.
- Egress is restricted with Harden-Runner in `block` mode; the allowlist is
  proven by an egress trial that runs a full cell with the same policy.
- Every external workflow action is pinned to a full commit SHA with a version
  comment, and `Workflow lint` runs actionlint when a workflow changes. A test
  rejects a tag pin: these jobs run with repository credentials, so a moved tag
  would be a supply-chain change.
- The CLI release decision is ADR 0007: `@solid-ground/cli`, owned by
  JoeyHammoth, first version 0.1.0. The package bundles to one `dist/index.js`
  with a dataset snapshot and no runtime dependencies; CI installs and runs the
  packed tarball. `0.1.0` is published on npm; `0.1.1` is staged and waits on
  maintainer 2FA. Publishing is manual-only, defaults to a dry run, runs from
  `main` in the protected `npm` environment, and Actions publishing still needs
  an `NPM_TOKEN` secret (#127).
- Only two jobs write to `data`: collect's publish job, and the verify
  matrix's publish (manual, no package code) and history (control log only)
  jobs. They share a concurrency group so a push cannot race another.
- Schema validation gates every stage boundary; an anomaly gate holds a run that
  would change more than 5% of statuses.

## Operational failure modes

| Failure | Behaviour |
|---|---|
| npm timeout or 429 | Backoff, keep last good facts, mark stale |
| GitHub rate limit | Stop at threshold, mark deferred, resume next run |
| Oversized or invalid tarball | `scan: skipped (reason)`, no `S` evidence |
| Sandbox crash | `smoke: error`, never `fail`; retry once |
| Control fixture misbehaves | Discard the batch as an infrastructure failure |
| Anomaly threshold tripped | Hold the commit, upload the diff, open an issue |
| Pipeline stops | Watchdog issue + site banner after 72 h |

## Runbooks

- Re-enable a disabled workflow: `gh workflow enable <workflow.yml>`
- Reproduce the scan accuracy measurement: `pnpm eval:scanner` (network access;
  exits non-zero while any disagreement lacks a hand verdict).
- Watchdog triage (disabled schedule vs failing collect):
  [`docs/runbooks/watchdog.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/docs/runbooks/watchdog.md)
- Roll back a bad dataset: revert the offending commit on `data`, then run
  `Deploy site` (`workflow_dispatch`). A push made outside `collect.yml` does
  not trigger a redeploy by itself.
- Inspect the smoke audit trail: `pnpm smoke:status --file data/smoke/controls.jsonl`.
- Compact it by hand (verify does this after every append):
  `pnpm smoke:compact --file data/smoke/controls.jsonl`; pass `--retention-days`
  or `--now` to test a different window.
- A red `blocked audit` job means the committed research note no longer matches
  the dataset: run `pnpm audit:blocked --data data`, review and commit the diff.
  The job syncs its issue through `pnpm audit:issue --stale|--clean` and closes
  it on the next green run; the create/comment/close branches are unit-tested.
  It goes red only when the stale state is new to that issue — created, or a
  changed comment — so a state the issue already records leaves the run green;
  the issue is the durable record, the red run marks news rather than existence.
- The home page and `/health/` count the clean days still needed before the
  publish gate opens; `pnpm smoke:gate --json` gives the same state to a monitor.
- `/health/` also reports build-time dataset consistency (records vs index vs
  meta, control days) and the deploy-recorded full schema result (timestamp,
  target and problem count). The deploy writes that summary from
  `pnpm validate --json` before building, outside the scanned tree so the
  summary never validates itself.
- `/api/v1/gate.json` publishes the same gate state (`streak`, `required`,
  `remaining`, `ready`, `lastRun`) for monitors, plus `fixture: { status,
  lastRun, checkedAt } | null` from the recorded API check, so a monitor can
  see that the count comes from a recording that may trail the deployed answer,
  and how old that recording is. The field is optional in the schema, so a
  payload built before it existed still validates, and `checkedAt` is optional
  inside it for the same reason. Only those three fields are published: the
  refresh outcome and the blocker issue stay in `api-check.json`, whose own
  schema `pnpm validate` checks, so a malformed record fails the deploy rather
  than rendering an unknown state.
  `/health/` links `gate.json` beside `meta.json` and `solid.json`. `/api/v1/controls.json` publishes the audit
  trail itself: the gate numbers plus one entry per UTC day with `runs`,
  `failures` and failures grouped by control id. `/api/v1/validation.json`
  publishes the recorded schema summary, returning `recorded: false` with null
  fields when a build has none; its `targets` are dataset labels (`data`), not
  runner checkout paths. Each response carries a `$schema` field pointing at its
  schema in `packages/schema/schemas/`, so a consumer can validate a payload
  without hard-coding the repository path. `pnpm check:live` fetches all seven
  endpoints from the deployed site and validates each body (network; exits
  non-zero on drift), and `fixtures/live/controls.json` is a recorded deployed
  answer that the offline suite validates. `pnpm smoke:fixture` regenerates it
  from the control log using the endpoint's own builder. A fixture one batch
  behind is the normal state between merges: `pnpm check:live` prints a `note`
  and the scheduled job keeps one pull request from `automation/api-fixture`
  current, because `main` takes changes only through a pull request. When the
  repository cannot grant Actions the permission to open that pull request, a
  `FIXTURE_REFRESH_TOKEN` secret (fine-grained, this repository, contents,
  pull requests and issues write) lets the step push and open it as its owner;
  without the secret it uses the workflow token. A blocked refresh comments on
  its `ci: …` issue once per fixture state rather than once per run, so a night
  with no change adds nothing. Only a
  larger lag, or a recorded day that no longer matches the deployed answer,
  prints a `warn`; `pnpm check:live --strict` fails on either, which is how a
  maintainer asks whether the recording is current. The scheduled job records
  the verdict and then goes red once the recording is more than one batch
  behind, so that state cannot sit unnoticed.
  `/health/` links `controls.json` beside the grouped failures. The separate
  `Live API` workflow (05:10 UTC) runs `pnpm check:live` and keeps two
  lifecycles, so a stale recording is its own red run rather than a matrix
  failure: drift in a published document owns `api: the deployed JSON no
  longer matches its schemas`, while a record older than the 26-hour window
  owns `api: the recorded deployed-API check is stale`. The second reddens the
  run only when its state is new to that issue, so a single late scheduled run
  does not fail the night, and neither title claims more than what failed. The check also compares `fixture.checkedAt` in
  `gate.json` with `checkedAt` in `api-check.json`: both are static files from
  one build, so a deploy that served them out of step fails instead of letting
  the gate's verdict look newer than the recorded check behind it.
  The header smoke badge carries the deployed API check, that check's age and
  the recorded fixture's lag — including a blocked refresh — in its tooltip, so
  a drift, or a recorder that went quiet, is visible from any page; the badge
  uses the same 26-hour window as `/health/` and `/llms.txt`, so the three
  cannot disagree. ADR 0006 records why `$schema` points at the
  raw schema files rather than the `solid-ground.dev` `$id` values. The refresh
  pull request and the two repository settings it needs are described in the
  [Verify runbook](https://github.com/JoeyHammoth/SolidGround/blob/main/docs/runbooks/verify.md).
  That workflow also writes `api-check.json` to the `data` branch and redeploys, and
  `/health/` reads it under **Deployed API**: pass or fail, when, how many
  endpoints answered and the problems behind a failure. A failed check is
  recorded there too, so the page cannot hide one behind the issue. The same
  file records the fixture verdict, so the page also says whether
  `fixtures/live/controls.json` is current, one batch behind or more than one
  batch behind, and a refresh the workflow token may not open owns a
  `ci: …` issue naming the Actions setting it needs. The record also says what
  that run did — current, opened, blocked or skipped — so the page links that
  issue by number when the refresh was blocked instead of promising a pull
  request, and `/llms.txt` follows the same wording. The number is reported by
  `pnpm run automation:issue --github-output` and stored as `fixture.issue`.
  `/health/` also shows the record's age and warns once it is older
  than 26 hours, and `pnpm check:live` fails the same window, so a recorder
  that stopped writing is visible from outside. `/llms.txt` names the check's
  time and age with the same warning, and `gate.json` publishes the timestamp,
  so a reader or monitor that never opens the page can notice. A test builds
  the site from a dataset whose recorded check is three days old and asserts
  the banner in the published HTML, not only the helper that decides it.
  `/api/v1/api-check.json`
  publishes that record itself under
  `api-check.schema.json` — outcome, endpoint count, problems, fixture verdict
  and blocker issue — and an edition with no recorded check publishes an `error` body, because the
  schema describes a check that happened. The recorded-answer test
  derives `streak` and `lastRun` from the recorded days instead of pinning
  them, so a refresh pull request can pass CI; the pinned values failed the
  suite on every refresh, which blocked the merge independently of the token.
- `/llms.txt` is generated at build rather than copied from `public/`, so its
  Publish gate section carries the current streak, remaining days, last control
  run and validation result, plus the recorded fixture's state and last run,
  and the recorded API check's time and age with a warning past 26 hours, so a
  reader can tell that the count comes from a recording that may trail
  `/api/v1/controls.json` and that the recorder itself may have stopped. `/health/` draws the last fourteen control days as
  a clean/failed timeline with a legend and per-cell date/state/run labels, plus
  a collapsible list of the individual control failures behind each failed day,
  grouped by control id, with the failure count on the cell itself.
  The footer links `llms.txt`, and a test fails when the README JSON API table
  and `site/src/pages/api/v1` disagree. The table links `gate.schema.json` and
  `validation.schema.json`, tests validate the generated bodies against them
  (including a gate with no runs and a grouped control day), and
  `pnpm smoke:status` uses the same grouped failure rendering as the page.
  `smoke:status --json` emits that grouped report for monitors, and `llms.txt`
  links all three schemas. `smoke:status --strict` exits non-zero when the
  newest control day is not clean, and tests pin both exit codes, so the
  command can gate CI rather than only print.
- Promote the matrix past phase 0: once the gate is met, dispatch `Verify` with
  `publish: true`; the same input is the roll-forward every night after that.
  `pnpm smoke:gate --file data/smoke/controls.jsonl` prints the count locally.
  The audit job runs it with `--notify`, which opens one reminder issue naming
  the dispatch; the publish job closes that issue with `--close` after the
  first batch is committed.
- Force a single-package refresh: `workflow_dispatch` with `packages: ["name"]`
  (once the pipeline workflows ship).
