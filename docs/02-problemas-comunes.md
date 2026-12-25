# Problemas comunes y soluciones (Windows)

Todos los comandos se escriben en **PowerShell**, dentro de la carpeta `windows` del repositorio (donde está el `docker-compose.yml`).

## Cómo diagnosticar cualquier fallo

```powershell
docker compose ps                        # ¿está corriendo cada contenedor?
docker compose logs --tail 50 radarr     # últimas líneas del registro (cambia el nombre)
```

---

## "Bad Request - Invalid Hostname" / un programa no conecta con otro (código 400)

**Síntoma:** al pulsar *Test* en Prowlarr, Bazarr, etc. sale un error de conexión, y esta prueba da `400`:

```powershell
docker exec prowlarr curl -s -o /dev/null -w "%{http_code}`n" http://radarr:7878/ping
```

**Causa:** Radarr, Sonarr o Prowlarr tienen en su `config.xml` un valor de `AllowedHosts` distinto de `*` (por ejemplo, la IP de tu equipo), y rechazan peticiones con otro nombre.

**Solución desde la web (la más sencilla):** en el programa afectado, *Settings → General → Host → Allowed Hosts*: déjalo vacío o con `*`, **Save** y reinicia el contenedor.

**Solución desde la terminal.** Comprueba el valor (cambia `radarr` por `sonarr` o `prowlarr` si hace falta):

```powershell
docker run --rm -v radarr_config:/config alpine grep -i allowedhosts /config/config.xml
```

Si sale algo distinto de `<AllowedHosts>*</AllowedHosts>`, **para el contenedor**, corrígelo y arráncalo:

```powershell
docker compose stop radarr
docker run --rm -v radarr_config:/config alpine sed -i 's|<AllowedHosts>.*</AllowedHosts>|<AllowedHosts>*</AllowedHosts>|' /config/config.xml
docker compose start radarr
```

Repite con `sonarr` (volumen `sonarr_config`) y `prowlarr` (volumen `prowlarr_config`) si dan el mismo `400`. Después de esto, Radarr puede mostrar el aviso amarillo *"Allowed Hosts is not configured, Radarr will accept requests for any hostname"*: es esperado y no es un error.

---

## "API Key is invalid" al conectar Prowlarr con Sonarr o Radarr

- Cada programa tiene **su propia** API Key (*Settings → General → Security*). No uses la de Radarr en Sonarr.
- Comprueba que la URL del servidor coincide con el programa: Sonarr es `http://sonarr:8989`, Radarr es `http://radarr:7878`. Es muy habitual dejar la URL de Radarr al crear la conexión de Sonarr.
- Copia la clave sin espacios al principio o al final.

---

## En Radarr/Sonarr la descarga queda en "Pending: Download client is unavailable"

Hay dos causas distintas:

1. **La versión elegida es de Usenet, no un torrent.** El registro de Radarr dice *"Usenet Download client isn't configured yet"*. qBittorrent solo descarga torrents. En *Interactive Search* mira la columna **Protocol**: elige una versión `torrent`, o configura un cliente de Usenet (SABnzbd/NZBGet) y un proveedor de pago, que este repositorio no incluye.
2. **Radarr marcó qBittorrent como caído** tras fallos previos. Arréglalo así:
   - *Settings → Download Clients* → abre qBittorrent → **Test** → **Save**.
   - Si no se quita: `docker compose restart radarr`.
   - En *Activity → Queue*, selecciona la película y pulsa **Remove Selected** (sin marcar borrar archivos ni *blocklist*), y vuelve a elegir la versión en *Interactive Search*.

Comprueba también que Radarr llega a qBittorrent (debe dar `200`):

