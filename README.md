# managed-permissions-drift-catalog

Daily drift catalog for AWS managed policies, Azure built-in roles, GCP predefined roles, GitHub fine-grained PAT permissions, and GitHub Actions token/settings schemas.

## Latest drift

- Refreshed: December 1, 2026 · [daily report](docs/daily/2026-12-01.md)

## Platform overview

| Platform | Last 7 days | Last 30 days | Main recent driver |
| --- | --- | --- | --- |
| AWS | `+381` net · `+9` objects · `~10` objects · `+392` atoms · `-3` atoms · 4 active days | `+5,799` net · `+37` objects · `~161` objects · `+6,392` atoms · `-93` atoms · 20 active days | AWS managed policies (7d, last changed [November 28, 2026](data/diffs/2026-11-28/aws-managed-policies.json)) |
| Azure | No movement | `+42` net · `+3` objects · `~4` objects · `+42` atoms · 2 active days | Azure built-in roles (30d, last changed [November 19, 2026](data/diffs/2026-11-19/azure-built-in-roles.json)) |
| GCP | `+290` net · `~38` objects · `+298` atoms · `-8` atoms · 1 active day | `+1,872` net · `+11` objects · `~236` objects · `+1,941` atoms · `-69` atoms · 4 active days | GCP predefined roles (7d, last changed [December 1, 2026](data/diffs/2026-12-01/gcp-predefined-roles.json)) |
| GitHub | No movement | `+6` net · `+2` objects · `~5` objects · `+4` atoms · 5 active days | GitHub fine-grained PAT permissions (30d, last changed [November 18, 2026](data/diffs/2026-11-18/github-fgpat-permissions.json)) |

## Dataset overview

| Dataset | Inventory | Last changed | Last 7 days | Last 30 days | Files |
| --- | ---: | --- | --- | --- | --- |
| AWS managed policies | `1,651` | [November 28, 2026](data/diffs/2026-11-28/aws-managed-policies.json) | `+381` net · `+9` objects · `~10` objects · `+392` atoms · `-3` atoms · 4 active days | `+5,799` net · `+37` objects · `~161` objects · `+6,392` atoms · `-93` atoms · 20 active days | [snapshot](data/latest/aws-managed-policies.json) · [diff](data/diffs/2026-12-01/aws-managed-policies.json) · [reverse index](data/reverse-index/aws-managed-policies.json) |
| Azure built-in roles | `507` | [November 19, 2026](data/diffs/2026-11-19/azure-built-in-roles.json) | No movement | `+42` net · `+3` objects · `~4` objects · `+42` atoms · 2 active days | [snapshot](data/latest/azure-built-in-roles.json) · [diff](data/diffs/2026-12-01/azure-built-in-roles.json) · [reverse index](data/reverse-index/azure-built-in-roles.json) |
| GCP predefined roles | `2,422` | [December 1, 2026](data/diffs/2026-12-01/gcp-predefined-roles.json) | `+290` net · `~38` objects · `+298` atoms · `-8` atoms · 1 active day | `+1,872` net · `+11` objects · `~236` objects · `+1,941` atoms · `-69` atoms · 4 active days | [snapshot](data/latest/gcp-predefined-roles.json) · [diff](data/diffs/2026-12-01/gcp-predefined-roles.json) · [reverse index](data/reverse-index/gcp-predefined-roles.json) |
| GitHub Actions default workflow settings | `6` | No movement | No movement | No movement | [snapshot](data/latest/github-actions-default-workflow-settings.json) · [diff](data/diffs/2026-12-01/github-actions-default-workflow-settings.json) · [reverse index](data/reverse-index/github-actions-default-workflow-settings.json) |
| GitHub fine-grained PAT permissions | `78` | [November 18, 2026](data/diffs/2026-11-18/github-fgpat-permissions.json) | No movement | `+6` net · `+2` objects · `~5` objects · `+4` atoms · 5 active days | [snapshot](data/latest/github-fgpat-permissions.json) · [diff](data/diffs/2026-12-01/github-fgpat-permissions.json) · [reverse index](data/reverse-index/github-fgpat-permissions.json) |
| GitHub GITHUB_TOKEN permissions | `17` | No movement | No movement | No movement | [snapshot](data/latest/github-token-permissions.json) · [diff](data/diffs/2026-12-01/github-token-permissions.json) · [reverse index](data/reverse-index/github-token-permissions.json) |

