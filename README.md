# managed-permissions-drift-catalog

Daily drift catalog for AWS managed policies, Azure built-in roles, GCP predefined roles, GitHub fine-grained PAT permissions, and GitHub Actions token/settings schemas.

## Latest drift

- Refreshed: December 18, 2026 · [daily report](docs/daily/2026-12-18.md)

## Platform overview

| Platform | Last 7 days | Last 30 days | Main recent driver |
| --- | --- | --- | --- |
| AWS | `+366` net · `+3` objects · `~25` objects · `+401` atoms · `-3` atoms · 3 active days | `+5,123` net · `+44` objects · `~144` objects · `+5,240` atoms · `-53` atoms · 16 active days | AWS managed policies (7d, last changed [December 18, 2026](data/diffs/2026-12-18/aws-managed-policies.json)) |
| Azure | No movement | `+34` net · `+1` object · `+34` atoms · 1 active day | Azure built-in roles (30d, last changed [November 19, 2026](data/diffs/2026-11-19/azure-built-in-roles.json)) |
| GCP | `+1,009` net · `+7` objects · `~189` objects · `+1,324` atoms · `-315` atoms · 1 active day | `+1,986` net · `+18` objects · `~312` objects · `+2,359` atoms · `-373` atoms · 5 active days | GCP predefined roles (7d, last changed [December 17, 2026](data/diffs/2026-12-17/gcp-predefined-roles.json)) |
| GitHub | `~5` objects · 3 active days | `~9` objects · 5 active days | GitHub fine-grained PAT permissions (7d, last changed [December 17, 2026](data/diffs/2026-12-17/github-fgpat-permissions.json)) |

## Dataset overview

| Dataset | Inventory | Last changed | Last 7 days | Last 30 days | Files |
| --- | ---: | --- | --- | --- | --- |
| AWS managed policies | `1,671` | [December 18, 2026](data/diffs/2026-12-18/aws-managed-policies.json) | `+366` net · `+3` objects · `~25` objects · `+401` atoms · `-3` atoms · 3 active days | `+5,123` net · `+44` objects · `~144` objects · `+5,240` atoms · `-53` atoms · 16 active days | [snapshot](data/latest/aws-managed-policies.json) · [diff](data/diffs/2026-12-18/aws-managed-policies.json) · [reverse index](data/reverse-index/aws-managed-policies.json) |
| Azure built-in roles | `507` | [November 19, 2026](data/diffs/2026-11-19/azure-built-in-roles.json) | No movement | `+34` net · `+1` object · `+34` atoms · 1 active day | [snapshot](data/latest/azure-built-in-roles.json) · [diff](data/diffs/2026-12-18/azure-built-in-roles.json) · [reverse index](data/reverse-index/azure-built-in-roles.json) |
| GCP predefined roles | `2,429` | [December 17, 2026](data/diffs/2026-12-17/gcp-predefined-roles.json) | `+1,009` net · `+7` objects · `~189` objects · `+1,324` atoms · `-315` atoms · 1 active day | `+1,986` net · `+18` objects · `~312` objects · `+2,359` atoms · `-373` atoms · 5 active days | [snapshot](data/latest/gcp-predefined-roles.json) · [diff](data/diffs/2026-12-18/gcp-predefined-roles.json) · [reverse index](data/reverse-index/gcp-predefined-roles.json) |
| GitHub Actions default workflow settings | `6` | No movement | No movement | No movement | [snapshot](data/latest/github-actions-default-workflow-settings.json) · [diff](data/diffs/2026-12-18/github-actions-default-workflow-settings.json) · [reverse index](data/reverse-index/github-actions-default-workflow-settings.json) |
| GitHub fine-grained PAT permissions | `78` | [December 17, 2026](data/diffs/2026-12-17/github-fgpat-permissions.json) | `~5` objects · 3 active days | `~9` objects · 5 active days | [snapshot](data/latest/github-fgpat-permissions.json) · [diff](data/diffs/2026-12-18/github-fgpat-permissions.json) · [reverse index](data/reverse-index/github-fgpat-permissions.json) |
| GitHub GITHUB_TOKEN permissions | `17` | No movement | No movement | No movement | [snapshot](data/latest/github-token-permissions.json) · [diff](data/diffs/2026-12-18/github-token-permissions.json) · [reverse index](data/reverse-index/github-token-permissions.json) |

