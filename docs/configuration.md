# Configuration

Place an optional `.upgradeguard.json` in the root directory being scanned. The supported properties are:

| Property | Type | Default | Behaviour |
| --- | --- | --- | --- |
| `targetVersion` | string | Latest stable version in the bundled data | Quarterly Shopify API version, such as `2026-10`. |
| `failOn` | string | `never` | One of `never`, `error`, `warning` or `info`. |
| `exclude` | string array | `[]` | Repository-relative glob patterns to skip. |
| `baseline` | string | `.upgradeguard-baseline.json` | Repository-relative baseline file used to classify findings. |

Example:

```json
{
  "targetVersion": "2026-10",
  "failOn": "warning",
  "exclude": ["fixtures/**"],
  "baseline": ".upgradeguard-baseline.json"
}
```

CLI options override the matching configuration values. For example, `--target 2027-01` overrides `targetVersion` for that run. The `--path` option selects the scan root and therefore the location of the configuration file.

The `baseline` property selects the file read during scans and baseline checks. `baseline create` writes `.upgradeguard-baseline.json` at the scan root; review that file before committing it. To use a different baseline path, place the generated file at that path and set `baseline` accordingly.

Malformed JSON, unsupported version or policy values, absolute paths, and traversal patterns fail the scan rather than being silently ignored.
