# Methodology

How a status is decided, in one page. The normative document is
[`docs/METHODOLOGY.md`](https://github.com/JoeyHammoth/SolidGround/blob/main/docs/METHODOLOGY.md).
This page is a summary.

## Principles

1. **Neutral and rule-based.** Anyone can reproduce a status from published rules.
2. **Evidence over declarations.** Peer ranges are weak evidence and are labelled as such.
3. **Say "unverified", not "broken".** Wording matters to volunteer maintainers.
4. **Right of reply.** Maintainers can correct their own entry with evidence, quickly.
5. **Failures reduce freshness, never truth.** Keep the last good record and mark it stale.
6. **Git is the audit trail.** Every data change is a commit.

## Evidence levels

| Level | What it means | Freshness |
|---|---|---|
| `D` Declared | npm peer/dependency range admits Solid 2 | 48 h |
| `S` Static | Published code parsed against the real Solid 2 exports | 7 days |
| `B` Build/import | Installs, imports and builds with Solid 2 in a sandbox | 21 days |
| `T` Types | A TypeScript consumer snippet compiles | 21 days |
| `A` Attested | A named maintainer claims support with public evidence | 90 days |
| `U` Upstream CI | The library's own CI tests Solid 2 | 90 days |

`ready` requires at least `D + S` (or a passing `B` when a scan cannot run).
**Verified** is reserved for a `ready` verdict with a passing build/import check
inside its freshness window. Everything else is *declared*, *analysed* or
*attested*.

## Decision logic

```mermaid
flowchart TD
  start["Package record"] --> agnosticQ{"Depends on Solid APIs?"}
  agnosticQ -->|no| agnostic["Framework-agnostic"]
  agnosticQ -->|yes| stableQ{"Highest stable line admits Solid 2 and is clean?"}
  stableQ -->|yes| ready["Ready"]
  stableQ -->|no| prereleaseQ{"Highest prerelease line admits Solid 2?"}
  prereleaseQ -->|yes| prerelease["Prerelease"]
  prereleaseQ -->|no| upstreamQ{"Visible upstream Solid 2 work?"}
  upstreamQ -->|yes| inprogress["In progress"]
  upstreamQ -->|no| staleQ{"Deprecated, archived, or no release for 18 months?"}
  staleQ -->|yes| unmaintained["Unmaintained"]
  staleQ -->|no| blockedQ{"Line caps Solid 1, or code imports removed APIs?"}
  blockedQ -->|yes| blocked["Blocked"]
  blockedQ -->|no| unknown["Unknown"]
```

Open ranges (`*`, `>=1.7`) technically admit Solid 2 but count only as `D`. If
the shipped code imports a removed API, the verdict is **blocked** with the reason
"peer range accepts Solid 2 but the code imports removed APIs".

Attestations that contradict the scan or smoke evidence are shown as
**disputed**, never silently accepted. Overrides are visible, need public
evidence, expire within 90 days and need a second maintainer's approval.

## What is deliberately not shown

- No quality rankings or "best library" lists. Downloads are context only.
- No maintainer emails, names or activity metrics.
- No claim without a source and a date.
- No raw logs or package-supplied HTML; every package string is escaped.
- No analytics, cookies or personalised views.

## Known limits

- Static analysis cannot see runtime semantics (batching, effect timing, async holds).
- Dead code and optional dual-support imports can cause false positives.
- Discovery is not exhaustive, and non-GitHub hosts have weaker upstream signals.
