# Instalación en Windows (Docker Desktop)

Para Windows 10 (22H2) y Windows 11 de 64 bits. Al terminar tendrás Jellyfin, Radarr, Sonarr, Prowlarr, Bazarr y qBittorrent en contenedores, y Tailscale instalado en Windows para acceder desde fuera.

Todos los comandos se escriben en **PowerShell** (no en CMD).

---

## Paso 0. Requisitos

- Windows 10 22H2 o Windows 11, 64 bits.
- **Virtualización activada** en la BIOS/UEFI. Compruébalo: `Ctrl + Shift + Esc` → pestaña *Rendimiento* → *CPU* → debe poner *Virtualización: Habilitada*. Si pone *Deshabilitada*, actívala en la BIOS (suele llamarse *Intel VT-x*, *SVM* o *AMD-V*).
- Al menos 8 GB de RAM (recomendado 16 GB) y unos 10 GB libres para Docker, más el espacio de tus medios.

---

## Paso 1. Instalar WSL 2

Abre **PowerShell como administrador** (clic derecho en Inicio → *Terminal (administrador)*):

```powershell
wsl --install
```

**Reinicia el equipo** cuando lo pida. Comprueba después:

```powershell
wsl --status
```

Debe indicar que la versión predeterminada es la 2.

---

## Paso 2. Instalar Docker Desktop

1. Descárgalo de https://www.docker.com/products/docker-desktop/ e instálalo con la opción **Use WSL 2 instead of Hyper-V** marcada.
2. Reinicia si lo pide y abre Docker Desktop. Acepta las condiciones (es gratuito para uso personal).
3. En **Settings → General** marca:
   - **Use the WSL 2 based engine**
   - **Start Docker Desktop when you sign in to Windows** (para que todo arranque solo al iniciar sesión)
4. Pulsa **Apply & restart**.

Comprueba en PowerShell:

```powershell
docker --version
docker compose version
docker run --rm hello-world
```

Los tres deben funcionar. Si `docker` no se reconoce, cierra y abre PowerShell, o reinicia sesión.

---

## Paso 3. Instalar Tailscale

1. Descárgalo de https://tailscale.com/download/windows e instálalo.
2. Se abre un icono en la bandeja del sistema (junto al reloj). Pulsa **Log in** e inicia sesión (Google, Microsoft o GitHub). Es gratis para uso personal.
3. Comprueba tu IP de Tailscale (la necesitarás luego):

```powershell
tailscale ip -4
```

Saldrá algo como `100.64.12.34`.

4. Instala la app de Tailscale en el móvil, tablet, portátil o TV desde los que quieras ver tus medios, **con la misma cuenta**.

---

## Paso 4. Descargar el repositorio

Con Git:

```powershell
git clone https://github.com/usermlz/servidor-multimedia-docker.git
cd servidor-multimedia-docker\windows
```

Sin Git: en GitHub pulsa **Code → Download ZIP**, descomprímelo y abre PowerShell dentro de la carpeta `windows` (clic derecho en la carpeta → *Abrir en Terminal*).

Todos los comandos siguientes se ejecutan **dentro de la carpeta `windows`**.

---

## Paso 5. Crear el archivo `.env`

```powershell
Copy-Item .env.example .env
notepad .env
```

Edita `MEDIA_DIR` con la carpeta donde guardarás tus películas y series. **Usa barras normales `/`**:

```
MEDIA_DIR=D:/Media
```

Deja el resto como está (`PUID=1000`, `PGID=1000`, `TZ=Europe/Madrid`; cambia la zona horaria si hace falta). Guarda y cierra.

---

## Paso 6. Crear las carpetas de medios

Con la misma ruta que pusiste en `MEDIA_DIR` (aquí con barras invertidas, que es lo normal en PowerShell):

```powershell
New-Item -ItemType Directory -Force D:\Media\Peliculas, D:\Media\Series, D:\Media\Descargas
```

Comprueba que existen:

```powershell
Get-ChildItem D:\Media
```

> No hace falta crear carpetas de configuración: en Windows la configuración vive en volúmenes de Docker.

---

## Paso 7. Validar la configuración

```powershell
docker compose config > $null; if ($?) { "Configuración correcta" }
```

Si da error, suele ser que falta `MEDIA_DIR` en el `.env` o que el archivo se guardó con otro nombre (por ejemplo `.env.txt`; en el Explorador activa *Ver → Extensiones de nombre de archivo* para comprobarlo).

---

## Paso 8. Arrancar todo

```powershell
docker compose up -d
```

La primera vez descarga las imágenes (varios minutos). Cuando termine:

```powershell
docker compose ps
```

Deben aparecer los seis contenedores como `running`: `jellyfin`, `qbittorrent`, `prowlarr`, `radarr`, `sonarr` y `bazarr`.

Windows puede mostrar avisos del Firewall la primera vez: permite el acceso en **redes privadas**.

> **Si solo vas a usar tus propios archivos** (sin descargas), arranca solo lo necesario:
> `docker compose up -d jellyfin radarr sonarr bazarr`

---

## Paso 9. Comprobar que cada panel abre

Abre en el navegador de ese mismo equipo:

| Programa | Dirección |
|---|---|
| Jellyfin | http://localhost:8096 |
| qBittorrent | http://localhost:8080 |
| Prowlarr | http://localhost:9696 |
| Radarr | http://localhost:7878 |
| Sonarr | http://localhost:8989 |
| Bazarr | http://localhost:6767 |

Comprueba también que los contenedores se ven entre sí (los dos deben imprimir `200`):

