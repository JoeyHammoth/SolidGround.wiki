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

Not implemented yet, tracked as issues:

- Static scanner against the live Solid 2 export surface.
- Hourly Solid sentinel and watchdog.
- Sandboxed import/build/types verification.
- Events feed and Atom output.

## Data layout

```text
data/
├─ index.json             # compact rows for the table, CLI and search
├─ meta.json              # counts, versions, freshness, anomaly state
├─ solid.json             # dist-tags and surface hashes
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
versions; the full per-fact envelope lands with the scanner.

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
- Roll back a bad dataset: revert the offending commit on `data`; the push
  triggers a redeploy.
- Force a single-package refresh: `workflow_dispatch` with `packages: ["name"]`
  (once the pipeline workflows ship).
