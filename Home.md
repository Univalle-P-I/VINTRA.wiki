# VINTRA

> **Coordinación de rutas e información clara para la recolección de residuos.**  
> Proyecto piloto para Buenaventura, Colombia.

## Acceso rápido

| Servicio | Enlace | Uso y acceso |
| --- | --- | --- |
| Aplicación principal | [vintra.qsuene.com](https://vintra.qsuene.com) | Entorno principal para presentación. |
| Staging del equipo | [vintra.qsuene.com/dev](https://vintra.qsuene.com/dev) | Revisión del trabajo de **develop**; entrar con una cuenta asignada por el equipo. |
| Jenkins | [cintra.qsuene.com](https://cintra.qsuene.com) | CI/CD; requiere iniciar sesión con una cuenta habilitada por el administrador. |
| Código en integración | [Rama develop](https://github.com/Univalle-P-I/VINTRA/tree/develop) | Fuente del entorno de staging. |

### Cuentas de prueba locales

Estas cuentas son datos ficticios del seeder de desarrollo. Solo se crean en una base local desechable cuando se habilita expresamente **VINTRA_ENABLE_DEV_SEEDERS=true**; no se deben habilitar en staging ni producción.

| Usuario | Rol | Entorno válido |
| --- | --- | --- |
| `admin@vintra.test` | Administrador | Desarrollo local |
| `operador@vintra.test` | Operador | Desarrollo local |
| `conductor@vintra.test` | Conductor | Desarrollo local |

La guía de [usuarios semilla y configuración local](https://github.com/Univalle-P-I/VINTRA/blob/develop/database/README.md#usuarios-de-prueba) documenta cómo habilitarlos. Las tres cuentas comparten la contraseña `admin_prueba` y solo deben usarse para desarrollo local; no reutilices esta clave en staging ni producción. Las credenciales de staging y de Jenkins se entregan por un canal privado del equipo y no se publican en esta Wiki.

### Evidencia reciente de CI

- Jenkins, build **#8** de **develop**: resultado **SUCCESS** para el commit [e40633a](https://github.com/Univalle-P-I/VINTRA/commit/e40633adb32f55dfd0026af999ae64ff879bfbfb). La [entrada de Jenkins](https://cintra.qsuene.com) requiere iniciar sesión.
- [GitHub Actions CI, run #900](https://github.com/Univalle-P-I/VINTRA/actions/runs/47708643558): **success** para el mismo commit.

Estos resultados verifican la canalización para ese commit; no sustituyen la aceptación funcional de la demo. Consulta [Calidad, integración y pendientes](https://github.com/Univalle-P-I/VINTRA/wiki/Calidad-e-integraci%C3%B3n).

## Qué es VINTRA

VINTRA es una plataforma web para apoyar la gestión y planeación de la operación de recolección de residuos sólidos en Buenaventura. La fase actual se concentra en la gestión interna de recursos, horarios, rutas y asignaciones. Las capacidades para personal de campo y ciudadanía, el GPS en tiempo real y las notificaciones solo deben presentarse como disponibles cuando estén implementadas y verificadas.

## Navegación de la Wiki

- [Proyecto y propuesta de valor](https://github.com/Univalle-P-I/VINTRA/wiki/Producto-y-alcance)
- [Organización y responsabilidades](https://github.com/Univalle-P-I/VINTRA/wiki/Organizacion-y-responsabilidades)
- [Tablero de tareas](https://github.com/Univalle-P-I/VINTRA/wiki/Tablero-de-tareas)
- [Casos de uso](https://github.com/Univalle-P-I/VINTRA/wiki/Casos-de-uso)
- [Arquitectura](https://github.com/Univalle-P-I/VINTRA/wiki/Arquitectura)
- [Modelo entidad-relación (MER)](https://github.com/Univalle-P-I/VINTRA/wiki/MER)
- [Infraestructura y despliegue](https://github.com/Univalle-P-I/VINTRA/wiki/Infraestructura-y-despliegue)
- [Calidad, integración y pendientes](https://github.com/Univalle-P-I/VINTRA/wiki/Calidad-e-integraci%C3%B3n)
- [Documentación oficial y referencias técnicas](https://github.com/Univalle-P-I/VINTRA/wiki/VINTRA-%7C-Documentaci%C3%B3n-Oficial)

## Documentación técnica

- [Índice de documentación](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/README.md)
- [Modelado funcional](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/modelado/README.md)
- [Diseño de base de datos](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/base-de-datos/README.md)
- [Especificación de API](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/API_SPECIFICATION.md)
- [Infraestructura VPS](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/infraestructura/VPS.md)
- [Jenkins: CI/CD, accesos y reversión](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/infraestructura/JENKINS.md)

Antes de presentar, verifica que el entorno y la cuenta estén disponibles, registra el commit que se mostrará y limita la demo a capacidades comprobadas con datos ficticios.