# Server de Minecraft (Java Edition, Fabric)

Server en Docker con mods solo del lado del servidor y backups automaticos.

## Contenido

| Archivo | Para que sirve |
|---|---|
| `compose.yaml` | Server base (Minecraft 26.4.1) y backups cada 6 horas |
| `compose.mods.yaml` | Mods opcionales de calidad de vida |
| `.env.server.example` | Plantilla de configuracion |
| `catalogo-mods.pdf` | Catalogo de mods |
| `packs-amigo/` | Packs para PCs con pocos recursos |

## Uso

1. Copiar `.env.server.example` como `.env` y cambiar `RCON_PASSWORD`.
2. Levantar:

```sh
docker compose up -d
# o, con los mods opcionales:
docker compose -f compose.yaml -f compose.mods.yaml up -d
```

## Seguridad

`ONLINE_MODE` esta en `false`: el server no verifica cuentas y el acceso se protege con EasyAuth
(`/register` y `/login`). Antes de abrir el puerto, registrar los nicks de administrador y
considerar activar la whitelist.

Al usar el server se acepta el [EULA de Minecraft](https://aka.ms/MinecraftEULA).
