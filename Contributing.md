# Contributing

Where to start, how work is claimed, and what a reviewable contribution looks
like. Canonical reference: [`CONTRIBUTING.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/CONTRIBUTING.md).

Start with
[`CONTRIBUTING.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/CONTRIBUTING.md),
then pick a
[good first issue](https://github.com/JoeyHammoth/SolidGround/labels/good%20first%20issue).

## Claiming an issue

Advertised issues are left unassigned on purpose. Comment on the issue to claim
it; a maintainer assigns it within two business days. Open a pull request within
seven days, or say in the issue that you need longer. After seven silent days the
issue is unassigned again and returns to the pool.

## Setup

```bash
git clone https://github.com/JoeyHammoth/SolidGround.git
cd SolidGround
corepack enable
pnpm install --frozen-lockfile --ignore-scripts
pnpm typecheck
pnpm test
```

Everything runs offline. The live collector is a deliberate, separate command.

## What CI runs

```bash
pnpm typecheck
pnpm test
pnpm validate registry fixtures
pnpm site:build
```

Plus CodeQL and dependency review.

## Where things live

| Want to change | Path |
|---|---|
| A package's category, family, aliases | `registry/packages/*.yml` |
| How a status is decided | `packages/engine/`, `rules/status-policy.yml` |
| Replacement hints | `rules/removed-apis.yml` |
| Discovery queries | `rules/discovery.yml` |
| Schemas and shared types | `packages/schema/` |
| npm collection | `packages/collector/` |
| Site and API output | `site/` |
| Methodology text | `docs/METHODOLOGY.md` |

## Rules of the road

- **Evidence, not opinion.** Data changes need links.
- **Small PRs.** One concern per PR.
- **Methodology changes** need an issue that states the effect on existing
  records, a before/after fixture run, and a maintainer who did not author the
  change.
- **Sign off** your commits with `git commit -s` (DCO, no CLA).
- **Conventional Commits** for messages.
- **AI-assisted work** is allowed; you are responsible for every line.
- Never commit secrets, tokens, package source or generated binaries.

## Review expectations

We aim to acknowledge issues and PRs within **5 business days**. Data corrections
are prioritised over features. If we are slow, a polite ping is welcome.
