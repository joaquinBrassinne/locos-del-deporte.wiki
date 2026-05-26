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