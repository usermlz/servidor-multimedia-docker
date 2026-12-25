# Configuración de las aplicaciones

Haz los pasos **en este orden**, porque algunos dependen de claves o datos que se crean en pasos anteriores.

**Regla de oro:** entre contenedores se usan **nombres de servicio**, nunca `localhost`.

| Para conectar con... | Usa |
|---|---|
| qBittorrent | `qbittorrent` puerto `8080` |
| Radarr | `radarr` puerto `7878` |
| Sonarr | `sonarr` puerto `8989` |
| Prowlarr | `prowlarr` puerto `9696` |
| Jellyfin | `jellyfin` puerto `8096` |

**Rutas dentro de los contenedores:** todo cuelga de `/data`.

| Carpeta | Ruta en los contenedores |
|---|---|
| Películas | `/data/Peliculas` |
| Series | `/data/Series` |
| Descargas | `/data/Descargas` |

Ve apuntando las **API Keys** que vayas obteniendo (Radarr, Sonarr y Jellyfin) en un bloc de notas.

---

## Paso 1. qBittorrent (cliente de descargas)

*(Omite este paso y los de Prowlarr si no vas a descargar nada.)*

1. Abre http://localhost:8080.
2. Usuario: `admin`. La contraseña es **temporal** y cambia en cada reinicio hasta que pongas una. Para verla:

   ```powershell
   docker logs qbittorrent 2>&1 | Select-String -Pattern password
   ```
3. Entra y pulsa el engranaje **Opciones** (*Tools → Options*).
4. Pestaña **Descargas** (*Downloads*), sección *Gestión de ahorro* (*Saving Management*):
   - **Modo de administración de torrent por defecto** (*Default Torrent Management Mode*): **Automático**.
   - **Ruta de guardado predeterminada** (*Default Save Path*): `/data/Descargas`.
   - **Utilice otra ruta para torrents incompletos**: déjalo desmarcado.
5. Pestaña **Conexión** (*Connection*):
   - **Puerto para conexiones entrantes**: `6881`.
   - **Usar UPnP / NAT-PMP**: desmárcalo (no funciona dentro de un contenedor).
6. Pestaña **WebUI**, sección *Autenticación*:
   - Pon tu usuario y una **contraseña fija**.
7. Baja y pulsa **Guardar**.

---

## Paso 2. Radarr (películas)

1. Abre http://localhost:7878.
2. Si te pide configurar la autenticación: **Authentication Method = Forms**, crea usuario y contraseña. Si no la pide, ve a *Settings → General → Security* y actívala igualmente.
3. **Carpeta raíz:** *Settings → Media Management → Root Folders → Add Root Folder* → `/data/Peliculas`.
4. En la misma pantalla, activa **Rename Movies** para que los archivos se nombren como espera Jellyfin.
5. **Cliente de descargas:** *Settings → Download Clients → +* → **qBittorrent**:
   - Name: `qBittorrent`
   - Host: `qbittorrent`
   - Port: `8080`
   - Username y Password: los que pusiste en el paso 1
   - Category: `radarr`
   - Pulsa **Test** (debe salir un check verde) y luego **Save**.
6. **API Key:** *Settings → General → Security → API Key*. Cópiala y guárdala como `API_RADARR`.

---

## Paso 3. Sonarr (series)

Igual que Radarr, cambiando lo siguiente:

1. Abre http://localhost:8989 y activa la autenticación (Forms).
2. **Carpeta raíz:** `/data/Series`.
3. Activa **Rename Episodes**.
4. **Cliente de descargas:** qBittorrent con host `qbittorrent`, puerto `8080`, tus credenciales y **Category: `sonarr`**.
5. **API Key:** cópiala y guárdala como `API_SONARR`.

---

## Paso 4. Prowlarr (indexadores)

1. Abre http://localhost:9696 y activa la autenticación (Forms).
2. **Conectar con Radarr:** *Settings → Apps → + → Radarr*:
   - Sync Level: **Full Sync**
   - Prowlarr Server: `http://prowlarr:9696`
   - Radarr Server: `http://radarr:7878`
   - API Key: `API_RADARR`
   - Pulsa **Test** y **Save**.
3. **Conectar con Sonarr:** *Settings → Apps → + → Sonarr*:
   - Prowlarr Server: `http://prowlarr:9696`
   - Sonarr Server: `http://sonarr:8989`
   - API Key: `API_SONARR`
   - **Cuidado:** comprueba que el campo del servidor dice `sonarr:8989` y no `radarr:7878` (error habitual al copiar el formulario).
   - **Test** y **Save**.
