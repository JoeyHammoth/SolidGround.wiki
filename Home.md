<p align="center">
  <img src="https://raw.githubusercontent.com/JoeyHammoth/SolidGround/main/docs/assets/social-preview.png" width="640" alt="Solid Ground: know what's solid before you upgrade">
</p>

# Solid Ground wiki

**Know what's solid before you upgrade.** This wiki is the community
notice-board for Solid Ground, an open, evidence-based tracker of which npm
packages work with **SolidJS 2**, on which version, and how we know.

The live tracker and the versioned documentation are canonical; this wiki links
to them rather than repeating them.

- **Live tracker (canonical):** https://joeyhammoth.github.io/SolidGround/
- **Repository:** https://github.com/JoeyHammoth/SolidGround
- **JSON API:** https://joeyhammoth.github.io/SolidGround/api/v1/index.json
- **Contribution guide:** https://github.com/JoeyHammoth/SolidGround/blob/main/CONTRIBUTING.md
- **Issues:** https://github.com/JoeyHammoth/SolidGround/issues
- **Discussions:** https://github.com/JoeyHammoth/SolidGround/discussions

> Community project. Not affiliated with or endorsed by the SolidJS team.

## Start here

| I want to… | Read |
|---|---|
| Understand a status | [Methodology](Methodology) |
| Check my own app | [Getting started](Getting-Started#check-your-app) |
| Add a package | [Adding a package](Adding-a-Package) |
| Correct a status | [Adding a package](Adding-a-Package#correcting-a-status) |
| Find a package to help with | [Needs help](https://joeyhammoth.github.io/SolidGround/needs-help/) |
| See today's coverage and freshness | [Health](https://joeyhammoth.github.io/SolidGround/health/) |
| Contribute code | [Contributing](Contributing) |
| Understand the pipeline | [Pipeline and data](Pipeline-and-Data) |
| Show a badge in my README | [Getting started](Getting-Started#badges) |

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
| ➖ Agnostic | Does not depend on Solid APIs. |
| ❓ Unknown | Not enough evidence, with the reason stated. |

Every status carries its evidence (`D S B T A U`), the exact Solid version
tested, and the last check time. A stale *verified* result is downgraded to
*declared* rather than left green.

## Coverage today

Coverage moves as packages release, so the live numbers are always the ones on
the [tracker](https://joeyhammoth.github.io/SolidGround/) and in
[`meta.json`](https://joeyhammoth.github.io/SolidGround/api/v1/meta.json). The
[health page](https://joeyhammoth.github.io/SolidGround/health/) states the
dataset's age, the Solid versions tested and the current publish-gate streak.

Discovery is not exhaustive; a package that peers on `solid-js` can still be
missing. Requests are welcome.
