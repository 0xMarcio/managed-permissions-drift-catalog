# managed-permissions-drift-catalog

Daily drift catalog for AWS managed policies, Azure built-in roles, GCP predefined roles, GitHub fine-grained PAT permissions, and GitHub Actions token/settings schemas.

## Latest drift

- Refreshed: December 11, 2026 · [daily report](docs/daily/2026-12-11.md)

## Platform overview

| Platform | Last 7 days | Last 30 days | Main recent driver |
| --- | --- | --- | --- |
| AWS | `+337` net · `+4` objects · `~24` objects · `+342` atoms · `-1` atom · 3 active days | `+6,490` net · `+50` objects · `~162` objects · `+6,591` atoms · `-67` atoms · 18 active days | AWS managed policies (7d, last changed [December 10, 2026](data/diffs/2026-12-10/aws-managed-policies.json)) |
| Azure | No movement | `+34` net · `+1` object · `+34` atoms · 1 active day | Azure built-in roles (30d, last changed [November 19, 2026](data/diffs/2026-11-19/azure-built-in-roles.json)) |
| GCP | `~4` objects · 1 active day | `+977` net · `+11` objects · `~123` objects · `+1,035` atoms · `-58` atoms · 4 active days | GCP predefined roles (7d, last changed [December 10, 2026](data/diffs/2026-12-10/gcp-predefined-roles.json)) |
| GitHub | `~4` objects · 2 active days | `+6` net · `+2` objects · `~5` objects · `+4` atoms · 4 active days | GitHub fine-grained PAT permissions (7d, last changed [December 11, 2026](data/diffs/2026-12-11/github-fgpat-permissions.json)) |

## Dataset overview

| Dataset | Inventory | Last changed | Last 7 days | Last 30 days | Files |
| --- | ---: | --- | --- | --- | --- |
| AWS managed policies | `1,668` | [December 10, 2026](data/diffs/2026-12-10/aws-managed-policies.json) | `+337` net · `+4` objects · `~24` objects · `+342` atoms · `-1` atom · 3 active days | `+6,490` net · `+50` objects · `~162` objects · `+6,591` atoms · `-67` atoms · 18 active days | [snapshot](data/latest/aws-managed-policies.json) · [diff](data/diffs/2026-12-11/aws-managed-policies.json) · [reverse index](data/reverse-index/aws-managed-policies.json) |
| Azure built-in roles | `507` | [November 19, 2026](data/diffs/2026-11-19/azure-built-in-roles.json) | No movement | `+34` net · `+1` object · `+34` atoms · 1 active day | [snapshot](data/latest/azure-built-in-roles.json) · [diff](data/diffs/2026-12-11/azure-built-in-roles.json) · [reverse index](data/reverse-index/azure-built-in-roles.json) |
| GCP predefined roles | `2,422` | [December 10, 2026](data/diffs/2026-12-10/gcp-predefined-roles.json) | `~4` objects · 1 active day | `+977` net · `+11` objects · `~123` objects · `+1,035` atoms · `-58` atoms · 4 active days | [snapshot](data/latest/gcp-predefined-roles.json) · [diff](data/diffs/2026-12-11/gcp-predefined-roles.json) · [reverse index](data/reverse-index/gcp-predefined-roles.json) |
| GitHub Actions default workflow settings | `6` | No movement | No movement | No movement | [snapshot](data/latest/github-actions-default-workflow-settings.json) · [diff](data/diffs/2026-12-11/github-actions-default-workflow-settings.json) · [reverse index](data/reverse-index/github-actions-default-workflow-settings.json) |
| GitHub fine-grained PAT permissions | `78` | [December 11, 2026](data/diffs/2026-12-11/github-fgpat-permissions.json) | `~4` objects · 2 active days | `+6` net · `+2` objects · `~5` objects · `+4` atoms · 4 active days | [snapshot](data/latest/github-fgpat-permissions.json) · [diff](data/diffs/2026-12-11/github-fgpat-permissions.json) · [reverse index](data/reverse-index/github-fgpat-permissions.json) |
| GitHub GITHUB_TOKEN permissions | `17` | No movement | No movement | No movement | [snapshot](data/latest/github-token-permissions.json) · [diff](data/diffs/2026-12-11/github-token-permissions.json) · [reverse index](data/reverse-index/github-token-permissions.json) |