```powershell
docker exec radarr curl -s -o /dev/null -w "%{http_code}`n" http://qbittorrent:8080
```

---

## "All indexers are unavailable due to failures"

Radarr/Sonarr desactivan los indexadores que dan errores repetidos y los reintentan cada vez con más espera.

1. En Prowlarr, menú **Indexers**: los que fallan salen en rojo o amarillo. Abre cada uno y pulsa **Test** para ver el error.
2. Borra los que no funcionen. Es mejor tener pocos que funcionen que muchos rotos.
3. Si el indexador exige pasar un anti-bots de Cloudflare, falla sin un proxy adicional (FlareSolverr), que este repositorio no incluye.
4. Un indexador de **Usenet** no funciona sin cliente ni proveedor de Usenet.
5. En Radarr/Sonarr, *Settings → Indexers*: **Test** y **Save** en cada uno para limpiar el estado. Si persiste, `docker compose restart radarr sonarr`.

---

## Bazarr muestra Series/Movies en rojo (**DOWN**) o la lista de películas está vacía

1. Comprueba la conexión desde Bazarr (los dos deben dar `200`):

   ```powershell
   docker exec bazarr curl -s -o /dev/null -w "%{http_code}`n" http://radarr:7878/ping
   docker exec bazarr curl -s -o /dev/null -w "%{http_code}`n" http://sonarr:8989/ping
   ```

   Si dan `400`, mira el apartado *Invalid Hostname*.
2. En *Settings → Radarr* y *Settings → Sonarr*: dirección `radarr`/`sonarr`, puertos `7878`/`8989`, API Key correcta, y pulsa **Save** (el *Test* solo prueba, no guarda).
3. `docker compose restart bazarr`, espera medio minuto y recarga la página.
4. En *System → Tasks* ejecuta **Update Movie List**.
5. **No añadas Path Mappings.** Con las rutas idénticas (`/data/...`) un mapeo innecesario impide que encuentre los archivos.
6. Bazarr solo lista películas que **Radarr tiene con archivo**. Si copiaste el vídeo a mano, impórtalo antes en Radarr (*Import Existing Movies*).

---

## Bazarr no encuentra subtítulos

- **System → Providers**: todos deben estar en **Good**. Un `AuthenticationError` (por ejemplo en OpenSubtitles.com) bloquea ese proveedor 12 horas: corrige usuario y contraseña y pulsa **Reset** y **Refresh**.
- **Subtitulamos.tv** y **Embedded Subtitles** no sirven para descargar subtítulos de películas: añade además OpenSubtitles.com, Subdivx y Podnapisi.
- La película debe tener asignado un **Languages Profile** (columna en *Movies*; si está vacío, usa la llave inglesa y elige el perfil).
- En la película, pulsa **Manual**: muestra todo lo que encuentran los proveedores. Si hay resultados pero Bazarr no los descarga solo, baja *Settings → Subtitles → Minimum Score*.
- Revisa *System → Logs* justo después de buscar.

---

## Jellyfin no muestra una película o serie

1. ¿Está el archivo donde toca y con buen nombre? `Peliculas\Nombre (2019)\Nombre (2019).mkv`.
2. ¿Ve el contenedor la carpeta?

   ```powershell
   docker exec jellyfin ls /data/Peliculas
   ```

   Si sale vacío o da error, `MEDIA_DIR` en el `.env` apunta a una carpeta distinta de la que usas.
3. La biblioteca debe apuntar a `/data/Peliculas` o `/data/Series` (rutas del contenedor, no las de tu disco como `D:\Media`).
4. *Panel de control → Escanear todas las bibliotecas*. Si no sale, en la biblioteca: **⋮ → Volver a escanear metadatos**.
5. Recuerda que en Windows Jellyfin **no detecta cambios al instante** en las carpetas: tras copiar archivos a mano hay que escanear.

---

## "Permission denied" / las aplicaciones no pueden escribir en las carpetas

En el archivo `.env` cambia `PUID=0` y `PGID=0`, y aplica:

```powershell
docker compose up -d
```

Comprueba además que la carpeta de `MEDIA_DIR` existe y que no es de solo lectura (clic derecho → *Propiedades*).

---

## Docker da error al arrancar o `docker` no se reconoce

- Abre **Docker Desktop** y espera a que el icono de la ballena indique que está funcionando.
- Si dice que no puede arrancar el motor: comprueba que la **virtualización está activada** en la BIOS y que WSL 2 está instalado (`wsl --status`).
- Cierra y vuelve a abrir PowerShell tras instalar Docker.

---

## No sé la contraseña de qBittorrent

El usuario es `admin`. La contraseña es temporal y aparece en los registros mientras no pongas una fija:

```powershell
docker logs qbittorrent 2>&1 | Select-String -Pattern password
```

Para restablecerla, reinicia el contenedor (`docker compose restart qbittorrent`) y vuelve a mirar los registros. Ponla fija en *Opciones → WebUI → Autenticación*.

Si Radarr no puede conectar con qBittorrent aunque las credenciales son correctas, en qBittorrent, *Opciones → WebUI*, desmarca **Habilitar protección contra CSRF** y **Habilitar validación de cabecera Host**, y guarda.

---

## Las descargas son muy lentas

- Comprueba en qBittorrent que hay semillas y pares.
- Mira que no haya límites en *Opciones → Velocidad* ni el modo de límites alternativos (icono de la tortuga) activado.
- El puerto de conexiones entrantes (6881) mejora la velocidad si lo reenvías en el router a tu equipo. Es opcional y es el único puerto que se abre hacia internet; no hace falta para que el resto funcione.
- Un archivo *Remux* de 1080p pesa entre 20 y 40 GB: tarda horas aunque vaya bien. Elige versiones más ligeras (WEB-DL o Bluray) si te importa el espacio.

---

## No puedo entrar desde fuera con Tailscale

1. Tailscale debe estar activo en el servidor **y** en el otro dispositivo, con la misma cuenta. Compruébalo en https://login.tailscale.com/admin/machines.
2. Usa la IP `100.x.x.x` del servidor (`tailscale ip -4`) y el puerto, por ejemplo `http://100.64.12.34:8096`.
3. El servidor debe estar encendido y **sin suspender**, con la sesión de Windows iniciada y Docker Desktop abierto.
4. Comprueba que creaste las reglas del Firewall del [paso 10 de la guía](../windows/README.md).

---

## Un contenedor no arranca o se reinicia continuamente

```powershell
docker compose logs --tail 50 NOMBRE
```

Causas típicas: falta `MEDIA_DIR` en `.env`, la ruta no existe, el `.env` se llama en realidad `.env.txt`, o un puerto ya está ocupado por otro programa (cambia el número de la izquierda en `ports`, por ejemplo `"18096:8096"`).

Para ver quién usa un puerto:

```powershell
netstat -ano | findstr 8096
```

---

## Actualizar, reiniciar y copias de seguridad

Están explicados al final de la [guía de Windows](../windows/README.md).

Para reiniciar **todos** los programas cuando algo da error:

```powershell
docker compose restart
```



