# Power BI Cybersecurity Portfolio

A self-directed Microsoft Power BI portfolio project exploring cybersecurity reporting through synthetic Security Operations Centre (SOC) incidents and vulnerability-management data.

> **Training project:** All records in the accompanying workbook are fictional and generated for practice. They do not represent real security incidents, vulnerabilities in a real organisation, customers, or employees.

## Project status

| Project | Status | Current scope |
|---|---|---|
| SOC Security Monitoring Dashboard | **Completed** | Incident KPIs, severity/category/department analysis, monthly trends, incident-status distribution, and interactive slicers |
| Vulnerability Management Dashboard | **In progress** | Vulnerability data imported and inspected in Power Query; KPI measures and visualisations are being developed |
| ISO 27001 Risk Dashboard | Planned | Risk-register analysis using the workbook's `Risk_Register` sheet |

## Project 1 — SOC Security Monitoring Dashboard

The first report page analyses 80 synthetic SOC incident records.

### Key metrics

| KPI | Current result | Definition |
|---|---:|---|
| Total incidents | 80 | Number of incident records |
| Critical incidents | 10 | Incidents where severity is `Critical` |
| Active incidents | 23 | Incidents with status `Open` or `In Progress` |
| Average resolution time | 61.26 hours | Average of recorded resolution times; blank values are excluded |

### Visualisations and interactivity

- Incidents by severity (column chart)
- Incidents by category (bar chart)
- Incidents by department (bar chart)
- Monthly incident trend (line chart)
- Incident status distribution (donut chart)
- Department and severity slicers

### DAX measures used

```dax
Total Incidents =
COUNTROWS('SOCIncidentsTable')
```

```dax
Critical Incidents =
CALCULATE(
    [Total Incidents],
    'SOCIncidentsTable'[Severity] = "Critical"
)
```

```dax
Active Incidents =
CALCULATE(
    [Total Incidents],
    'SOCIncidentsTable'[Status] IN {"Open", "In Progress"}
)
```

```dax
Average Resolution Time =
AVERAGE('SOCIncidentsTable'[TimeToResolveHours])
```
<img width="1477" height="820" alt="image" src="https://github.com/user-attachments/assets/1c90c6db-20f6-4127-a787-0d15130b7808" />


## Project 2 — Vulnerability Management Dashboard

The second report page is being developed using 45 synthetic vulnerability records. The table has been imported and its data types inspected in Power Query.

Fields include:

- `VulnerabilityID` — record identifier
- `Asset` and `Department` — affected asset and business department
- `CVE` — vulnerability identifier
- `Severity` and `CVSSScore` — severity classification and numerical score
- `DateDiscovered` and `DaysOpen` — discovery and age information
- `PatchStatus` — remediation status
- `InternetExposed` — whether the asset is marked as internet-exposed

Planned analysis includes critical/high vulnerability counts, patch status, internet-exposed assets, vulnerability ageing, and remediation prioritisation. These are planned measures and visuals, not a completed analysis yet.

## Data workbook

The practice workbook contains these sheets:

| Worksheet | Records | Intended use |
|---|---:|---|
| `SOC_Incidents` | 80 | SOC incident dashboard |
| `Vulnerabilities` | 45 | Vulnerability-management dashboard |
| `Risk_Register` | 25 | Future risk and ISO 27001 analysis |

The `Start_Here` sheet contains basic guidance for the training dataset.

## Tools and skills practised

- Microsoft Power BI Desktop
- Power Query for importing, profiling, and checking data types
- DAX measures using `COUNTROWS`, `CALCULATE`, and `AVERAGE`
- KPI cards, bar/column charts, line charts, and donut charts
- Interactive slicers and report filtering
- Cybersecurity incident reporting and vulnerability-management concepts

## How to open the report

1. Download the `.pbix` report and the `cybersecurity_powerbi_practice.xlsx` workbook from this repository.
2. Open the `.pbix` file in Microsoft Power BI Desktop.
3. If Power BI cannot find the Excel source file, use **Transform data → Data source settings** to update the workbook path to the downloaded `.xlsx` file, then refresh the report.

## Repository contents

Add the following files as they become available:

- Power BI `.pbix` report
- `cybersecurity_powerbi_practice.xlsx` — synthetic practice dataset
- `screenshots/` — exported dashboard screenshots (optional)

## Limitations

- The data is synthetic and for learning/demo use only.
- The dashboards are static practice reports; they are not connected to a live SIEM, vulnerability scanner, ticketing platform, or production environment.
- Incident counts and response-time metrics should not be interpreted as real organisational performance.
- CVSS scores and patch statuses in the practice workbook are illustrative and are not intended to represent a current vulnerability assessment.

## Next steps

- Complete the vulnerability-management dashboard.
- Develop the risk-register dashboard using the `Risk_Register` worksheet.
- Add screenshots and document additional DAX measures as the projects progress.
