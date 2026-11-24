# FAQ

### Is this an official SolidJS project?

No. It is a community project, not affiliated with or endorsed by the SolidJS
team. "SolidJS" is used descriptively to distinguish the framework from the
unrelated Solid decentralised-web project.

### Why not just read `peerDependencies`?

Because ranges lie. A package can accept `solid-js >=1.7` by accident and still
import `mergeProps` or `solid-js/web`, which Solid 2 removed. The tracker labels
metadata-only evidence as **declared** and prefers parsed code and sandbox
results.

### Why is my package "blocked" when the peer range includes Solid 2?

A permissive range plus shipped code that imports removed APIs is still blocked.
Open the package page: the reason names the imports found. If the scan is wrong,
file a correction with evidence.

### What does "verified" mean?

A `ready` verdict backed by a passing build/import smoke test against the tested
Solid version, inside its freshness window. Static analysis alone never produces
"verified".

### How often is data refreshed?

The target cadence is: metadata every 6 hours, scans daily and on new versions,
smoke weekly and on any Solid release, sentinel hourly. v0.1 ships the collector
and dataset; the scheduled pipeline stages are tracked as issues. Every record
shows its actual `checkedAt`, and stale records are marked.

### Can I use the dataset?

Yes. Data, registry and docs are **CC BY 4.0**; code is **MIT**. Attribute Solid
Ground and link the licence. See
[`LICENSE-DATA`](https://github.com/JoeyHammoth/SolidGround/blob/main/LICENSE-DATA).

### Can I embed a badge?

Yes, and it is optional. See [Getting started](Getting-Started#badges). The badge
states the status in text so colour is not the only signal.

### How do I get my package added?

Use the [Add a package](https://github.com/JoeyHammoth/SolidGround/issues/new?template=add-package.yml)
form, or open a PR with a registry entry. See [Adding a package](Adding-a-Package).

### A package is missing. Is the dataset complete?

No. Discovery is not exhaustive. Coverage is stated everywhere counts are shown,
and requests are welcome. Do not assume absence means "not ready".

### Why is SolidStart marked against Solid 1?

SolidStart v2 targets Solid **1** even after Solid 2 shipped. A framework's own
major version and the Solid version it supports are different things; the
version-line table shows the mapping so the two are not confused.

### Do you collect my data?

No. No cookies, no analytics, no fingerprinting. The browser checker parses your
file locally and uploads nothing. Maintainer emails are never collected; public
GitHub handles appear only on public attestations.

### How do I report a security issue?

Privately, via the Security tab's "Report a vulnerability" button. Do not open a
public issue. See
[`SECURITY.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/SECURITY.md).

### Can I help?

Yes — corrections with evidence are the most valuable contribution, followed by
issues labelled `good first issue`. See [Contributing](Contributing).
