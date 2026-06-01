# 📚 Documentación Técnica y Planificación

Esta sección centraliza los artefactos de diseño, arquitectura y el cronograma de trabajo para el proyecto **Locos por el Deporte**.

---

## 🗺️ Planificación del Proyecto (Gantt)
El siguiente diagrama detalla la hoja de ruta desde el inicio del análisis hasta la defensa final. Se utiliza para monitorear el progreso de los Sprints y asegurar el cumplimiento de los hitos académicos.

```mermaid
gantt
    title Cronograma de Trabajo - Locos por el Deporte
    dateFormat  YYYY-MM-DD
    axisFormat  %d-%m
    tickInterval 1w

    section Sprint 1: Análisis y Diseño
    Requerimientos y HUs             :done, s1, 2026-04-27, 7d
    Diseño de Arquitectura y APIs    :done, s2, after s1, 7d
    Configuración de GitHub/Wiki     :done, s3, after s2, 7d

    section Sprint 2: Desarrollo Core
    Setup DB (PostgreSQL + Docker)   :done, d1, 2026-05-18, 4d
    Módulo de Autenticación          :active, d2, after d1, 10d
    Gestión de Perfiles Fullstack    :active, d3, after d2, 10d

    section Sprint 3: Cierre y QA
    Integración de Mapas (Leaflet)   :crit, c1, 2026-06-01, 5d
    Carga de Datos Reales (Río III)  :c2, after c1, 10d
    Testing y Ajustes Finales        :c3, after c2, 5d

    section Hitos
    Pre-entrega (15/05)              :milestone, m1, 2026-05-15, 0d
    Entrega Gestión GitHub (26/05)   :milestone, m2, 2026-05-26, 0d
    Defensa Oral (01/06)             :milestone, m3, 2026-06-01, 0d
```


## 🏗️ Arquitectura de Software (Backend: Java Spring Boot)

El sistema utiliza una arquitectura multi-capa basada en el ecosistema de **Spring**, garantizando escalabilidad, seguridad y facilidad de testeo.

* **Tecnología Core:** Java 21 con **Spring Boot 4.x**.
* **Persistencia:** **Spring Data JPA** con Hibernate para el mapeo objeto-relacional (ORM) sobre PostgreSQL.
* **Seguridad:** **Spring Security + JWT** (JSON Web Tokens) para el manejo de sesiones sin estado (Stateless) y control de acceso por roles.
* **Contenedores:** Implementación de **Docker** para asegurar que el entorno de desarrollo y producción sean idénticos (PostgreSQL + App).
* **Patrón de Diseño:** **Arquitectura por Capas** (Controller, Service, Repository,models).

---

## 🛠️ Artefactos de Diseño

Para asegurar que el desarrollo sea coherente entre los 4 integrantes, nos basamos en los siguientes documentos técnicos:

1.  **Diagrama de Clases (UML):** Define las entidades principales (`Usuario`, `Deportista`, `Club`, `Evento`) y sus relaciones de herencia y composición.
2.  **Diagramas de Secuencia (PlantUML):** Modelado del flujo de comunicación entre el Frontend y los controladores de Spring para procesos críticos como el Login y el Registro de Solicitudes.
3.  **Modelo Entidad-Relación:** Esquema de base de datos normalizado para optimizar las consultas de búsqueda y filtrado de deportistas.

---

## 📂 Recursos de Consulta

Acceso centralizado a la documentación externa y herramientas de gestión del equipo:

* **[Documentación en Google Drive](https://drive.google.com/drive/folders/1SpvgGe6XW7IYJS8fJbDxDOcatP6UAMfd):** Repositorio con el Diagrama de Gantt detallado y archivos complementarios.
* **[Documetacion mas completa del proyecto](https://drive.google.com/drive/folders/1Vwd9DuaeSseIKu-YR06mD254OYCCpwJK?usp=sharing):** Diagramas de clases, Maquetacion del front end.
* **[Tablero Kanban](https://github.com/users/joaquinBrassinne/projects/14):** Seguimiento de Historias de Usuario (HU) y Tareas Técnicas (TK).