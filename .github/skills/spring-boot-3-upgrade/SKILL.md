---
name: spring-boot-3-upgrade
description: Step-by-step procedure for upgrading a Spring Boot 2.x / Java 8 application to Spring Boot 3.x on Java 21, including the javax-to-jakarta migration. Use for the runtime upgrade slice.
---

# Spring Boot 2.7 / Java 8 → Spring Boot 3.x / Java 21

## Procedure

1. **Baseline.** Run `./mvnw -B -ntp verify` on the current JDK and record the result.
2. **Java first.** Set `<java.version>21</java.version>` in the root `pom.xml`; build with JDK 21
   and fix compile errors that come from the JDK change only.
3. **Spring Boot 3.** Raise the `spring-boot-starter-parent` version to the newest 3.x release
   supported by the libraries in use. Automated recipes help:
   - OpenRewrite (no pom change needed):
     `./mvnw -B -U org.openrewrite.maven:rewrite-maven-plugin:run -Drewrite.recipeArtifactCoordinates=org.openrewrite.recipe:rewrite-spring:RELEASE -Drewrite.activeRecipes=<recipe>`
     with the newest `org.openrewrite.java.spring.boot3.UpgradeSpringBoot_3_x` recipe
     (check the exact name at docs.openrewrite.org before running).
   - Review every automated change; do not commit what you do not understand.
4. **javax → jakarta.** `javax.persistence`, `javax.servlet`, `javax.validation`,
   `javax.annotation` → `jakarta.*`. Leave `javax.crypto`, `javax.net`, `javax.sql` alone –
   they belong to the JDK.
5. **Common breaking changes.**
   - Spring Security 6: replace `WebSecurityConfigurerAdapter` with a `SecurityFilterChain` bean.
   - Hibernate 6: check ID generation strategies and native queries.
   - Renamed properties: add `spring-boot-properties-migrator` temporarily, fix the warnings,
     then remove it.
   - Third-party libraries (AWS SDK, AMQP clients, Thumbnailator or other imaging libraries):
     move to versions that support Spring Boot 3 / Java 21.
6. **Prove it.** All characterization tests from the safety-net slice pass unchanged.
7. **Evidence.** List version changes (before → after) and every behavior test in the
   evidence file.

## Do not

- Do not swap infrastructure (S3, RabbitMQ, PostgreSQL) in this slice – later slices do that.
- Do not suppress deprecation warnings wholesale.