4. **Añadir indexadores:** menú principal **Indexers → + Add Indexer** (no el de *Settings*).
   - Prowlarr no trae ninguno configurado: eliges tú cuáles usar. Esta guía no recomienda ninguno.
   - Los **públicos** no piden cuenta. Los **privados** piden la API key o *passkey* de tu cuenta en ese sitio (se saca de su web, en tu perfil).
   - Rellena lo que pida, pulsa **Test** y **Save**.
   - **El tipo debe coincidir con tu cliente de descargas:** los indexadores de tipo *torrent* funcionan con qBittorrent. Los de tipo *usenet* necesitan un proveedor de pago y otro cliente (SABnzbd o NZBGet) que este repositorio no incluye.
5. Se sincronizan solos con Radarr y Sonarr. Compruébalo en *Radarr → Settings → Indexers*: deben aparecer con "(Prowlarr)" en el nombre. Si no, en Prowlarr: *Settings → Apps → Sync App Indexers*.

Los indexadores **solo se añaden en Prowlarr**, nunca en Radarr, Sonarr, Bazarr, qBittorrent ni Jellyfin.

---

## Paso 5. Jellyfin (reproductor)

1. Abre http://localhost:8096 y sigue el asistente inicial:
   - Idioma.
   - Crea tu usuario y contraseña.
   - **Añadir biblioteca → tipo Películas → Carpetas → +** → `/data/Peliculas`. Idioma de metadatos: Español, país España.
   - Repite con **Series** → `/data/Series`.
   - Termina el asistente.
2. Si saltaste el asistente: *Panel de control → Bibliotecas → Añadir biblioteca de medios*, con los mismos datos.
3. **Crear una API Key** para que Radarr y Sonarr avisen a Jellyfin: *Panel de control → (sección Avanzado) → Claves API → +*. Nombre `arr`. Copia la clave como `API_JELLYFIN`.
4. **Conectar Radarr:** *Settings → Connect → + → Emby / Jellyfin*:
   - Name: `Jellyfin`
   - Host: `jellyfin`, Port: `8096`
   - API Key: `API_JELLYFIN`
   - Activa **On Import**, **On Upgrade** y **Update Library** (y On Rename, si quieres).
   - **Test** y **Save**.
5. **Conectar Sonarr:** igual, en *Sonarr → Settings → Connect*.

---

## Paso 6. Bazarr (subtítulos)

1. Abre http://localhost:6767. En *Settings → General → Security* activa la autenticación (Forms) y pon usuario y contraseña.
2. **Conectar con Sonarr:** *Settings → Sonarr*:
   - Enabled: activado
   - Address: `sonarr`, Port: `8989`
   - API Key: `API_SONARR`
   - SSL desactivado, Base URL vacío
   - **Test** y **Save**.
3. **Conectar con Radarr:** *Settings → Radarr*: igual con `radarr`, `7878` y `API_RADARR`.
4. **Path Mappings:** déjalo **vacío**. Bazarr ve las carpetas con la misma ruta (`/data/...`) que Radarr y Sonarr, y un mapeo innecesario le impediría encontrar los archivos.
5. **Idiomas:** *Settings → Languages*:
   - En **Languages Filter** activa **Spanish** (y otros que quieras).
   - En **Languages Profiles → Add New Profile**: nombre `Español`, añade **Spanish** y guarda.
   - En **Default Settings** activa **Series** y **Movies** y elige el perfil `Español`.
   - **Save** (arriba a la derecha).
6. **Proveedores de subtítulos:** *Settings → Providers → +*. Recomendados para español:

   | Proveedor | Para qué | Cuenta |
   |---|---|---|
   | OpenSubtitles.com | El mayor catálogo | Sí, gratuita (límite diario) |
   | Subdivx | Castellano y latino, sobre todo películas | No |
   | Podnapisi | Respaldo | No |
   | Subtitulamos.tv | Series en español de España | No |

   Añade al menos dos y pulsa **Save**. Comprueba en *System → Providers* que todos salen en **Good**. Si OpenSubtitles da `AuthenticationError`, revisa usuario y contraseña (el usuario, no el email) y pulsa **Reset** en esa pantalla.
7. Espera un minuto: en el menú lateral, **Series** y **Movies** deben mostrar **LIVE** (no **DOWN**).

---

## Paso 7. Prueba completa con un archivo propio

Para comprobar toda la cadena sin descargar nada:

1. Copia una película tuya a la carpeta `Peliculas` de tu `MEDIA_DIR`, con este formato:

   ```
   Peliculas/Nombre (2019)/Nombre (2019).mkv
   ```

