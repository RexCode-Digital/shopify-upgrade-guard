# Getting started

Requires Node.js 22 or later.

## Install

Add Upgrade Guard to your development dependencies:

```sh
npm install --save-dev shopify-upgrade-guard
```

## Run a scan

Start with an explicit Shopify API target and inspect the findings without enforcing a threshold:

```sh
npx shopify-upgrade-guard scan --target 2026-10 --fail-on never
```

For automation, select JSON or SARIF output:

```sh
npx shopify-upgrade-guard scan --target 2026-10 --format json
npx shopify-upgrade-guard scan --target 2026-10 --format sarif > upgradeguard.sarif
```

## Introduce a baseline

If the repository already has findings, create a baseline, review the generated file and commit it with the project:

```sh
npx shopify-upgrade-guard baseline create --target 2026-10
npx shopify-upgrade-guard baseline check --target 2026-10 --fail-on warning
```

Creating a baseline writes `.upgradeguard-baseline.json` at the repository root. Review the file before committing it; creating it again replaces its contents. The check applies the selected threshold to findings that are not in the baseline.

See the [CLI reference](cli.md), [configuration guide](configuration.md) and [GitHub Action guide](github-action.md) for options and CI usage.
