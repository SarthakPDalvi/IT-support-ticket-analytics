# IT Support Ticket Analytics — Power BI Dashboard

> End-to-end IT service desk analytics covering **11,923 support tickets** (Jan 2024 – May 2025) to uncover queue bottlenecks, isolate root causes, track First Contact Resolution (FCR), and build an operational optimization roadmap.

![Workload & Triage Overview](assets/01-workload-triage.png)

## Business Problem
IT support teams often struggle with reactive firefighting—high ticket volumes, overloaded queues, and recurring technical issues that slow down resolution times. This 4-page interactive Power BI dashboard answers four core operational questions:
1. **Where is the workload concentrated?** (Queues, ticket types, and priority pressure)
2. **What is driving recurring tickets?** (Primary, secondary, and technical root-cause tags)
3. **How effective is First Contact Resolution?** (Resolution efficiency across support tiers)
4. **Where should the team optimize first?** (High-impact areas to reduce backlog and improve SLAs)

## Key Insights
- **High-Urgency Pressure:** Nearly **80%** of incoming volume is **Medium (4,952)** or **High (4,571)** priority, with an overall average resolution time of **2.82 days** (2.0 days for High, 3.0 for Medium, 4.0 for Low).
- **Incidents Dominate Demand:** **Incidents (38.9%)** and **Requests (29.3%)** account for **68.2%** of all tickets, ahead of Problems (21.0%) and Changes (10.8%).
- **Queue Bottlenecks:** **Technical Support (28.6%)** and **Product Support (18.7%)** handle nearly half of total ticket volume.
- **Top Root Causes:** **Technical (3,057)**, **Security (2,033)**, and **Bug (1,253)** are the leading primary drivers across European markets (led by Belgium, Sweden, and Latvia).

## Dashboard Walkthrough
| Page | Focus |
| :--- | :--- |
| **1. Workload & Triage** | Ticket volume trends, queue load, priority mix, and resolution time KPIs |
| **2. Root Causes & Tags** | Multi-tag breakdown of technical, security, bug, and feature drivers |
| **3. First Contact Resolution** | FCR performance and support efficiency across queues and ticket types |
| **4. Optimization Roadmap** | Prioritized action areas for backlog reduction and workload balancing |

<details>
<summary>View All Dashboard Pages</summary>

### Root Causes & Tags
![Root Causes & Tags](assets/02-root-causes-tags.png)

### First Contact Resolution
![First Contact Resolution](assets/03-first-contact-resolution.png)

### Optimization Roadmap
![Optimization Roadmap](assets/04-optimization-roadmap.png)

</details>

## Tech Stack & Features
- **BI Tool:** Microsoft Power BI Desktop
- **Data Source:** ZoomCharts Challenge 28 (`Challenge_28_IT_Support_Ticket_Desk.xlsx` — 11,923 rows, 20 columns)
- **Interactivity:** Built-in Page Navigator, 4 dynamic slicers per page, Action Buttons, KPI cards, and cross-filtered matrices and charts

## Project Structure
```text
it-support-ticket-analytics/
├── assets/
│   ├── 01-workload-triage.png
│   ├── 02-root-causes-tags.png
│   ├── 03-first-contact-resolution.png
│   └── 04-optimization-roadmap.png
├── dashboard/
│   └── IT_Support_Ticket_Analytics.pbix
├── data/
│   └── Challenge_28_IT_Support_Ticket_Desk.xlsx
└── README.md