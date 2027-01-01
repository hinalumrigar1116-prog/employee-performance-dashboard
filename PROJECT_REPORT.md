# Project Report: Employee Performance Dashboard

## 1. Executive Summary

This project analyzes **7,999 daily activity records** for **10 employees** across **4 locations** (`Location A`, `Location B`, `Location C`, `Location D`) covering **January 1, 2020 – April 9, 2020**.

Across the organization, employees logged **31,823 total hours**, of which **15,712 hours (49.37%) were billable**. Out of **23,915 assigned clients**, **16,028 were seen**, leaving **32.98% of clients not seen**—a clear operational efficiency gap.

## 2. Business Objectives

- Monitor employee utilization via **Billable Hours** and **% Billable Hours**.
- Measure client delivery efficiency by comparing **Clients Assigned** vs. **Clients Seen**.
- Compare workload distribution and client completion across the four office locations.
- Identify top performers and support coaching opportunities for lower billability rates.

## 3. Dataset Description

- **File:** `Employee_data.csv`
- **Rows / Columns:** 7,999 rows × 8 columns
- **Fields:** `Random`, `Name`, `Date`, `Location`, `Total Hours`, `Billable Hours`, `Clients Assigned`, `Clients Seen`
- **Data Cleaning Notes:** Trim trailing whitespace and non-breaking spaces in `Name` and trailing space in the `Clients Seen ` column header before building BI visuals or DAX formulas.

## 4. Key Findings (from `Final_Dashboard.pdf` & `Employee_data.csv`)

### Overall KPIs

| KPI | Value |
| :--- | ---: |
| Total Hours | 31,823 |
| Billable Hours | 15,712 |
| % Billable Hours | 49.37% |
| Clients Assigned | 23,915 |
| Clients Seen | 16,028 |
| Clients Not Seen % | 32.98% |

### Employee Utilization Breakdown

| Rank | Employee Name | Total Hours | Billable Hours | % Billable Hours | Clients Seen |
| :---: | :--- | ---: | ---: | ---: | ---: |
| 1 | Khalilah Gratz | 3,485 | 1,789 | 51.33% | 1,704 |
| 2 | Mariano Defibaugh | 3,258 | 1,617 | 49.63% | 1,660 |
| 3 | Felica Pajak | 3,183 | 1,531 | 48.10% | 1,562 |
| 4 | Frederica Tope | 3,170 | 1,572 | 49.59% | 1,617 |
| 5 | Bobbie Cannella | 3,161 | 1,583 | 50.08% | 1,625 |
| 6 | Rueben Maxfield | 3,148 | 1,555 | 49.40% | 1,577 |
| 7 | Dorine Varnell | 3,135 | 1,546 | 49.31% | 1,570 |
| 8 | Archie Mobley | 3,111 | 1,545 | 49.66% | 1,521 |
| 9 | Carolina Golla | 3,099 | 1,451 | 46.82% | 1,625 |
| 10 | Alvina Brazee | 3,073 | 1,523 | 49.56% | 1,567 |

### Location Comparison

| Location | Clients Assigned | Clients Seen | Completion % |
| :--- | ---: | ---: | ---: |
| Location A | 6,016 | 4,020 | 66.8% |
| Location B | 5,956 | 4,027 | 67.6% |
| Location C | 5,985 | 4,004 | 66.9% |
| Location D | 5,958 | 3,977 | 66.8% |

## 5. Key Insights & Recommendations

1. **Close the 32.98% Unseen Client Gap:** Nearly one in three assigned clients across every location is not seen. Review scheduling, handoffs, cancellations, and follow-up capacity.
2. **Consistent Location Balance:** Workload and completion rates are remarkably uniform across Locations A–D (~66.8%–67.6% completion), meaning the opportunity is systemic rather than isolated to one branch.
3. **Standardize High-Utilization Practices:** **Khalilah Gratz** leads across total hours (3,485), billable hours (1,789), billability rate (51.33%), and clients seen (1,704), while **Carolina Golla** shows high client throughput (1,625 seen) but lower billability (46.82%)—indicating an opportunity to review billing capture or non-billable admin time.
4. **Raise Organizational Billability Target:** Moving average billable utilization from 49.37% toward 55% would unlock roughly **1,790+ additional billable hours** over a similar ~100-day period.

## 6. Deliverables

- `Final_Dashboard.pdf` — Exported 1-page visual performance dashboard
- `Employee_data.csv` — Source dataset (7,999 rows × 8 columns)
- `README.md` — Project overview and documentation
