# Job Maroc Recruitment Platform

A recruitment application for candidates, hiring managers and administrators. React handles offer browsing and application history. Spring Boot exposes the APIs and persists records through JPA. You can compile both modules before configuring a database.

**Stack** · Java 21, Spring Boot, Spring Security, JWT, JPA, MySQL, React 19, Vite, Axios, Tailwind CSS, Python

[Windows setup](#windows-setup) · [Architecture](#architecture) · [Evidence and results](#evidence-and-results) · [Limitations](#limitations-and-next-steps)

## Project structure

```text
JOB MAROC/
  backend/
    pom.xml                         Java build and dependencies
    src/main/java/tech/ouss/backend/
      controllers/                  HTTP routes
      models/                       Persistent entities
      configurations/               Security rules
  frontend/
    src/components/                 Candidate, manager and admin views
    src/services/Api.js             Axios client
    package.json                    Vite scripts
  datascraped/                      Optional offline listing utilities
```

## Windows setup

Install JDK 21, Node.js and npm. The backend includes a Maven wrapper. Start from the repository root in PowerShell. The folder name contains a space.

```powershell
cd "JOB MAROC"
cd backend
.\mvnw.cmd -DskipTests compile
cd ..
```

For the full application, start MySQL. From `JOB MAROC`, create an empty development database. Supply a private Spring configuration with datasource URL, username and password, `spring.app.jwtSecret`, `spring.app.jwtExpirationMs`, `google.client.id` and mail settings. Review entity mappings and seed roles with fictional users. The included schema script covers only part of the model. A full migration and role seed are still needed for a fresh deployment. Configure `VITE_BACKEND_URL` in `frontend/.env.local` to point to the local API.

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

In another terminal from `JOB MAROC` run the following.

```powershell
cd frontend
npm ci
npm run build
npm run dev
```

Use test accounts to submit an application, change its status as a manager and reload the candidate history. The Python utilities are optional and use `requests`, `beautifulsoup4` and `mysql-connector-python`. Test on approved offline fixtures.

## Verify a candidate and manager workflow

Use a private development database with fictional accounts. The steps below describe the expected behavior once the database, roles and authentication are configured. Only compilation and the frontend production build were verified locally.

| Step | Action | Check |
|---|---|---|
| 1 | Sign in as a candidate and open an offer | Confirm the offer details match the selected card. |
| 2 | Submit one application | Inspect `POST /applications/add` in the browser Network panel. |
| 3 | Open candidate history | Confirm the application appears in `GET /applications/talent/{email}`. |
| 4 | Sign in as the manager for that offer | Update its status through `PUT /applications/status/{applicationId}`. |
| 5 | Return to the candidate account | Reload history and verify the saved status. |

For a reporting check, compare `GET /statistics/offers-by-region` with the admin chart. Use an authorized account and test records from more than one region.

## Troubleshooting

| Symptom | First check |
|---|---|
| Missing generated Java methods | Use the checked-in Maven configuration with Lombok annotation processing enabled. |
| Requests target the frontend origin | Set `VITE_BACKEND_URL` in the frontend environment and restart Vite. |
| Manager lookup returns the wrong record | Use `/manager/id/{userId}` for numeric IDs and `/manager/{email}` for email addresses. |
| Startup reports unresolved properties | Review the private Spring settings above. Keep signing keys and mail credentials outside the frontend. |

## Architecture

```mermaid
flowchart TD
React[Role-specific React views] --> Client[Axios] --> Security[Spring Security and JWT] --> REST[REST controllers] --> JPA[JPA repositories] --> DB[MySQL]
HTML[Job listing HTML] --> Parser[Python parsing and normalization] --> JSON[JSON import utility] --> DB
```

`JOB MAROC/frontend` contains talent, manager and admin views. `TalentApplications.jsx` retrieves application history. `ManagerOffers.jsx` updates status through `PUT /applications/status/{applicationId}`. `OffersByRegionChart.jsx` reads `GET /statistics/offers-by-region`. The backend also contains sign-in, Google authentication, application creation and offer management code. Separate Python utilities parse listings with Beautiful Soup and normalize study levels.

## Evidence and results

Four active statistics mappings in `StatiscticsController.java` cover sectors, modality, study level and region. The monthly mapping is commented out. `backend/pom.xml` specifies Spring Boot 3.2.10. `frontend/package.json` defines Vite scripts. These are source-level checks. No end-to-end test results or usage metrics were found.

## Limitations and next steps

The manager ID route now uses `/manager/id/{userId}` to distinguish it from email lookup. The upload paths require authentication through the default Spring Security rule. Add file validation, ownership checks, migration scripts and integration tests. Set `DB_USER` and `DB_PASSWORD` separately for the optional Python importer.
