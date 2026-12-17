# Job Maroc Recruitment Platform

How can candidates track applications while managers review offers and administrators monitor recruitment activity?

**Stack** · Java 21, Spring Boot, Spring Security, JWT, JPA, MySQL, React 19, Vite, Axios, Tailwind CSS, Python

## Architecture

```mermaid
flowchart TD
React[Role-specific React views] --> Client[Axios] --> Security[Spring Security and JWT] --> REST[REST controllers] --> JPA[JPA repositories] --> DB[MySQL]
HTML[Job listing HTML] --> Parser[Python parsing and normalization] --> JSON[JSON import utility] --> DB
```

`JOB MAROC/frontend` contains talent, manager and admin views. `TalentApplications.jsx` retrieves application history. `ManagerOffers.jsx` updates status through `PUT /applications/status/{applicationId}`. `OffersByRegionChart.jsx` reads `GET /statistics/offers-by-region`. The backend also contains sign-in, Google authentication, application creation and offer management code. Separate Python utilities parse listings with Beautiful Soup and normalize study levels.

## Evidence and results

Four active statistics mappings in `StatiscticsController.java` cover sectors, modality, study level and region. The monthly mapping is commented out. `backend/pom.xml` specifies Spring Boot 3.2.10. `frontend/package.json` defines Vite scripts. These are source-level checks. No end-to-end test results or usage metrics were found.

## Local setup

Use JDK 21, Maven or the wrapper, MySQL, Node.js and npm. From `JOB MAROC`, create an empty development database. Supply a private Spring configuration with datasource URL, username and password, `spring.app.jwtSecret`, `spring.app.jwtExpirationMs`, `google.client.id` and mail settings. Review entity mappings and seed roles with fictional users. The included SQL snapshots cover only part of the model. Avoid importing their records. Configure `VITE_BACKEND_URL` in `frontend/.env.local` to point to the local API.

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

## Limitations and next steps

The manager ID route now uses `/manager/id/{userId}` to distinguish it from email lookup. The upload paths require authentication through the default Spring Security rule. Add file validation, ownership checks, migration scripts and integration tests. Set `DB_USER` and `DB_PASSWORD` separately for the optional Python importer.
