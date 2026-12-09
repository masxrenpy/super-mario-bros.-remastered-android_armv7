# Notas de la release / Release notes
Super Mario Bros. Remastered - Android 32-bit (unofficial)

> Los datos entre `<...>` los rellena el workflow solos al crear el borrador (version, etiqueta, SHA-256, certificado).
> Fields in `<...>` are filled in automatically by the workflow when it creates the draft.

---

## English (this is the text published on GitHub)

**Unofficial 32-bit (armeabi-v7a) build** of the Android port of *Super Mario Bros. Remastered*, for older Android devices that cannot run the 64-bit builds. It is not made, endorsed or supported by the original authors or by Nintendo. If your device is 64-bit, use the original 64-bit builds instead.

### Before you install
- You must provide your own Super Mario Bros. ROM file; the game asks you to select it. The ROM is not included.
- Requires Android API level `<min sdk>` or newer, 32-bit ARM (armeabi-v7a).
- Enable "install unknown apps" for your browser or file manager to install the APK.
- Builds are signed with one fixed key, so future releases update over this one. Test builds from earlier (different signature) must be uninstalled first.

### Differences from the 64-bit build
- Only the armeabi-v7a library is included (no arm64).
- Renderer: gl_compatibility.
- New installs start with drop shadows off and the original pixel-perfect rendering mode, which run much faster on low-end devices. Both can be changed in the Video settings.
- The animated-sprite script is cheaper to run (same behaviour, less work per frame).
- Brick-block sprites now stop animating while their block is off screen, instead of running all the time. This makes levels with hundreds of bricks faster.
- Animated GIF icons for resource packs are disabled (the GIF extension has no 32-bit version).
- The shader pre-bake step is turned off for this build.
- Includes an on-device crash reporter: if the app closes unexpectedly, the next launch shows a report you can copy and attach to a bug report. Holding 3 fingers on the screen for 2 seconds shows the current log.

### Performance
Measured with the built-in FPS meter on one device (Redmi 9A: Helio G25, PowerVR GE8320, Android 10, 32-bit), following roughly the same route each time. Results vary with the device and with how you play.

| Level | Average FPS before | Average FPS after |
|---|---|---|
| SMB1 1-2 (underground) | 35.2 - 36.4 | 39.7 |
| SMB1 4-2 (underground) | 25.5 - 27.7 | 31.5 |
| SMB1 4-1 | 51.7 - 53.3 | 54.8 |

"Before" is the range of four earlier runs without the brick-block change; "after" is a single run with it. The levels with many brick blocks were the slowest; they are still not as smooth as the lighter levels.

### Known limitations
- Underground levels with many blocks (for example 4-2 underground) still run below 60 FPS on low-end devices.
- Brief freezes (a fraction of a second, up to about one second) can happen a few times per session.
- Resource pack GIF icons are not shown.

### Source code and license
Licensed under GPL-3.0, like the project it is based on. The exact source of this release is the tag `<tag>` of this repository, built with the workflow in `.github/workflows/android-32bit.yml`, which applies the changes listed above at build time.

