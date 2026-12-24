# smojeFPGA cores for MiSTer

Database for the MiSTer *Downloader* / *update_all*.

## Contents

| Core | Games | Source |
|---|---|---|
| NYNY | New York! New York! (Sigma and Gottlieb), Waga Seishun no Arcadia | [Arcade-NYNY_MiSTer](https://github.com/smojeFPGA/Arcade-NYNY_MiSTer) |

ROMs are not included.

## Installation

1. Download [downloader_smojeFPGA_MiSTer_smojeFPGA.zip](https://raw.githubusercontent.com/smojeFPGA/MiSTer_smojeFPGA/db/downloader_smojeFPGA_MiSTer_smojeFPGA.zip).
2. Extract the `.ini` file to the root of the MiSTer SD card, next to `downloader.ini`.
3. Run *update_all* (or *update*).

Or add these lines to the end of `downloader.ini`:

```ini
[smojeFPGA/MiSTer_smojeFPGA]
db_url = https://raw.githubusercontent.com/smojeFPGA/MiSTer_smojeFPGA/db/db.json.zip
```

---

## Instalación (español)

1. Descarga [downloader_smojeFPGA_MiSTer_smojeFPGA.zip](https://raw.githubusercontent.com/smojeFPGA/MiSTer_smojeFPGA/db/downloader_smojeFPGA_MiSTer_smojeFPGA.zip).
2. Extrae el archivo `.ini` en la raíz de la SD de MiSTer, junto a `downloader.ini`.
3. Ejecuta *update_all* (o *update*).

Las ROMs no se incluyen.
