# Getting started

## Check your app

Use the published CLI:

```bash
npx @solid-ground/cli check package.json
```

The package is `@solid-ground/cli` on
[npm](https://www.npmjs.com/package/@solid-ground/cli). The unscoped name
`solid-ground` is taken by an unrelated package, so **do not** run
`npx solid-ground`.

The checker also accepts `package-lock.json`, `pnpm-lock.yaml` and `yarn.lock`.
It reads them without installing anything.

Output:

- **Ready** dependencies, with the first version known to support Solid 2.
- **Blocking** dependencies: `blocked`, `in-progress`, `prerelease` or `unknown`.
- **Not tracked** Solid packages, with a link to request them.

The command exits non-zero when blockers exist, so it can gate CI.

Prefer a browser? The [Check my app](https://joeyhammoth.github.io/SolidGround/check/)
page parses the same files locally with the same parser. Nothing is uploaded.

### Run the checker from a clone

```bash
git clone https://github.com/JoeyHammoth/SolidGround.git
cd SolidGround
corepack enable
pnpm install --frozen-lockfile --ignore-scripts
pnpm check:app /path/to/your/package.json
```

## Read a package page

A package page answers four questions in order:

1. **What is the status?** With its evidence level and a plain-language verdict.
2. **Why?** The engine's reasons, each linked to evidence.
3. **Which versions matter?** A version-line table with declared `solid-js`
   ranges, stability and channel.
4. **What can I do?** Use a version, try a prerelease, watch the upstream issue,
   or contribute.

## Badges

Maintainers can embed a badge that always reflects the current record:

```markdown
[![Solid 2](https://img.shields.io/endpoint?url=https://joeyhammoth.github.io/SolidGround/badges/YOUR_PACKAGE.json)](https://joeyhammoth.github.io/SolidGround/packages/YOUR_PACKAGE/)
```

Scoped package names use `__` in URLs and badge paths, for example
`@kobalte/core` → `@kobalte__core.json`.

The badge message is the status in text, so colour is never the only signal.
Badges are optional: a maintainer can decline without affecting their entry.

## Use the JSON API

Everything the site shows is available as static JSON. The key files are:

| File | Contents |
|---|---|
| `/api/v1/index.json` | Compact rows: name, status, confidence, Solid 2 version, category, downloads bucket, checked time |
| `/api/v1/packages/<name>.json` | Full record with lines, reasons, upstream signals and attestations |
| `/api/v1/meta.json` | Counts, generated time, Solid versions tested, rules and tool versions, anomaly state |
| `/api/v1/solid.json` | Solid dist-tags and surface hashes |
| `/api/v1/events.json` | Recent new-package, status, version and dataset events |

The full endpoint list, live links and freshness rules are on the
[Live data and API](Live-Data) page. Always check `meta.json.generatedAt` before
trusting a status. A record past its freshness window is stale and the site
shows it as such.

## Run the project locally

```bash
pnpm install --frozen-lockfile --ignore-scripts
pnpm test          # offline unit tests
pnpm typecheck
pnpm dataset --out data   # live npm collection
DATA_DIR=./data pnpm site:dev
pnpm site:build
```

`site:dev` falls back to the committed golden dataset in `fixtures/dataset` when
no `data/` directory exists.
