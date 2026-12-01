> **Español:** [README.md](README.md) · **English:** [README.en.md](README.en.md)

# PES 2013 PS3 — Copa Movistar 2013 (Liga Peruana) — Pack completo

**Option File + Data Pack 5.00 PS3** para jugar la **Liga Máster con Alianza Lima** (o cualquier equipo peruano) con plantiles coherentes, kits, escudos y estadios peruanos.

Probado y funcionando en **HEN 3.5.0 / HFW 4.93** (diciembre 2026). Debería funcionar en cualquier HEN 4.84–4.93 y CFW.

**Descarga:** [Archive.org](https://archive.org/details/pes-2013-ps3-copa-movistar-2013-pack-blus31029) · [GitHub Releases v1.0.0](https://github.com/AnthonyLzq/pes2013-ps3-copa-movistar-pack/releases/download/v1.0.0/PES2013_PS3_CopaMovistar2013_LigaPeruana_BLUS31029.zip)

## Qué incluye

El bundle completo (zip, ~328 MB) está en [Releases](../../releases) e incluye:

| Archivo | Qué es |
|---|---|
| `01_DataPack_5.00_PS3/PS3_DLC5.0.rar` | Data Pack 5.00 **específico de PS3** (168 MB) |
| `02_OptionFile_CopaMovistar/OF_copa_movistar_v2013_dlc5.rar` | Option File de diegonm10 (PeSoccerWorld): 757 carpetas de guardado con la base de edición completa, kits, estadios y 19 equipos exportables (TM01 = Alianza Lima) |
| `03_webMAN_MOD/webMAN_MOD_1.47.50_Installer.pkg` | Para instalar por FTP desde la PC (opcional: también sirve USB + multiMAN) |
| `CHECKSUMS.txt` | SHA-256 de los tres archivos |
| `README.txt` | La guía de instalación (también está acá abajo) |

Logra: Copa Movistar 2013 completa (los 18 equipos), Premier League, Ligue 1, Serie A, Eredivisie, Liga BBVA, Liga ZON Sagres y Bundesliga licenciadas, Brasileirão, estadios peruanos (Monumental, Matute, Nacional, Alberto Gallardo, Garcilaso…) y la Selección de Perú actualizada.

## Requisitos

- PS3 con **HEN** habilitado (HFW 4.84–4.93) o CFW
- PES 2013 **BLUS31029** (versión americana) actualizado al **parche 1.04**
- ~800 MB libres en el HDD interno

## Instalación (el orden importa — leer hasta el final)

### Paso 1 — Data Pack 5.00 PS3

Extraé `PS3_DLC5.0.rar` → `dt0f.img` y copialo a:

```
/dev_hdd0/game/BLUS31029_DOWNLOAD/USRDIR/
```

(USB con multiMAN o FTP con webMAN MOD, lo que prefieras; si la carpeta no existe, creala con ese nombre exacto.)

> ⚠️ **ADVERTENCIA CRÍTICA**: los Data Pack de PC (los de pespatchs/ModDB, 168.570.880 bytes) **NO funcionan en PS3** — el juego no los reconoce (probado). El archivo correcto de PS3 pesa **168.370.176 bytes**. No los mezcles.

### Paso 2 — Option File

Extraé `OF_copa_movistar_v2013_dlc5.rar` → carpeta `PS3/SAVEDATA/` con ~750 carpetas `BLUS31029*`. Copialas **todas** a:

```
/dev_hdd0/home/<TU_USUARIO>/savedata/
```

(el usuario con el que jugás al PES).

### Paso 3 — Rebuild Database (obligatorio)

Sin este paso el juego **no ve** los archivos copiados a mano. Con HEN habilitado:

```
Network → Hybrid Firmware Tools → Service Tools → Rebuild Database
```

Puede tardar un rato si tenés muchos juegos. No la interrumpas.

### Paso 4 — Arrancar el juego

**Information → "Paquete de datos"** debe decir **5.00**.

> ⚠️ **Gotcha**: si cambiaste el Data Pack recién ahora, el juego **borra los datos de edición** al arrancar (comportamiento de PES 2013). Solución: con Information ya mostrando 5.00, volvé a copiar las carpetas del **Paso 2** y repetí el **Rebuild**. El orden que siempre funciona: **Data Pack primero, Option File después, Rebuild al final.**

### Paso 5 — Verificar

- Plantel de Alianza coherente (jugadores de Alianza en Alianza)
- La Copa Movistar aparece en el slot de "2ª división" (nombre cosmético que le puso el autor del OF — ahí está la liga peruana completa)
- Creá la **Liga Máster** y elegí **Alianza Lima** ⚽

## Notas

- **Verificación de archivos** (Mac/Linux): `shasum -a 256 -c CHECKSUMS.txt`. En Windows, cualquier verificador de hashes con los valores del txt.
- **No instales el Data Pack 6.00** más tarde: rompería el OF otra vez (está construido sobre DLC 5.00). Si algún día aparece un OF para DLC 6.00, recién ahí.
- **Copia europea (BLES01709)**: renombrá la carpeta a `BLES01709_DOWNLOAD` (truco de región documentado). Las carpetas de guardado vienen con prefijo BLUS31029 — puede requerir renombrarlas también (no probado).
- **Si el juego se traba al salir**: webMAN MOD tiene comandos web (`http://IP-DE-TU-PS3/quit.ps3` o `/restart.ps3`). Si no responde, reinicio físico con el botón Power; no se pierde nada.

## Créditos

- **Option File**: diegonm10 (foros [PeSoccerWorld](https://www.pesoccerworld.com), mayo 2013), basado en los trabajos de pesperufutbol (gigiogomez77), garlius (Bundesliga) y la comunidad peruana de edición.
- **Data Pack 5.00 PS3**: upload de we6wa6 (abril 2013), difundido por [paul2478](http://paul2478pesoptionfiles.blogspot.com/2013/05/data-pack-600.html).
- **webMAN MOD**: aldostools, Matsumot0, NzV & contributors.
- **Empaquetado y receta verificada**: diciembre 2026, HEN 3.5.0 / HFW 4.93.
