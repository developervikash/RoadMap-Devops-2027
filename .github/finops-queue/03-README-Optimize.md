# Phase 2: Optimize

**Goal:** Use the data from Inform to find ways to improve efficiency and value.

## Usage optimization (use less)
- Delete idle resources: unused disks, old snapshots, unattached IPs.
- Rightsize oversized VMs and databases.
- Schedule dev and test environments to switch off at night and on weekends.
- Use autoscaling.
- Move rarely used data to cheaper storage tiers.

## Rate optimization (pay less per unit)
- Savings Plans and Reserved Instances for steady workloads.
- Committed use discounts.
- Spot instances for interruptible jobs.
- Negotiated enterprise discounts.

**Tip:** Rightsize first, then commit. Otherwise you may lock in waste.

## How to prioritize
| Opportunity | Savings | Effort | Priority |
|---|---|---|---|
| Delete unused disks | Medium | Low | Do first |
| Schedule non-production | High | Low | Do first |
| Redesign application | High | High | Plan |

## Example
A dev server running 24x7 is 168 hours a week. Running it 10 hours a day, 5 days a week is 50 hours, about 70% fewer compute hours. Storage is still billed while it is off.

## Output
A prioritized list of actions with owners, which goes to [Operate](04-README-Operate.md).
