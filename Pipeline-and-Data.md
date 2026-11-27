# Pipeline and data

## What exists in v0.1

```text
registry/*.yml + rules/*.yml
        │
        ▼
collector (npm packuments, downloads)  ──►  pure engine  ──►  fixtures/dataset
                                                               │
                                        Astro site + /api/v1 ◄─┘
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
  unreadable. A collect that changes the dataset dispatches a redeploy.

Partially implemented, tracked in
[#4](https://github.com/JoeyHammoth/SolidGround/issues/4):

- Sandboxed import/build/types verification, phase 0. `verify.yml` plans a batch
  from the published edition (three packages plus both controls), runs one cell
  per job with Harden-Runner in `audit` mode, and `smoke:report` validates every
  artifact. Two control fixtures run in every batch; if the known-bad control
  imports, the batch is discarded and nothing is written. There is deliberately
  no publish job yet, so a run can be read but cannot change a record. A pass
  stamps `smokeAt` on the record, so verification ages out with the policy's
  `smokeDays` window even when Solid stands still.
  Plan: [`docs/design/smoke-verification-matrix.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/docs/design/smoke-verification-matrix.md).

## Data layout

```text
data/
├─ index.json             # compact rows for the table, CLI and search
├─ meta.json              # counts, versions, freshness, anomaly state
├─ solid.json             # dist-tags and surface hashes
├─ events.ndjson          # one change per line, oldest data compacted
└─ packages/
   ├─ @kobalte__core.json # scoped names use "__"
   └─ ...
```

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
- Egress is restricted with Harden-Runner (audit first, then block).
- The publish job is the only writer, and only to the `data` branch.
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
- Force a single-package refresh: `workflow_dispatch` with `packages: ["name"]`
  (once the pipeline workflows ship).
