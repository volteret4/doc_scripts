+++
title = 'MoverMusica'
weight = 6
+++

Ruta: `~/Scripts/Musica/MoverMusica/`

Conversión y traslado de archivos de audio entre carpetas/servidores.

Lo de la carpeta Mix (`mover_mix_playerctl.py`, revisión de calidad, renombrado, fecha original…) está en
[mover_mix/escritorio](https://github.com/volteret4/mover_mix/tree/main/escritorio).

| Script | Qué hace |
|---|---|
| `agrupar_descargas_flac.py` | Agrupa los FLAC sueltos de `~/Descargas` en carpetas `ARTISTA - ALBUM`. |
| `convert_to_flac16_44.py` | Analiza FLACs con `ffprobe` (sample rate, bits) y los reconvierte a 16-bit/44.1kHz cuando hace falta. |
| `convertir_mp3_320.sh` | Convierte una carpeta de FLAC a MP3 320kbps, pensado para subir el resultado a un VPS. |
| `Mover_torrents.sh` | Vigila `~/Descargas` y envía los `.torrent` encontrados por `rsync`/`ssh` a las carpetas *watch* de un tracker remoto (dietpi). |
| `NewPipe/add_item_to_playlist.sh` | Añade un vídeo a una playlist de NewPipe vía `adb` (marcado *WIP*, requiere el móvil conectado). |