### Credits
- Super Mario Bros. Remastered by [JoeMama](https://github.com/JHDev2006) and [its contributors](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/graphs/contributors).
- Android port by [mircey](https://github.com/mircey/super-mario-bros.-remastered-android); this build is based on [mircowuffwuff/super-mario-bros.-remastered-android](https://github.com/mircowuffwuff/super-mario-bros.-remastered-android).
- 32-bit Godot export libraries from [mircey/Godot-Android-Export-Template-libs](https://github.com/mircey/Godot-Android-Export-Template-libs).

### Verify the download
SHA-256 of the APK: `<sha-256>`
Signing certificate SHA-256: `<certificate sha-256>`

---

## Español

**Version NO oficial de 32 bits (armeabi-v7a)** del port de Android de *Super Mario Bros. Remastered*, para dispositivos Android antiguos que no pueden usar las versiones de 64 bits. No esta hecha, respaldada ni soportada por los autores originales ni por Nintendo. Si tu dispositivo es de 64 bits, usa las versiones originales de 64 bits.

### Antes de instalar
- Debes aportar tu propio archivo ROM de Super Mario Bros.; el juego te pide seleccionarlo. La ROM no esta incluida.
- Requiere Android API `<min sdk>` o superior, ARM de 32 bits (armeabi-v7a).
- Activa "instalar apps desconocidas" para tu navegador o administrador de archivos.
- Las versiones se firman con una sola clave fija, asi que las proximas se instalan encima de esta. Las versiones de prueba anteriores (otra firma) hay que desinstalarlas primero.

### Diferencias con la version de 64 bits
- Solo incluye la biblioteca armeabi-v7a (sin arm64).
- Motor grafico: gl_compatibility.
- Las instalaciones nuevas empiezan con las sombras apagadas y el modo grafico original, que van mucho mas rapido en dispositivos modestos. Ambos se pueden cambiar en los ajustes de video.
- El script de los sprites animados trabaja menos (mismo comportamiento, menos trabajo por fotograma).
- Los sprites de los bloques de ladrillo dejan de animarse mientras su bloque esta fuera de pantalla, en vez de funcionar siempre. Esto acelera los niveles con cientos de ladrillos.
- Los iconos GIF animados de los paquetes de recursos estan desactivados (la extension GIF no tiene version de 32 bits).
- El paso de precompilado de shaders esta desactivado en esta version.
- Incluye un reporte de fallos en el dispositivo: si la app se cierra de forma inesperada, al abrirla de nuevo muestra un reporte que puedes copiar y adjuntar. Mantener 3 dedos en la pantalla durante 2 segundos muestra el registro actual.

### Rendimiento
Medido con el medidor de FPS integrado en un solo dispositivo (Redmi 9A: Helio G25, PowerVR GE8320, Android 10, 32 bits), siguiendo mas o menos la misma ruta cada vez. Los resultados varian segun el dispositivo y como se juegue.

| Nivel | FPS promedio antes | FPS promedio despues |
|---|---|---|
| SMB1 1-2 (subterraneo) | 35.2 - 36.4 | 39.7 |
| SMB1 4-2 (subterraneo) | 25.5 - 27.7 | 31.5 |
| SMB1 4-1 | 51.7 - 53.3 | 54.8 |

"Antes" es el rango de cuatro pruebas previas sin el cambio de los bloques; "despues" es una sola prueba con el cambio. Los niveles con muchos ladrillos eran los mas lentos y todavia no van tan fluidos como los ligeros.

### Limitaciones conocidas
- Los niveles subterraneos con muchos bloques (por ejemplo 4-2 subterraneo) siguen por debajo de 60 FPS en dispositivos modestos.
- Pueden ocurrir pausas breves (una fraccion de segundo, hasta cerca de un segundo) unas pocas veces por sesion.
- Los iconos GIF de los paquetes de recursos no se muestran.

### Codigo fuente y licencia
Licencia GPL-3.0, igual que el proyecto en el que se basa. El codigo exacto de esta release es la etiqueta `<tag>` de este repositorio, compilado con el workflow de `.github/workflows/android-32bit.yml`, que aplica en la compilacion los cambios listados arriba.

### Creditos
- Super Mario Bros. Remastered, de [JoeMama](https://github.com/JHDev2006) y [sus colaboradores](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/graphs/contributors).
- Port de Android de [mircey](https://github.com/mircey/super-mario-bros.-remastered-android); esta version se basa en [mircowuffwuff/super-mario-bros.-remastered-android](https://github.com/mircowuffwuff/super-mario-bros.-remastered-android).
- Bibliotecas de exportacion de Godot de 32 bits de [mircey/Godot-Android-Export-Template-libs](https://github.com/mircey/Godot-Android-Export-Template-libs).

### Verificar la descarga
SHA-256 del APK: `<sha-256>`
SHA-256 del certificado de firma: `<sha-256 del certificado>`
