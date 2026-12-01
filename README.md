# Windows Server 2012 Migration Dashboard (Power BI)

> **Fictional data.** All server codes (SRV-0001 to SRV-1200), entities, owners and budgets are generated for this portfolio project. No real company, server name or internal document is reused.

A Power BI dashboard for tracking the migration of 1,200 servers after the end of Windows Server 2012 extended support (10/10/2023). It shows progress by entity, late servers, planning and budget, inventory quality, and an end-date projection compared with the target.

The report is in English. This documentation is in English as well, with a French summary below.

## Pages

1. **Summary**: key insight, KPIs (Done, OnGoing, ToDo, % migrated, late servers, under ESU), progress by entity, critical servers behind schedule, late servers by owner, slicers for entity, owner and criticality.
2. **Inventory Quality**: share of servers in the CMDB, with an owner assigned, and with patches up to date, by entity. The unidentified entity is excluded from the chart and noted on the page.
3. **Planning**: cumulative planned vs actual migrations against the 1,200 target, planned and actual budget by entity, budget variance.
4. **Projection**: servers remaining, monthly pace, estimated end date, target end date, cautious scenario (pace reduced by 20 %), monthly history.

## Key figures (sample data as of 31/03/2024)

| Indicator | Value |
|---|---|
| Total servers | 1,200 |
| Done / OnGoing / ToDo | 799 / 217 / 184 |
| % migrated | 67 % |
| Late servers | 296 |
| Under ESU | 38 % |
| Servers remaining | 401 |
| Pace per month (Jan–Feb 2024) | 39 |
| Estimated end | February 2025 |
| Target end | December 2024 |
| Cautious end (pace −20 %) | May 2025 |
| Planned budget | 1,655,300 € |
| Actual spend | 1,210,600 € |
| Consumed − planned | −444,700 € |

## Definitions

- **Late server**: planned migration date before 31/03/2024 and status not Done.
- **Pace per month**: average of January and February 2024 migrations.
- **Estimated end**: servers remaining divided by pace, counted from March 2024.
- **Cautious end**: same calculation with a pace reduced by 20 %.
- **Under ESU**: share of servers still under Extended Security Updates.

## Points of attention

- **March 2024 spike (332 migrations)**: flagged as a value to verify in the source data. It is excluded from the pace calculation. Including it would bring the estimated end forward to mid-2024, which does not match the history.
- **Unidentified entity**: included in the summary and budget, excluded from the inventory quality chart.

## Repository contents

| File | Description |
|---|---|
| `obso_serveurs_windows.pbix` | Power BI report (fictional data) |
| `Obsolescence_Serveurs_Fictif.xlsx` | Source data (fictional) |
| `serveurs_pro_theme.json` | Power BI theme |
| `obso_projet.pdf` | Project presentation and report export |
| `1.Résumé.png`, `2.Qualité_inventaire.png`, `3.planning_and_budget.png`, `4-projection.png` | Screenshots of the four pages |

## How to use

1. Open `obso_serveurs_windows.pbix` in Power BI Desktop.
2. If the data needs refreshing, check the source path in **Transform data**.
3. Apply the theme: **View** > **Themes** > **Browse for themes**, then choose `serveurs_pro_theme.json`.

## Tools

Power BI Desktop, DAX, Power Query, Excel.

## Model

Star schema: `Serveurs1` (fact table, one row per server), `Budget2` (fact table, budget by entity and month), `Dim_Entite` and `Calendrier` (dimensions). The date relationship on `Calendrier[Date]` is inactive and used through `USERELATIONSHIP`.

## Author

Nabila Gherouat Mendjel, Data Analyst, Business Intelligence and PMO.

---

## Résumé en français

Tableau de bord Power BI fictif pour suivre la migration de 1 200 serveurs après la fin du support étendu de Windows Server 2012. Les données, les codes serveurs (SRV-0001 à SRV-1200) et les budgets sont générés. Le rapport est en anglais ; ce README aussi. Fin estimée au rythme de janvier–février 2024 : février 2025 ; objectif : décembre 2024 ; scénario prudent (−20 %) : mai 2025. Le pic de mars 2024 (332 migrations) est à vérifier dans les données source et exclu du calcul de rythme.
