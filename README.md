# Jmg SuiteMultimedia: audio multicanal 5.1 / 7.1 y vídeo, gratis y de código abierto

**Español** · [English](#english)

<img src="Jmg%20AudioProcesador%20Multicanal/jmg_software_logo.svg" alt="Jmg Software" width="320">

Dos programas gratuitos y de código abierto (GNU GPL v3) en una sola instalación, para Windows y Linux, para mejorar el **audio multicanal 5.1 y 7.1** y el **vídeo** de tus películas y series. Usan FFmpeg y **nunca modifican tus archivos originales**.

- **Jmg AudioProcesador Multicanal 1.6.5**: procesa, convierte, sincroniza y combina pistas de audio de 1.0 a 7.1: volumen, voces, graves, ecualización, dinámica, doblajes, Dolby Digital (AC3), E-AC3, DTS, TrueHD, FLAC, Opus...
- **Jmg VideoEncoder 1.5.5**: comprime y convierte vídeos a H.264, H.265 / HEVC, H.266 / VVC, AV1 y VP9 con el procesador o la tarjeta gráfica (NVIDIA, AMD, Intel), conservando todas las pistas de audio y los subtítulos. También DVD y Blu-ray.

Probado de verdad: con películas reales y escuchado en un receptor AV de cine en casa, en 7.1, 5.1, estéreo y mono.

## Vídeo tutorial

[![Tutorial de Jmg SuiteMultimedia en YouTube](https://img.youtube.com/vi/Qg61nox0Ox4/hqdefault.jpg)](https://youtu.be/Qg61nox0Ox4)

▶️ **[Ver el tutorial en YouTube](https://youtu.be/Qg61nox0Ox4)** (3 minutos, con subtítulos en 9 idiomas)

También doblado en: [Español](https://youtu.be/Qg61nox0Ox4) · [English](https://youtu.be/F5a_0C-4iZw) · [Français](https://youtu.be/wQW2m7Ejoco) · [Deutsch](https://youtu.be/gIqQqycyFZk) · [Português](https://youtu.be/fmZs9UNtxaI) · [Русский](https://youtu.be/j38NfoqlnSM) · [हिन्दी](https://youtu.be/h6ygC4n67YE) · [中文](https://youtu.be/h5cUSRnSc-g) · [日本語](https://youtu.be/51X65EwN1nw)

## Descarga

👉 **[Última versión](https://github.com/jmgsoftwaremultimedia/JmgSuiteMultimedia/releases/latest)**

| Archivo | Para |
|---|---|
| `JmgSuiteMultimedia_1.2.5_setup.exe` | Windows 10 / 11 (64 bits): instalador. Puedes elegir los dos programas (recomendado) o solo uno |
| `JmgSuiteMultimedia_1.2.5_portable.zip` | Windows sin instalar: descomprime y abre `Jmg SuiteMultimedia\Jmg SuiteMultimedia.exe` |
| `jmg-audioprocesador_1.6.5_all.deb` · `jmg-videoencoder_1.5.5_all.deb` | Linux (Debian, Ubuntu...): `sudo apt install ./jmg-videoencoder_1.5.5_all.deb` |

En Windows, FFmpeg va incluido (una sola vez para los dos programas): no hace falta instalar nada más. Los programas avisan cuando sale una versión nueva.

> **Descargas oficiales: solo aquí, en GitHub ([jmgsoftwaremultimedia](https://github.com/jmgsoftwaremultimedia/JmgSuiteMultimedia/releases/latest)), y en [Uptodown](https://jmg-suitemultimedia.en.uptodown.com/windows).** No lo descargues de otros sitios: una copia cambiada por otra persona puede traer virus. En la página de cada versión están las huellas SHA256 de sus archivos (y el `SHA256SUMS.txt`) para comprobar que son los nuestros.

> Algunos antivirus desconfían de los programas nuevos sin firma digital. Si te avisa, es un falso positivo: el código fuente está aquí.

## Jmg AudioProcesador Multicanal

Para quien cuida el sonido de sus películas en un equipo de cine en casa.

- **Multicanal de verdad, hasta 7.1**: lee y escribe 1.0, 2.0, 2.1, 3.1, 4.0, 4.1, 5.0, 5.1, 6.1, 7.0 y 7.1, con cada canal en su sitio (FL, FR, FC, LFE, BL, BR, SL, SR).
- **Dolby Atmos y DTS:X → 7.1**: extrae la pista multicanal 7.1 de base de un TrueHD Atmos (Blu-ray UHD) o de un DTS:X (su núcleo DTS-HD MA 7.1), para procesarla o convertirla. Los objetos y las alturas de Atmos y DTS:X no se conservan.
- **Formatos de salida**: Passthrough, Dolby Digital (AC3) con FFmpeg o con el codificador **Aften** (con sus opciones de flujo para el amplificador), E-AC3, DTS, TrueHD, AAC, Opus, FLAC, WAV (también un archivo por canal), RF64 y W64. En 7.1: FLAC, AAC, Opus, WAV, RF64 y W64.
- **Volumen**: master con anticlipping, volumen por canal, normalización EBU R128 (Loudnorm), DynAudNorm y SpeechNorm para los diálogos.
- **Voces y presencia**: subir la voz del canal central, música/ambiente, efectos y subwoofer; ecualizador de 3 bandas por grupo (frontales, central, traseros, laterales); separación de canales y suavizado digital.
- **Graves**: Bass Management y Double Bass, con su frecuencia de corte; procesado dinámico por grupo de canales.
- **Limpieza de audio**: reducir ruido, quitar clics y crujidos y reparar la saturación (clipping).
- **Upmix de estéreo a 5.1** con central y voces ajustables, y **downmix** de 7.1 o 5.1 a estéreo.
- **Sincronización**: cambio de framerate (25 ↔ 23,976 fps, con o sin cambio de tono), delay inicial, **delay automático** comparando con otra pista y **corrección por tramos** para pistas con cortes distintos.
- **Combinar pistas (doblajes)**: monta una pista nueva cogiendo cada canal de la pista que quieras (por ejemplo, la voz del doblaje en el central y la música y los efectos de la versión original), con los delays calculados solos, la EQ igualada y la voz original quitada de los frontales y traseros.
- **Visualización antes / después** de los seis u ocho canales, con escucha en estéreo o multicanal y un editor para subir o bajar el volumen de un trozo.
- **MKV con vídeo (remux)**: guarda la pista procesada junto al vídeo con subtítulos, capítulos, portadas y metadatos; busca la portada de la película en TMDB.

## Jmg VideoEncoder

- **Códecs de vídeo**: H.264, H.265 / HEVC, H.266 / VVC, AV1 y VP9, y para edición Apple ProRes 422 LT y Avid DNxHR HQ. Calidad constante o bitrate, una o dos pasadas.
- **Con la tarjeta gráfica**: NVIDIA (NVENC), AMD (AMF), Intel (QSV) y Vulkan, o con el procesador.
- **Imagen**: resolución, profundidad de color, desentrelazado, proporción, HDR10 conservado o pasado a SDR, vídeo logarítmico (S-Log, V-Log, C-Log) con LUT, brillo, contraste, saturación, tono, nitidez y quitar ruido, con vista antes / después; quitar bandas negras; 3D a 2D.
- **Audio**: cada pista en su formato (AC3 también con Aften, E-AC3, TrueHD, DTS, AAC, MP3, FLAC, Opus), con volumen por canal hasta 7.1, Double Bass, ecualizador, presencia, procesado dinámico, delay, framerate y corrección por tramos, con su visualización de ondas.
- **Subtítulos, capítulos y portada**; idioma, título, pista por defecto y forzada; subtítulos grabados en la imagen.
- **Recorte por tramos** con la imagen a la vista y **Combinar vídeos**: une trozos de varios vídeos en uno, con fundido entre trozos.
- **DVD y Blu-ray**: ripear e imágenes ISO (copias sin protección o ya descifradas, si la ley de tu país lo permite). **Extracción** de cada pista sin recomprimir.
- Contenedores MKV, MP4, MOV, AVI y WebM.

**Los dos programas**: interfaz en español e inglés, ayuda completa en 9 idiomas (español, inglés, francés, alemán, portugués, ruso, hindi, chino y japonés), botón **Auto** que mide la película y coloca los ajustes, deshacer y rehacer, presets compartidos, procesado por lotes con pausa y «al terminar» (apagar o suspender). Los botones «AudioProcesador» y «VideoEncoder» pasan los archivos de un programa al otro.

## En desarrollo

- Codificador propio de **E-AC3 (Dolby Digital Plus) 7.1**.
- Codificador de **TrueHD 7.1**.
- **DTS con pérdida a bajo bitrate**, hasta 7.1.

Saldrán cuando estén bien probados en receptores AV reales.

## Capturas

| | |
|---|---|
| ![Jmg SuiteMultimedia: elige un programa](capturas/1_suite.png) | ![Jmg AudioProcesador Multicanal: presencia y ecualizador](capturas/6_audioprocesador_presencia.png) |
| ![Jmg AudioProcesador Multicanal: visualización antes y después de los canales 5.1](capturas/7_audioprocesador_visualizacion.png) | ![Jmg AudioProcesador Multicanal: combinar pistas para un doblaje](capturas/8_audioprocesador_combinar.png) |
| ![Jmg AudioProcesador Multicanal: volumen y sincronización](capturas/5_audioprocesador.png) | ![Jmg AudioProcesador Multicanal: salida y remux a MKV](capturas/9_audioprocesador_salida.png) |
| ![Jmg VideoEncoder: códec de vídeo con NVIDIA, AMD o Intel](capturas/2_videoencoder.png) | ![Jmg VideoEncoder: pistas de audio](capturas/3_videoencoder_audio.png) |
| ![Jmg VideoEncoder: más opciones de imagen](capturas/4_videoencoder_opciones.png) | ![Jmg VideoEncoder: extracción sin recomprimir](capturas/10_videoencoder_extraccion.png) |

## Construirlo desde el código

Cada programa es un solo archivo, `main.pyw` (Python 3 con tkinter). Para hacer los paquetes en Windows:

1. Instala Python 3 (con `pyinstaller` y `tkinterdnd2`) y [Inno Setup](https://jrsoftware.org/isinfo.php).
2. Copia `ffmpeg.exe`, `ffprobe.exe` y `ffplay.exe` de una compilación GPL de 64 bits de [BtbN](https://github.com/BtbN/FFmpeg-Builds/releases) en `Jmg AudioProcesador Multicanal\bin`.
3. Ejecuta `Jmg SuiteMultimedia\construir_suite.bat`. El instalador, el portable y los .deb salen en `Jmg SuiteMultimedia\salida`.

## Licencia

Software libre bajo la licencia **GNU GPL v3** ([LICENSE](LICENSE)). Usa [FFmpeg](https://ffmpeg.org) (compilación de BtbN, GPL v3), [Aften](https://aften.sourceforge.net) (el codificador AC3, GNU LGPL 2.1) y un modelo de [rnnoise-models](https://github.com/GregorR/rnnoise-models). Los datos de las películas vienen de [TMDB](https://www.themoviedb.org); los programas usan su API, pero no están avalados ni certificados por TMDB. «Jmg AudioProcesador», «Jmg VideoEncoder», «Jmg SuiteMultimedia» y el logo Jmg Software son de su autor: las versiones modificadas deben usar otro nombre. Quien modifique el programa debe decir claramente que lo ha cambiado. Lo explica el archivo [NOTICE](NOTICE) (GPL v3, secciones 7e y 5a).

## Contacto y apoyo

- jmgsoftwaremultimedia@gmail.com
- Si te resulta útil, puedes apoyar el proyecto: [paypal.com/paypalme/JmgSoftware](https://www.paypal.com/paypalme/JmgSoftware)

Desarrollado por JMG (Jmg Software) con la ayuda de Claude, la inteligencia artificial de Anthropic.

---

<a name="english"></a>
## English: free multichannel 5.1 / 7.1 audio processor and GPU video encoder

Two free, open-source programs (GNU GPL v3) in a single installation, for Windows and Linux, to improve the **5.1 and 7.1 multichannel audio** and the **video** of your movies and series. They use FFmpeg and **never modify your original files**.

- **Jmg AudioProcesador Multicanal 1.6.5**: processes, converts, syncs and combines audio tracks from 1.0 to 7.1: volume, dialogue, bass, EQ, dynamics, dubbing, Dolby Digital (AC3), E-AC3, DTS, TrueHD, FLAC, Opus...
- **Jmg VideoEncoder 1.5.5**: compresses and converts videos to H.264, H.265 / HEVC, H.266 / VVC, AV1 and VP9 on the CPU or the graphics card (NVIDIA, AMD, Intel), keeping every audio track and subtitle. Also DVD and Blu-ray.

Really tested: with real movies, listened to on a home-theater AV receiver, in 7.1, 5.1, stereo and mono.

▶️ **[Watch the tutorial on YouTube](https://youtu.be/F5a_0C-4iZw)** (3 minutes, in English) · Other languages: [Español](https://youtu.be/Qg61nox0Ox4) · [English](https://youtu.be/F5a_0C-4iZw) · [Français](https://youtu.be/wQW2m7Ejoco) · [Deutsch](https://youtu.be/gIqQqycyFZk) · [Português](https://youtu.be/fmZs9UNtxaI) · [Русский](https://youtu.be/j38NfoqlnSM) · [हिन्दी](https://youtu.be/h6ygC4n67YE) · [中文](https://youtu.be/h5cUSRnSc-g) · [日本語](https://youtu.be/51X65EwN1nw)

### Download

👉 **[Latest version](https://github.com/jmgsoftwaremultimedia/JmgSuiteMultimedia/releases/latest)**: `JmgSuiteMultimedia_1.2.5_setup.exe` (Windows 10 / 11 installer: both programs or just one), `JmgSuiteMultimedia_1.2.5_portable.zip` (Windows, no install) or the `.deb` packages (Linux: `sudo apt install ./jmg-videoencoder_1.5.5_all.deb`). FFmpeg is included on Windows. The programs tell you when a new version is out.

> **Official downloads: only here on GitHub ([jmgsoftwaremultimedia](https://github.com/jmgsoftwaremultimedia/JmgSuiteMultimedia/releases/latest)) and on [Uptodown](https://jmg-suitemultimedia.en.uptodown.com/windows).** Do not download it from other sites: a copy changed by someone else may contain viruses. Each release page lists the SHA256 fingerprints of its files (and a `SHA256SUMS.txt`) so you can check they are ours.

> Some antivirus programs distrust new unsigned software. If yours complains, it is a false positive: the source code is here.

### Jmg AudioProcesador Multicanal

- **True multichannel, up to 7.1**: reads and writes 1.0 to 7.1 layouts, every channel in its place (FL, FR, FC, LFE, BL, BR, SL, SR).
- **Dolby Atmos and DTS:X → 7.1**: extracts the 7.1 bed from a TrueHD Atmos track (UHD Blu-ray) or from DTS:X (its DTS-HD MA 7.1 core), to process or convert it. Atmos and DTS:X objects and height channels are not kept.
- **Output formats**: Passthrough, Dolby Digital (AC3) with FFmpeg or with the **Aften** encoder (with its bitstream options for the AV receiver), E-AC3, DTS, TrueHD, AAC, Opus, FLAC, WAV (also one file per channel), RF64 and W64. In 7.1: FLAC, AAC, Opus, WAV, RF64 and W64.
- **Volume**: master with anti-clipping, per-channel volume, EBU R128 normalization (Loudnorm), DynAudNorm and SpeechNorm for dialogue.
- **Dialogue and presence**: raise the center-channel voice, music/ambience, effects and subwoofer; 3-band EQ per group (fronts, center, surrounds, sides); channel separation and digital smoothing.
- **Bass**: Bass Management and Double Bass with crossover frequency; dynamic processing per channel group.
- **Audio cleanup**: noise reduction, declick and declip.
- **Stereo to 5.1 upmix** and **downmix** from 7.1 or 5.1 to stereo.
- **Sync**: framerate change (25 ↔ 23.976 fps, with or without pitch change), initial delay, **automatic delay** against another track and **fix by parts** for tracks with different cuts.
- **Combine tracks (dubbing)**: build a new track taking each channel from the track you want (for example the dubbed voice in the center and the original music and effects), with delays calculated automatically, matched EQ and the original voice removed from the fronts and surrounds.
- **Before / after waveform view** of all channels, stereo or multichannel playback, and an editor to raise or lower the volume of a section.
- **MKV with video (remux)**: keeps subtitles, chapters, covers and metadata; finds the movie poster on TMDB.

### Jmg VideoEncoder

- **Video codecs**: H.264, H.265 / HEVC, H.266 / VVC, AV1, VP9, Apple ProRes 422 LT and Avid DNxHR HQ. Constant quality or bitrate, one or two passes.
- **GPU encoding**: NVIDIA (NVENC), AMD (AMF), Intel (QSV) and Vulkan, or the CPU.
- **Picture**: resolution, bit depth, deinterlacing, aspect ratio, HDR10 kept or tone-mapped to SDR, log video (S-Log, V-Log, C-Log) with LUT, brightness, contrast, saturation, hue, sharpness and denoise with before / after preview; black-bar removal; 3D to 2D.
- **Audio**: every track in its own format (AC3 also with Aften, E-AC3, TrueHD, DTS, AAC, MP3, FLAC, Opus), per-channel volume up to 7.1, Double Bass, EQ, presence, dynamics, delay, framerate and sync fix by parts, with waveform view.
- **Subtitles, chapters and cover**; language, title, default and forced flags; burned-in subtitles.
- **Trimming by parts** with the picture in view and **Combine videos** with crossfades.
- **DVD and Blu-ray**: ripping and ISO images (unprotected or already decrypted copies, where the law allows it). **Extraction** of every stream without re-encoding.
- MKV, MP4, MOV, AVI and WebM.

**Both programs**: Spanish and English interface, full help in 9 languages, **Auto** buttons that measure the movie and set the controls, undo / redo, shared presets, batch queue with pause and «when done» (shut down or sleep).

### In development

- Our own **E-AC3 (Dolby Digital Plus) 7.1** encoder.
- A **TrueHD 7.1** encoder.
- **Lossy low-bitrate DTS** up to 7.1.

They will be released once they are well tested on real AV receivers.

### Build from source

Each program is a single file, `main.pyw` (Python 3 with tkinter). Install Python 3 (with `pyinstaller` and `tkinterdnd2`) and Inno Setup, copy `ffmpeg.exe`, `ffprobe.exe` and `ffplay.exe` from a 64-bit GPL build by BtbN into `Jmg AudioProcesador Multicanal\bin`, and run `Jmg SuiteMultimedia\construir_suite.bat`.

### License

Free software under the **GNU GPL v3** ([LICENSE](LICENSE)). Uses FFmpeg (BtbN build, GPL v3), Aften (AC3 encoder, GNU LGPL 2.1) and an rnnoise-models model. Movie data from TMDB; the programs use the TMDB API but are not endorsed or certified by TMDB. «Jmg AudioProcesador», «Jmg VideoEncoder», «Jmg SuiteMultimedia» and the Jmg Software logo belong to their author: modified versions must use another name. Anyone who modifies the program must clearly say that it has been changed. See the [NOTICE](NOTICE) file (GPL v3, sections 7e and 5a).

Contact: jmgsoftwaremultimedia@gmail.com · Support: [paypal.com/paypalme/JmgSoftware](https://www.paypal.com/paypalme/JmgSoftware)

Developed by JMG (Jmg Software) with the help of Claude, Anthropic's AI.
