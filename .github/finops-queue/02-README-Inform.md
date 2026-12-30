# Phase 1: Inform

**Goal:** Give everyone clear visibility of cost and usage. You cannot optimize what you cannot see.

## Key activities
1. **Collect data:** billing exports and usage metrics (AWS CUR / Data Exports, Azure Cost Management, GCP Billing export).
2. **Tag resources:** for example `team`, `project`, `environment`, `owner`.
3. **Allocate cost:** map every cost to a team or product, including shared costs.
4. **Report:** build dashboards for engineers, finance and leadership.
5. **Budget and forecast:** set budgets and predict future spend.
6. **Detect anomalies:** alert on sudden cost spikes.

## Example
The monthly bill is $50,000. After tagging: Team A = $25,000, Team B = $15,000, untagged = $10,000. The first task is to find owners for the untagged $10,000.

## Useful KPIs
- % of cost allocated to an owner
- % of resources tagged correctly
- Forecast vs actual variance
- Cost per customer or per transaction (unit cost)

## Output
Trusted cost data that feeds the [Optimize](03-README-Optimize.md) phase.