## Latest dataset movement

### AWS managed policies

- Inventory: `1,651` objects.
- Last 7 days: `+381` net · `+9` objects · `~10` objects · `+392` atoms · `-3` atoms · 4 active days.
- Last 30 days: `+5,799` net · `+37` objects · `~161` objects · `+6,392` atoms · `-93` atoms · 20 active days.
- Recent highlights: November 28, 2026: ~2 changed, +8 atoms, -3 atoms (`AmplifyGen3ServiceRolePolicy` (+8)); November 27, 2026: +7 objects, ~3 changed, +357 atoms (`AWSContinuumForAgentsServiceRolePolicy` (+129 atoms), `CloudWatchOmniSpaceAccessPolicy` (+45)); November 26, 2026: +1 objects, ~1 changed, +8 atoms (`AWSContinuumConfigurationsServiceRolePolicy` (+7 atoms), `CloudWatchReadOnlyAccess` (+1)).
- Files: [snapshot](data/latest/aws-managed-policies.json) · [diff](data/diffs/2026-12-01/aws-managed-policies.json) · [reverse index](data/reverse-index/aws-managed-policies.json)

### Azure built-in roles

- Inventory: `507` objects.
- Last 7 days: No movement.
- Last 30 days: `+42` net · `+3` objects · `~4` objects · `+42` atoms · 2 active days.
- Recent highlights: November 19, 2026: +1 objects, +34 atoms (`Azure Arc Kubernetes Reader` (+34 atoms)); November 4, 2026: +2 objects, ~4 changed, +8 atoms (`Foundry Project Runtime User` (+3 atoms), `Foundry Account Owner` (+1)).
- Files: [snapshot](data/latest/azure-built-in-roles.json) · [diff](data/diffs/2026-12-01/azure-built-in-roles.json) · [reverse index](data/reverse-index/azure-built-in-roles.json)

### GCP predefined roles

- Inventory: `2,422` objects.
- Last 7 days: `+290` net · `~38` objects · `+298` atoms · `-8` atoms · 1 active day.
- Last 30 days: `+1,872` net · `+11` objects · `~236` objects · `+1,941` atoms · `-69` atoms · 4 active days.
- Recent highlights: December 1, 2026: ~38 changed, +298 atoms, -8 atoms (`Backup and DR Admin` (+51)).
- Files: [snapshot](data/latest/gcp-predefined-roles.json) · [diff](data/diffs/2026-12-01/gcp-predefined-roles.json) · [reverse index](data/reverse-index/gcp-predefined-roles.json)

### GitHub fine-grained PAT permissions

- Inventory: `78` objects.
- Last 7 days: No movement.
- Last 30 days: `+6` net · `+2` objects · `~5` objects · `+4` atoms · 5 active days.
- Recent highlights: November 18, 2026: ~1 changed (`Issues` (+1)); November 12, 2026: +2 objects, +4 atoms (`Issue Fields` (+2 atoms)); November 10, 2026: ~2 changed (`Administration` (+2)).
- Files: [snapshot](data/latest/github-fgpat-permissions.json) · [diff](data/diffs/2026-12-01/github-fgpat-permissions.json) · [reverse index](data/reverse-index/github-fgpat-permissions.json)

### GitHub GITHUB_TOKEN permissions

- Inventory: `17` objects.
- Last 7 days: No movement.
- Last 30 days: No movement.
- Files: [snapshot](data/latest/github-token-permissions.json) · [diff](data/diffs/2026-12-01/github-token-permissions.json) · [reverse index](data/reverse-index/github-token-permissions.json)

### GitHub Actions default workflow settings

- Inventory: `6` objects.
- Last 7 days: No movement.
- Last 30 days: No movement.
- Files: [snapshot](data/latest/github-actions-default-workflow-settings.json) · [diff](data/diffs/2026-12-01/github-actions-default-workflow-settings.json) · [reverse index](data/reverse-index/github-actions-default-workflow-settings.json)