```powershell
docker exec radarr curl -s -o /dev/null -w "%{http_code}`n" http://qbittorrent:8080
docker exec prowlarr curl -s -o /dev/null -w "%{http_code}`n" http://radarr:7878/ping
```

Si el segundo da `400`, mira [docs/02-problemas-comunes.md](../docs/02-problemas-comunes.md) (apartado "Invalid Hostname").

Comprueba que los contenedores ven la carpeta de medios:

```powershell
docker exec radarr ls /data
```

Debe listar `Peliculas`, `Series` y `Descargas`.

---

## Paso 10. Permitir el acceso desde Tailscale y desde tu red

Windows Defender Firewall puede bloquear las conexiones entrantes desde otros dispositivos. Abre PowerShell **como administrador** y ejecuta:

```powershell
New-NetFirewallRule -DisplayName "Servidor multimedia (Tailscale)" -Direction Inbound -Protocol TCP -LocalPort 8096,8080,9696,7878,8989,6767 -InterfaceAlias "Tailscale" -Action Allow
```

Esto permite los puertos **solo** a través de la interfaz de Tailscale. Si también quieres entrar desde otros dispositivos de tu red local (por ejemplo la tele):

```powershell
New-NetFirewallRule -DisplayName "Servidor multimedia (red local)" -Direction Inbound -Protocol TCP -LocalPort 8096,8080,9696,7878,8989,6767 -Profile Private -RemoteAddress LocalSubnet -Action Allow
```

> **No reenvíes ningún puerto en tu router.** Para ver tus medios desde fuera usa Tailscale (siguiente paso). El puerto 6881 de qBittorrent solo mejora la velocidad de descarga si lo reenvías; es opcional y no es necesario para que todo funcione.

---

## Paso 11. Acceder desde fuera con Tailscale

Con Tailscale activo en el servidor y en el otro dispositivo (misma cuenta), usa la IP del paso 3:

| Qué | Dirección |
|---|---|
| Jellyfin en el navegador | `http://100.x.x.x:8096` |
| App de Jellyfin (móvil, TV) | Añadir servidor → `http://100.x.x.x:8096` |
| Paneles de gestión | `http://100.x.x.x:7878`, `:8989`, etc. |

Sustituye `100.x.x.x` por tu IP real. Verás todos tus dispositivos en https://login.tailscale.com/admin/machines.

---

## Paso 12. Que funcione siempre

- **Arranque automático:** Docker Desktop arranca al iniciar sesión (paso 2) y los contenedores tienen `restart: unless-stopped`, así que se levantan solos. Tailscale también arranca con Windows.
- **Que el PC no se suspenda** (si se duerme, no podrás acceder desde fuera). PowerShell como administrador:

```powershell
powercfg /change standby-timeout-ac 0
powercfg /change hibernate-timeout-ac 0
```

- **Importante:** el servidor funciona mientras la sesión de Windows esté iniciada y Docker Desktop abierto. Si reinicias, inicia sesión para que todo se levante.

---

## Paso 13. Configurar las aplicaciones

Los contenedores ya funcionan, pero todavía no están conectados entre sí. Sigue la guía:

**→ [docs/01-configuracion-apps.md](../docs/01-configuracion-apps.md)**

---

## Mantenimiento

```powershell
cd servidor-multimedia-docker\windows

docker compose ps                    # estado
docker compose logs -f radarr        # ver registros de un programa (Ctrl+C para salir)
docker compose restart               # reiniciar TODOS los programas
docker compose restart radarr        # reiniciar solo uno
docker compose stop                  # parar todo
docker compose start                 # volver a arrancar
```

**Actualizar a las últimas versiones:**

```powershell
docker compose pull
docker compose up -d
docker image prune -f
```

**Copia de seguridad de la configuración** (ajustes, claves y bases de datos de cada aplicación). Crea un archivo `.tar.gz` por volumen en la carpeta actual:

```powershell
docker compose stop
foreach ($v in "jellyfin_config","qbittorrent_config","prowlarr_config","radarr_config","sonarr_config","bazarr_config") {
  docker run --rm -v "${v}:/config" -v "${PWD}:/backup" alpine tar czf "/backup/$v.tar.gz" -C /config .
}
docker compose start
```

**Restaurar** un volumen (ejemplo con Radarr; con los contenedores parados):

```powershell
docker run --rm -v radarr_config:/config -v "${PWD}:/backup" alpine sh -c "cd /config && tar xzf /backup/radarr_config.tar.gz"
```

**Desinstalar todo** (los medios en `MEDIA_DIR` no se tocan):

```powershell
docker compose down -v     # -v borra también la configuración: no se puede deshacer
```

---

## Particularidades de Windows

- **Configuración en volúmenes:** por eso no verás carpetas `config` en el repositorio. Es intencionado: las bases de datos SQLite fallan ("database is locked") si están en un disco NTFS montado en el contenedor.
- **Las carpetas de medios sí son carpetas de Windows:** puedes abrir `D:\Media` y copiar archivos como siempre.
- **Jellyfin no detecta cambios al instante:** la vigilancia automática de carpetas no funciona sobre discos de Windows montados en Docker. Radarr y Sonarr avisan a Jellyfin al importar (se configura en la guía de aplicaciones). Si copias archivos a mano, pulsa *Panel de control → Escanear todas las bibliotecas*.
- **Rendimiento y espacio:** al descargar y mover archivos, es posible que se copien en vez de moverse al instante, así que durante unos minutos puede haber el archivo duplicado.
- **Permisos:** si Radarr, Sonarr o qBittorrent dan "permission denied" al escribir en tu carpeta de medios, cambia en `.env` `PUID=0` y `PGID=0`, y ejecuta `docker compose up -d`.
- **Aceleración por GPU:** esta guía no la incluye en Windows.



