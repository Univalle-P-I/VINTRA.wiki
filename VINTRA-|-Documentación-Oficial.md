# VINTRA

> Plataforma para coordinar la operación de recolección de residuos sólidos y facilitar el acceso de la ciudadanía a información del servicio.

---

## Descripción General

VINTRA es una solución tecnológica diseñada para apoyar la coordinación operativa de la recolección de residuos sólidos, optimizando la gestión de rutas, el seguimiento operativo y la comunicación con la ciudadanía.

Esta Wiki centraliza la documentación técnica, funcional y operativa del proyecto.

---

# Arquitectura Resumida

```mermaid
flowchart TD

    A[VINTRA<br/>Plataforma de Gestión de Residuos]

    A --> B[Gestión de Rutas]
    A --> C[Tracking y Geolocalización]
    A --> D[Comunicación Ciudadana]

    B --> E[Backend<br/>REST API]
    C --> E
    D --> E

    E --> F[(PostgreSQL)]
    E --> G[Servicios Geográficos]
    E --> H[Notificaciones y Alertas]

    I[Frontend<br/>Dashboard y Mapa]
    I --> E

    I --> J[Operador]
    I --> K[Administrador]
    I --> L[Ciudadanía]

    M[GitHub]
    N[GitHub Actions]
    O[VPS / Despliegue]

    M --> N
    N --> O
```

---

# Acceso Rápido

| Sección | Descripción |
|----------|------------|
| Producto y Alcance | Objetivos, alcance y visión del proyecto |
| Arquitectura | Diseño general y decisiones técnicas |
| Entorno de Desarrollo | Configuración inicial del proyecto |
| Frontend | Componentes y estructura visual |
| Backend y API | Servicios, módulos y endpoints |
| Base de Datos | Modelo relacional y diseño |
| Infraestructura | Despliegue y configuración |
| Pull Requests | Flujo de contribución |
| Gestión del Trabajo | Organización y seguimiento |

---

# Tecnología Utilizada

| Componente | Tecnología |
|------------|------------|
| Frontend | React + Vite |
| Backend | NestJS |
| Base de Datos | PostgreSQL |
| Infraestructura | Docker Compose |
| Control de Versiones | GitHub |
| Integración Continua | GitHub Actions |

---

# Flujo de Trabajo

```mermaid
flowchart LR

A[Issue] --> B[Branch]
B --> C[Desarrollo]
C --> D[Pull Request]
D --> E[Revisión]
E --> F[Aprobación]
F --> G[Merge]
G --> H[Deploy]
```

---

# Organización del Proyecto

| Área | Responsabilidad |
|---------|---------|
| Frontend | Desarrollo de interfaces y experiencia de usuario |
| Backend/API | Implementación de reglas de negocio y servicios |
| Base de Datos | Diseño y administración de datos |
| Integración | Comunicación entre componentes |
| Calidad | Pruebas y aseguramiento de calidad |
| DevOps | Automatización y despliegue |
| Producto | Gestión y priorización de requerimientos |

---

# Estado Técnico

| Componente | Estado |
|------------|---------|
| Frontend | Activo |
| Backend | Activo |
| Base de Datos | Activo |
| Infraestructura | Activa |
| Documentación | En actualización |

---

# Documentación Principal

### Arquitectura

- Arquitectura General
- Decisiones de Arquitectura
- Arquitectura Backend

### Desarrollo

- Guía Frontend
- Especificación API
- Diseño de Base de Datos
- Guía de Contribución

### Operación

- Infraestructura
- Calidad e Integración
- Despliegue

### Gestión

- Scrum
- Gestión del Trabajo
- Pull Requests
- Decisiones Pendientes

---

# Consideraciones

> La documentación puede describir funcionalidades en análisis, diseño o desarrollo. Antes de asumir que una funcionalidad está disponible, valide su implementación en el código fuente, Issues activos y Pull Requests aprobados.

---

# Mantenimiento de la Wiki

1. Actualizar primero la documentación fuente.
2. Registrar cambios mediante Pull Request.
3. Mantener actualizados los enlaces.
4. Verificar consistencia con el código.
5. Evitar la publicación de información sensible.

---

# Objetivo

Mantener una fuente única de información para facilitar la incorporación de nuevos integrantes, promover la colaboración entre equipos y garantizar la disponibilidad de documentación actualizada del proyecto VINTRA.