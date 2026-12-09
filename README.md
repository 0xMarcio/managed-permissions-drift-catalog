# managed-permissions-drift-catalog

Daily drift catalog for AWS managed policies, Azure built-in roles, GCP predefined roles, GitHub fine-grained PAT permissions, and GitHub Actions token/settings schemas.

## Latest drift

- Refreshed: December 9, 2026 · [daily report](docs/daily/2026-12-09.md)

## Platform overview

| Platform | Last 7 days | Last 30 days | Main recent driver |
| --- | --- | --- | --- |
| AWS | `+350` net · `+15` objects · `~33` objects · `+350` atoms · 3 active days | `+6,191` net · `+48` objects · `~167` objects · `+6,360` atoms · `-89` atoms · 19 active days | AWS managed policies (7d, last changed [December 9, 2026](data/diffs/2026-12-09/aws-managed-policies.json)) |
| Azure | No movement | `+34` net · `+1` object · `+34` atoms · 1 active day | Azure built-in roles (30d, last changed [November 19, 2026](data/diffs/2026-11-19/azure-built-in-roles.json)) |
| GCP | No movement | `+977` net · `+11` objects · `~119` objects · `+1,035` atoms · `-58` atoms · 3 active days | GCP predefined roles (30d, last changed [December 1, 2026](data/diffs/2026-12-01/gcp-predefined-roles.json)) |
| GitHub | `~2` objects · 1 active day | `+6` net · `+2` objects · `~5` objects · `+4` atoms · 4 active days | GitHub fine-grained PAT permissions (7d, last changed [December 9, 2026](data/diffs/2026-12-09/github-fgpat-permissions.json)) |

## Dataset overview

| Dataset | Inventory | Last changed | Last 7 days | Last 30 days | Files |
| --- | ---: | --- | --- | --- | --- |
| AWS managed policies | `1,666` | [December 9, 2026](data/diffs/2026-12-09/aws-managed-policies.json) | `+350` net · `+15` objects · `~33` objects · `+350` atoms · 3 active days | `+6,191` net · `+48` objects · `~167` objects · `+6,360` atoms · `-89` atoms · 19 active days | [snapshot](data/latest/aws-managed-policies.json) · [diff](data/diffs/2026-12-09/aws-managed-policies.json) · [reverse index](data/reverse-index/aws-managed-policies.json) |
| Azure built-in roles | `507` | [November 19, 2026](data/diffs/2026-11-19/azure-built-in-roles.json) | No movement | `+34` net · `+1` object · `+34` atoms · 1 active day | [snapshot](data/latest/azure-built-in-roles.json) · [diff](data/diffs/2026-12-09/azure-built-in-roles.json) · [reverse index](data/reverse-index/azure-built-in-roles.json) |
| GCP predefined roles | `2,422` | [December 1, 2026](data/diffs/2026-12-01/gcp-predefined-roles.json) | No movement | `+977` net · `+11` objects · `~119` objects · `+1,035` atoms · `-58` atoms · 3 active days | [snapshot](data/latest/gcp-predefined-roles.json) · [diff](data/diffs/2026-12-09/gcp-predefined-roles.json) · [reverse index](data/reverse-index/gcp-predefined-roles.json) |
| GitHub Actions default workflow settings | `6` | No movement | No movement | No movement | [snapshot](data/latest/github-actions-default-workflow-settings.json) · [diff](data/diffs/2026-12-09/github-actions-default-workflow-settings.json) · [reverse index](data/reverse-index/github-actions-default-workflow-settings.json) |
| GitHub fine-grained PAT permissions | `78` | [December 9, 2026](data/diffs/2026-12-09/github-fgpat-permissions.json) | `~2` objects · 1 active day | `+6` net · `+2` objects · `~5` objects · `+4` atoms · 4 active days | [snapshot](data/latest/github-fgpat-permissions.json) · [diff](data/diffs/2026-12-09/github-fgpat-permissions.json) · [reverse index](data/reverse-index/github-fgpat-permissions.json) |
| GitHub GITHUB_TOKEN permissions | `17` | No movement | No movement | No movement | [snapshot](data/latest/github-token-permissions.json) · [diff](data/diffs/2026-12-09/github-token-permissions.json) · [reverse index](data/reverse-index/github-token-permissions.json) |

