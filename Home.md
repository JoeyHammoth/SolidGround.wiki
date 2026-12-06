<p align="center">
  <img src="assets/hero-blocks.png" width="240" alt="Translucent blocks stacked into a stable structure">
</p>

# Solid Ground wiki

**Know what's solid before you upgrade.** Solid Ground tracks which npm packages
work with **SolidJS 2**, on which version, and what the evidence is.

- **Live tracker:** https://joeyhammoth.github.io/SolidGround/
- **Repository:** https://github.com/JoeyHammoth/SolidGround
- **JSON API:** https://joeyhammoth.github.io/SolidGround/api/v1/index.json
- **Issues:** https://github.com/JoeyHammoth/SolidGround/issues
- **Discussions:** https://github.com/JoeyHammoth/SolidGround/discussions

> Community project. Not affiliated with or endorsed by the SolidJS team.

## Start here

| I want to… | Read |
|---|---|
| Understand a status | [Methodology](Methodology) |
| Check my own app | [Getting started](Getting-Started#check-your-app) |
| Add a package | [Adding a package](Adding-a-Package) |
| Correct a status | [Correcting a status](Adding-a-Package#correcting-a-status) |
| Find a package to help with | [Needs help](https://joeyhammoth.github.io/SolidGround/needs-help/) |
| Contribute code | [Contributing](Contributing) |
| Understand the pipeline | [Pipeline and data](Pipeline-and-Data) |
| Show a badge in my README | [Badges](Getting-Started#badges) |

## The one-paragraph version

Solid 2 is a breaking release: async moved into the reactive graph, rendering
moved to `@solidjs/web`, stores moved into `solid-js`, and many 1.x APIs were
removed. Every dependency needs its own Solid 2 release. Solid Ground collects
npm metadata, parses published code against the real Solid 2 export surface, and
— once the verification stage ships — imports and builds packages in a sandbox.
The result is a dated, evidence-labelled status with public reasons, published as
static JSON under a CC BY 4.0 licence.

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

The initial golden dataset tracks **14 packages** against Solid **2.0.3**:
7 ready, 2 prerelease and 5 blocked. Discovery is not exhaustive; requests are
welcome.
