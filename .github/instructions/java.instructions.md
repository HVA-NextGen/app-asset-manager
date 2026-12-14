---
applyTo: "**/*.java,**/pom.xml,**/*.properties,**/*.yml,**/*.yaml"
---

# Java conventions for this factory line

- Keep the Maven module structure (`web`, `worker`) unless a slice says otherwise.
- Use constructor injection; no field injection in new code.
- Configuration comes from `application*.properties` / `application*.yml` and environment
  variables. No credentials in these files – use managed identity (azure-passwordless skill).
- Keep the `dev` style local profile working (local file system storage) for developers.
- Logging: SLF4J, parameterized messages, never log file contents, tokens or personal data.
- Tests: JUnit 5, Mockito, `@WebMvcTest` for controllers. Integration tests that need Docker
  are tagged `@Tag("integration")`.
- After the Spring Boot 3 upgrade: `jakarta.*` namespaces only; Spring Security uses a
  `SecurityFilterChain` bean (no `WebSecurityConfigurerAdapter`).
- Raise `<java.version>` in the root `pom.xml` when the runtime changes – CI picks its JDK
  from that value.