## Latest dataset movement

### AWS managed policies

- Inventory: `1,671` objects.
- Last 7 days: `+366` net · `+3` objects · `~25` objects · `+401` atoms · `-3` atoms · 3 active days.
- Last 30 days: `+5,123` net · `+44` objects · `~144` objects · `+5,240` atoms · `-53` atoms · 16 active days.
- Recent highlights: December 18, 2026: +2 objects, ~4 changed, +65 atoms, -3 atoms (`AWSMarketplaceStorefrontSellerServiceRolePolicy` (+55 atoms), `SageMakerStudioProjectUserRolePolicy` (+3, -3)); December 17, 2026: +1 objects, ~7 changed, +74 atoms (`AWSMarketplaceStorefrontBuyerServiceRolePolicy` (+47 atoms), `AWSCompromisedKeyQuarantineV4` (+16)); December 15, 2026: ~14 changed, +262 atoms (`AWSConfigServiceRolePolicy` (+82)).
- Files: [snapshot](data/latest/aws-managed-policies.json) · [diff](data/diffs/2026-12-18/aws-managed-policies.json) · [reverse index](data/reverse-index/aws-managed-policies.json)

### Azure built-in roles

- Inventory: `507` objects.
- Last 7 days: No movement.
- Last 30 days: `+34` net · `+1` object · `+34` atoms · 1 active day.
- Recent highlights: November 19, 2026: +1 objects, +34 atoms (`Azure Arc Kubernetes Reader` (+34 atoms)).
- Files: [snapshot](data/latest/azure-built-in-roles.json) · [diff](data/diffs/2026-12-18/azure-built-in-roles.json) · [reverse index](data/reverse-index/azure-built-in-roles.json)

### GCP predefined roles

- Inventory: `2,429` objects.
- Last 7 days: `+1,009` net · `+7` objects · `~189` objects · `+1,324` atoms · `-315` atoms · 1 active day.
- Last 30 days: `+1,986` net · `+18` objects · `~312` objects · `+2,359` atoms · `-373` atoms · 5 active days.
- Recent highlights: December 17, 2026: +7 objects, ~189 changed, +1,324 atoms, -315 atoms (`Fault Testing Service Agent` (+135 atoms), `DLP Organization Data Profiles Driver` (+49, -12)).
- Files: [snapshot](data/latest/gcp-predefined-roles.json) · [diff](data/diffs/2026-12-18/gcp-predefined-roles.json) · [reverse index](data/reverse-index/gcp-predefined-roles.json)

### GitHub fine-grained PAT permissions

- Inventory: `78` objects.
- Last 7 days: `~5` objects · 3 active days.
- Last 30 days: `~9` objects · 5 active days.
- Recent highlights: December 17, 2026: ~1 changed (`Contents` (+3)); December 15, 2026: ~3 changed (`Pull requests` (+5)); December 14, 2026: ~1 changed (`Administration` (+2, -2)).
- Files: [snapshot](data/latest/github-fgpat-permissions.json) · [diff](data/diffs/2026-12-18/github-fgpat-permissions.json) · [reverse index](data/reverse-index/github-fgpat-permissions.json)

### GitHub GITHUB_TOKEN permissions

- Inventory: `17` objects.
- Last 7 days: No movement.
- Last 30 days: No movement.
- Files: [snapshot](data/latest/github-token-permissions.json) · [diff](data/diffs/2026-12-18/github-token-permissions.json) · [reverse index](data/reverse-index/github-token-permissions.json)

### GitHub Actions default workflow settings

- Inventory: `6` objects.
- Last 7 days: No movement.
- Last 30 days: No movement.
- Files: [snapshot](data/latest/github-actions-default-workflow-settings.json) · [diff](data/diffs/2026-12-18/github-actions-default-workflow-settings.json) · [reverse index](data/reverse-index/github-actions-default-workflow-settings.json)
