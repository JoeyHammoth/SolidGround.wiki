# Adding a package

How a package gets tracked, and how to correct a status with evidence.
Canonical reference: [`CONTRIBUTING.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/CONTRIBUTING.md).

Inclusion is curated, not automatic. A package is in scope when it depends or
peers on `solid-js` or `@solidjs/*`, and either meets the download threshold, is
part of a curated family, or was requested with a use case.

## Fast path: an issue

Open the [Add a package](https://github.com/JoeyHammoth/SolidGround/issues/new?template=add-package.yml)
form with:

- the npm name and repository URL;
- a category;
- an optional family (for example `solid-primitives`);
- why it should be tracked.

A maintainer reviews the request. If you want to do the work, say so and the
issue can be assigned to you.

## PR path: add a registry entry

Create `registry/packages/<name>.yml`:

```yaml
name: "@scope/package"
category: ui-components   # see registry/categories.yml
tracked: true
family: null
aliases: []
supersededBy: null
alternatives: []
notes: Short, neutral context. No marketing.
attestations: []
```

Then run the checks:

```bash
pnpm validate registry fixtures
pnpm dataset --out data --no-downloads   # confirm the collector can read it
```

Commit, push and open a PR. CI validates the YAML against
[`registry-entry.schema.json`](https://github.com/JoeyHammoth/SolidGround/blob/main/packages/schema/schemas/registry-entry.schema.json).
No status is ever committed by hand — the engine derives it.

## Correcting a status

Use the [Correct a package status](https://github.com/JoeyHammoth/SolidGround/issues/new?template=correct-status.yml)
form. Include **links**, not screenshots:

- the release or dist-tag that supports Solid 2;
- a CI run showing the package testing against Solid 2;
- an upstream PR, branch or issue.

Maintainers of the package get priority. A maintainer claim with evidence can be
recorded as an attestation:

```yaml
attestations:
  - claim: ready
    version: "2.0.0"
    evidence: https://github.com/example/lib/actions/runs/123456789
    attestedBy: github:example-maintainer
    expires: 2027-02-24
```

Attestations expire after 90 days by default. The evidence must be an
`https://` link on `github.com`, `gist.github.com`, `raw.githubusercontent.com`,
`npmjs.com` or `www.npmjs.com`, naming a specific run, pull request, release or
package; `attestedBy` must be a public `github:` or `npm:` handle, and `expires`
must be a real calendar date. `pnpm validate registry` enforces those rules, and
CI probes the links: a missing page fails, while a host that refuses an
anonymous probe only warns. For a cited GitHub Actions run, `pnpm evidence:runs`
asks the API whether the run exists, belongs to the repository named in the link
and concluded successfully; use it when the run is the main evidence. If the
claim contradicts the scan or smoke evidence, the package page shows
**disputed** and explains why.

## Renames and supersession

For a package that moved, record it instead of deleting the entry:

```yaml
supersededBy: "@solidjs/vite-plugin"
notes: Renamed for the Solid 2 line. Kept for 1.x users.
```

The old entry stays visible so people following an old dependency understand what
happened. Deprecation messages that say "moved to" are flagged for human review,
never auto-applied.

## What we will not add

- Packages that do not depend on Solid APIs (unless there is a clear reason to
  show them as `agnostic`).
- Unpublished, private or unlicensed packages.
- Entries with no verifiable source.
