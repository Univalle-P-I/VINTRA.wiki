# Casos de uso de VINTRA

El alcance prioritario es la administración y planeación interna. Los casos de personal de campo y ciudadanía se muestran como posteriores, no como funcionalidades disponibles por defecto.

## Actores

- **Administrador:** administra cuentas, roles y parámetros habilitados.
- **Personal administrativo / operador:** gestiona recursos, rutas y asignaciones.
- **Personal de campo:** actor de etapa posterior para consultar recorridos y comunicar novedades.
- **Ciudadanía:** actor de etapa posterior para consultar el servicio y registrar reportes.

## Diagrama

```mermaid
flowchart LR
  Admin[Administrador] --> U1((Administrar usuarios y permisos))
  Admin --> U2((Gestionar vehículos))
  Operador[Personal administrativo / operador] --> U2
  Operador --> U3((Gestionar conductores y cuadrillas))
  Operador --> U4((Gestionar macrorrutas y microrrutas))
  Operador --> U5((Consultar horarios y disponibilidad))
  Operador --> U6((Planear asignaciones de operación))
  Operador --> U7((Revisar conflictos y restricciones))
  Operador --> U8((Consultar cambios e indicadores disponibles))
  Campo[Personal de campo — etapa posterior] -.-> U9((Consultar recorrido y reportar novedades))
  Ciudadania[Ciudadanía — etapa posterior] -.-> U10((Consultar servicio y reportar situación))
```

## Flujo principal: planear una operación

1. El operador consulta la programación y disponibilidad de recursos.
2. Selecciona microrruta, horario, vehículo, conductor y cuadrilla según la configuración del sistema.
3. VINTRA valida los datos y restricciones implementadas.
4. Si hay conflicto, el sistema debe explicar la causa para permitir corregir la selección.
5. El operador confirma y consulta la asignación registrada.

Validar cada paso con las historias aprobadas y la versión desplegada antes de presentarlo como flujo implementado. La fuente funcional es el [modelado del sistema](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/modelado/README.md).