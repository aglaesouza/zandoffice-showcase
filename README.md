# ZandOffice

**A web platform that runs a law practice in one place:** clients, cases, deadlines, calendar, tasks, documents, electronic signatures, finance and reports.

A project by **Aglaé Souza**, Computing student (Software Development) at Dublin Business School.

> **Status:** built and in testing, not launched yet.
> **Source code:** private, because this is a commercial product. This repository is an overview of the project. I am happy to give a live demo and walk through parts of the code in an interview.

![Dashboard](screenshots/02-dashboard.png)

## The problem

Small practices often split their work between several tools: one for cases, one for signatures, another for finance, plus spreadsheets. The same information is typed many times and deadlines get lost between them.

ZandOffice connects everything. A client has cases, a case has deadlines and tasks, and these feed the calendar and the dashboard without being typed again.

## What I did

- Turned a real operational problem into a product: requirements, modules, rules and priorities
- Defined how each area works, including who can see and change what
- Directed the user experience, from the first sign-in to the daily dashboard
- Tested each version, reported what was wrong and decided what to improve
- Ran the project with Git and GitHub: feature branches, pull requests and automated checks

## Tech stack

| Area | Technologies |
|---|---|
| **Languages** | TypeScript, Python, SQL, CSS |
| **Frontend** | Next.js, React, Three.js |
| **Backend** | FastAPI, SQLAlchemy, Pydantic, Alembic |
| **Database** | PostgreSQL |
| **Testing and quality** | Vitest, pytest, ESLint, Ruff, mypy |
| **DevOps** | Docker, GitHub Actions |

## Architecture

```mermaid
flowchart LR
    U["Desktop browser"] --> W["Web app<br/>Next.js, React, TypeScript"]
    W --> A["REST API<br/>Python, FastAPI"]
    A --> D[("PostgreSQL")]
```

- **Modular backend:** one API divided into modules, such as clients, cases, calendar, tasks and finance
- **Multi-tenant:** many offices use the same system, and each one only reaches its own data, a rule enforced by the API and again by the database
- **Typed end to end:** the TypeScript types of the web app are generated from the API's own specification
- **Two languages:** each person chooses English or Brazilian Portuguese

## Engineering highlights

- **Security:** passwords hashed with Argon2id, encryption of sensitive data, account lockout and an audit log
- **Permissions:** access is granted per person and per area, so finance can stay closed to part of the team
- **Testing:** more than 1,400 automated tests across the backend and the web app
- **Continuous integration:** style, types, tests, build and a scan for leaked secrets are checked on every pull request

## Screens

All names and records below are invented.

### Sign in
![Sign in](screenshots/01-sign-in.png)

### Cases
Grouped by area, with new court publications flagged until someone reviews them.
![Cases](screenshots/03-cases.png)

### Deadlines
Live countdowns, with the nearest one first.
![Deadlines](screenshots/05-deadlines.png)

### Calendar
![Calendar](screenshots/04-calendar.png)

## Contact

[LinkedIn](https://www.linkedin.com/in/aglaesouza) · [GitHub](https://github.com/aglaesouza)

---

© 2026 Aglaé Souza. All rights reserved. See [LICENSE](LICENSE).
