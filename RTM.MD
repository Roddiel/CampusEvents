# CEMS — Requirements Traceability Matrix (RTM) and acceptance evidence

Repository: https://github.com/Roddiel/CampusEvents
Deployment: https://cems-app-84509.azurewebsites.net

## Requirement status legend

- PLANNED: requirement-related implementation is scheduled.
- DEFERRED: requirement-related work has an explicit approved deferral.
- PARTIAL: only part of the required scope is complete or supported by observed results.
- IMPLEMENTED—UNVERIFIED: implementation exists; the relevant observed check is outstanding.
- VERIFIED FOR LESSON SLICE: a bounded behavior has been observed successfully.
- FAILED: an executed check did not meet its expected result.

NOT EXECUTED appears only in the evidence field for an activity that has not run.

## Evidence context

| Item | Value |
| --- | --- |
| Manual test date / environment | 2026-12-11, local Development run (Windows laptop) against the Azure SQL database `cems-db`, following each lesson's manual test list |
| First CI run | 2026-12-11, GitHub Actions (ubuntu runner, SQL Server 2022 container): 79 tests discovered, 75 passed, 4 failed. Causes were test-code issues (project-root lookup path `src/CampusEvents`; GET `/Events/DeleteConfirmed/{id}` returns 404 instead of the expected 405). Both were fixed and re-pushed. |
| Final CI run | 2026-12-11, GitHub Actions: green after the two test fixes (79 tests, 0 failed). Run link: https://github.com/Roddiel/CampusEvents/actions/runs/48850584118. |
| Deployment | 2026-12-11: first CD attempt failed its smoke test (HTTP 503) because the Azure app setting `ConnectionStrings__DefaultConnection` was entered incorrectly and the app crashed at startup (exit code 134). Reproduced locally in Production mode, corrected the setting, restarted. The rerun of CD (manual dispatch) was green and `/Events` loads on the live URL. Run link: https://github.com/Roddiel/CampusEvents/actions/runs/48867376782 |
| Commit | bff9023 |

## Requirement and acceptance records

