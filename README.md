# Employee Performance Dashboard

Analytics dashboard and dataset tracking **employee utilization, billable hours, and client coverage** across **10 employees** and **4 office locations** (`Location A` – `Location D`) from January 1 to April 9, 2020.

## Project Highlights

| Metric | Value |
| :--- | ---: |
| **Total Hours** | 31,823 |
| **Billable Hours** | 15,712 |
| **% Billable Hours** | 49.37% |
| **Clients Assigned** | 23,915 |
| **Clients Seen** | 16,028 |
| **Clients Not Seen %** | 32.98% |
| **Employees Tracked** | 10 |
| **Locations** | 4 (`Location A` – `Location D`) |
| **Records** | 7,999 |
| **Date Range** | Jan 1, 2020 – Apr 9, 2020 |

## Repository Structure

```text
├── Employee_data.csv       # Raw employee activity dataset (7,999 rows × 8 columns)
├── Final_Dashboard.pdf     # Exported visual dashboard report (1 page)
├── PROJECT_REPORT.md       # Detailed analytical project report
└── README.md               # Project overview and usage guide
```

> **Note:** This repository contains the source dataset (`Employee_data.csv`) and the exported final dashboard (`Final_Dashboard.pdf`). A `.pbix` source file is not included in this folder.

## Dashboard Overview (`Final_Dashboard.pdf`)

The single-page dark-themed dashboard presents:
- **5 KPI Scorecard Tiles:** Total Hours, Billable Hours, % Billable Hours, Clients Seen, and Clients Not Seen %.
- **Interactive Filters (in live BI tool):** `Name`, `Location`, and `Date`.
- **Employee Performance Table:** Ranked breakdown of Total Hours, Billable Hours, and % Billable Hours per employee.
- **Clients Assigned vs. Clients Seen Chart:** Grouped column comparison across Locations A–D.
- **Clients Seen Trend by Employee:** Line chart highlighting individual client throughput.

## Data Schema (`Employee_data.csv`)

`Random`, `Name`, `Date`, `Location`, `Total Hours`, `Billable Hours`, `Clients Assigned`, `Clients Seen`

## Tools & Data Source

- Business Intelligence Dashboard Export (`Final_Dashboard.pdf`)
- Structured CSV Dataset (`Employee_data.csv`)
