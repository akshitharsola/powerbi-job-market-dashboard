# Data Jobs Market Dashboard — Power BI

Two Power BI dashboards analyzing 2024 data-job market postings (job titles, salaries, locations, remote work) — built to practice end-to-end Power BI analytics: Power Query ETL, data modeling, DAX measures, and interactive report design.

![Dashboard overview](screenshots/project1-overview.png)

## What's here

| File | Description |
|---|---|
| [`dashboards/Data_Jobs_Dashboard.pbix`](dashboards/Data_Jobs_Dashboard.pbix) | v1 — two-page dashboard: market overview + job-title drill-through |
| [`dashboards/Data_Jobs_Dashboard_2.0.pbix`](dashboards/Data_Jobs_Dashboard_2.0.pbix) | v2 — single-page redesign built on a star schema data model |

Open either file in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) to explore interactively (slicers, drill-through, tooltips).

## What the dashboards show

- **Market KPIs**: total job postings, average/median hourly and yearly salary
- **Job title breakdown**: posting volume by role (Data Engineer, Data Analyst, Data Scientist, and related titles)
- **Geographic distribution**: global map of where postings originate
- **Drill-through analysis** (v1): from a high-level summary into per-job-title detail — salary ranges, remote-work share, top hiring platforms

## Skills applied

- **Power Query (ETL)**: cleaning raw scraped job-posting data, type conversions, handling blanks, merging/appending monthly extracts
- **Data modeling**: star schema design (`job_postings_fact` + `company_dim` / `skills_dim` / `skills_job_dim`) in v2, vs. a flat single-table model in v1
- **DAX**: implicit and explicit measures for salary aggregation and job counts, parameters
- **Report design**: cards, bar/column/line/area charts, map visuals, tables, slicers, bookmarks, drill-through navigation

## Data

Real-world 2024 data-job postings dataset (title, location, salary, platform, remote status, skills). Source: [datanerd.tech](https://datanerd.tech).

## Credit

Built while completing [Luke Barousse's free Power BI for Data Analytics course](https://github.com/lukebarousse/PowerBI_Data_Analytics_Course). The course provided the dataset and project brief; the dashboard builds, data modeling, and DAX measures in this repo are my own work following along.
