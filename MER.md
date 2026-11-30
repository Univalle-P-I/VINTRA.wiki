# Modelo entidad-relación (MER)

El diseño de datos documentado comprende cuentas y roles, flota, cuadrillas y conductores, rutas, horarios, asignaciones, posiciones geográficas y tablas de auditoría. Este diagrama resume el núcleo del modelo; omite las tablas `*_log` para mantener legibilidad.

```mermaid
erDiagram
    USER_ACCOUNT ||--o{ PROFILE : tiene
    USER_ACCOUNT ||--o{ SESSION : abre
    USER_ACCOUNT ||--o{ DRIVER : representa
    CREW ||--o{ DRIVER : tiene
    CREW ||--o{ CREW_MEMBER : agrupa
    DRIVER ||--o{ ASSIGNMENT : realiza
    MICROROUTE_SCHEDULE ||--o{ ASSIGNMENT : programa
    VEHICLE ||--o{ ASSIGNMENT : utiliza
    ASSIGNMENT ||--o{ VEHICLE_POSITION : reporta
    MACROROUTE ||--o{ MICROROUTE : contiene
    MICROROUTE ||--o{ MICROROUTE_SCHEDULE : tiene
    SCHEDULE ||--o{ MICROROUTE_SCHEDULE : define
    BTURA_NEIGHBORHOOD ||--o{ MICROROUTE_NEIGHBORHOOD : relaciona
    MICROROUTE ||--o{ MICROROUTE_NEIGHBORHOOD : recorre
    VEHICLE_TYPE ||--o{ VEHICLE : clasifica
```

## Reglas relevantes

- `microroute_neighborhood` resuelve la relación de varios a varios entre microrrutas y barrios; `order_visit` conserva el orden.
- Una asignación reúne conductor, programación de microrruta y vehículo.
- `vehicle_position` registra puntos espaciales asociados a una asignación.
- Las tablas de auditoría registran cambios de entidades y su actor; no guardar secretos ni hashes en los valores auditados.

Este resumen se basa en el [DER y diccionario de datos versionados](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/base-de-datos/README.md). Si el MER se usa como evidencia del esquema implementado, contrastarlo con migraciones y base de datos aplicadas.