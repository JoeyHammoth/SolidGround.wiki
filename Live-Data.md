# Live data and API

Everything on the tracker is generated as static files at build time. There is
no request-time backend, no cookies and no analytics. The deployed
[`meta.json`](https://joeyhammoth.github.io/SolidGround/api/v1/meta.json) carries
the generated time and counts, and the
[health page](https://joeyhammoth.github.io/SolidGround/health/) carries the
freshness, control-gate and deployed-API state.

## Live links

| Page | What it shows |
|---|---|
| [Tracker](https://joeyhammoth.github.io/SolidGround/) | Overview, counts, blockers and package directory |
| [Health](https://joeyhammoth.github.io/SolidGround/health/) | Data age, publish-gate streak, control history and deployed-API check |
| [Changes](https://joeyhammoth.github.io/SolidGround/changes/) | Recent new-package, status, version and dataset events |
| [Atom feed](https://joeyhammoth.github.io/SolidGround/feed.xml) | The same events as a feed |
| [Needs help](https://joeyhammoth.github.io/SolidGround/needs-help/) | Blocked and in-progress packages ordered by weekly downloads |
| [Check my app](https://joeyhammoth.github.io/SolidGround/check/) | Local browser parser for manifests and lockfiles |
| [JSON API index](https://joeyhammoth.github.io/SolidGround/api/v1/index.json) | One compact row per tracked package |

## How data stays live

```mermaid
flowchart LR
  sentinel["Sentinel (hourly)"] --> collect["Collect"]
  collect --> data["data branch"]
  verify["Verify smoke + controls"] --> data
  canary["Canary (daily)"] --> data
  liveapi["Live API check (daily)"] --> data
  data --> deploy["Deploy site"]
  deploy --> pages["Site, JSON API, badges"]
```

- **Sentinel** checks for Solid releases and upstream changes hourly and
  dispatches collection when needed.
- **Collect** runs on a daily schedule as well, fetches npm and GitHub facts,
  applies the rules and publishes a commit to the `data` branch.
- **Verify** runs the nightly sandboxed smoke matrix and appends control results
  to the durable control log.
- **Canary** runs the same matrix against `solid-js@next`; it is advisory and
  never changes a status.
- **Live API check** validates every deployed JSON endpoint and records the
  result on `data`.
- **Deploy** builds the site from `data` and publishes it to GitHub Pages.

The detailed pipeline is on the [Pipeline and data](Pipeline-and-Data) page.

## JSON API

The full endpoint table and schema links are in the
[README](https://github.com/JoeyHammoth/SolidGround#json-api). Key files:

| Endpoint | What it answers |
|---|---|
| [`/api/v1/index.json`](https://joeyhammoth.github.io/SolidGround/api/v1/index.json) | Compact status rows for all tracked packages |
| [`/api/v1/packages/<name>.json`](https://joeyhammoth.github.io/SolidGround/api/v1/packages/solid-js.json) | Full record for one package; scoped names use `__` |
| [`/api/v1/meta.json`](https://joeyhammoth.github.io/SolidGround/api/v1/meta.json) | Counts, generated time, Solid versions, rules and tool versions |
| [`/api/v1/solid.json`](https://joeyhammoth.github.io/SolidGround/api/v1/solid.json) | Solid dist-tags and surface hashes |
| [`/api/v1/events.json`](https://joeyhammoth.github.io/SolidGround/api/v1/events.json) | Recent change events |
| [`/api/v1/gate.json`](https://joeyhammoth.github.io/SolidGround/api/v1/gate.json) | Publish-gate streak, required days and readiness |
| [`/api/v1/controls.json`](https://joeyhammoth.github.io/SolidGround/api/v1/controls.json) | Control-day history with grouped failure reasons |
| [`/api/v1/validation.json`](https://joeyhammoth.github.io/SolidGround/api/v1/validation.json) | Deploy-recorded schema validation |
| [`/api/v1/canary.json`](https://joeyhammoth.github.io/SolidGround/api/v1/canary.json) | Advisory `next` channel cells |
| [`/api/v1/api-check.json`](https://joeyhammoth.github.io/SolidGround/api/v1/api-check.json) | Recorded deployed-API check and fixture verdict |

Always read `meta.json.generatedAt` before trusting a status. A record past its
freshness window is stale and the site shows it as such.

## Freshness

| Evidence or fact | Window |
|---|---|
| npm metadata | 48 hours |
| Static scan | 7 days |
| Sandboxed smoke | 21 days |
| Maintainer attestation | 90 days |

A stale `verified` result is downgraded to `declared`. After 72 hours without a
successful pipeline run, the site shows a banner. A failed fetch keeps the last
good value and marks the record stale; it never deletes or downgrades a record
on its own.

## Badges

Maintainers can embed a badge that always reflects the current record. See
[Getting started](Getting-Started#badges) for the snippet and the `__` rule for
scoped package names. Badges carry the status as text, so colour is never the
only signal.
