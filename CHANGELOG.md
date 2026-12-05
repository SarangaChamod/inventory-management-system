# Changelog

All notable changes to this project are recorded here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Newest first.
Record only verified changes. Detailed progress and session notes live in `.plan`.

## [Unreleased]
### Added
- Project initialised: `.plan`, `PROJECT_CONTEXT.md`, `CHANGELOG.md`, `README.md`, `.gitignore` (2026-11-16).
- Store Management REST API v1.0.0 (2026-11-16):
  - Product CRUD, search by name, filter by category, stock check, case-insensitive unique SKU.
  - Category CRUD with unique names.
  - Inventory increase/decrease with row locking and no negative stock (409 on insufficient stock).
  - Consistent JSON error responses via `@RestControllerAdvice`; Jakarta validation.
  - Flyway migration `V1__create_store_schema.sql`; Hibernate `ddl-auto: validate`.
  - Actuator `/actuator/health` (with DB status, no details) and `/actuator/info`.
  - Springdoc OpenAPI / Swagger UI.
  - Multi-stage non-root Dockerfile with HEALTHCHECK, `.dockerignore`, `docker-compose.yml`, `.env.example`.
  - GitHub Actions `devsecops.yml`: Gitleaks, Maven tests, Trivy fs/image scans, Docker smoke test, GHCR publish.
  - 63 tests (service, controller, repository, integration), all passing with `mvn verify`.
  - Maven wrapper (`mvnw`, `mvnw.cmd`, Maven 3.9.9).

### Changed
- Removed the unused OIDC trust-policy reference file and cleaned local temporary tools, logs, and generated build output; retained all tests and CI configuration (2026-12-05).
- Upgraded to Spring Boot 4.0.10 / Spring Framework 7.0.11, Tomcat 11.0.29, PostgreSQL JDBC 42.7.15, and springdoc 3.0.3 to replace vulnerable dependencies while retaining Java 17. Adapted validation, query, JSON configuration, and test APIs; all 63 tests and timestamp compatibility checks pass. Container scan and ECR publishing verified by successful Actions run 47551305643 (2026-12-05).
- Switched ECR publishing from OIDC to dedicated IAM user credentials in GitHub Secrets; removed OIDC diagnostics and token permission, added configuration/account checks and manual workflow runs. Added a repository-scoped IAM policy and setup guide (2026-12-05). Credentials configured with user approval; ECR publishing verified in Actions run 47551305643 without activating advanced features.

### Fixed
- Refresh Alpine runtime packages during Docker builds to obtain BusyBox and OpenSSL security patches missing from the upstream Temurin image; enforced HIGH/CRITICAL container scan passes in Actions run 47551305643 (2026-12-05).
- CI now packages the exact tested JAR through a pinned artifact upload/download pair and a dedicated Docker target, avoiding dependency resolution failures in the separate Maven build container. Default local multi-stage Docker builds remain available (2026-12-05).
- Added JaCoCo XML coverage reporting for SonarCloud and upgraded the vulnerable Sonar scanner action to the pinned v6 release. All 63 tests pass with 236/275 application lines covered locally; SonarCloud quality gate passes in Actions run 47551305643 (2026-12-05).
- Defaulted AWS publishing to the verified ECR region (`ap-southeast-2`) when no region setting exists, and derived the registry from ECR login instead of a mismatched hardcoded account (2026-12-05).
- Limited GitHub Actions OIDC write permission to the AWS publishing job to address SonarCloud security rule `githubactions:S8233` (2026-12-05).