## Latest dataset movement

### AWS managed policies

- Inventory: `1,666` objects.
- Last 7 days: `+350` net · `+15` objects · `~33` objects · `+350` atoms · 3 active days.
- Last 30 days: `+6,191` net · `+48` objects · `~167` objects · `+6,360` atoms · `-89` atoms · 19 active days.
- Recent highlights: December 9, 2026: +2 objects, ~6 changed, +24 atoms (`AWSPaymentsManagerServiceRolePolicy` (+10 atoms), `AmazonRDSPreviewServiceRolePolicy` (+6)); December 6, 2026: ~4 changed, +4 atoms (`AWSIAMRoleManagerServiceRolePolicy` (+1)); December 4, 2026: +13 objects, ~23 changed, +322 atoms (`AmazonSageMakerAICoreAccess` (+86 atoms), `AWSBackupOperatorAccess` (+15)).
- Files: [snapshot](data/latest/aws-managed-policies.json) · [diff](data/diffs/2026-12-09/aws-managed-policies.json) · [reverse index](data/reverse-index/aws-managed-policies.json)

### Azure built-in roles

- Inventory: `507` objects.
- Last 7 days: No movement.
- Last 30 days: `+34` net · `+1` object · `+34` atoms · 1 active day.
- Recent highlights: November 19, 2026: +1 objects, +34 atoms (`Azure Arc Kubernetes Reader` (+34 atoms)).
- Files: [snapshot](data/latest/azure-built-in-roles.json) · [diff](data/diffs/2026-12-09/azure-built-in-roles.json) · [reverse index](data/reverse-index/azure-built-in-roles.json)

### GCP predefined roles

- Inventory: `2,422` objects.
- Last 7 days: No movement.
- Last 30 days: `+977` net · `+11` objects · `~119` objects · `+1,035` atoms · `-58` atoms · 3 active days.
- Recent highlights: December 1, 2026: ~38 changed, +298 atoms, -8 atoms (`Backup and DR Admin` (+51)); November 24, 2026: ~1 changed (`Data pipelines Invoker` (metadata only)); November 19, 2026: +11 objects, ~80 changed, +737 atoms, -50 atoms (`Firebase Telemetry Admin Admin Beta` (+18 atoms), `Assured Workloads Monitoring Service Agent` (+112)).
- Files: [snapshot](data/latest/gcp-predefined-roles.json) · [diff](data/diffs/2026-12-09/gcp-predefined-roles.json) · [reverse index](data/reverse-index/gcp-predefined-roles.json)

### GitHub fine-grained PAT permissions

- Inventory: `78` objects.
- Last 7 days: `~2` objects · 1 active day.
- Last 30 days: `+6` net · `+2` objects · `~5` objects · `+4` atoms · 4 active days.
- Recent highlights: December 9, 2026: ~2 changed (`Administration` (+5, -2)).
- Files: [snapshot](data/latest/github-fgpat-permissions.json) · [diff](data/diffs/2026-12-09/github-fgpat-permissions.json) · [reverse index](data/reverse-index/github-fgpat-permissions.json)

### GitHub GITHUB_TOKEN permissions

- Inventory: `17` objects.
- Last 7 days: No movement.
- Last 30 days: No movement.
- Files: [snapshot](data/latest/github-token-permissions.json) · [diff](data/diffs/2026-12-09/github-token-permissions.json) · [reverse index](data/reverse-index/github-token-permissions.json)

### GitHub Actions default workflow settings

- Inventory: `6` objects.
- Last 7 days: No movement.
- Last 30 days: No movement.
- Files: [snapshot](data/latest/github-actions-default-workflow-settings.json) · [diff](data/diffs/2026-12-09/github-actions-default-workflow-settings.json) · [reverse index](data/reverse-index/github-actions-default-workflow-settings.json)
