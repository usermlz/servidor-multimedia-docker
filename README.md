# Servidor multimedia automatizado con Docker (Windows)

Jellyfin + Radarr + Sonarr + Prowlarr + Bazarr + qBittorrent, con acceso privado desde cualquier sitio mediante Tailscale.

Es tu propio "Netflix" en casa: ordena y renombra tu biblioteca de películas y series, les busca carátulas, sinopsis y subtítulos, y la puedes ver desde el móvil, la tele o el ordenador, en casa o fuera, **sin abrir puertos en el router**.

> **Aviso legal.** Este repositorio es solo infraestructura. No incluye ni recomienda indexadores, trackers ni fuentes de contenido. Úsalo únicamente con contenido que tengas derecho a obtener y ver: tus propias copias, compras digitales, contenido libre o de dominio público. Descargar obras con derechos de autor sin permiso es ilegal en muchos países, y una VPN o Tailscale no lo cambian.

## Qué hace cada pieza

| Pieza | Función | Puerto |
|---|---|---|
| **Jellyfin** | Reproductor. Muestra tu biblioteca con carátulas y la reproduce en cualquier dispositivo | 8096 |
| **Radarr** | Gestiona **películas**: las busca, las manda a descargar, las renombra y las coloca en su carpeta | 7878 |
| **Sonarr** | Lo mismo para **series**, y vigila los episodios nuevos | 8989 |
| **Prowlarr** | Guarda en un solo sitio tus indexadores (fuentes de búsqueda) y se los pasa a Radarr y Sonarr | 9696 |
| **qBittorrent** | Cliente de descargas (torrents) al que Radarr y Sonarr mandan las descargas | 8080 (panel), 6881 (conexiones) |
| **Bazarr** | Descarga **subtítulos** de lo que ya está en Radarr y Sonarr | 6767 |
| **Tailscale** | Red privada entre tus dispositivos para llegar a todo desde fuera de casa. Se instala **en Windows**, no en Docker | no abre puertos |

## Cómo encaja todo

```mermaid
flowchart LR
  P["Prowlarr<br/>indexadores"] --> R["Radarr<br/>películas"]
  P --> S["Sonarr<br/>series"]
  R --> Q["qBittorrent<br/>descargas"]
  S --> Q
  Q --> M[("Carpetas<br/>Peliculas / Series")]
  R --> M
  S --> M
  M --> J["Jellyfin<br/>reproductor"]
  R -. avisa .-> J
  S -. avisa .-> J
  R --> B["Bazarr<br/>subtítulos"]
  S --> B
  B --> M
  T["Tailscale"] -. acceso privado .-> J
```

1. Añades una película o serie en Radarr o Sonarr.
2. Ellos preguntan a los indexadores que les da Prowlarr.
3. Mandan la descarga a qBittorrent.
4. Cuando termina, Radarr o Sonarr la renombran y la mueven a `Peliculas` o `Series`.
5. Avisan a Jellyfin, que la añade a la biblioteca.
6. Bazarr le busca los subtítulos.

**Importante:** Radarr, Sonarr y Bazarr solo automatizan lo que ellos gestionan. Si copias un vídeo a mano a una carpeta, Jellyfin lo muestra, pero Radarr, Sonarr y Bazarr no lo conocen hasta que lo importes con *Import Existing Movies* (se explica en la guía de configuración).

> **Si solo vas a ver tus propios archivos** puedes arrancar solo Jellyfin, Radarr, Sonarr y Bazarr y omitir Prowlarr y qBittorrent. La guía lo indica.

## Estructura de carpetas

Todas las aplicaciones ven **una única carpeta de medios** con el mismo nombre (`/data`) dentro de los contenedores. Así las rutas coinciden entre Radarr, Sonarr, qBittorrent, Bazarr y Jellyfin, y no hace falta configurar mapeos de rutas.

```
MEDIA_DIR/                 (en tu disco, por ejemplo D:\Media; se monta como /data en los contenedores)
├── Peliculas/             ← Radarr deja aquí las películas, Jellyfin las lee
├── Series/                ← Sonarr deja aquí las series, Jellyfin las lee
└── Descargas/             ← qBittorrent descarga aquí
```

## Empieza aquí

1. **[windows/README.md](windows/README.md):** instalación paso a paso (WSL 2, Docker Desktop, Tailscale, contenedores).
2. **[docs/01-configuracion-apps.md](docs/01-configuracion-apps.md):** cómo conectar las seis aplicaciones entre sí.
3. **[docs/02-problemas-comunes.md](docs/02-problemas-comunes.md):** los errores más habituales y su solución.

> La versión para Linux está en preparación.

## Contenido del repositorio

```
.
├── README.md
├── .gitignore
├── windows/
│   ├── README.md
│   ├── docker-compose.yml
│   └── .env.example
└── docs/
    ├── 01-configuracion-apps.md
    └── 02-problemas-comunes.md
```

## Seguridad en resumen

- **No abras puertos en el router.** Accede desde fuera con Tailscale.
- **Pon contraseña en todos los paneles** (la guía lo incluye): cualquier dispositivo de tu red local puede llegar a ellos.
- **Tailscale protege el acceso a tu servidor, no oculta tu tráfico de descarga**: ese tráfico sale por la IP de tu conexión.
- Mantén las imágenes actualizadas (`docker compose pull` y `docker compose up -d`).

## Licencia

Elige la que prefieras (por ejemplo MIT) y añade un archivo `LICENSE`.



