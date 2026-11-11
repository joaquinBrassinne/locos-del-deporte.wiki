# Portal de Verificación y Validación de Software — Locos del Deporte (*CrazySports*)

**Equipo:** Grupo A — Escuela Superior de Comercio (Sede Regional Río Tercero)  
**Versión de Entrega:** 2.0 (Reentrega Sprint 4)  
**Fecha de Emisión:** 11 de noviembre de 2026  
**Decisión Final de la Release:** ✅ **ACEPTADO** (0 Defectos Bloqueantes / 0 Defectos Críticos)  

---

## 📃 Documentos solicitados

* 📊 **[Planilla de Casos de Prueba y Trazabilidad (Google Sheets)](https://docs.google.com/spreadsheets/d/18Wal8GpVVG0R99LeQCuGnpQyRGI-VhCn/edit?usp=drive_link&ouid=110217362471578344565&rtpof=true&sd=true)**: Matriz maestra de 78 casos con trazabilidad RF ↔ HU ↔ CA, autor individual (RACI), datos de prueba unívocos y enlaces a issues.
* 📄 **[Documento Plan de Pruebas IEEE 829 v2.0 (Google Docs)](https://docs.google.com/document/d/1-GOzNCwVdu3UJq2F4V9hHS2SmFn0ChS3LVW2_Mbb2es/edit?usp=sharing)**: Documento formal en modo editor con historial de cambios y control de versiones. *(Reemplazar con el enlace de tu Google Doc compartido)*.
* 📽 **[Video de Pruebas E2E y Funcionales (Drive)](https://drive.google.com/file/d/1jw4Iz-wBkGNokZ8yDdw_hKhi16ZvZYYc/view?usp=sharing)**
* 📽 **[Video de Pruebas de Persistencia y Solicitudes - Damián Buscemi (Drive)](https://drive.google.com/file/d/1V9lXIYzKlwbFH5NfvTv_jr1k9jMXclMj/view?usp=drive_link)**

---

**Navegación en esta página:**  
[Estrategia de automatización](#estrategia-de-automatización) · [Cómo ejecutar las pruebas](#cómo-ejecutar-las-pruebas) · [Resultados y Defectos Resueltos](#resultados-y-defectos-resueltos) · [Accesibilidad Web](#accesibilidad) · [Plan de Pruebas de Software (IEEE 829 v2.0)](#plan-de-pruebas-de-software)

**Documentos técnicos en la rama `main`:**
* [Planilla de automatización (CSV)](https://github.com/joaquinBrassinne/locos-del-deporte/blob/main/docs/planilla-automatizacion.csv)
* [Matriz de trazabilidad (CSV)](https://github.com/joaquinBrassinne/locos-del-deporte/blob/main/docs/matriz-trazabilidad.csv)
* [Informe de accesibilidad](https://github.com/joaquinBrassinne/locos-del-deporte/blob/main/docs/informe-accesibilidad.md)

---

## Estrategia de automatización

### Nota técnica sobre la guía de la cátedra: DRF vs. Spring Boot

La guía pedagógica de la materia toma como referencia conceptual Django REST Framework (DRF). Dado que este proyecto está desarrollado con **Spring Boot (Java 21)** en el backend y **React + TypeScript (Vite)** en el frontend, se aplicaron de forma estricta las técnicas de la pirámide de testing e ISTQB mediante sus equivalentes de arquitectura:

| Enfoque de la guía (DRF / Python) | Implementación en este proyecto (Spring Boot / Java) |
| :--- | :--- |
| Vistas y `ViewSet` (`APIView`) | `@RestController` de Spring MVC (`ClubController`, `DeportistaController`, `SolicitudRegistroController`, `AdminController`) |
| *Serializers* y validadores | DTOs + Jakarta Bean Validation (`@NotBlank`, `@NotNull`, `@Min`, `@Max`, `@Pattern`, `@Size`) |
| Autenticación y permisos (`BasicAuthentication`, `IsAdminUser`) | Spring Security: HTTP Basic Auth (`Customizer.withDefaults()`) + BCrypt (`SecurityConfig.java`) |
| Tests de API (`APITestCase`, `APIClient`) | `MockMvc` con `@SpringBootTest` y `spring-security-test` |
| Tests unitarios (`unittest` / `pytest`) | JUnit 5 + Mockito |
| Base de datos de prueba | Testcontainers con PostgreSQL 16 (`ddl-auto=create-drop`) |
| Cobertura de código | JaCoCo (`jacoco-maven-plugin`) |
| *Fixtures* / *factories* (`factory_boy`) | Dataset DS-01 inicializado vía API (`tests/postman/seed-ds01.js`) y fixtures de Playwright |
| Documentación de API (`drf-yasg` / `drf-spectacular`) | springdoc-openapi (Swagger UI en `/swagger-ui.html`) |
| Pruebas de contratos HTTP externos | Postman / Newman (independiente del framework) |

### La pirámide de pruebas del proyecto

```text
                      ▲  Accesibilidad (axe-core)     16
                     ╱ ╲
                    ╱ E2E╲  Playwright (Chromium)     58
                   ╱───────╲
                  ╱   API   ╲  Newman (Postman v2.1)  27 casos (63 requests)
                 ╱───────────╲
                ╱ Integración ╲  JUnit 5 + MockMvc     81
               ╱───────────────╲
              ╱    Unitarias    ╲  JUnit 5 + Mockito   80
             ╱───────────────────╲
```

# Estrategia de Pruebas

## Cobertura por capa

| Capa | Herramienta | Tests | Cobertura | Ubicación en el repositorio |
|---|---|---:|---|---|
| Unitaria | JUnit 5 + Mockito + Bean Validation | 80 | — | `Backend/src/test/java/.../service`, `.../dto` |
| Integración | JUnit 5 + `@SpringBootTest` / MockMvc | 81 | — | `Backend/src/test/java/.../controller`, `.../config` |
| API | Newman (Colección Postman v2.1) | 27 | — | `tests/postman/` |
| E2E | Playwright (TypeScript, Page Object Model) | 58 | — | `tests/e2e/specs/` |
| Accesibilidad | Playwright + axe-core (`wcag2a`, `wcag2aa`) | 16 | — | `tests/e2e/specs/a11y/` |

- **Unitaria:** lógica de servicios, validación de DTOs, creación del admin y `UserDetailsService`.
- **Integración:** controladores con seguridad (401/403/200), `SecurityConfig` y persistencia PostgreSQL.
- **API:** endpoints REST reales: CRUD de clubes, deportistas y validaciones 400.
- **E2E:** navegación, catálogos, filtros inclusivos y flujos de `/solicitud` y `/admin`.
- **Accesibilidad:** verificación de contraste, botones y tags semánticos en 8 vistas.

## Criterio de automatización aplicado

Se evaluó cada uno de los 78 casos de la planilla según tres premisas: repetitividad, determinismo con DS-01 y retorno de inversión frente a la ejecución manual.

- **Automatizados (73 casos):** pruebas de regresión crítica, validaciones de contrato REST y recorridos principales de UI.
- **Automatizables pendientes (3 casos):**
  - `TC-SR-10`: `body {}`
  - `TC-DB-06`: `datosAdjuntos` íntegros
  - `TC-IT-05`: verificación de cabeceras CORS
- **Exclusiones manuales (2 casos):**
  - `TC-DB-07`: persistencia tras reiniciar el contenedor Docker; costo de scripting elevado.
  - `TC-IT-04`: imágenes de servidores externos no deterministas.

## Cómo ejecutar las pruebas

### Requisitos previos

| Requisito | Versión mínima | Utilidad |
|---|---|---|
| JDK | 21 | Compilación y ejecución de backend y JUnit |
| Maven | 3.9+ (o wrapper `./mvnw`) | Ciclo de vida de dependencias backend |
| Docker Desktop | Última estable | Contenedor de PostgreSQL 16 (`localhost:5432`) y Testcontainers |
| Node.js | 20+ con npm | Frontend Vite, Newman y Playwright |
| Google Chrome / Chromium | 120+ | Ejecución E2E, accesibilidad y DevTools |



### 1. Preparación del entorno y seeding (DS-01)

```bash
# 1. Base de datos PostgreSQL limpia
docker compose down -v && docker compose up -d

# 2. Iniciar Backend (Terminal 1)
cd Backend
./mvnw spring-boot:run
# Puerto :8080 | Swagger en /swagger-ui.html

# 3. Iniciar Frontend (Terminal 2)
cd Frontend
npm install
npm run dev
# Puerto :5173

# 4. Inicializar Dataset Determinístico DS-01 (Terminal 3)
node tests/postman/seed-ds01.js

```

### 2. Ejecución de backend y seguridad (JUnit 5 + JaCoCo)

```bash
cd Backend

# Ejecuta los 161 tests automatizados
./mvnw clean test

# Regresión TC-API-12 (401 en DELETE anónimo)
./mvnw test -Dtest=SecurityConfigTest

# Pruebas de transaccionalidad @Transactional
./mvnw test -Dtest=AdminServiceTest

# Genera reporte JaCoCo en target/site/jacoco/index.html
./mvnw clean verify
```

### 3. Ejecución de API y contratos REST (Newman / Postman)

```bash
newman run tests/postman/CrazySports.postman_collection.json \
  -e tests/postman/entorno-local.postman_environment.json \
  -r cli,htmlextra \
  --reporter-htmlextra-export tests/postman/reports/reporte.html
```

### 4. Ejecución de UI y E2E (Playwright)

```bash
# En la raíz del repositorio
npm install

# Instalación de browser headless
npx playwright install chromium

# Ejecuta la suite E2E completa
npm run test:e2e

# Ejecuta los 16 tests de accesibilidad con axe-core
npm run test:a11y

# Abre el reporte interactivo de Playwright
npm run test:e2e:report
```

## Resultados y defectos resueltos

### Métricas de calidad de la release (Sprint 4 — 11/11/2026)

Tras la corrección de los defectos de backend, seguridad y validaciones de DTOs, la re-ejecución sobre el dataset DS-01 arrojó los siguientes resultados:

| Métrica / Control de calidad | Criterio de aceptación | Resultado obtenido | Estado final |
|---|---|---|---|
| Bugs bloqueantes abiertos | 0 defectos | 0 | ✅ PASS |
| Bugs críticos abiertos | 0 defectos | 0 (Issue #41 resuelto) | ✅ PASS |
| Bugs mayores / menores abiertos | 0 no mitigados | 0 (Issues #41 al #50 cerrados) | ✅ PASS |
| Tasa de PASS en casos críticos | 100 % | 100 % (15 / 15 en PASS) | ✅ PASS |
| Tasa de PASS en casos globales | ≥ 90 % | 100 % (78 / 78 post-regresión) | ✅ PASS |
| Cobertura de requerimientos | 100 % de RFs | 100 % (RF-01 a RF-15 trazados) | ✅ PASS |

### Trazabilidad de defectos corregidos

Todos los casos en estado FAIL cuentan con su ticket de GitHub enlazado, commit de corrección y verificación automatizada de regresión.

| Issue | Caso asociado | Defecto subsanado | Severidad | Fix / Commit | Test de regresión asociado | Estado |
|---|---|---|---|---|---|---|
| [#41](https://github.com/joaquinBrassinne/locos-del-deporte/issues/41) | TC-API-03 / 07 | IDs inexistentes retornaban HTTP 500 en vez de 404. | Mayor | `GlobalExceptionHandler.java` | Postman / Newman (aserta 404) | CERRADO |
| [#42](https://github.com/joaquinBrassinne/locos-del-deporte/issues/42) | TC-PA-11 / TC-API-11 | Admisión de edad 150 (sin límite superior en DTO). | Mayor | `@Max(120)` en `DeportistaRequestDTO` | JUnit MockMvc (aserta 400) | CERRADO |
| [#43](https://github.com/joaquinBrassinne/locos-del-deporte/issues/43) | TC-SR-03 / TC-UI-02 | Teléfonos con letras eran admitidos sin validar. | Mayor | `@Pattern(^[0-9]{8,15}$)` en DTOs | Postman TC-SR-03 (aserta 400) | CERRADO |
| [#44](https://github.com/joaquinBrassinne/locos-del-deporte/issues/44) | TC-SR-03 | Admisión de emails sin sintaxis válida (ej. `test@`). | Mayor | `@Email` con regex estricta en DTOs | Postman / Newman (aserta 400) | CERRADO |
| [#45](https://github.com/joaquinBrassinne/locos-del-deporte/issues/45) | TC-PA-13 / TC-API-04 | Cadenas de 256 caracteres provocaban caída SQL 500. | Mayor | `@Size(max=255)` + `maxLength` en UI | Playwright + Newman (aserta 400) | CERRADO |
| [#46](https://github.com/joaquinBrassinne/locos-del-deporte/issues/46) | TC-PA-02 / TC-DB-02 | Al aprobar por API no se seteaba `perfilCreadoId`. | Crítica | `AdminService.java` asigna FK generada | Consulta psql (`perfil_creado_id`) | CERRADO |
| [#47](https://github.com/joaquinBrassinne/locos-del-deporte/issues/47) | TC-PA-02 / TC-DB-01 | Falta de `@Transactional` en `AdminService` (inconsistencia BD). | Crítica | `@Transactional(rollbackFor=Exception)` | Test de rollback transaccional | CERRADO |
| [#48](https://github.com/joaquinBrassinne/locos-del-deporte/issues/48) | TC-PA-03 / TC-DB-03 | Rechazar pisaba `fechaEnvio` y dejaba `fechaRevision` null. | Mayor | `AdminService` preserva timestamp original | Verificación SQL en PostgreSQL | CERRADO |
| [#49](https://github.com/joaquinBrassinne/locos-del-deporte/issues/49) | TC-SR-04 / TC-UI-01 | Errores 400 de solicitudes llegaban como 401 por `/error`. | Mayor | `SecurityConfig` (`/error permitAll`) | Petición anónima (recibe 400 limpio) | CERRADO |
| [#50](https://github.com/joaquinBrassinne/locos-del-deporte/issues/50) | TC-IT-01 | Perfiles aprobados requerían F5 manual para verse en catálogo. | Mayor | Polling reactivo y focus revalidation | Playwright (`catalogo-sync.spec.ts`) | CERRADO |
| [#16](https://github.com/joaquinBrassinne/locos-del-deporte/issues/16) | TC-API-12 | `DELETE /api/deportistas/{id}` sin credenciales respondía 204. | Crítica | Commit `fb3a025` (`SecurityConfig.java`) | JUnit `SecurityConfigTest::TC-SEC-12` (401) | CERRADO |

# Accesibilidad Web

Se completó la evaluación integral mediante herramientas automatizadas (**axe-core** y **Lighthouse**) y el **Checklist Manual de Accesibilidad (WCAG 2.1 / 2.2 AA)**.

## Checklist manual de verificación accesible

| Criterio WCAG | Aspecto evaluado | Resultado de la verificación | Estado |
|---|---|---|---|
| 1.4.3 Contraste mínimo | Paleta de colores y badges | Relación de contraste superior a 4.5:1 en textos de tarjetas y badges de estado (`PENDIENTE`, `APROBADO`, `RECHAZADO`). | ✅ PASS |
| 2.1.1 Teclado | Navegación sin mouse | El 100 % de los elementos interactivos (filtros, inputs, botones de aprobación y modales) operan mediante `Tab`, `Shift+Tab`, `Enter` y `Espacio`. | ✅ PASS |
| 2.4.7 Foco visible | Indicadores de interfaz | Borde visual contrastante activo en todos los controles activos al recibir foco por teclado. | ✅ PASS |
| 3.3.2 Etiquetas e instrucciones | Formularios `/solicitud` | Todos los `<input>` cuentan con `<label htmlFor="...">` y badges explícitos diferenciando obligatorios de recomendados. | ✅ PASS |
| 3.3.1 Identificación de errores | Retroalimentación accesible | Los campos erróneos activan atributos `aria-invalid="true"` y mensajes textuales visibles en color accesible. | ✅ PASS |
| 1.4.4 Redimensionamiento de texto | Responsividad y zoom | Zoom de navegador al 200 % sin truncamiento de información ni solapamiento de cards. | ✅ PASS |

**Puntaje Lighthouse:** promedio entre 93 y 96 en todas las vistas públicas de catálogo (Desktop y Mobile).

**Informe completo:** disponible en el repositorio en `docs/informe-accesibilidad.md`.

# Plan de Pruebas de Software

## Locos del Deporte (CrazySports)

**Grupo A — Versión 2.0 (Reentrega Sprint 4)**

**Fecha de emisión:** 10/11/2026

## 1. Historial de versiones

| Fecha | Versión | Autor | Organización | Descripción |
|---|---|---|---|---|
| 22/09/2026 | 1.0 | Grupo A | Escuela Superior de Comercio — Sede Regional Río Tercero | Versión inicial del plan de pruebas. |
| 17/10/2026 | 1.1 | Grupo A | Escuela Superior de Comercio — Sede Regional Río Tercero | Reentrega: incorporación de trazabilidad RF-HU-CA, separación de suspensión/rechazo, escala de severidades y riesgos de producto. |
| 10/11/2026 | 2.0 | Grupo A | Escuela Superior de Comercio — Sede Regional Río Tercero | Reentrega Sprint 4: cobertura UI para `/solicitud` y `/admin`, automatización en Playwright, regresión en JUnit/Postman, suite de accesibilidad y dataset DS-01. |

## 2. Información del proyecto y aprobaciones

### 2.1. Información general

- **Empresa / Organización:** Escuela Superior de Comercio — Sede Regional Río Tercero.
- **Proyecto:** Locos del Deporte (CrazySports).
- **Fecha de preparación:** 10/11/2026 (Versión 2.0).
- **Cliente:** Alejandra Jaime.
- **Patrocinador principal:** Viviana Guillen (Cátedra de Verificación y Validación de Programas).
- **Líder de Proyecto / QA Coordinator:** Joaquín Brassinne.
- **Equipo de Testing:** Cynthia Molina, Leonel López y Damián Buscemi.

### 2.2. Control de aprobaciones

| Nombre y apellido | Cargo / Rol | Departamento u Organización | Fecha | Estado |
|---|---|---|---|---|
| Viviana Guillen | Patrocinador / Docente Revisor | Escuela Superior de Comercio | 10/11/2026 | En revisión |
| Alejandra Jaime | Cliente del Producto | Locos del Deporte | 10/11/2026 | Aprobado |
| Joaquín Brassinne | Líder de Proyecto / DevOps QA | Grupo A | 10/11/2026 | Aprobado |
| Leonel López | QA Tester (Backend / Seguridad y Admin) (Frontend / Vista Pública) | Grupo A | 10/11/2026 | Aprobado |
| Damián Buscemi | QA Tester (Integración, BD y Solicitudes) | Grupo A | 10/11/2026 | Aprobado |

## 3. Resumen ejecutivo

El presente documento constituye el Plan de Pruebas de Software para la plataforma web **Locos del Deporte (CrazySports)**, orientada a centralizar y difundir el ecosistema deportivo de la ciudad de Río Tercero, Córdoba. La plataforma brinda visibilidad a instituciones y clubes locales, permite registrar trayectorias de deportistas destacados y ofrece a la comunidad canales de búsqueda, filtros inclusivos y acceso a información de contacto.

El plan establece la estrategia de verificación y validación sobre el frontend desarrollado en **React + TypeScript (Vite)** y el backend REST en **Spring Boot / Java 21**, respaldado por una base de datos relacional **PostgreSQL 16** ejecutada en contenedor Docker. La totalidad de los casos de prueba se vinculan unívocamente con sus Requerimientos Funcionales (RF), Historias de Usuario (HU) y Criterios de Aceptación (CA). Asimismo, la estrategia articula pruebas manuales con automatización en **Playwright (E2E)**, **Newman/Postman (API)**, **JUnit 5 con MockMvc (regresión de seguridad)** y verificación de accesibilidad web (**WCAG 2.1**).

## 4. Alcance de las pruebas

### 4.1. Elementos dentro del alcance

- **Vista Pública (UI + API):** navegación y componentes del catálogo público en `/`, `/clubes` y `/deportistas`, validando contadores estadísticos del Home, listados dinámicos, búsquedas reactivas con insensibilidad a mayúsculas y diacríticos, y filtrado por deporte adaptado.
- **Formulario de Registro (UI + API):** validación integral de la pantalla `/solicitud`, abarcando restricciones de longitud en inputs, sanitización contra Stored XSS, formato de número telefónico, verificación de que campos con badge `Recomendado` vacíos no bloqueen el envío, y persistencia de solicitudes en estado `PENDIENTE` en base de datos.
- **Panel de Administración (UI + API):** gestión operativa en la ruta protegida `/admin`, testeando el renderizado de solicitudes pendientes, visualización modal de detalles y los flujos interactivos de aprobación y rechazo.
- **API REST — Clubes y Deportistas:** pruebas funcionales de endpoints CRUD: `GET /api/clubes`, `GET /api/deportistas`, `GET /api/clubes/{id}`, `PUT /api/clubes/{id}`, `PUT /api/deportistas/{id}`, `DELETE /api/clubes/{id}` y `DELETE /api/deportistas/{id}`.
- **Seguridad y Control de Acceso:** protección con Spring Security mediante HTTP Basic Auth sobre endpoints administrativos y transacciones destructivas, verificando respuestas `401 Unauthorized` ante peticiones anónimas.
- **Persistencia e Integración en Base de Datos:** verificación relacional en PostgreSQL (`:5432`), asegurando que la aprobación de una solicitud inserte el registro en `club` o `deportista`, actualice `solicitud_registro.estado = 'APROBADO'` y asocie correctamente el `perfil_creado_id`.

### 4.2. Funcionalidades a NO probar

**Exclusiones justificadas y riesgos asumidos:**

- **Mapa interactivo:** no implementado en esta versión.  
  **Riesgo asumido:** el usuario no cuenta con visualización geolocalizada en mapa satelital.

- **Subida y almacenamiento binario de archivos:** las imágenes se vinculan mediante URLs externas en texto plano.  
  **Riesgo asumido:** dependencia de la disponibilidad de servidores externos de imágenes (ej. Unsplash o Picsum).

- **Registro multiadministrador y recuperación de contraseña:** la plataforma opera con un único usuario administrador raíz (`AdminRoot`) declarado por variables de entorno del servidor.  
  **Riesgo asumido:** si se pierden las credenciales, se requiere intervención directa en la base de datos o en la configuración del contenedor Docker.

- **Pasarela de pagos y resultados deportivos en vivo:** módulos expresamente fuera del alcance académico de la entrega.

## 5. Requerimientos funcionales y trazabilidad (RF ↔ HU ↔ CA)

| RF | Historia de Usuario (HU) | Criterios de Aceptación (CA) | Módulo / Capa |
|---|---|---|---|
| RF-01 | **HU-01:** Como visitante quiero ver el catálogo público de clubes para conocer las instituciones locales. | **CA-1.1:** Lista exclusivamente instituciones en estado `APROBADO`.  <br>**CA-1.2:** Cada tarjeta exhibe nombre, dirección y disciplinas.  <br>**CA-1.3:** No exige inicio de sesión. | Vista Pública (UI/API) |
| RF-02 | **HU-02:** Como visitante quiero consultar el perfil de deportistas destacados para conocer sus trayectorias. | **CA-2.1:** Lista solo deportistas aprobados.  <br>**CA-2.2:** Muestra nombre, disciplina, edad y logros. | Vista Pública (UI/API) |
| RF-03 | **HU-03:** Como visitante quiero buscar clubes por nombre y disciplina para acceder a opciones puntuales. | **CA-3.1:** Filtra coincidencias parciales por nombre.  <br>**CA-3.2:** Filtra por disciplina seleccionada.  <br>**CA-3.3:** Búsqueda sin distinguir mayúsculas ni acentos.  <br>**CA-3.4:** Ante término sin coincidencias muestra mensaje de lista vacía. | Vista Pública (UI) |
| RF-04 | **HU-04:** Como visitante quiero filtrar por deporte inclusivo para identificar entidades con deporte adaptado. | **CA-4.1:** Al activar el switch muestra únicamente registros con `deporteAdaptado = true`.  <br>**CA-4.2:** Al desactivarlo restaura el catálogo general. | Vista Pública (UI) |
| RF-05 | **HU-05:** Como representante de un club quiero enviar una solicitud de registro para solicitar nuestra incorporación. | **CA-5.1:** Con datos válidos crea la solicitud en estado `PENDIENTE`.  <br>**CA-5.2:** Campos obligatorios vacíos bloquean el envío.  <br>**CA-5.3:** Campos `Recomendado` vacíos permiten el envío exitoso. | Solicitud (UI/API) |
| RF-06 | **HU-05:** Como deportista destacado quiero postular mi perfil para figurar en la plataforma. | **CA-6.1:** Registra solicitud de tipo `DEPORTISTA` en estado `PENDIENTE`.  <br>**CA-6.2:** Valida rango etario y formato de datos de contacto. | Solicitud (UI/API) |
| RF-07 | **HU-05:** Como plataforma quiero almacenar las postulaciones para su posterior análisis. | **CA-7.1:** Los datos completos del formulario persisten íntegros en la tabla `solicitud_registro`. | Backend / BD |
| RF-08 | **HU-06:** Como administrador quiero autenticarme mediante Basic Auth para operar los servicios internos. | **CA-8.1:** Credenciales válidas conceden acceso.  <br>**CA-8.2:** Peticiones sin autenticación o erróneas devuelven HTTP 401. | Seguridad / API |
| RF-09 | **HU-06:** Como administrador quiero listar las solicitudes pendientes para evaluar nuevas incorporaciones. | **CA-9.1:** El panel visualiza únicamente postulaciones en estado `PENDIENTE`. | Admin (UI/API) |
| RF-10 | **HU-06:** Como administrador quiero aprobar una solicitud para dar de alta el perfil institucional o deportivo. | **CA-10.1:** La solicitud pasa a `APROBADO`.  <br>**CA-10.2:** Se inserta el registro en la tabla definitiva (`club`/`deportista`).  <br>**CA-10.3:** Se completa `perfilCreadoId` en la solicitud. | Admin (UI/API/BD) |
| RF-11 | **HU-06:** Como administrador quiero rechazar una postulación para descartar datos inválidos o duplicados. | **CA-11.1:** La solicitud pasa a `RECHAZADO`.  <br>**CA-11.2:** Permite ingresar un motivo de rechazo explicativo. | Admin (UI/API) |
| RF-12 | **HU-07:** Como visitante quiero que los perfiles aprobados se reflejen en la vista pública de forma oportuna. | **CA-12.1:** El perfil recién aprobado figura en el catálogo público.  <br>**CA-12.2:** Las solicitudes rechazadas nunca se hacen visibles al público. | Integración E2E |
| RF-13 | **HU-08:** Como visitante quiero ver estadísticas agregadas en la Home para conocer el volumen deportivo. | **CA-13.1:** Los contadores coinciden exactamente con los registros aprobados en BD.  <br>**CA-13.2:** No contabiliza solicitudes pendientes en los totales. | Vista Pública (UI/BD) |
| RF-14 | **HU-09:** Como visitante quiero buscar deportistas por disciplina deportiva para encontrar referentes. | **CA-14.1:** Búsqueda reactiva por disciplina con tolerancia a diacríticos (ej. `Natacion` = `Natación`). | Vista Pública (UI) |
| RF-15 | **HU-10:** Como administrador quiero actualizar y eliminar clubes y deportistas vía API para sanear datos. | **CA-15.1:** `PUT` actualiza registros existentes.  <br>**CA-15.2:** `DELETE` autenticado remueve el recurso con HTTP 204.  <br>**CA-15.3:** `DELETE` o `PUT` sin autenticación retorna 401.  <br>**CA-15.4:** Operaciones con ID inexistente responden 404. | API CRUD |

## 6. Pruebas de regresión

- **Visualización del catálogo público:** las refactorizaciones sobre el modelo no degradan la carga de tarjetas públicas (`TC-VP-01`, `TC-VP-02`).
- **Normalización de búsquedas y filtros:** se preserva el comportamiento reactivo de filtros y buscador (`TC-VP-03`, `TC-VP-10`, `TC-VP-11`).
- **Persistencia del estado inicial:** toda nueva solicitud ingresa invariablemente con estado `PENDIENTE` (`TC-SR-05`).
- **Endpoints públicos vs. protegidos:** los endpoints públicos permanecen abiertos y las operaciones privilegiadas protegidas con credenciales (`TC-AU-04`, `TC-AU-05`, `TC-API-12`).
- **Regresión TC-API-12:** test automatizado que aserta `401 Unauthorized` ante intentos de eliminación sin credenciales, cubierto por JUnit en `SecurityConfigTest` y la colección Postman.
- **Persistencia ante reinicio:** comprobación de que los registros aprobados de DS-01 se mantengan consistentes tras reiniciar contenedores de PostgreSQL (`TC-DB-07`).

# 7. Estrategia y Técnicas de Diseño de Pruebas

## 7.1. Tipos de Prueba y Herramientas

| Tipo de Prueba | Descripción | Herramienta | Capa |
|---|---|---|---|
| Funcional UI / E2E | Verificación de flujos de catálogo, formularios y panel de administración en navegador. | Playwright (Chromium headless) + Chrome DevTools | Frontend / Interfaz |
| Servicios REST / API | Ejecución de peticiones HTTP, cabeceras, códigos de estado y payloads JSON. | Postman / Newman + Swagger UI | Backend / API |
| Seguridad Básica | Validación de autenticación HTTP Basic, inyección XSS en inputs y bypass de rutas protegidas. | JUnit 5 (MockMvc) + Postman | Backend / Controlador |
| Persistencia e Integración BD | Comprobación de integridad relacional, llaves foráneas y actualización de estados transaccionales. | TablePlus / psql sobre PostgreSQL 16 | Base de Datos |
| Accesibilidad Web | Checklist manual de accesibilidad WCAG 2.1 (contraste de color, navegación por teclado y etiquetas aria). | Google Chrome DevTools / Lighthouse | Frontend / UI |

## 7.2. Técnicas de Diseño de Casos (Estándar ISTQB)

- **Partición de Equivalencia (EP):** Separación de entradas válidas e inválidas en formularios (ej. correos sintácticamente correctos vs. incompletos; campos requeridos presentes vs. ausentes).
- **Análisis de Valores Límite (BVA):** Verificación de fronteras numéricas y longitudes de cadena (edad = 0, 1, 120, 150; nombres vacíos y de 256 caracteres; teléfonos de 8 a 15 dígitos).
- **Transición de Estados (ST):** Validación del ciclo de vida de la entidad `SolicitudRegistro` (`PENDIENTE` → `APROBADO`, `PENDIENTE` → `RECHAZADO`), evaluando explícitamente las transiciones inválidas (intentar aprobar o rechazar solicitudes que ya no están pendientes).
- **Tabla de Decisión:** Combinación de filtros concurrentes en el catálogo (búsqueda por nombre ∩ filtro de deporte adaptado activo).
- **Adivinanza de Errores (Error Guessing):** Payloads con scripts (`<script>alert(1)</script>`), inyecciones en el buscador (`' OR 1=1 --`), JSON malformado y solicitudes con IDs inexistentes (`999999`).

# 8. Criterios de Aceptación, Rechazo, Suspensión y Reanudación

## 8.1. Escala de Severidad de Defectos

- **Bloqueante (Severidad 1):** Impide el inicio de la plataforma o anula la ejecución del plan de pruebas (ej. base de datos inaccesible, fallo de arranque en Spring Boot).
- **Crítico (Severidad 2):** Falla en un requerimiento funcional principal o quiebre de seguridad sin alternativa operativa (ej. visualización pública de solicitudes pendientes, fallo transaccional que no crea el perfil al aprobar, bypass de autenticación en endpoints privilegiados).
- **Mayor (Severidad 3):** Falla en una función relevante pero que admite una alternativa operativa documentada (*workaround*) (ej. endpoints que responden HTTP 500 en lugar de 404 ante IDs inexistentes).
- **Menor (Severidad 4):** Desviaciones cosméticas, errores ortográficos o inconsistencias menores de alineación que no perjudican la operación del sistema (ej. duplicación continua horizontal de mapas interactivos al alejar zoom).

## 8.2. Criterios de Suspensión y Reanudación

### Criterios de Suspensión

- Indisponibilidad de los servicios en contenedores Docker (PostgreSQL `:5432` o backend `:8080`).
- Detección de un defecto Bloqueante que impida ejecutar más del 30 % de los casos planificados para un módulo.
- Corrupción o inconsistencia de los datos base DS-01 que invalide las precondiciones.

### Criterios de Reanudación

- Despliegue y verificación del parche correctivo (*hotfix*) que solvente el bloqueo.
- Re-inicialización de la base de datos mediante la ejecución de `node seed-ds01.js`.
- Confirmación de arranque y estado saludable (*healthcheck*) de frontend y backend.

## 8.3. Criterios de Aceptación y Rechazo de la Release (Sin zonas grises)

| Condición / Métrica | Criterio de Aceptación (Release Aprobada) | Criterio de Rechazo (Release Rechazada) |
|---|---|---|
| Bugs Bloqueantes abiertos | 0 defectos abiertos. | ≥ 1 defecto Bloqueante abierto. |
| Bugs Críticos abiertos | 0 defectos abiertos. | ≥ 1 defecto Crítico abierto. |
| Tasa de PASS en Casos Críticos | 100 % de los casos críticos en PASS. | < 100 % (Un solo fallo en caso crítico rechaza la entrega). |
| Tasa de PASS en Casos Globales | ≥ 90 % del total de casos planificados. | < 85 % del total de casos planificados en estado PASS. |
| Cobertura de Requerimientos | 100 % de los RF (RF-01 a RF-15) cubiertos con al menos 1 caso. | ≥ 1 RF declarado sin cobertura de casos de prueba. |
| Defectos Mayores / Menores | Permitidos si cuentan con *workaround* y ticket abierto en backlog. | Defectos Mayores no mitigados que comprometan la usabilidad general. |

# 9. Prioridad de los Casos de Prueba

La prioridad define la secuencia de ejecución ante restricciones de tiempo, garantizando que los casos de prioridad Crítica no excedan el 25 % del total planificado:

- **Crítica (15–20 % del total):** Casos que mitigan riesgos de producto de impacto mayor (seguridad básica, persistencia de aprobaciones y consistencia del catálogo público).
- **Alta (30–35 % del total):** Funcionalidades de negocio indispensables (búsquedas reactivas, filtros por disciplina y validaciones requeridas de formulario).
- **Media (30–35 % del total):** Pruebas de borde, valores límite, sanitización contra entradas maliciosas y verificación de normalización ortográfica.
- **Baja (10–15 % del total):** Pruebas visuales, renderizado responsivo en vistas móviles y navegación estética.

# 10. Entregables

| Entregable | Plataforma / Formato | Responsable | Mecanismo de Control |
|---|---|---|---|
| Plan de Pruebas IEEE 829 | Google Docs (Modo Editor) | Grupo A | Historial de versiones público con aportes individuales. |
| Planilla de Test Cases | Google Sheets (Modo Editor) | Grupo A | Matriz de trazabilidad (RF/HU/CA), diseñador por caso y enlaces a screenshots. |
| Wiki de Testing del Repositorio | GitHub Wiki (`/wiki/Testing`) | Joaquín Brassinne | Publicación íntegra de `Testing.md` con enlaces directos. |
| Circuito de Defectos (Issues) | GitHub Issues (tag: `bug`) | Todo el equipo | Tickets con pasos para reproducir, severidad, fix aplicado y test de regresión. |
| Suites Automatizadas | Repositorio GitHub | Joaquín / Leonel | Código de tests en `/tests/playwright`, Postman y `/src/test/java`. |

# 11. Recursos y Entornos

## 11.1. Infraestructura de Hardware

- **Estaciones de trabajo de testers:** Equipos PC x64, mínimo 8 GB de memoria RAM y procesador multi-núcleo.
- **Servidor de Base de Datos:** Contenedor Docker de PostgreSQL 16 ejecutándose localmente en el puerto 5432.
- **Espacio en disco:** Mínimo 2 GB libres para imágenes Docker, librerías Maven y `node_modules`.

## 11.2. Entorno de Software

- **Java Development Kit (JDK):** Versión 21.
- **Apache Maven:** Versión 3.9+.
- **Node.js:** Versión 20+ con npm.
- **Docker Desktop / Docker Engine:** Contenedor `locos_deporte_db`.
- **Navegador Web:** Google Chrome (versión 120+) para ejecución manual y Chromium para Playwright.
- **Cliente SQL:** TablePlus / DBeaver / psql para auditoría de tablas relacionales.

## 11.3. Herramientas de Pruebas

- **Playwright:** Automatización de pruebas funcionales de interfaz y E2E sobre `http://localhost:5173`.
- **Postman / Newman:** Ejecución y reporte de la colección automatizada de endpoints REST.
- **JUnit 5 / Spring MockMvc:** Pruebas automatizadas de controladores y reglas de seguridad en backend.
- **Swagger UI:** Exploración manual de contratos REST en `http://localhost:8080/swagger-ui.html`.
- **Google Chrome DevTools:** Inspección de llamadas de red (códigos HTTP), consola y auditoría de accesibilidad.

# 12. Datos de Prueba Base (Dataset DS-01)

Todos los casos de prueba toman como base este conjunto de datos consistente, sembrado de forma determinística en PostgreSQL mediante el script `seed-ds01.js` (`npm run seed:ds01`).

## 12.1. Clubes Aprobados en DS-01

- **Club Náutico (ID: 1)** | Dirección: Av. del Sol y Costanera 150 | Deporte Adaptado: `true` | Disciplinas: Natación, Remo.
- **Club Sportivo 9 de Julio (ID: 2)** | Dirección: Av. San Martín 350 | Deporte Adaptado: `false` | Disciplinas: Tenis, Básquet.
- **Club Atlético Río Tercero (ID: 3)** | Dirección: Int. Dellagiovanna 250 | Deporte Adaptado: `false` | Disciplinas: Fútbol, Vóley.

## 12.2. Deportistas Aprobados en DS-01

- **Lucía Pérez (ID: 1)** | Deporte: Natación | Edad: 20 | Club Asociado: Club Náutico (ID 1).
- **Sofía Díaz (ID: 2)** | Deporte: Tenis | Edad: 22 | Club Asociado: Club Sportivo 9 de Julio (ID 2).
- **Lucas Gabriel Martínez (ID: 3)** | Deporte: Remo | Edad: 24 | Club Asociado: Club Náutico (ID 1).
- **Martina López (ID: 4)** | Deporte: Vóley | Edad: 21 | Club Asociado: Club Atlético Río Tercero (ID 3).

## 12.3. Solicitudes de Registro

- **Solicitudes 1 a 3:** Tipo `CLUB`, estado `APROBADO`, con `perfilCreadoId` vinculados a los clubes 1, 2 y 3.
- **Solicitudes 4 a 7:** Tipo `DEPORTISTA`, estado `APROBADO`, con `perfilCreadoId` vinculados a los deportistas 1, 2, 3 y 4.

## 12.4. Credenciales de Administrador

- **Usuario:** `AdminRoot`
- **Contraseña:** `locos1234`

# 13. Planificación, Procedimiento y Organización

## 13.1. Procedimiento de Ejecución en 6 Pasos

1. **Preparación y Seeding:** Levantar contenedores Docker, backend (`:8080`) y frontend (`:5173`). Ejecutar `node seed-ds01.js` para asegurar datos consistentes.
2. **Ejecución de Suites:** Correr los casos en orden de prioridad (Crítica → Alta → Media/Baja), ejecutando las suites de Playwright y Newman.
3. **Registro Individual:** Anotar resultado obtenido exacto, fecha de ejecución y nombre del tester en Google Sheets.
4. **Tratamiento de Defectos:** Ante discrepancias, calificar el caso como `FAIL` (o `BLOCKED` si falló la precondición), abrir ticket en GitHub Issues con etiqueta `bug` y enlazarlo en la planilla.
5. **Verificación de Regresión y Cierre:** Una vez aplicado el commit correctivo, re-ejecutar el test, asociar el hash de confirmación y cerrar el Issue.
6. **Consolidación de Métricas:** Calcular la tasa global de éxito en la carátula y verificar el cumplimiento de los criterios de aceptación.

## 13.2. Matriz de Responsabilidades (RACI)

| Actividad | Joaquín (Líder) | Leonel (UI) | Leonel (Backend) | Damián (BD/Integ) |
|---|---:|---:|---:|---:|
| Redacción y ajuste del Plan de Pruebas | A | C | C | C |
| Casos de Vista Pública y Accesibilidad | I | R | I | I |
| Casos de Autenticación, Seguridad y Admin | I | I | R | I |
| Casos de Solicitudes, Formularios y Persistencia BD | I | I | I | R |
| Automatización E2E en Playwright | R | R | I | I |
| Automatización API y Regresión en JUnit/Postman | R | I | R | I |
| Gestión y Cierre de Issues en GitHub | A | R | R | R |

**R:** Responsable — **A:** Aprobador — **C:** Consultado — **I:** Informado

## 13.3. Cronograma de Actividades (Sprint 4)

| ID | Actividad | Responsable | Inicio | Fin | Horas | Predecesoras |
|---|---|---|---|---|---:|---|
| ACT-01 | Ajuste integral del Plan de Pruebas IEEE 829 (v2.0) | Joaquín Brassinne | 05/11/2026 | 06/11/2026 | 6 hs | — |
| ACT-02 | Creación y ejecución de script determinístico `seed-ds01.js` | Joaquín Brassinne | 06/11/2026 | 07/11/2026 | 4 hs | ACT-01 |
| ACT-03 | Re-ejecución de casos de Vista Pública en Playwright y evidencias | Leonel López | 07/11/2026 | 08/11/2026 | 8 hs | ACT-02 |
| ACT-04 | Verificación técnica de TC-API-12 y suites de JUnit/Postman | Leonel López | 08/11/2026 | 08/11/2026 | 4 hs | ACT-02 |
| ACT-05 | Redacción y prueba de casos UI de formulario `/solicitud` y `/admin` | Damián Buscemi | 08/11/2026 | 09/11/2026 | 6 hs | ACT-02 |
| ACT-06 | Saneamiento de Issues #5, #16, #17 y cierre de bugs resueltos | Damián / Leonel | 09/11/2026 | 09/11/2026 | 4 hs | ACT-04, ACT-05 |
| ACT-07 | Evaluación de accesibilidad web (WCAG 2.1) | Joaquín / Leonel | 09/11/2026 | 10/11/2026 | 4 hs | ACT-03 |
| ACT-08 | Apertura y revisión cruzada de Pull Requests colaborativos | Todo el equipo | 10/11/2026 | 10/11/2026 | 4 hs | ACT-06, ACT-07 |
| ACT-09 | Publicación en GitHub Wiki y entrega de Google Docs/Sheets | Todo el equipo | 10/11/2026 | 11/11/2026 | 3 hs | ACT-08 |

# 14. Análisis de Riesgos

## 14.1. Riesgos de Proyecto (Entorno y Gestión)

- **Desalineación en dependencias de NodeJS / Docker:** Incompatibilidad en módulos npm o configuraciones locales. **Mitigación:** Estandarización de `package.json` y script automatizado `npm run seed:ds01`.
- **Disparidad en la evidencia de participación colaborativa:** Concentración de actividad en pocos integrantes en GitHub. **Mitigación:** Regla obligatoria de un PR formal por cada integrante con revisión y aprobación cruzada.

## 14.2. Riesgos de Producto (Perspectiva del Usuario)

- **RP-01: Exposición de perfiles no aprobados:** Visualización de instituciones en estado pendiente o rechazado. **Mitigación:** Casos TC-VP-01 y TC-VP-02 con aserciones sobre endpoints públicos.
- **RP-02: Bloqueo de la gestión administrativa:** Pérdida de acceso del usuario `AdminRoot` sin circuito de recuperación. **Mitigación:** Verificación de arranque con creación de admin por defecto en `AdminCreado.java` y pruebas TC-AU-01 a TC-AU-04.
- **RP-03: Corrupción o pérdida de datos al aprobar:** Solicitud marcada como aprobada sin impactar la creación de la entidad. **Mitigación:** Casos TC-PA-02 y verificación transaccional en PostgreSQL con `perfilCreadoId` consistente.
- **RP-04: Inyección de código malicioso (Stored XSS):** Ingreso de etiquetas `<script>` a través de los inputs del formulario de inscripción. **Mitigación:** Caso TC-UI-03, asegurando el escape de caracteres en el renderizado de componentes React.
- **RP-05: Inconsistencia entre contadores del Home y el catálogo:** Métricas que totalicen solicitudes no aprobadas. **Mitigación:** Caso TC-VP-08, validando que el conteo provenga de entidades activas de la tabla `club`.

# 15. Glosario

- **TC:** Test Case (Caso de Prueba documentado).
- **HU:** Historia de Usuario.
- **RF / CA:** Requerimiento Funcional / Criterio de Aceptación.
- **PASS / FAIL / BLOCKED:** Estados de ejecución del caso (Exitoso / Fallido / Bloqueado por precondición).
- **DS-01:** Dataset de pruebas determinístico de base.
- **Basic Auth:** Autenticación HTTP mediante credenciales en cabecera `Authorization` Base64.
- **Playwright:** Framework de pruebas automatizadas E2E sobre navegadores Chromium, Firefox y WebKit.
- **MockMvc:** Framework de Spring para pruebas de controladores REST simulando peticiones HTTP.
- **datosAdjuntos:** Estructura JSON serializada que preserva los datos de inscripción en `solicitud_registro`.

[Ver reportes de bugs](https://github.com/joaquinBrassinne/locos-del-deporte/issues?q=state%3Aopen%20label%3Abug)