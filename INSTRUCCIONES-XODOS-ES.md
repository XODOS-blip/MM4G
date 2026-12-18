# MH4U EUR – XODOS (Android ARM64)

Proyecto basado en MH4UltimateDC. Este repositorio prepara el APK Android dedicado.
No contiene el juego, la actualización ni la biblioteca recompilada.

## 1. Crear el APK en GitHub

1. Crea un repositorio nuevo en tu cuenta de GitHub.
2. Sube TODO el contenido de esta carpeta a la rama `main` (no subas la carpeta exterior).
3. Abre **Actions**.
4. Selecciona **Android build**.
5. Pulsa **Run workflow** y espera a que termine.
6. En la ejecución, abre **Artifacts** y descarga `mh4u-port-android`.
7. Dentro estará `mh4u-port-android.apk`.

El APK se compila para `arm64-v8a`. La primera compilación sin secretos usa una clave de depuración.
Si luego compilas otra versión, Android podría pedir desinstalar la anterior antes de instalar la nueva.
No configures ni compartas claves de firma en el repositorio público.

## 2. Archivos europeos que necesitas conservar en tu dispositivo/PC

- Tu copia propia del juego europeo, normalmente `.3ds`, `.cci` o `.cxi`.
- Tu actualización europea v1.1.0 en `.cia` (título `0004000E00126100`).

No uses la actualización USA. Juego y actualización deben ser de la misma región.

## 3. Crear la biblioteca europea

Esto NO se hace en GitHub Actions. Según la guía del proyecto, se hace en un PC Windows, Linux o macOS usando las herramientas de la misma versión del repositorio y tu CIA europea:

```bash
python3 tools/build_game.py --dump "RUTA/A/TU/ACTUALIZACION_EUR_v1.1.0.cia" --android --fetch-compiler
```

En Windows puedes usar `py` en lugar de `python3`.

La biblioteca resultante para Europa se llama:

`build/game/recomp/android/0004000000126100.so`

Mantén esa biblioteca y los archivos generados en `build/` privados. No los subas a GitHub ni los incluyas en una publicación.

## 4. Instalar en Android

1. Instala el APK.
2. Abre la app y configura tu copia europea del juego.
3. Instala tu actualización europea v1.1.0 desde el menú de instalación CIA.
4. Copia `0004000000126100.so` a la carpeta `recomp/` de la carpeta de datos de usuario de la app, siguiendo la guía oficial del proyecto.
5. Inicia el juego y revisa el registro: debe indicar `running recompiled code from ...`.

## Importante

- Android está marcado como experimental por el proyecto.
- La guía del repositorio no certifica Android 16 ni tu modelo T50.
- El soporte europeo fue probado de forma limitada; no hay garantía de que todas las misiones, rendimiento o funciones en línea funcionen.
- El APK por sí solo no incluye el juego ni la actualización.
- No subas ROM, CIA, claves, bibliotecas de juego ni archivos extraídos del juego a GitHub.
- Consulta `docs/PLAYING.md`, sección **Android (experimental)**, y `docs/LEGAL.md` para las instrucciones y límites completos.
