# Arquitectura de VINTRA

VINTRA separa la aplicación web, la API de negocio y la base de datos. El frontend consume el backend; no se conecta directamente a PostgreSQL.

```mermaid
flowchart LR
  User[Personal autorizado] -->|HTTPS| Frontend[React + Vite]
  Frontend -->|REST / JSON| API[NestJS]
  API --> Rules[Validación y reglas de negocio]
  Rules --> ORM[TypeORM]
  ORM --> DB[(PostgreSQL + PostGIS)]
  CI[GitHub Actions] -. valida y construye .-> Frontend
  CI -. valida y construye .-> API
```

| Componente | Responsabilidad |
| --- | --- |
| Frontend | Presentar flujos administrativos y consumir la API. |
| Backend | Aplicar validaciones y reglas de negocio y exponer contratos REST. |
| PostgreSQL / PostGIS | Persistir datos relacionales y geográficos. |
| CI | Ejecutar las automatizaciones definidas en el repositorio. |

Mostrar integraciones de mapas, GPS en vivo o notificaciones como disponibles solo si están implementadas y verificadas. Referencias: [arquitectura técnica](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/arquitectura/README.md), [API](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/API_SPECIFICATION.md), [seguridad](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/SECURITY_DESIGN.md).