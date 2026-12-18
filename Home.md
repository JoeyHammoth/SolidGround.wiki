<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JoeyHammoth/SolidGround/main/.github/assets/banner-dark.svg">
    <img alt="Solid Ground banner: a reactive signal graph with a SolidJS 2 core and evidence nodes above layered ground, with the tagline Know what's solid before you upgrade." src="https://raw.githubusercontent.com/JoeyHammoth/SolidGround/main/.github/assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@solid-ground/cli" title="View @solid-ground/cli on the npm registry">
    <img src="https://raw.githubusercontent.com/JoeyHammoth/SolidGround/main/.github/assets/npm.svg" alt="npm: @solid-ground/cli" width="44" height="44">
  </a>
</p>

# Solid Ground wiki

**Know what's solid before you upgrade.** Solid Ground is an open,
evidence-based tracker of which npm packages work with **SolidJS 2**, on which
version, and how we know.

The live tracker and the versioned documentation are canonical. This wiki is
the community notice-board: quick orientation, live data links, changes,
roadmap and ways to take part.

- **Live tracker:** https://joeyhammoth.github.io/SolidGround/
- **Live changes:** https://joeyhammoth.github.io/SolidGround/changes/
- **Health and freshness:** https://joeyhammoth.github.io/SolidGround/health/
- **JSON API:** https://joeyhammoth.github.io/SolidGround/api/v1/index.json
- **npm package:** https://www.npmjs.com/package/@solid-ground/cli
- **Repository:** https://github.com/JoeyHammoth/SolidGround
- **Contribution guide:** https://github.com/JoeyHammoth/SolidGround/blob/main/CONTRIBUTING.md
- **Issues:** https://github.com/JoeyHammoth/SolidGround/issues
- **Discussions:** https://github.com/JoeyHammoth/SolidGround/discussions

<p align="center">
  <a href="https://joeyhammoth.github.io/SolidGround/api/v1/meta.json"><img alt="Tracked packages (live)" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fjoeyhammoth.github.io%2FSolidGround%2Fapi%2Fv1%2Fmeta.json&query=%24.counts.total&label=tracked&style=flat-square&labelColor=070b16&color=2dd4bf"></a>
  <a href="https://joeyhammoth.github.io/SolidGround/api/v1/meta.json"><img alt="Ready packages (live)" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fjoeyhammoth.github.io%2FSolidGround%2Fapi%2Fv1%2Fmeta.json&query=%24.counts.ready&label=ready&style=flat-square&labelColor=070b16&color=2dd4bf"></a>
  <a href="https://joeyhammoth.github.io/SolidGround/health/"><img alt="Last collect time (live)" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fjoeyhammoth.github.io%2FSolidGround%2Fapi%2Fv1%2Fmeta.json&query=%24.generatedAt&label=last%20collect&style=flat-square&labelColor=070b16&color=818cf8"></a>
</p>

> Community project. Not affiliated with or endorsed by the SolidJS team.

## Start here

| I want to… | Read |
|---|---|
| Understand a status | [Methodology](Methodology) |
| Check my own app | [Getting started](Getting-Started#check-your-app) |
| Add a package | [Adding a package](Adding-a-Package) |
| Correct a status | [Adding a package](Adding-a-Package#correcting-a-status) |
| See what changed | [Changelog and live feeds](Changelog) |
| Track milestones and open work | [Roadmap](Roadmap) |
| Use the JSON API or live data | [Live data and API](Live-Data) |
| Find a package to help with | [Needs help](https://joeyhammoth.github.io/SolidGround/needs-help/) |
| See coverage and freshness | [Health](https://joeyhammoth.github.io/SolidGround/health/) |
| Understand the pipeline | [Pipeline and data](Pipeline-and-Data) |
| Contribute code | [Contributing](Contributing) |
| Show a badge in my README | [Getting started](Getting-Started#badges) |

## How Solid Ground works

```mermaid
flowchart LR
  sources["npm + GitHub + rules"] --> collect["Collect"]
  collect --> scan["Scan, never execute"]
  scan --> publish["Publish dated dataset"]
  scan -->|after the control gate| smoke["Sandboxed smoke"]
  smoke -->|folded evidence| publish
  publish --> outputs["Site, JSON API, badges"]
```

- **Facts are separate from judgements.** Rules can change and every status is
  recomputed without re-fetching.
- **Code is parsed, never executed** during scanning. Smoke tests run in
  ephemeral jobs with no secrets and an egress allowlist.
- **Git is the audit trail.** Every published data change is a commit.
- **Failures reduce freshness, not truth.** A failed fetch keeps the last good
  record and marks it stale.

Read the canonical [methodology](https://github.com/JoeyHammoth/SolidGround/blob/main/docs/METHODOLOGY.md)
and [architecture](https://github.com/JoeyHammoth/SolidGround/blob/main/docs/ARCHITECTURE.md)
for the exact rules and pipeline.

## The one-paragraph version

Solid 2 is a breaking release: async moved into the reactive graph, rendering
moved to `@solidjs/web`, stores moved into `solid-js`, and many 1.x APIs were
removed. Every dependency needs its own Solid 2 release. Solid Ground collects
npm metadata, parses published code against the real Solid 2 export surface, and
imports and builds packages in a sandbox once the control gate allows. The result
is a dated, evidence-labelled status with public reasons, published as static
JSON under a CC BY 4.0 licence.

## Status vocabulary

| Status | Meaning |
|---|---|
| ✅ Ready | A stable release admits Solid 2 and the evidence policy is met. |
| 🧪 Prerelease | Only an alpha, beta, rc or `next` line supports Solid 2. |
| 🚧 In progress | No release yet, but upstream work is visible. |
| ⛔ Blocked | No support and no visible upstream work. |
| 🪦 Unmaintained | Deprecated, archived, or no release for 18 months. |
| ➖ Framework-agnostic | Does not depend on Solid APIs. |
| ❓ Unknown | Not enough evidence, with the reason stated. |

Every status carries its evidence (`D S B T A U`), the exact Solid version
tested, and the last check time. A stale *verified* result is downgraded to
*declared* rather than left green.

## Coverage today

The live badges above read the deployed `meta.json`. Coverage moves as packages
release, so the [tracker](https://joeyhammoth.github.io/SolidGround/),
[meta.json](https://joeyhammoth.github.io/SolidGround/api/v1/meta.json) and
[health page](https://joeyhammoth.github.io/SolidGround/health/) are always the
current answer.

A snapshot read on 2026-12-18: 128 tracked packages — 53 `ready`, 4
`prerelease`, 17 `blocked` and 54 `unmaintained` — checked against Solid `2.0.5`,
with the 14-day publish gate met.

Discovery is not exhaustive; a package that peers on `solid-js` can still be
missing. Requests are welcome.

## Ways to use Solid Ground

- **Browse the [tracker](https://joeyhammoth.github.io/SolidGround/)** to see
  statuses, evidence, package pages and the current blockers.
- **Check your app** with `npx @solid-ground/cli check package.json` or the
  browser checker at https://joeyhammoth.github.io/SolidGround/check/.
- **Use the [JSON API](https://joeyhammoth.github.io/SolidGround/api/v1/index.json)**
  or the static badges on package pages.
- **Follow changes live** on the [changes page](https://joeyhammoth.github.io/SolidGround/changes/),
  the [Atom feed](https://joeyhammoth.github.io/SolidGround/feed.xml), or the
  [changelog page](Changelog).
- **Help a blocked package** through the
  [needs-help list](https://joeyhammoth.github.io/SolidGround/needs-help/).
- **See where the project is going** on the [roadmap page](Roadmap).
