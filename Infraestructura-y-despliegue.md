# Infraestructura y despliegue

## Entornos

| Entorno | URL | Uso declarado |
| --- | --- | --- |
| Principal | [vintra.qsuene.com](https://vintra.qsuene.com) | Versión definitiva para presentación. |
| Equipo | [vintra.qsuene.com/dev](https://vintra.qsuene.com/dev) | Versión de trabajo y validación. |

## Diagrama de despliegue

La documentación VPS describe un VPS con Apache/TLS y directorios separados para principal y desarrollo. El diagrama resume esa topología; confirmar la configuración real antes de presentarla como evidencia del servidor activo.

```mermaid
flowchart TB
  Browser[Navegador] -->|HTTPS 443| Apache[Apache + TLS — VPS]
  HTTP[HTTP 80] -->|Redirección HTTPS por confirmar| Apache
  subgraph VPS[VPS]
    Apache -->|ruta /| Main[Frontend principal — html-main]
    Apache -->|ruta /dev| Dev[Frontend equipo — html-dev]
    Apache -->|proxy interno documentado| ApiMain[API NestJS principal — puerto 3000]
    Apache -->|proxy interno por confirmar| ApiDev[API de desarrollo — por confirmar]
    ApiMain --> DbMain[(PostgreSQL — puerto documentado 5433)]
    ApiDev --> DbDev[(Base de desarrollo — separación por confirmar)]
  end
```

## Comprobaciones para la sustentación

- Probar ambos enlaces e identificar la versión/commit servido.
- Confirmar reglas de Apache, rutas de API, firewall y puertos expuestos.
- Confirmar si los datos de ambos entornos están separados.
- Registrar health check, logs y procedimiento de reversión.
- La guía del VPS deja backups “en proceso”: no afirmar que son restaurables sin evidencia y prueba de restauración.
- No publicar IP, credenciales, tokens ni archivos `.env`.

Para desarrollo local: [Docker Compose](https://github.com/Univalle-P-I/VINTRA/blob/develop/docker-compose.yml). Fuente: [guía VPS](https://github.com/Univalle-P-I/VINTRA/blob/develop/docs/infraestructura/VPS.md).