2. **Radarr:** *Movies → Add Movies → Import Existing Movies* (o *Library Import*), elige `/data/Peliculas`, confirma y pulsa **Import**.
3. **Bazarr:** espera un minuto o ve a *System → Tasks* y ejecuta **Update Movie List**. La película aparece en *Movies*. Pulsa la llave inglesa y asígnale el perfil `Español`; luego entra en la película y pulsa la lupa para buscar subtítulos.
4. **Jellyfin:** *Panel de control → Bibliotecas → Escanear todas las bibliotecas*. La película aparece con carátula; al reproducirla, elige **Español** en el menú de subtítulos.

Para series el flujo es igual con `Series/Nombre/Season 01/Nombre S01E01.mkv` y *Sonarr → Library Import*.

Si algo falla, mira [02-problemas-comunes.md](02-problemas-comunes.md).

---

## Paso 8. Probar el flujo automático de descargas (opcional)

Solo con contenido que tengas derecho a obtener, y con al menos un indexador funcionando en Prowlarr.

1. En Radarr: **Add New**, busca la película, elige:
   - Root Folder: `/data/Peliculas`
   - Monitor: *Movie Only*
   - Minimum Availability: *Released*
   - Quality Profile: *HD-1080p*
   - Marca **Start search for missing movie** y pulsa **Add Movie**.
2. Mira *Activity → Queue*. Cuando se envíe, debe aparecer el torrent en qBittorrent con la categoría `radarr`.
3. Si no encuentra nada automáticamente, entra en la película y pulsa **Interactive Search** (la lupa): muestra todas las versiones disponibles, con la columna **Protocol** (`torrent` o `usenet`) y el motivo de rechazo si lo hay. Pulsa el icono de descarga en la que quieras.
4. Al terminar, Radarr la renombra, la mueve a `/data/Peliculas/...`, avisa a Jellyfin y Bazarr busca los subtítulos.

---

## Paso 9. Seguridad: contraseñas en todos los paneles

Cualquier dispositivo de tu red local puede llegar a los paneles, así que comprueba que todos tienen contraseña:

| Programa | Dónde |
|---|---|
| Radarr, Sonarr, Prowlarr | *Settings → General → Security → Authentication: Forms* |
| Bazarr | *Settings → General → Security* |
| qBittorrent | *Opciones → WebUI → Autenticación* |
| Jellyfin | Se crea al hacer el asistente |

---

## Extra: preferir un idioma de audio en Radarr

Radarr no lee el idioma de la web del indexador: lo deduce del **nombre de la versión**. Para que prefiera el español:

1. *Settings → Custom Formats → +*. Nombre: `Español`.
2. Pulsa **+** para añadir una condición de tipo **Language**: Language = **Spanish**. Deja **desmarcada** la casilla *Except Language* (si la marcas, hace justo lo contrario).
3. Añade otra condición de tipo **Release Title** con esta expresión regular:

   ```
   \b(castellano|espa[ñn]ol|spanish|latino|dual|multi|spa|esp)\b
   ```

   (Sin *Required*: basta con que coincida una de las dos condiciones.)
4. **Save**.
5. *Settings → Profiles* → abre tu perfil (por ejemplo HD-1080p) → en **Custom Formats** pon al formato `Español` una puntuación alta (por ejemplo `100`) → **Save**.
6. En *Interactive Search* verás los formatos coincidentes en la columna **Formats**.

Si activas *Minimum Custom Format Score* = 100, solo aceptará versiones en español, y si no hay ninguna no descargará nada. Empieza sin mínimo.

---

## Extra: subtítulos desfasados

Prueba en este orden, de lo más fácil a lo más lento:

1. **Bazarr → la película → menú del subtítulo → Sync.**
2. **Elegir otro subtítulo:** en la película, **Manual**, descarga uno distinto y borra el malo. Muchas veces el subtítulo es de otra edición y ninguna sincronización lo arregla.
3. **Automatizar la sincronización:** *Settings → Subtitles → Automatic Subtitles Synchronization* → activa la sincronización, **Golden-Section Search** y sube *Max Offset Seconds*.
4. **A mano con `ffsubsync`** (se instala en Windows, no en Docker). Necesita Python y FFmpeg; en PowerShell:

   ```powershell
   winget install --id Python.Python.3.12 -e
   winget install --id Gyan.FFmpeg -e
   ```

   Cierra y abre PowerShell, y luego:

   ```powershell
   pip install ffsubsync
   ffs "Pelicula.mkv" -i "Pelicula.srt" -o "Pelicula.sync.srt"
   ```

   Si `pip install ffsubsync` falla al compilar una dependencia, usa los pasos 1 a 3. Para quedarte con el resultado, haz antes una copia del `.srt` original, renombra el `.sync.srt` sobre él y escanea la biblioteca en Jellyfin.



