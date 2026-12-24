# managed-permissions-drift-catalog

Daily drift catalog for AWS managed policies, Azure built-in roles, GCP predefined roles, GitHub fine-grained PAT permissions, and GitHub Actions token/settings schemas.

## Latest drift

- Refreshed: December 24, 2026 · [daily report](docs/daily/2026-12-24.md)

## Platform overview

| Platform | Last 7 days | Last 30 days | Main recent driver |
| --- | --- | --- | --- |
| AWS | `+319` net · `+3` objects · `~22` objects · `+450` atoms · `-3` atoms · 6 active days | `+1,663` net · `+30` objects · `~100` objects · `+1,842` atoms · `-7` atoms · 16 active days | AWS managed policies (7d, last changed [December 24, 2026](data/diffs/2026-12-24/aws-managed-policies.json)) |
| Azure | `+22` net · `+4` objects · `+22` atoms · 1 active day | `+22` net · `+4` objects · `+22` atoms · 1 active day | Azure built-in roles (7d, last changed [December 23, 2026](data/diffs/2026-12-23/azure-built-in-roles.json)) |
| GCP | No movement | `+1,299` net · `+7` objects · `~231` objects · `+1,622` atoms · `-323` atoms · 3 active days | GCP predefined roles (30d, last changed [December 17, 2026](data/diffs/2026-12-17/gcp-predefined-roles.json)) |
| GitHub | No movement | `~9` objects · 5 active days | GitHub fine-grained PAT permissions (30d, last changed [December 17, 2026](data/diffs/2026-12-17/github-fgpat-permissions.json)) |

## Dataset overview

| Dataset | Inventory | Last changed | Last 7 days | Last 30 days | Files |
| --- | ---: | --- | --- | --- | --- |
| AWS managed policies | `1,672` | [December 24, 2026](data/diffs/2026-12-24/aws-managed-policies.json) | `+319` net · `+3` objects · `~22` objects · `+450` atoms · `-3` atoms · 6 active days | `+1,663` net · `+30` objects · `~100` objects · `+1,842` atoms · `-7` atoms · 16 active days | [snapshot](data/latest/aws-managed-policies.json) · [diff](data/diffs/2026-12-24/aws-managed-policies.json) · [reverse index](data/reverse-index/aws-managed-policies.json) |
| Azure built-in roles | `511` | [December 23, 2026](data/diffs/2026-12-23/azure-built-in-roles.json) | `+22` net · `+4` objects · `+22` atoms · 1 active day | `+22` net · `+4` objects · `+22` atoms · 1 active day | [snapshot](data/latest/azure-built-in-roles.json) · [diff](data/diffs/2026-12-24/azure-built-in-roles.json) · [reverse index](data/reverse-index/azure-built-in-roles.json) |
| GCP predefined roles | `2,429` | [December 17, 2026](data/diffs/2026-12-17/gcp-predefined-roles.json) | No movement | `+1,299` net · `+7` objects · `~231` objects · `+1,622` atoms · `-323` atoms · 3 active days | [snapshot](data/latest/gcp-predefined-roles.json) · [diff](data/diffs/2026-12-24/gcp-predefined-roles.json) · [reverse index](data/reverse-index/gcp-predefined-roles.json) |
| GitHub Actions default workflow settings | `6` | No movement | No movement | No movement | [snapshot](data/latest/github-actions-default-workflow-settings.json) · [diff](data/diffs/2026-12-24/github-actions-default-workflow-settings.json) · [reverse index](data/reverse-index/github-actions-default-workflow-settings.json) |
| GitHub fine-grained PAT permissions | `78` | [December 17, 2026](data/diffs/2026-12-17/github-fgpat-permissions.json) | No movement | `~9` objects · 5 active days | [snapshot](data/latest/github-fgpat-permissions.json) · [diff](data/diffs/2026-12-24/github-fgpat-permissions.json) · [reverse index](data/reverse-index/github-fgpat-permissions.json) |
| GitHub GITHUB_TOKEN permissions | `17` | No movement | No movement | No movement | [snapshot](data/latest/github-token-permissions.json) · [diff](data/diffs/2026-12-24/github-token-permissions.json) · [reverse index](data/reverse-index/github-token-permissions.json) |

