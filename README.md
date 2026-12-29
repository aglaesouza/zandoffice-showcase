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

## Hosting

I started with Render in Frankfurt, Germany, then compared it with AWS, which has regions in both São Paulo and the European Union.

For the launch I chose **AWS in São Paulo**: closer to the users, so faster for them, with data kept in Brazil and room to grow into Europe later.

## Screens

All names and records below are invented.

[Sign in](#sign-in) · [Dashboard](#dashboard) · [Clients](#clients) · [Client folder](#client-folder) · [Documents](#documents) · [Cases](#cases) · [Inside a case](#inside-a-case) · [Deadlines](#deadlines) · [Calendar](#calendar) · [Tasks](#tasks) · [Electronic signatures](#electronic-signatures) · [Finance](#finance) · [Reports](#reports) · [Team access](#team-access) · [Built-in assistant](#built-in-assistant)

### Sign in

![Sign in](screenshots/01-sign-in.png)

### Dashboard

The day at a glance: next 30 days, key numbers and the nearest deadlines.

![Dashboard](screenshots/02-dashboard.png)

### Clients

Everyone in alphabetical order, with search and filters.

![Clients](screenshots/06-clients.png)

### Client folder

One place for the history, cases, documents and signatures of each client.

![Client folder](screenshots/07-client-folder.png)

### Documents

What was handed in and what is still missing.

![Documents](screenshots/08-documents.png)

### Cases

Grouped by area, with new court publications flagged until someone reviews them.

![Cases](screenshots/03-cases.png)

### Inside a case

A publication can become a deadline or a task in one click.

![Inside a case](screenshots/09-case.png)

### Deadlines

Live countdowns, with the nearest one first.

![Deadlines](screenshots/05-deadlines.png)

### Calendar

Tasks, meetings and hearings together, each with its own colour.

![Calendar](screenshots/04-calendar.png)

### Tasks

A board where work is dragged from one stage to the next.

![Tasks](screenshots/10-tasks.png)

### Electronic signatures

A guided flow, from choosing the document to sending it.

![Electronic signatures](screenshots/11-signatures.png)

### Finance

Amounts stay hidden until access is confirmed.

![Finance](screenshots/12-finance.png)

### Reports

Plain questions, answered with numbers and charts.

![Reports](screenshots/13-reports.png)

### Team access

What each person can open, area by area.

![Team access](screenshots/14-team-access.png)

### Built-in assistant

Questions about the calendar, tasks and cases, written in everyday words.

![Built-in assistant](screenshots/15-assistant.png)

## Contact

[LinkedIn](https://www.linkedin.com/in/aglaesouza) · [GitHub](https://github.com/aglaesouza)

---

© 2026 Aglaé Souza. All rights reserved. See [LICENSE](LICENSE).
