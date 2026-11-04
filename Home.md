# VINTRA

> Plataforma para coordinar la operación de recolección de residuos sólidos y facilitar el acceso de la ciudadanía a información del servicio.

## Para empezar

- [Qué es VINTRA y cuál es su alcance](https://github.com/Univalle-P-I/VINTRA#qué-es-vintra)
- [Preparar el entorno de desarrollo](https://github.com/Univalle-P-I/VINTRA/blob/main/CONTRIBUTING.md)
- [Arquitectura y estado de sus decisiones](https://github.com/Univalle-P-I/VINTRA/blob/main/docs/ARCHITECTURE.md)
- [Tablero de trabajo](https://github.com/Univalle-P-I/VINTRA/issues)

## Estado técnico

Esta Wiki orienta al equipo y enlaza la documentación mantenida en el repositorio. El código actual contiene una aplicación frontend basada en React y Vite y una API basada en NestJS. La API todavía es una base inicial; la presencia de módulos, contratos o diagramas en la documentación no significa que esas funciones estén implementadas.

PostgreSQL forma parte del entorno definido en Docker Compose. El modelo funcional y varios contratos siguen sujetos a revisión y aprobación. Antes de tratar una capacidad como disponible, comprueba su implementación y estado en el código, los issues y las decisiones registradas.

## Organización del trabajo

Las células son una forma de distribuir tickets y coordinar responsabilidades; no necesariamente representan módulos independientes del sistema.

| Célula | Responsabilidad principal |
| --- | --- |
| Frontend (incluye UI/UX) | Interfaz, experiencia de usuario e integración con la API. |
| Backend/API | Reglas de negocio, endpoints, validaciones y coordinación con la base de datos. |
| Base de Datos | Modelo relacional, integridad, migraciones y consultas. |
| Integración | Coordinación de contratos y validación de flujos completos entre componentes. |
| Calidad, DevOps/GitHub y Producto/Coordinación | Pruebas y revisión, repositorio y automatización, organización de tickets, prioridades y criterios de aceptación. |

Una persona puede colaborar en más de una responsabilidad. Asignen cada ticket a quienes lo realizarán y coordinen las dependencias entre células antes de cerrar el trabajo.

## Documentación del repositorio

- [Arquitectura](https://github.com/Univalle-P-I/VINTRA/blob/main/docs/ARCHITECTURE.md)
- [Decisiones de arquitectura](https://github.com/Univalle-P-I/VINTRA/blob/main/docs/ARCHITECTURE_DECISIONS.md)
- [Especificación de API](https://github.com/Univalle-P-I/VINTRA/blob/main/docs/API_SPECIFICATION.md)
- [Arquitectura backend](https://github.com/Univalle-P-I/VINTRA/blob/main/docs/BACKEND_ARCHITECTURE.md)
- [Diseño de base de datos](https://github.com/Univalle-P-I/VINTRA/blob/main/docs/DATABASE_DESIGN.md)
- [Guía de Frontend](https://github.com/Univalle-P-I/VINTRA/blob/main/docs/frontend/README.md)
- [Guía de contribución y Pull Requests](https://github.com/Univalle-P-I/VINTRA/blob/main/CONTRIBUTING.md)
- [Infraestructura](https://github.com/Univalle-P-I/VINTRA/tree/main/docs/infraestructura)
- [Gestión del trabajo](https://github.com/Univalle-P-I/VINTRA/blob/main/docs/scrum/README.md)

## Cómo mantener esta Wiki

Usa la Wiki para orientar a integrantes y enlazar recursos. Mantén los detalles técnicos en los documentos del repositorio, que se revisan mediante Pull Request. Cuando una decisión cambie, actualiza primero su fuente oficial y luego corrige los enlaces o el resumen de esta página. No publiques credenciales, tokens, datos personales ni direcciones internas sensibles.
