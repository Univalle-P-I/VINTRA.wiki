# VINTRA | Documentación Oficial

VINTRA es una plataforma para apoyar la gestión y planeación de la operación de recolección de residuos sólidos. Esta Wiki ofrece una guía de entrada; los contratos y decisiones técnicas se mantienen en la documentación versionada del repositorio.

## Alcance

La fase actual se enfoca en la gestión interna desde la empresa prestadora del servicio. Las capacidades de campo y ciudadanía son etapas posteriores, salvo que se indique que una función ya está implementada y comprobada.

## Acceso rápido

| Página | Contenido |
| --- | --- |
| [Proyecto y alcance](Producto-y-alcance) | Problema, propuesta de valor y alcance por etapas. |
| [Organización y responsabilidades](Organizacion-y-responsabilidades) | Áreas, colaboración y prorrateo del esfuerzo. |
| [Tablero de tareas](Tablero-de-tareas) | Flujo, campos y criterios de cierre. |
| [Casos de uso](Casos-de-uso) | Actores y flujo principal de planeación. |
| [Arquitectura](Arquitectura) | Componentes, contratos y límites de integración. |
| [MER](MER) | Modelo entidad-relación resumido. |
| [Infraestructura y despliegue](Infraestructura-y-despliegue) | Entornos y diagrama de despliegue. |
| [Calidad e integración](Calidad-e-integracion) | Evidencias, revisiones y pendientes. |

## Entornos

- [Principal — versión definitiva](https://vintra.qsuene.com)
- [Equipo — desarrollo](https://vintra.qsuene.com/dev)

Comprobar disponibilidad, commit desplegado y datos de demostración antes de presentar.

## Stack documentado

| Componente | Tecnología |
| --- | --- |
| Frontend | React + Vite |
| Backend | NestJS |
| Datos | PostgreSQL + PostGIS |
| Acceso a datos | TypeORM |
| CI | GitHub Actions |

## Fuentes técnicas

- [Índice de documentación](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/README.md)
- [Modelado funcional](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/modelado/README.md)
- [Diseño de base de datos](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/base-de-datos/README.md)
- [Especificación de la API](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/API_SPECIFICATION.md)
- [Arquitectura](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/arquitectura/README.md)
- [Infraestructura VPS](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/infraestructura/VPS.md)
- [Contribución al proyecto](https://github.com/Univalle-P-I/VINTRA/blob/develop/CONTRIBUTING.md)

## Mantenimiento

Actualizar primero la fuente técnica del repositorio y luego esta Wiki. Confirmar enlaces y diagramas, reportar validaciones reales y no publicar secretos. La Wiki puede describir diseño o propuesta: verificar en código, despliegues y pruebas antes de afirmar que una capacidad está disponible.