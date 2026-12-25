# CLI reference

Requires Node.js 22 or later. After installing the package, run commands with `npx shopify-upgrade-guard`.

## Scan options

| Option | Behaviour |
| --- | --- |
| `--target YYYY-MM` | Shopify API version to evaluate. Defaults to the latest stable version in the bundled data. |
| `--path DIR` | Repository directory to scan. Defaults to the current directory. |
| `--format human \| json \| sarif` | Output format. Defaults to `human`. |
| `--fail-on never \| error \| warning \| info` | Failure threshold. Defaults to `never`; `warning` fails on warnings and errors, `error` on errors, and `info` on any finding. |
| `--base-ref REF` | Compare findings with a Git base reference available in the local repository. |
| `--fail-on-new` | Apply the failure threshold only to findings introduced since the Git base. Requires a successful comparison. |
| `--exclude GLOB` | Exclude a repository-relative path pattern. Can be repeated. |

## Examples

Scan a repository and enforce a warning threshold:

```sh
npx shopify-upgrade-guard scan --target 2026-10 --fail-on warning
```

Write machine-readable output:

```sh
npx shopify-upgrade-guard scan --target 2026-10 --format json
npx shopify-upgrade-guard scan --target 2026-10 --format sarif > upgradeguard.sarif
```

Fail only when the scan introduces a finding compared with a fetched base branch:

```sh
npx shopify-upgrade-guard scan --target 2026-10 --base-ref origin/main --fail-on warning --fail-on-new
```

The base reference must exist locally. The command returns an error if it cannot complete the comparison; it does not treat every finding as pre-existing.

## Baselines

`baseline create` writes the current findings to `.upgradeguard-baseline.json` in the scan root. It replaces that file if it already exists, so review the generated diff before committing it. `baseline check` loads the baseline and applies `--fail-on` only to findings that are not recorded there:

```sh
npx shopify-upgrade-guard baseline create --target 2026-10
npx shopify-upgrade-guard baseline check --target 2026-10 --fail-on warning
```

`--fail-on-new` refers to findings introduced by the Git comparison, not findings absent from a baseline. For Git-based new-finding checks, provide `--base-ref` as well.

## Other commands

- `rules` lists the bundled rules and their evidence links.
- `versions` lists bundled Shopify version support metadata.
- `explain RULE-ID` prints a rule's evidence and migration guidance.

The CLI exits with status `0` when the selected policy passes, `1` when its threshold is exceeded, and `2` for invalid arguments, configuration, scan errors or an unavailable Git comparison.