## Latest dataset movement

### AWS managed policies

- Inventory: `1,672` objects.
- Last 7 days: `+319` net · `+3` objects · `~22` objects · `+450` atoms · `-3` atoms · 6 active days.
- Last 30 days: `+1,663` net · `+30` objects · `~100` objects · `+1,842` atoms · `-7` atoms · 16 active days.
- Recent highlights: December 24, 2026: +1 objects, ~6 changed, +74 atoms (`AWSContinuumIntegrationsServiceRolePolicy` (+8 atoms), `AWSCompromisedKeyQuarantine` (+16)); December 23, 2026: ~3 changed, +286 atoms (`AWSSupportServiceRolePolicy` (+279)); December 21, 2026: ~1 changed, +6 atoms (`AIDevOpsOperatorAppAccessPolicy` (+6)).
- Files: [snapshot](data/latest/aws-managed-policies.json) · [diff](data/diffs/2026-12-24/aws-managed-policies.json) · [reverse index](data/reverse-index/aws-managed-policies.json)

### Azure built-in roles

- Inventory: `511` objects.
- Last 7 days: `+22` net · `+4` objects · `+22` atoms · 1 active day.
- Last 30 days: `+22` net · `+4` objects · `+22` atoms · 1 active day.
- Recent highlights: December 23, 2026: +4 objects, +22 atoms (`Azure Kubernetes Fleet Manager ABAC Custom Resources Writer` (+7 atoms)).
- Files: [snapshot](data/latest/azure-built-in-roles.json) · [diff](data/diffs/2026-12-24/azure-built-in-roles.json) · [reverse index](data/reverse-index/azure-built-in-roles.json)

### GCP predefined roles

- Inventory: `2,429` objects.
- Last 7 days: No movement.
- Last 30 days: `+1,299` net · `+7` objects · `~231` objects · `+1,622` atoms · `-323` atoms · 3 active days.
- Recent highlights: December 17, 2026: +7 objects, ~189 changed, +1,324 atoms, -315 atoms (`Fault Testing Service Agent` (+135 atoms), `DLP Organization Data Profiles Driver` (+49, -12)); December 10, 2026: ~4 changed (`DLP Administrator` (metadata only)); December 1, 2026: ~38 changed, +298 atoms, -8 atoms (`Backup and DR Admin` (+51)).
- Files: [snapshot](data/latest/gcp-predefined-roles.json) · [diff](data/diffs/2026-12-24/gcp-predefined-roles.json) · [reverse index](data/reverse-index/gcp-predefined-roles.json)

### GitHub fine-grained PAT permissions

- Inventory: `78` objects.
- Last 7 days: No movement.
- Last 30 days: `~9` objects · 5 active days.
- Recent highlights: December 17, 2026: ~1 changed (`Contents` (+3)); December 15, 2026: ~3 changed (`Pull requests` (+5)); December 14, 2026: ~1 changed (`Administration` (+2, -2)).
- Files: [snapshot](data/latest/github-fgpat-permissions.json) · [diff](data/diffs/2026-12-24/github-fgpat-permissions.json) · [reverse index](data/reverse-index/github-fgpat-permissions.json)

### GitHub GITHUB_TOKEN permissions

- Inventory: `17` objects.
- Last 7 days: No movement.
- Last 30 days: No movement.
- Files: [snapshot](data/latest/github-token-permissions.json) · [diff](data/diffs/2026-12-24/github-token-permissions.json) · [reverse index](data/reverse-index/github-token-permissions.json)

### GitHub Actions default workflow settings

- Inventory: `6` objects.
- Last 7 days: No movement.
- Last 30 days: No movement.
- Files: [snapshot](data/latest/github-actions-default-workflow-settings.json) · [diff](data/diffs/2026-12-24/github-actions-default-workflow-settings.json) · [reverse index](data/reverse-index/github-actions-default-workflow-settings.json)
