# GitHub Action

The Action runs on Node.js 24 and uses the bundled `dist/index.js`; it does not install npm dependencies. Pin checkout and Upgrade Guard to reviewed immutable commit SHAs.

## Inputs and failure policy

| Input | Default | Behaviour |
| --- | --- | --- |
| `target` | Latest stable bundled version | Shopify API version to evaluate. |
| `fail-on` | `never` | `never`, `error`, `warning` or `info`; warning fails on warnings and errors, error on errors, and info on any finding. |
| `fail-on-new` | `false` | Apply the threshold only to findings introduced by the Git comparison. |
| `base-ref` | Pull request base when new-only mode is enabled | Git base reference used for classification. |
| `path` | `.` | Repository path to scan. |

For new-only checks, fetch complete Git history. On pull requests the Action uses `origin/<base-branch>` when `base-ref` is omitted. For other events, set `base-ref` to a reference that has been fetched locally. If the comparison is unavailable or the reference is invalid, the Action reports an error instead of treating all findings as pre-existing.

This pull-request example applies the warning threshold only to introduced findings:

```yaml
name: Shopify migration review
on: [pull_request]

permissions:
  contents: read

jobs:
  upgrade-guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0
          persist-credentials: false
      - uses: RexCode-Digital/shopify-upgrade-guard@64b68f183e4172248462b0ffd0cb06a3d640695d # v0.5.0
        with:
          target: 2026-10
          fail-on: warning
          fail-on-new: 'true'
```

Without `fail-on-new: 'true'`, `fail-on` applies to all active findings. Supplying `base-ref` still produces comparison and lifecycle output, but does not change the threshold policy.

## Outputs

The Action writes `outcome`, `finding-count`, `new-finding-count`, `resolved-finding-count`, `error-count`, `current-versions` and `result-json`. It also adds findings to the workflow log and writes a summary when GitHub provides a step summary.
