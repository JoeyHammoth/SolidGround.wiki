# Changelog and live feeds

This page is the wiki entry point for changes. The dataset's live change feed is
generated on every collect and published by the tracker, so it always describes
the edition that is actually deployed.

<p align="center">
  <a href="https://joeyhammoth.github.io/SolidGround/api/v1/meta.json"><img alt="Last collect time (live)" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fjoeyhammoth.github.io%2FSolidGround%2Fapi%2Fv1%2Fmeta.json&query=%24.generatedAt&label=last%20collect&style=flat-square&labelColor=070b16&color=818cf8"></a>
  <a href="https://www.npmjs.com/package/@solid-ground/cli"><img alt="Latest CLI version" src="https://img.shields.io/npm/v/@solid-ground/cli?style=flat-square&labelColor=070b16&label=cli"></a>
</p>

## Live change feeds

| Feed | Best for | Link |
|---|---|---|
| Changes page | Reading and filtering recent events by transition and category | https://joeyhammoth.github.io/SolidGround/changes/ |
| Atom feed | Subscribing in a feed reader | https://joeyhammoth.github.io/SolidGround/feed.xml |
| `events.json` | Building on the data or alerting | https://joeyhammoth.github.io/SolidGround/api/v1/events.json |
| Health | Freshness, publish gate, controls and deployed API check | https://joeyhammoth.github.io/SolidGround/health/ |
| `meta.json` | Counts, versions and generated time | https://joeyhammoth.github.io/SolidGround/api/v1/meta.json |

```mermaid
flowchart LR
  collect["Collect"] --> diff["Diff with published edition"]
  diff --> events["Append events.ndjson"]
  events --> changes["Changes page"]
  events --> atom["Atom feed"]
  events --> json["events.json"]
```

## What the live feed includes

- A new tracked package.
- A status change.
- A Solid 2 version change.
- An override that crossed its expiry.
- A new Solid stable or `next` release.
- A rules version change.
- An anomaly hold appearing, changing or clearing.

Events older than twelve months are compacted into one monthly `summary` event.
Every line is validated against `change-event.schema.json`, so a malformed event
fails the run that produced it instead of vanishing from the feed.

## Project releases and code changelog

- **Canonical code changelog:** [`CHANGELOG.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/CHANGELOG.md)
- **GitHub releases:** https://github.com/JoeyHammoth/SolidGround/releases
- **CLI package on npm:** https://www.npmjs.com/package/@solid-ground/cli
- **CLI release runbook:** [`docs/runbooks/release-cli.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/docs/runbooks/release-cli.md)

As of 2026-12-18, `@solid-ground/cli@0.1.0` is published. Version `0.1.1` is
staged and waits for maintainer 2FA approval; Actions publishing also waits on
the `NPM_TOKEN` secret. See
[issue #127](https://github.com/JoeyHammoth/SolidGround/issues/127) for the
current release state.

## Follow along

Subscribe to the [Atom feed](https://joeyhammoth.github.io/SolidGround/feed.xml)
for dataset changes, and watch the [repository releases](https://github.com/JoeyHammoth/SolidGround/releases)
or the [project changelog](https://github.com/JoeyHammoth/SolidGround/blob/main/CHANGELOG.md)
for code and workflow changes.
