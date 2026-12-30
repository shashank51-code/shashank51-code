# Project walkthroughs and test evidence

Start here for a quick tour of three AI-assisted learning and portfolio projects. The examples use fictional or sample data. The live demos are not production services or claims of independent professional experience.

## 1. LedgerPay | Employee Payroll Management

[Live demo](https://ledgerpay-payroll.onrender.com/) · [Source and setup](https://github.com/shashank51-code/employee-payroll-springboot) · [API test report](https://github.com/shashank51-code/employee-payroll-springboot/blob/main/docs/API-TEST-REPORT.md)

**What to look for:** payroll reports, employee/month history, exact decimal calculations, validation and role-based access.

**Quick demo:** open the live app, use the sample read-only viewer experience, select a payroll month, inspect an employee's historical payslip and compare the gross, deductions and net totals. HR-only mutations are best explored in the documented disposable local setup. Do not enter real payroll or employee details.

**Backend flow:** HTML/CSS/JavaScript → Spring MVC controller → validated DTO → transactional service → Spring Data JPA/Hibernate → PostgreSQL. Flyway manages schema versions. Monthly payroll snapshots preserve historical values even when an employee is edited later.

**Selected checks recorded on 24 Dec 2026**

| Test | Observed result |
| --- | --- |
| Salary calculation (12,000.25 basic + 500.25 allowance − 250.50 deduction) | Gross 12,500.50; net 12,250.00 |
| Repeat monthly generation | 0 generated; 1 already generated |
| Update current employee salary | Previous payslip amount unchanged |
| Viewer attempts payroll generation | HTTP 403 |
| Duplicate department code | HTTP 409 |
| Signup with seven vs. eight characters | HTTP 400 vs. 201; eight-character account signed in read-only |

Latest tested revision: **45/45 HTTP checks** against an isolated PostgreSQL 16.16 database, across 19 distinct REST contracts, plus **35/35 Spring integration tests**. Browser interaction was not executed in that recorded local test report.

Raw results: [HTTP CSV](https://github.com/shashank51-code/employee-payroll-springboot/blob/main/docs/min8-http-smoke-results.csv) · [JUnit CSV](https://github.com/shashank51-code/employee-payroll-springboot/blob/main/docs/min8-junit-results.csv)

Reproduce locally using the source README, `mvn test` and the included `scripts/http-smoke.py` runner. The HTTP runner writes synthetic data; use it only with a disposable database.

## 2. DeskFlow | Internal Helpdesk

[Live demo](https://deskflow-helpdesk.onrender.com/) · [Source and setup](https://github.com/shashank51-code/internal-helpdesk-springboot) · [API test report](https://github.com/shashank51-code/internal-helpdesk-springboot/blob/main/docs/API-TEST-REPORT.md)

**What to look for:** requester and support-staff roles, queue search, assignment, comments, controlled lifecycle and activity history.

**Quick demo:** use the fictional demo sign-in, open the dashboard, inspect status and priority filters, then view a sample ticket and its history. To demonstrate ticket assignment and changes without affecting other visitors, run locally with a disposable database.

[Dashboard screenshot](https://github.com/shashank51-code/internal-helpdesk-springboot/blob/main/docs/screenshots/02-dashboard.png) · [Mobile screenshot](https://github.com/shashank51-code/internal-helpdesk-springboot/blob/main/docs/screenshots/04-mobile-overview.png)

**Backend flow:** Spring Security session and CSRF checks → validated controller request → transactional TicketService and ownership rules → JPA repositories → PostgreSQL. The workflow enforces OPEN → IN_PROGRESS → RESOLVED → CLOSED and preserves activity events.

**Selected checks recorded on 24 Dec 2026**

| Test | Observed result |
| --- | --- |
| Create valid ticket | HTTP 201, OPEN state |
| Unauthenticated queue request | HTTP 401 |
| Requester attempts assignment | HTTP 403 |
| Different requester attempts to read ticket | HTTP 404 |
| Skip OPEN directly to RESOLVED | HTTP 409 |
| Comment on closed ticket | HTTP 409 |
| Requester signup / sign-in | HTTP 201 / 204; requester-only account |

Recorded results: **46/46 HTTP checks** across 14 distinct REST method/path pairs on a synthetic PostgreSQL database; **17/17 Spring integration methods** and **16/16 Chromium browser checks** (including mobile viewport). No professional or Postman execution claim is made for these automated runner results.

Raw results: [HTTP CSV](https://github.com/shashank51-code/internal-helpdesk-springboot/blob/main/docs/api-smoke-results.csv) · [Browser evidence](https://github.com/shashank51-code/internal-helpdesk-springboot/blob/main/docs/screenshots/ui-smoke.json)

Reproduce locally with `mvn test` and `python3 scripts/api_smoke.py --url http://localhost:8080 --report /tmp/deskflow-api-smoke.csv`. Run the HTTP smoke flow only against a disposable database.

## 3. SQL Visualizer | Interactive SQL playground

[Live dark-mode Studio](https://sql-visualizer-ochre.vercel.app/) · [Source and implementation notes](https://github.com/shashank51-code/sql-visualizer)

**Quick demo:** open the query editor, run the sample query below, and use execution playback to see grouping, sorting and row transformations. Try a filter or JOIN and compare the resulting rows.

```sql
SELECT city, COUNT(*) AS n
FROM students
GROUP BY city
ORDER BY n DESC;
```

This browser-based, dependency-free educational SQL engine implements a subset of SQL. Its execution flow is a teaching trace, not a database optimizer. The hosted release is the non-AI dark-mode Studio; the repository's default branch and local experimental features may differ. There is no hosted AI tutor.

Source documentation includes `node --test` regression and curriculum checks, and `python browser_test.py` browser verification instructions.

---

### Verification scope

Read-only live checks on 30 Dec 2026: all three demo landing pages returned HTTP 200, and both Java applications' public health endpoints reported UP. The linked test evidence is from the recorded local and synthetic database runs, not a new production write test. Free-hosted Java apps can take time to wake and may become unavailable if free-tier hosting expires.

For interview preparation, reproduce the examples, study the controller/service/repository flow and distinguish your own contributions from AI-assisted implementation. These demo projects do not handle real payroll, company helpdesk or customer information; they are not production-certified.
