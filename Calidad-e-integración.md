# Calidad, integración y pendientes de entrega

> Estado comprobado el 6 de diciembre de 2026. Esta página separa los resultados de CI de la aceptación funcional: un build exitoso no demuestra por sí solo que el despacho completo se haya validado.

## Accesos rápidos

| Recurso | Enlace | Uso |
| --- | --- | --- |
| Aplicación principal | [vintra.qsuene.com](https://vintra.qsuene.com) | Entorno principal; no usar para pruebas destructivas |
| Staging | [vintra.qsuene.com/dev](https://vintra.qsuene.com/dev) | Integración y demo, solo con aprobación y cuenta asignada |
| Jenkins | [cintra.qsuene.com](https://cintra.qsuene.com) | Builds y trazabilidad; requiere cuenta habilitada por el administrador |
| Inicio de la Wiki | [Cuentas de prueba y alcance](https://github.com/Univalle-P-I/VINTRA/wiki/Home) | Acceso y orientación general |
| Ticket de aceptación integrada | [VIN-036 · Issue #87](https://github.com/Univalle-P-I/VINTRA/issues/87) | Guion y resultado funcional por criterio |
| Entrega de demo | [VIN-039 · Issue #90](https://github.com/Univalle-P-I/VINTRA/issues/90) | Runbook, staging, evidencia y entrega |

### Usuarios de prueba de la aplicación

| Usuario | Rol | Disponibilidad documentada |
| --- | --- | --- |
| `admin@vintra.test` | Administrador | Seeder de desarrollo local |
| `operador@vintra.test` | Operador | Seeder de desarrollo local |
| `conductor@vintra.test` | Conductor | Seeder de desarrollo local |

Estos usuarios se crean únicamente si se activa `VINTRA_ENABLE_DEV_SEEDERS=true` en una base local desechable. No habilitar seeders ni reutilizar estas cuentas en staging o producción. La contraseña y el acceso remoto se coordinan por un canal privado con el responsable. Las cuentas web de Jenkins también las habilita su administrador. La identidad `jenkins_ci` es de servicio en el VPS, no una cuenta de inicio de sesión de Jenkins; `vintra_deploy` y `vintra-vps-deploy` corresponden al despliegue restringido.

## Evidencia comprobada

| Comprobación | Resultado | Alcance de la evidencia |
| --- | --- | --- |
| Jenkins build [#8](https://cintra.qsuene.com) | SUCCESS en `develop` para [`e40633adb32f55dfd0026af999ae64ff879bfbfb`](https://github.com/Univalle-P-I/VINTRA/commit/e40633adb32f55dfd0026af999ae64ff879bfbfb) | El build valida los pasos de CI mostrados por Jenkins; registra aparte el despliegue y el entorno presentado |
| GitHub Actions CI [run #900](https://github.com/Univalle-P-I/VINTRA/actions/runs/47708643558) | Éxito para el mismo commit | Evidencia de CI; no sustituye la aceptación funcional |
| Página principal y página pública de staging | Cargaron el 6 de diciembre de 2026 | Solo se comprobó que respondían las páginas públicas; no se inició sesión ni se validaron funciones |
| VIN-036 · Issue #87 | Abierto, estado Todo | Falta dejar guion y resultado por criterio, registrar entorno/commit y demostrar repetibilidad |
| VIN-039 · Issue #90 | Abierto, estado Todo | La entrega completa sigue pendiente |

## Dependencias y planificación

| Elemento | Estado al 6 de diciembre de 2026 | Efecto para VIN-039 |
| --- | --- | --- |
| VIN-002 · Issue [#54](https://github.com/Univalle-P-I/VINTRA/issues/54) | Cerrado | Stack y arquitectura aprobados |
| VIN-016 · Issue [#68](https://github.com/Univalle-P-I/VINTRA/issues/68) | Cerrado | Entorno local reproducible |
| VIN-017 · Issue [#69](https://github.com/Univalle-P-I/VINTRA/issues/69) | Cerrado | CI mínimo implementado |
| VIN-036 · Issue [#87](https://github.com/Univalle-P-I/VINTRA/issues/87) | Abierto | Aceptación integrada pendiente |
| PR de planificación [#98](https://github.com/Univalle-P-I/VINTRA/pull/98) | Cerrada sin merge | No despliega staging ni satisface la aceptación funcional |

No se identificó evidencia de una GitHub Release o etiqueta formal asociada a esta demostración. Jenkins reporta el SHA del commit y las imágenes de CI usan el SHA completo; para la entrega debe anotarse también el entorno y el resultado real del despliegue.

## Guion de aceptación del despacho

**Estado: pendiente de ejecutar y registrar en staging aprobado.** Este guion sigue el alcance de VIN-036. No marca como aprobados escenarios que todavía no tienen resultado registrado.

1. Confirma con el equipo que staging está disponible y aprobado. Usa una cuenta asignada y datos ficticios; nunca ejecutes pruebas destructivas en producción.
2. Registra fecha, entorno, rama, SHA completo, número y estado del build de Jenkins, y quién ejecuta la demo.
3. Inicia sesión con los roles de prueba provisionados por el responsable. Comprueba que cada rol solo pueda realizar las acciones autorizadas y registra cualquier acceso permitido o denegado inesperadamente.
4. Registra un recurso ficticio y consulta que quedó disponible.
5. Crea una ruta, asigna un recurso disponible y verifica que se genere y pueda consultarse la orden de trabajo correspondiente.
6. Intenta asignar el mismo recurso a una operación incompatible y confirma que el conflicto se rechace sin crear una asignación duplicada.
7. Inhabilita un recurso ficticio y confirma que no pueda asignarse. Registra el resultado de cada escenario, incluso cuando falle.
8. Clasifica defectos P0/P1, adjunta evidencia sin datos personales y deja constancia de si fueron corregidos o aceptados explícitamente por producto/profesor.

### Registro de ejecución

| Fecha | Entorno | Rama y SHA/tag | Build Jenkins | Resultado y evidencia | Defectos / decisión |
| --- | --- | --- | --- | --- | --- |
| Pendiente | Staging aprobado por confirmar | Pendiente | Pendiente | Pendiente de VIN-036 | Pendiente |

### Flujo de validación y entrega

```mermaid
flowchart TD
  PR[Pull Request] --> CI[CI de GitHub Actions y Jenkins]
  Push[Push a develop o main] --> Build[Jenkins: lint, pruebas y build]
  CI --> Result{Checks aprobados?}
  Build --> Result
  Result -->|No| Fix[Corregir y repetir CI]
  Result -->|Sí| SHA[Registrar rama, SHA y artefacto]
  SHA --> Env{Entorno autorizado}
  Env -->|develop| Stage[Staging]
  Env -->|main| Prod[Principal]
  Stage --> Demo[Ejecutar guion VIN-036]
  Demo --> Evidence[Guardar resultados, entorno y defectos]
  Evidence --> Handoff[Entregar estado a profesor y equipo]
```

## Estado para profesor y equipo

| Completado con evidencia | Diferido / pendiente | Defectos y limitaciones conocidas |
| --- | --- | --- |
| CI de Jenkins #8 y GitHub Actions #900 para el mismo SHA; runbook de infraestructura y Jenkins enlazados desde la [página de infraestructura](https://github.com/Univalle-P-I/VINTRA/wiki/Infraestructura-y-despliegue); accesos y cuentas locales documentados en [Inicio](https://github.com/Univalle-P-I/VINTRA/wiki/Home). | Aceptación funcional de VIN-036; ejecución repetible del guion; confirmar cuentas y staging aprobado; registrar despliegue, entorno y commit/tag; comunicar el cierre con resultados al profesor/equipo. | No hay un resultado integrado con el que declarar ausencia de defectos P0/P1. La restauración de respaldos de base de datos no está probada según la guía VPS. Las páginas públicas respondieron, pero no se verificaron flujos con sesión. No presentar GPS/seguimiento en vivo, notificaciones ciudadanas ni otros flujos marcados como futuros como funciones aceptadas sin evidencia actual. |

## Límites y referencias operativas

- Los seeders de usuarios son solo para desarrollo local con base desechable; consulta el [README de base de datos](https://github.com/Univalle-P-I/VINTRA/blob/develop/database/README.md).
- La restauración de respaldo de PostgreSQL no se ha validado; consulta el [estado VPS](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/infraestructura/VPS.md).
- Jenkins es la ruta documentada de despliegue. Los workflows CD manuales de GitHub son contingencia y no validan el build antes de desplegar; revisa [Jenkins CI/CD](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/infraestructura/JENKINS.md).
- Para alcance funcional actual, consulta [Producto y alcance](https://github.com/Univalle-P-I/VINTRA/wiki/Producto-y-alcance) y [Casos de uso](https://github.com/Univalle-P-I/VINTRA/wiki/Casos-de-uso).