| Requirement / Reference | Implementation / Artifact | Verification / Evidence | Status | Notes |
| --- | --- | --- | --- | --- |
| UC-001, FR-SRH-001–009, AC-001 | `EventsController` (Index/Details), `EventSearchViewModel`, `Views/Events/Index|Details.cshtml` | Lesson 3 manual test list (search, category filter, paging 10/25/50, invalid pageSize → 400) on 2026-12-11; `EventsHttpTests`, `EventsControllerTests` in CI | VERIFIED FOR LESSON SLICE | Deployed-site check recorded in the Deployment row once done. |
| UC-002, FR-ACC-001–007, AC-002 | `AccountController`, Identity, Register/Login/Logout/AccessDenied views, cookie config | Lesson 4 manual test: both seeded accounts sign in; participant registration; `AuthenticationHttpTests` in CI | VERIFIED FOR LESSON SLICE | Generic invalid-login message; local-only return URLs. |
| UC-005, FR-EVT-001–011, BR-EVT-001–010, AC-003 | `EventsController` Manage/Create/Edit/Publish/Cancel/Delete, `EventInputModel`, owner-scoped queries | Lessons 5–6 manual tests: draft create/edit, publish, cancel, draft delete, foreign-owner access returns 404; `OrganizerEventHttpTests` in CI | VERIFIED FOR LESSON SLICE | GET on `/Events/DeleteConfirmed/{id}` returns 404 (not 405); draft stays unchanged, so it is safe. |
| UC-003, UC-004, FR-REG-001–008, AC-004 | `RegistrationService`, `RegistrationsController`, `Mine.cshtml`, Details register form | Lesson 7 manual tests: register, duplicate rejected with count unchanged, cancel; `RegistrationServiceTests`, `OrganizerEventHttpTests` in CI | VERIFIED FOR LESSON SLICE | Status, start-time, and capacity refusals covered by tests. |
| BR-REG-002–004, BR-EVT-009, BR-CAT-001–002, AC-005 | Unique index on (EventId, UserId), `UPDLOCK, HOLDLOCK` transaction, `IX_Categories_Name` (CI collation), category FK guard, migrations | Relational tests against SQL Server in CI; Lesson 8 category duplicate/capitalization manual test | PARTIAL | Forced concurrent last-seat demo recorded in the walkthrough video, not in this table. |
| UC-006, FR-REG-009, FR-REG-010, AC-006 | Organizer `Registrations` action/view, Event-first authorized query | Lesson 8 manual test; owner/foreign HTTP tests in CI | VERIFIED FOR LESSON SLICE | |
| UC-007, UC-008, FR-ADM-001–007, AC-007 | `AdminController`, `AdminUsersController`, `AdminCategoriesController` and views | Lesson 8 manual tests (cancel any event, grant/remove Organizer, category CRUD); admin tests in CI | VERIFIED FOR LESSON SLICE | |
| NFR-REL-001, AC-008 | EF Core persisted state, migration history | Created/edited data persisted across refresh and app restart on 2026-12-11 (local, Azure SQL) | PARTIAL | Re-verify on the deployed app after a restart. |
| SRS §11, NFR-SEC-005, AC-009 | Shared `Error.cshtml`, exception handler, `HomeController.Error()` returns HTTP 500 | Lesson 9 manual check: missing event shows the friendly 404 page with status 404; Not executed | PARTIAL | Update to VERIFIED once the temporary-fault check is done. |
| AC-010 | `tests/CampusEvents.Tests/` (79 test cases discovered) | CI test step on GitHub Actions with SQL Server 2022 container: first run 75 passed / 4 failed (test-code issues, fixed); latest run green, 79 of 79 passed, 2026-12-11 | VERIFIED FOR LESSON SLICE | Includes capacity, duplicate and authorization-sensitive cases. Tests need real SQL Server, so they ran in CI, not locally. |
| NFR-SEC-001 | Role and owner guards on protected endpoints | Direct-URL checks and HTTP tests (foreign draft by changing the ID → 404; wrong role → Access Denied) | VERIFIED FOR LESSON SLICE | |
| NFR-SEC-002 | ASP.NET Core Identity password hashing | Framework default; authentication tests | VERIFIED FOR LESSON SLICE | No plaintext passwords stored. |
| NFR-SEC-003 | `[ValidateAntiForgeryToken]` / form tag helper on POST actions | HTTP tests post without a token | IMPLEMENTED—UNVERIFIED | |
| NFR-SEC-004 | User Secrets locally; Azure App Service settings and GitHub secret in production; `.gitignore` | Repository review: no credentials, `bin`, `obj` or database files tracked | PARTIAL | 2026-12-11: git ls-files shows no bin, obj, database or secret files |
| NFR-PER-001 | Public browse/Details routes | Not measured against the 500-event dataset | PARTIAL | NOT EXECUTED at the instructor dataset size. |
| NFR-PER-002 | Database-composed filtered/paged query | Code review; page size limited to 10/25/50 | IMPLEMENTED—UNVERIFIED | |
| NFR-USA-001–004 | Role navigation, validation messages, confirmation pages | Manual use of all four actor flows | VERIFIED FOR LESSON SLICE | |
| NFR-ACC-001–003 | Semantic Razor labels/headings, paging links | Keyboard tab-through of login and event pages | PARTIAL | |
| NFR-REL-002, NFR-REL-003 | Validation guards, transactional registration | Negative cases and `RegistrationServiceTests`; concurrent registration test | PARTIAL | |
| NFR-COM-001, NFR-COM-002 | Responsive Razor pages, project CSS | Opera GX (Chromium) at laptop width and a narrowed window (~400px) | PARTIAL | |
| AC-011 | Combined NFR checks above | See rows above | PARTIAL | Not claimed as met until all rows are verified. |
| AC-012 | CD workflow, Azure App Service `cems-app-84509`, Azure SQL | CD run green on 2026-12-11 including smoke test of `/Events` (HTTP 200); public catalog loads on the live URL. Administrator and Organizer sign-in verified on the live URL 2026-12-11 | PARTIAL | Mark VERIFIED after the deployed UC-001–UC-008 run in the demo video. |
| AC-013 | `README.md`, repository layout, `RTM.MD` | README commands follow the repository layout | IMPLEMENTED—UNVERIFIED | Verify with a fresh clone. |
