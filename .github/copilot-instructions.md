# Modernization factory – repository instructions

This repository is a production line of the **HVA-NextGen modernization factory** (kit v1.0).
The shared custom agents live in the organization (`HVA-NextGen/.github-private/agents`).
This file, `.github/instructions/` and `.github/skills/` carry the app-specific knowledge.

## Factory app profile

| Item | Value |
|---|---|
| Application | asset-manager – `web` (upload and view images) and `worker` (creates thumbnails), imported from Azure-Samples/java-migration-copilot-samples (MIT) |
| Legacy stack | Java 8, Spring Boot 2.7.x, Maven multi-module (`web`, `worker`) with Maven Wrapper |
| Build and test | `./mvnw -B -ntp verify` – use the JDK that matches `<java.version>` in the root `pom.xml` (the agent environment has JDK 8 and 21; look for `$JAVA_HOME_8_X64` / `$JAVA_HOME_21_X64`) |
| Legacy dependencies | AWS S3 (access key), RabbitMQ with a retry queue (password), PostgreSQL (password); local file system storage in the dev profile |
| Target | Java 21, Spring Boot 3.x, Azure Blob Storage, Azure Service Bus, Azure Database for PostgreSQL Flexible Server – all with managed identity – on Azure Container Apps |
| Evidence | `docs/modernization/` |
| Fallback branches (read-only) | `reference/java-upgrade`, `reference/migrated`, `reference/deployed` |

## Rules for every agent and every pull request

1. One slice per pull request, linked to its issue (`Closes #<number>`).
2. Preserve the documented behaviors (`BH-xx` in `docs/modernization/01-discovery.md`) and
   prove it with tests.
3. Keep `main` releasable: the **build-and-test** check must pass.
4. No secrets, keys or passwords in code, configuration, tests or docs. Azure access is
   passwordless (managed identity).
5. Do not modify factory-owned files unless the issue explicitly asks:
   `.github/workflows/**`, `.github/agents/**`, `.github/skills/**`,
   `.github/instructions/**`, this file.
6. Describe every pull request with the **factory-evidence** skill.
7. Never push to `reference/*` branches.

## Review guidance (also used by Copilot code review)

Flag: secrets or keys; skipped, deleted or weakened tests; swallowed exceptions;
`javax.*` imports left after the Spring Boot 3 upgrade; hard-coded endpoints or credentials;
missing validation on the upload endpoint (file type, size); changes outside the slice scope.
