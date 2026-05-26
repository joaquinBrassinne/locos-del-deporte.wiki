🗓️ Registro de Ceremonias

En esta sección se documentan los encuentros y decisiones del equipo siguiendo metodologías ágiles para asegurar el avance de **Locos por el Deporte**.

---

## 🎯 Sprint Planning (Sprint 1)
**Fecha:** 04/05/2026
* **Objetivo:** Definir la arquitectura base, el modelo de datos y las primeras 10 Historias de Usuario (HU).
* **Decisiones:** * Se optó por una arquitectura de **Backend en Java** y **Frontend en React**.
    * Se decidió utilizar un sistema de usuarios basado en roles (Admin, Jugador, Club, Usuario).
    * Se definieron los Milestones en GitHub para los Sprints 1, 2 y 3.

## 🏃 Daily Standups (Resumen Semanal)
**Semana del 18/05 al 22/05**
* **Joaquín:** Finalizó el diseño de la API REST y los diagramas de secuencia en PlantUML.
* **Leonel:** Trabajó en el setup inicial de la base de datos PostgreSQL con Docker Compose.
* **Damian:** Avanzó con el maquetado del Home en React.
* **Bloqueos:** Ninguno reportado. El equipo avanza según el cronograma.

## 🔍 Sprint Review
**Fecha:** 22/05/2026
* **Resultado:** Se validó la documentación técnica (API, Clases, Casos de Uso) con el Tech Lead.
* **Feedback:** Los DTOs están bien definidos para evitar tráfico innecesario entre Front y Back.

## 🔄 Retrospectiva
**Fecha:** 25/05/2026
* **Qué salió bien:** La comunicación interna y la claridad en el reparto de tareas por Issues.
* **A mejorar:** Documentar los cambios en el modelo de datos más rápido en la Wiki.
"""

# Page 3: Documentación.md
# Incorporating the Mermaid Gantt directly as requested.
documentacion_content = """# 📚 Documentación del Proyecto

Centralización de recursos técnicos y planificación para la defensa del 01/06.

---

## 🗺️ Planificación (Gantt)

A continuación se detalla el cronograma actual del proyecto, visualizando el avance de los Sprints y los hitos de entrega.

```mermaid
gantt
    title Planificación: Locos por el Deporte (Río Tercero)
    dateFormat  YYYY-MM-DD
    axisFormat  %d-%m
    tickInterval 1w

    section Sprint 1: Diseño
    Análisis de HUs y Requerimientos   :done, s1, 2026-04-27, 7d
    Diseño de Arquitectura y APIs      :done, s2, after s1, 7d
    Gestión GitHub (Issues/Wiki)       :done, s3, after s2, 7d

    section Sprint 2: Desarrollo Core
    Setup DB y Docker                  :done, d1, 2026-05-18, 4d
    Desarrollo de Autenticación        :active, d2, after d1, 10d
    Gestión de Perfiles Fullstack      :active, d3, after d2, 10d

    section Sprint 3: Cierre
    Integración de Mapa (Leaflet)      :crit, c1, 2026-06-01, 5d
    Carga de Clubes Locales            :c2, after c1, 10d
    QA y Entrega Final                 :c3, after c2, 5d

    section Hitos
    Pre-entrega (15/05)                :milestone, m1, 2026-05-15, 0d
    Entrega Gestión GitHub (26/05)     :milestone, m2, 2026-05-26, 0d
    Defensa Oral (01/06)               :milestone, m3, 2026-06-01, 0d