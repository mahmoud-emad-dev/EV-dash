# Analytics and reports

[← Back to the overview](../README.md)

Every figure in a report is calculated by code. The model receives the finished figures, explains them and recommends next steps. It is not asked to do arithmetic, and a number that is not in the facts is rejected. [Answer checks](ANSWER-CHECKS.md)

![A monthly performance report](../media/screenshots/s01-monthly-report.png)

## Equal periods

- A weekly report covers 7 calendar days, including today. A monthly report covers 30.
- The previous period has the same length and ends at the same time of day. A half-finished day is not compared with a full one.
- If the history has no earlier period, the report compares the two halves of the current one and says so. This is the case for the 30-day report here: the latest 14 days against the 14 days before them.
- If there is too little data to compare, no trend is given.

![Two equal periods compared](../media/screenshots/s02-comparison.png)

## How the main figures are calculated

| Figure | Rule |
|---|---|
| **Energy** | Energy of completed sessions, counted in the period in which the session started |
| **Sessions** | All sessions that started in the period |
| **Availability** | Time in service divided by the time with known status. Planned service counts as downtime |
| **Utilisation** | Time spent charging divided by the time with known status |
| **Data coverage** | Share of the period with known status. Lost contact is unknown time, not working time |
| **Fault incidents** | Incidents that were open at any time in the period |

## Estimated revenue

> **Estimated revenue** = energy of completed sessions x price per kWh for the charger type, before VAT

There is a price for AC, for DC up to 50 kW and for faster DC. The prices in this showcase are illustrative. Billing is not connected, so this is never presented as billed or received money. Only the Operations Manager sees revenue figures, and the API withholds the per-charger breakdown behind them from other roles.

## Estimated missed revenue

> **Estimated missed revenue** = hours faulted or without contact x what the same charger earned per hour in service, in the same period

- Planned service is not counted.
- A charger with less than 24 hours in service uses the average of its price group.

## Site ranking

| Question | Ranked by |
|---|---|
| Which sites need attention? | A critical open fault first, then any open fault, then estimated missed revenue |
| Which sites earn the most? | Estimated revenue |
| Which sites underperform? | Estimated revenue against the average for the same charger types and hours in service |

Low revenue alone does not make a site weak. It may have fewer or slower chargers, so each site is compared with the network average for its own charger types.

**Downtime or low use?** For the weaker sites, the assistant sets estimated missed revenue from downtime beside the shortfall against that average. The average is a benchmark, not proven lost sales, and the answer says so.

![Sites compared by availability and estimated revenue](../media/screenshots/s03-site-ranking.png)

## Repeated faults and software versions

Faults are grouped by vendor, model, software version and code. A software version is highlighted only when at least three of its units have the fault and the affected share is at least three times that of the other versions. This is a pattern to raise with the vendor, not proof.

![One software version compared with the others](../media/screenshots/s04-vendor-analysis.png)

## Limits

- Missed revenue assumes average use. It does not know whether a driver used the charger next to it, or how busy that hour would have been.
- High availability with low coverage is not good news, so coverage is part of the facts.
- An incident that cleared is not counted as a confirmed repair.
- The network is simulated. The figures show how the method works, not the results of a real operator.

[← Back to the overview](../README.md)
