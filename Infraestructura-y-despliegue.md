# Infraestructura y despliegue

> Consulta los accesos primero. Esta página resume la configuración documentada; la guía de infraestructura y el Jenkinsfile del repositorio son la fuente operativa.

## Accesos

| Entorno o servicio | Rama / propósito | Enlace | Acceso |
| --- | --- | --- | --- |
| Principal | main; presentación | [vintra.qsuene.com](https://vintra.qsuene.com) | Cuenta de aplicación autorizada |
| Staging del equipo | develop; integración | [vintra.qsuene.com/dev](https://vintra.qsuene.com/dev) | Cuenta de aplicación asignada por el equipo |
| Jenkins | CI y despliegue | [cintra.qsuene.com](https://cintra.qsuene.com) | Inicio de sesión requerido; alta por el administrador |

El 6 de diciembre de 2026 cargaron las páginas públicas de ambos entornos y la pantalla de inicio de sesión de Jenkins. Esta comprobación no valida el inicio de sesión, los datos ni los flujos funcionales de la aplicación.

## Topología y puertos documentados

Apache recibe HTTPS en el VPS y enruta las solicitudes a los dos proyectos Docker Compose. Los puertos publicados se enlazan a loopback; no se deben exponer directamente a Internet.

| Entorno | Frontend | API pública | API en VPS | PostgreSQL en VPS |
| --- | --- | --- | ---: | ---: |
| Principal | / | /api | 3003 | 5432 |
| Staging | /dev | /dev/api | 3004 | 5434 |

Los puertos de frontend documentados son 5174 para principal y 5175 para staging. La guía VPS registró estos puertos con una comprobación del servidor el 30 de noviembre de 2026; confirmar de nuevo antes de una presentación o cambio de infraestructura.

### Flujo de tráfico

```mermaid
flowchart LR
  Browser[Navegador] -->|HTTPS 443| Apache[Apache + TLS]
  Apache -->|/| Main[Frontend principal :5174]
  Apache -->|/dev| Stage[Frontend staging :5175]
  Apache -->|/api| ApiMain[API principal :3003]
  Apache -->|/dev/api| ApiStage[API staging :3004]
  ApiMain --> DbMain[(PostgreSQL principal :5432)]
  ApiStage --> DbStage[(PostgreSQL staging :5434)]
```

## Jenkins y cuentas de servicio

- Jenkins: [cintra.qsuene.com](https://cintra.qsuene.com). El sitio solicita autenticación; las cuentas web las habilita el administrador del equipo.
- **jenkins_ci** es una cuenta de servicio del VPS usada para ejecutar CI/CD; no es un usuario de la aplicación VINTRA ni necesariamente el nombre de una cuenta web de Jenkins.
- **vintra_deploy** es la identidad SSH de despliegue. La clave se limita a un comando de despliegue para staging o producción. El identificador **vintra-vps-deploy** apunta a la credencial guardada en Jenkins; no es la clave privada ni una contraseña para publicar.
- No incluir contraseñas, claves SSH, tokens, archivos .env ni datos reales en esta Wiki. Las credenciales web de Jenkins se solicitan al administrador por un canal privado.

## CI, despliegue y reversión

Las PR validan código; los builds de Jenkins solo despliegan las ramas de integración y principal cuando terminan todas las etapas. La cuenta restringida ejecuta el despliegue del commit de ese build.

```mermaid
flowchart TD
  PR[Pull Request] --> GHA[GitHub Actions: CI]
  PR --> JenkinsPR[Jenkins: pruebas y build, sin despliegue]
  Push[Push a develop o main] --> Jenkins[Jenkins: lint, pruebas y build]
  Jenkins --> Gate{Pasan todas las etapas?}
  Gate -->|No| Stop[Build fallido; no se despliega]
  Gate -->|Sí| SSH[SSH con comando restringido]
  SSH --> Branch{Rama}
  Branch -->|develop| StageEnv[Despliegue en staging]
  Branch -->|main| MainEnv[Despliegue en principal]
  Manual[GitHub Actions CD manual] -. respaldo; no valida el build .-> VPS[VPS]
```

**Trazabilidad:** Jenkins muestra rama, commit completo y resultado en el resumen. Las imágenes de CI llevan el SHA completo como etiqueta y metadato OCI de revisión. El build #8 de develop terminó SUCCESS para el commit [e40633a](https://github.com/Univalle-P-I/VINTRA/commit/e40633adb32f55dfd0026af999ae64ff879bfbfb); la [CI de GitHub Actions #900](https://github.com/Univalle-P-I/VINTRA/actions/runs/47708643558) también pasó para ese commit. Esto prueba CI; registrar por separado el resultado de la etapa de despliegue y el entorno presentado.

**Respaldo manual:** los workflows CD de GitHub Actions se pueden ejecutar desde Actions si Jenkins no está disponible. Despliegan la punta de la rama sin validar el build; usarlos solo como contingencia controlada.

**Reversión de aplicación:** revertir en GitHub la PR que causó el problema y fusionar la PR de reversión; el nuevo build vuelve a desplegar el código revertido. La restauración de la base de datos no está probada: los respaldos siguen pendientes según la guía VPS. No anunciar una restauración disponible hasta probarla.

## Preparar una demo

1. Usa principal o staging según el alcance autorizado y confirma la cuenta con el responsable.
2. Anota entorno, rama, SHA completo del commit y resultado del build de Jenkins.
3. Usa solo datos ficticios. Los seeders de usuario se habilitan para una base local desechable; no se habilitan en staging ni producción.
4. Comprueba acceso y pasos funcionales de la demo; registra fallos y limita la presentación a capacidades verificadas.

## Referencias de operación

- [Guía VPS](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/infraestructura/VPS.md)
- [Jenkins: CI/CD, credenciales, despliegue y reversión](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/infraestructura/JENKINS.md)
- [Docker Compose local](https://github.com/Univalle-P-I/VINTRA/blob/develop/docker-compose.yml)
- [Calidad, integración y pendientes de entrega](https://github.com/Univalle-P-I/VINTRA/wiki/Calidad-e-integraci%C3%B3n)