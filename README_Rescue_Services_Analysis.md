# Rescue Services Operations & Financial Performance Analysis

## Project overview

This project uses SQL to analyse a fictional rescue-services operation across four service zones. It brings together dispatch activity, revenue, fleet expenditure and workforce/payroll data to understand how operational demand relates to cost.

The analysis is organised into three notebooks:

| Notebook | Focus |
|---|---|
| `Rescue Zone.ipynb` | Completed dispatch volume and each zone's share of demand |
| `Rescue Services Financial KPI(1).ipynb` | Revenue by payer and zone, weekly operating-cost/revenue analysis, cost-to-revenue, revenue per active rescue hour and cost per incident |
| `Rescue Service Payroll & Workforce KPI.ipynb` | Burdened payroll, overtime, standby payments and workforce cost by zone/certification tier |

The SQL uses the tables `workspace.default.dispatch`, `workspace.default.payroll`, `workspace.default.fleet` and `workspace.default.shift`.

---

## Business question

> **Where are rescue-service operating costs most out of line with service demand, and what changes to resource allocation should management investigate to improve cost efficiency while maintaining operational coverage?**

### Business answer

**Zone D – Outer Suburbs is the clearest cost-efficiency concern.** It accounts for only **404 completed dispatches (3.51% of all dispatches)**, yet the zone-level cost-per-incident calculation reports an average of **$10,406.19 per incident**. This is substantially higher than the other zones:

| Zone | Completed dispatches | Share of dispatches | Units | Average cost per incident |
|---|---:|---:|---:|---:|
| Zone A – Central Metro | 5,971 | 51.92% | 4 | $1,562.77 |
| Zone B – North Urban | 3,173 | 27.59% | 3 | $1,829.07 |
| Zone C – East Suburban | 1,952 | 16.97% | 3 | $2,802.63 |
| Zone D – Outer Suburbs | 404 | 3.51% | 2 | $10,406.19 |

Zone D's cost per incident is approximately **6.7 times Zone A's**. Its low call volume, two-unit fleet and comparatively high payroll allocation make it the strongest candidate for a detailed deployment and staffing review. The result does **not**, by itself, prove that a unit can safely be removed: travel distances, response-time targets, simultaneous-call risk, shift coverage and service outcomes need to be assessed first.

The other zones show a different pattern:

- **Zone A** handles over half of all completed dispatches and has the lowest calculated cost per incident. Its scale makes it a major driver of total operating activity, but its demand share is broadly aligned with its larger resource footprint.
- **Zone B** handles 27.59% of dispatches and records a cost per incident of $1,829.07, relatively close to Zone A.
- **Zone C** handles 16.97% of dispatches but has a higher cost per incident of $2,802.63. It merits a secondary review of fleet utilisation, staffing mix and incident complexity.
- **Zone D** has the largest apparent mismatch between demand and allocated cost and should be the first area investigated.

### Supporting financial and workforce findings

- The payer/zone analysis shows that **Home Insurance in Zone A** is the largest individual revenue segment in the result set, with **$1,379,621.08** across 2,495 incidents. Direct out-of-pocket revenue in Zone A contributes a further **$1,172,033.31**.
- The dispatch-volume analysis records **11,500 completed dispatches** across the four zones.
- The payroll-hours analysis reports the largest paid-hours total in Zone A: **171,716.1 hours across 79 employees**, with an overtime share of **5.03%**. The corresponding overtime shares are 3.84% in Zone B, 3.55% in Zone C and 3.70% in Zone D.
- Zone D has notably high standby payments in several certification groups. For example, Tier 3 Senior Breachers have **$65,620** in standby pay and Tier 2 Rescue Medics have **$43,485**. This is a useful prompt to review standby arrangements and coverage requirements, rather than evidence that standby is unnecessary.
- The weekly cost/revenue query produces 52 weekly periods. Its output labels `operational_cost - revenue` as `net_profit`; that calculation is actually a **cost-over-revenue gap**. A positive value means the calculated operating cost is greater than billed revenue, not that the operation made a profit.

**Management takeaway:** prioritise a Zone D deployment and workforce review, then investigate Zone C's higher unit cost. Protect coverage and response performance while testing whether shift patterns, standby arrangements or fleet allocation can be adjusted. Validate any proposed savings against operational constraints before implementing changes.

---

## Key performance indicators

