# Propuesta de migración de seguridad: Spring Boot 4

## Alcance

Esta rama parte de Eventix v1.4.0 después del PR #112. Es una propuesta
independiente de actualización del backend, no una publicación ni un despliegue.

- Java 21 permanece como versión objetivo.
- Spring Boot 4.0.10 gestiona Spring Framework 7.0.11, Spring Security 7.0.9,
  Hibernate 7.2.25.Final y Jackson 3.1.8.
- Tomcat 11.0.29 se fija explícitamente para CVE-2026-118028 (el BOM de
  Spring Boot 4.0.10 gestiona 11.0.27).
- Se sustituyen los starters de MVC, OAuth2 y Flyway por sus módulos de Boot 4;
  se adaptan MockMvc, Testcontainers 2 y la serialización de Apple/Google Wallet.
- Se mantienen los perfiles, la arquitectura monolítica modular, SQL Server,
  H2 para Render, Thymeleaf, los controles de seguridad y las migraciones V1–V36.
- Las excepciones CVE-2026-47884 y CVE-2026-47890 se retiran de Trivy:
  el objetivo es sustituir las bibliotecas afectadas, no silenciar el escaneo.

## Validación local (27 de diciembre de 2026)

- `mvn test-compile`: 450 archivos de producción y 251 archivos de pruebas
  compilados con Java 21.
- `mvn test` (selección local sin los 16 contextos que requieren SQL Server):
  468 pruebas, 0 fallos, 0 errores y 0 omitidas. Incluye las 5 pruebas del
  perfil Render con H2 (renderizado, catálogo, filtros y health), las pruebas
  MockMvc y las pruebas de Wallet.
- Sin Docker local; no se afirma que CI, las migraciones SQL Server ni Trivy
  hayan sido aprobados todavía.

## Criterios antes del merge

- [ ] Maven `clean verify` en CI con SQL Server y Flyway, incluyendo autorización,
  persistencia, concurrencia y cobertura.
- [ ] Docker Compose: arranque, readiness, reinicio persistente y rotación de credenciales.
- [ ] Chromium: navegación pública, flujos de administrador y capturas.
- [ ] Dependency review y Trivy HIGH/CRITICAL sin nuevas excepciones.
- [ ] Revisar resultados y aprobar el merge de manera expresa.

Render despliega automáticamente `main`; por ello, no fusionar hasta revisar
estos controles. La validación de Wallet con credenciales reales y la
habilitación de pagos comerciales están fuera de alcance; no se deben activar
en la demostración pública. No se modifican migraciones aplicadas.

## Reversión

Antes de fusionar, basta mantener o cerrar esta propuesta. Si se aprueba y
más adelante se detecta una regresión, revertir el commit de integración
en una nueva rama y validar CI antes de redeplegar. No borrar la base ni
cambiar su historial de Flyway.

Referencias:
- https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide
- https://tomcat.apache.org/security-11.html