## Latest dataset movement

### AWS managed policies

- Inventory: `1,668` objects.
- Last 7 days: `+337` net · `+4` objects · `~24` objects · `+342` atoms · `-1` atom · 3 active days.
- Last 30 days: `+6,490` net · `+50` objects · `~162` objects · `+6,591` atoms · `-67` atoms · 18 active days.
- Recent highlights: December 10, 2026: +2 objects, ~14 changed, +314 atoms, -1 atoms (`AWSEC2OrganizationsServiceRolePolicy` (+8 atoms), `ReadOnlyAccess` (+99, -1)); December 9, 2026: +2 objects, ~6 changed, +24 atoms (`AWSPaymentsManagerServiceRolePolicy` (+10 atoms), `AmazonRDSPreviewServiceRolePolicy` (+6)); December 6, 2026: ~4 changed, +4 atoms (`AWSIAMRoleManagerServiceRolePolicy` (+1)).
- Files: [snapshot](data/latest/aws-managed-policies.json) · [diff](data/diffs/2026-12-11/aws-managed-policies.json) · [reverse index](data/reverse-index/aws-managed-policies.json)

### Azure built-in roles

- Inventory: `507` objects.
- Last 7 days: No movement.
- Last 30 days: `+34` net · `+1` object · `+34` atoms · 1 active day.
- Recent highlights: November 19, 2026: +1 objects, +34 atoms (`Azure Arc Kubernetes Reader` (+34 atoms)).
- Files: [snapshot](data/latest/azure-built-in-roles.json) · [diff](data/diffs/2026-12-11/azure-built-in-roles.json) · [reverse index](data/reverse-index/azure-built-in-roles.json)

### GCP predefined roles

- Inventory: `2,422` objects.
- Last 7 days: `~4` objects · 1 active day.
- Last 30 days: `+977` net · `+11` objects · `~123` objects · `+1,035` atoms · `-58` atoms · 4 active days.
- Recent highlights: December 10, 2026: ~4 changed (`DLP Administrator` (metadata only)).
- Files: [snapshot](data/latest/gcp-predefined-roles.json) · [diff](data/diffs/2026-12-11/gcp-predefined-roles.json) · [reverse index](data/reverse-index/gcp-predefined-roles.json)

### GitHub fine-grained PAT permissions

- Inventory: `78` objects.
- Last 7 days: `~4` objects · 2 active days.
- Last 30 days: `+6` net · `+2` objects · `~5` objects · `+4` atoms · 4 active days.
- Recent highlights: December 11, 2026: ~2 changed (`Administration` (+2, -2)); December 9, 2026: ~2 changed (`Administration` (+5, -2)).
- Files: [snapshot](data/latest/github-fgpat-permissions.json) · [diff](data/diffs/2026-12-11/github-fgpat-permissions.json) · [reverse index](data/reverse-index/github-fgpat-permissions.json)

### GitHub GITHUB_TOKEN permissions

- Inventory: `17` objects.
- Last 7 days: No movement.
- Last 30 days: No movement.
- Files: [snapshot](data/latest/github-token-permissions.json) · [diff](data/diffs/2026-12-11/github-token-permissions.json) · [reverse index](data/reverse-index/github-token-permissions.json)

### GitHub Actions default workflow settings

- Inventory: `6` objects.
- Last 7 days: No movement.
- Last 30 days: No movement.
- Files: [snapshot](data/latest/github-actions-default-workflow-settings.json) · [diff](data/diffs/2026-12-11/github-actions-default-workflow-settings.json) · [reverse index](data/reverse-index/github-actions-default-workflow-settings.json)