### Demand and service activity
- Completed dispatches by zone
- Share of total completed dispatches
- Incident count by payer type and zone
- Revenue per incident
- Active rescue hours by incident/entrapment type

### Financial performance
- Total billed revenue and revenue share by payer type/zone
- Average billed revenue per incident
- Weekly operating cost
- Weekly billed revenue
- Cost-over-revenue gap
- Cost-to-revenue ratio
- Revenue per active rescue hour (the SQL expression is `revenue_billed / active_rescue_hours`)
- Average operating cost per incident

### Workforce and payroll
- Burdened payroll cost
- Base, overtime and standby pay
- Paid hours and overtime share of paid hours
- Overtime share of burdened payroll cost
- Overtime-premium share of burdened payroll cost
- Standby pay and average standby shifts by certification tier
- Average burdened cost by zone and certification tier

---

## Technical approach

- **SQL:** aggregations, `GROUP BY`, conditional calculations, `NULLIF`, `COALESCE`, common table expressions (CTEs), joins and window functions such as `DENSE_RANK()` and windowed `SUM()`.
- **Analysis:** compare operational demand, financial contribution and workforce/fleet cost across zones and time periods.
- **Business interpretation:** translate KPI differences into areas for management investigation, while distinguishing analytical signals from operational decisions.

## Repository contents

```text
.
├── Rescue Zone.ipynb
├── Rescue Services Financial KPI(1).ipynb
├── Rescue Service Payroll & Workforce KPI.ipynb
└── README.md
```

## How to use

1. Clone or download this repository.
2. Open the notebooks in Jupyter or the notebook environment used for the project.
3. Connect to an environment containing the source tables:
   - `workspace.default.dispatch`
   - `workspace.default.payroll`
   - `workspace.default.fleet`
   - `workspace.default.shift`
4. Run the SQL cells in sequence and review the result tables.

The notebooks use `%sql` cell magic and the `workspace.default` schema, so they will need an environment with a compatible SQL notebook integration and access to those tables. The source data itself is not included in this repository.

---

## Data and interpretation notes

The figures above are taken from the saved notebook outputs. They should be treated as the results of this analytical dataset, not as audited financial statements or live operational figures.

A few SQL details should be reviewed before using the notebooks for formal reporting:

1. **Weekly operating-cost KPI:** the `payroll_cost` CTE is weekly and zone-level, but `fleet_cost` and `shift_cost` in the first total-operational-cost query are aggregated only by zone. Joining those zone totals to every payroll week repeats the full zone totals across weeks. Do not use that query's weekly figures as a valid weekly trend without allocating fleet/shift costs to the relevant week.
2. **Net-profit naming:** the weekly query calculates `total_operational_cost - total_revenue` and calls it `net_profit`. This is a cost gap, not profit. Rename it to `cost_over_revenue_gap`; if profit is intended, calculate `total_revenue - total_operational_cost`. Apply the same sign convention when naming the margin.
3. **Payroll grouping and percentage denominators:** the first payroll query groups by `total_burdened_payroll_cost` and divides summed pay components by that non-aggregated field. This can split otherwise comparable groups and produce percentages that do not represent valid shares. Aggregate the burdened cost with `SUM(total_burdened_payroll_cost)` and group only by the intended dimensions (for example, zone and certification tier) before calculating pay shares.
4. **Revenue per active rescue hour:** the SQL calculates `SUM(revenue_billed) / SUM(active_rescue_hours)`, which is dollars per active rescue hour. The current alias `avg_rescue_hours_per_dollar` describes the inverse and should be renamed, for example, to `revenue_per_active_rescue_hour`.
5. **Cost-per-incident interpretation:** the reported zone KPI combines total burdened payroll and fleet incident cost, then divides by distinct incidents. It is a useful allocated-cost comparison, but it does not establish avoidable cost or account for differences in geography, call complexity or required readiness.

## Recommended next steps

- Rebuild the weekly cost query with fleet costs allocated by shift date/week and ensure each cost is counted once.
- Correct the payroll aggregation and pay-share calculations, then refresh the workforce findings.
- Compare Zone D's cost per incident with response times, coverage hours, distance travelled, simultaneous incidents and incident severity.
- Review unit-level and shift-level utilisation before proposing a consolidation or redeployment.
- Build a dashboard with zone filters and weekly trends for dispatch volume, revenue, operating cost, overtime and cost per incident.

---

*This is an analytical portfolio project using SQL to explore operational performance, financial KPIs and workforce allocation in a rescue-services dataset.*
