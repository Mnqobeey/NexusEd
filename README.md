# NexusEd

[![CI](https://github.com/Mnqobeey/NexusEd/actions/workflows/ci.yml/badge.svg)](https://github.com/Mnqobeey/NexusEd/actions/workflows/ci.yml)
![.NET Framework 4.7.2](https://img.shields.io/badge/.NET%20Framework-4.7.2-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-WebForms-239120?logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-LocalDB-CC2927?logo=microsoftsqlserver&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A student feedback platform for higher education. Students rate modules, lecturers, tutors and facilities. Coordinators manage the question bank and turn the responses into dashboards and filterable reports.

![NexusEd home](docs/screenshots/01-home.png)

## Features

| Area | What it does |
| --- | --- |
| Student feedback | Students sign in, choose a feedback category, answer rating questions and add comments. |
| Administration | Coordinators manage feedback categories and the questions in each one. |
| Dashboard | Shows feedback totals, recent submissions and quick actions at a glance. |
| Reports | Filters feedback by category and period, with Chart.js trends and per-question breakdowns. |
| Access control | Navigation and page access depend on the user's role (Student or Admin Coordinator). |

## Screens

| | |
| --- | --- |
| ![Login](docs/screenshots/02-login.png) | ![Feedback category](docs/screenshots/03-feedback-category.png) |
| ![Admin dashboard](docs/screenshots/05-admin-dashboard.png) | ![Reports](docs/screenshots/09-report.png) |

## Architecture

```text
ASP.NET Web Forms pages (.aspx + code-behind)
        │
AuthNavigation        role-aware menu and page guards (Forms Authentication + session)
        │
ADO.NET               parameterised SqlCommand queries
        │
SQL Server LocalDB    relational schema (DatabaseSetup.sql)
```

The relational schema models students, modules, lecturers, tutors and facilities, plus the links between them. Feedback is stored per subject (module, lecturer, tutor, administration or facility), so reports can drill into each area separately.

## Tech stack

C# · ASP.NET Web Forms · .NET Framework 4.7.2 · ADO.NET · SQL Server / LocalDB · Chart.js · HTML/CSS

## Getting started

Prerequisites: Visual Studio 2022 with the *ASP.NET and web development* workload, and SQL Server LocalDB.

1. Open `NexusEd.sln` in Visual Studio and restore NuGet packages.
2. Create the database by running `DatabaseSetup.sql` against LocalDB. Alternatively, place a database file at `App_Data/NexusEdLocal.mdf` and update the `MyConnection` connection string in `Web.config`.
3. Run with IIS Express (F5).

`DatabaseSetup.sql` seeds sample users and reference data for local testing.

## Project structure

```text
*.aspx / *.aspx.cs        Pages and their code-behind
AuthNavigation.cs         Role-aware navigation and access checks
DatabaseSetup.sql         Schema and seed data
Web.config                Configuration and connection string
docs/screenshots/         Screenshots
```

## Known limitations

NexusEd started as an academic project, and a few things would need hardening before production use:

- Sample credentials are stored in plain text. A production build would hash passwords (for example with PBKDF2 or ASP.NET Identity).
- Web Forms targets .NET Framework. A rewrite on ASP.NET Core would be the natural next step.

Local database files and build output are not committed.

## License

[MIT](LICENSE)
