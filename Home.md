# VINTRA

> Plataforma para coordinar la operación de recolección de residuos sólidos y facilitar el acceso de la ciudadanía a información del servicio.

---

## Visión General

VINTRA centraliza la gestión operativa de la recolección de residuos sólidos, permitiendo organizar procesos, consultar información y facilitar la coordinación entre los diferentes actores involucrados.

Esta Wiki concentra la documentación funcional, técnica y operativa del proyecto.

---

## Navegación rápida

<table>
<tr>
<td width="33%">

### Producto

- Alcance
- Objetivos
- Casos de uso
- Contexto del proyecto

</td>

<td width="33%">

### Desarrollo

- Entorno de desarrollo
- Frontend
- Backend y API
- Base de datos

</td>

<td width="33%">

### Operación

- Infraestructura
- Despliegue
- Calidad
- Integración

</td>
</tr>
</table>

---

## Mapa del Proyecto

```text
                  VINTRA
                     │
     ┌───────────────┼───────────────┐
     │               │               │
  Frontend        Backend       Base de Datos
 (React)         (NestJS)      (PostgreSQL)
     │               │               │
     └──────────── API ──────────────┘
```

---

## Estado Tecnológico

| Categoría | Tecnología |
|------------|------------|
| Frontend | React + Vite |
| Backend | NestJS |
| Base de Datos | PostgreSQL |
| Contenedores | Docker Compose |
| Repositorio | GitHub |
| Gestión | GitHub Issues |

---

## Documentación Principal

### Arquitectura
| Documento | Descripción |
|------------|------------|
| Arquitectura General | Vista global del sistema |
| Arquitectura Backend | Componentes y módulos |
| Decisiones Técnicas | Registro de decisiones |

### Desarrollo
| Documento | Descripción |
|------------|------------|
| Frontend | Componentes y estructura |
| API | Endpoints y contratos |
| Base de Datos | Modelo relacional |
| Contribución | Flujo de trabajo |

### Operación
| Documento | Descripción |
|------------|------------|
| Infraestructura | Servicios y configuración |
| Integración | Coordinación entre módulos |
| Calidad | Estándares y validaciones |

---

## Flujo de Trabajo

```text
Issue
  │
  ▼
Rama de trabajo
  │
  ▼
Desarrollo
  │
  ▼
Pull Request
  │
  ▼
Revisión
  │
  ▼
Aprobación
  │
  ▼
Integración
```

---

## Responsabilidades

| Área | Enfoque |
|--------|------------|
| Frontend | Interfaz y experiencia de usuario |
| Backend | Reglas de negocio y servicios |
| Base de Datos | Persistencia e integridad |
| Integración | Comunicación entre componentes |
| Calidad | Validación y pruebas |
| DevOps | Automatización y despliegue |
| Producto | Planeación y priorización |

---

## Consideraciones

> La documentación puede contener funcionalidades en análisis o desarrollo. Antes de asumir que una característica se encuentra disponible, verificar su implementación en el código fuente y en los Pull Requests aprobados.

---

## Mantenimiento de la Wiki

- Mantener la documentación alineada con el código.
- Actualizar cambios mediante Pull Request.
- Registrar decisiones importantes.
- Revisar enlaces periódicamente.
- Evitar la publicación de información sensible.

---

## Objetivo

Mantener una fuente única de información que facilite la incorporación de nuevos integrantes, la comprensión de la solución y la colaboración entre los equipos de trabajo.