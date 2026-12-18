# Roadmap

The canonical stable summary is [`docs/ROADMAP.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/docs/ROADMAP.md).
This page mirrors the milestones with live links. Statuses describe what is on
`main`, not what is planned.

For current public numbers, use [`meta.json`](https://joeyhammoth.github.io/SolidGround/api/v1/meta.json),
the [health page](https://joeyhammoth.github.io/SolidGround/health/) and the
[live changelog](Changelog).

## Milestones

```mermaid
flowchart TD
  M0["M0 Foundations"] --> M1["M1 Collector + engine"]
  M1 --> M2["M2 Site MVP"]
  M2 --> M3["M3 Scan + badges + sentinel"]
  M3 --> M4["M4 Smoke + canary"]
  M4 --> M5["M5 Check my app + CLI"]
  M5 --> M6["M6 Community + push"]
  M5 --> M8["M8 Full ecosystem coverage"]
  M6 --> M7["M7 Sustain"]
```

| Milestone | Current status | Scope and next step |
|---|---|---|
| **M0 Foundations** | Done | Governance, licences, CI, security settings and spikes. |
| **M1 Collector + engine** | Done (v0.1) | Registry schema, npm collector, provenance, pure engine and dataset. |
| **M2 Site MVP** | Live | Astro dashboard, package pages, methodology, JSON API and Pages deploy; axe checks run in CI. |
| **M3 Static scan + badges + sentinel** | Live | Export-surface builder, tarball scanner, Shields endpoints and hourly sentinel; 320/320 on the pinned corpus. |
| **M4 Smoke verification + canary** | Live | Sandboxed import/build/types matrix, `next` canary, stale downgrades; controls gate writes, canary stays empty until `next` is newer than stable. |
| **M5 Check my app + CLI** | Published | Lockfile parsers, browser checker and `@solid-ground/cli@0.1.0`; `0.1.1` is staged and Actions publishing needs `NPM_TOKEN` ([#127](https://github.com/JoeyHammoth/SolidGround/issues/127)). |
| **M6 Community + push model** | In progress | Attestation flow and reusable Solid 2 workflow are shipped; waiting on maintainer attestations and corrections. |
| **M7 Sustain** | Owner action | Quarterly rules review, dependency hygiene and succession; second maintainer onboarding is [#10](https://github.com/JoeyHammoth/SolidGround/issues/10). |
| **M8 Full ecosystem coverage** | In progress | 156 ecosystem projects catalogued, 128 packages tracked, weekly catalog sync proposing reviewed updates; continue scaling collect, API and smoke. |

## Live snapshot (2026-12-18)

- **Published edition:** 128 tracked packages — 53 `ready`, 4 `prerelease`, 17
  `blocked` and 54 `unmaintained` — checked against Solid `2.0.5` (stable) with
  `2.0.0-rc.23` on `next`.
- **Publish gate:** 21 clean control days recorded against the 14-day
  requirement; the gate is met. A fixture one batch behind is normal between
  nightly checks; the [health page](https://joeyhammoth.github.io/SolidGround/health/)
  and [`api-check.json`](https://joeyhammoth.github.io/SolidGround/api/v1/api-check.json)
  show the current state.
- **CLI:** `@solid-ground/cli@0.1.0` is on npm; `0.1.1` is staged and waits on
  maintainer 2FA approval.
- **Open owner work:** [#10](https://github.com/JoeyHammoth/SolidGround/issues/10)
  second maintainer and conduct contact, [#11](https://github.com/JoeyHammoth/SolidGround/issues/11)
  60-day scheduled-workflow test, and
  [#127](https://github.com/JoeyHammoth/SolidGround/issues/127) CLI release
  token and approval.

These are dated snapshot values. The live links carry the current answer.

## How to follow progress

- **Health:** https://joeyhammoth.github.io/SolidGround/health/
- **Changes:** https://joeyhammoth.github.io/SolidGround/changes/
- **Issues:** https://github.com/JoeyHammoth/SolidGround/issues
- **Discussions:** https://github.com/JoeyHammoth/SolidGround/discussions
