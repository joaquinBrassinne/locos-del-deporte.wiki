### Cronograma del Proyecto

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