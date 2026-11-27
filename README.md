# TACTIC-HUD Stadium HD Pro — Aplicación Android

Este repositorio genera una **APK instalable de Android**. No es solamente una PWA: incluye un proyecto Android nativo (Java) con una actividad `WebView` que empaqueta la aplicación web original dentro de `app/src/main/assets/www/`.

## Crear la APK usando GitHub Actions

1. Descarga y descomprime este ZIP en tu computadora.
2. Entra en https://github.com y crea un repositorio nuevo, por ejemplo `tactic-hud-android`.
3. Sube **todo el contenido de la carpeta `tactic-hud-android`** al nivel principal del repositorio. Debes ver `app/`, `build.gradle`, `settings.gradle` y `.github/` directamente en la página principal del repositorio.
4. Abre la pestaña **Actions**. Si GitHub pregunta si deseas habilitar workflows, confirma.
5. El workflow **Build Android APK** se ejecuta automáticamente al subir los archivos. También puedes abrirlo y pulsar **Run workflow**.
6. Cuando termine correctamente, abre la ejecución y baja hasta **Artifacts**.
7. Descarga `TACTIC-HUD-Pro-APK.zip`, descomprímelo e instala `app-debug.apk` en tu teléfono Android.

## Características de la app

- Aplicación Android instalable con icono y nombre propios.
- Interfaz a pantalla completa e interacción táctil.
- JavaScript, almacenamiento local del navegador y aceleración por hardware habilitados.
- Contenido web incluido dentro del APK.
- Compatible desde Android 6.0 (API 23).

## Requisito de conexión

El HTML original utiliza Tailwind CSS, Three.js y Google Fonts desde CDN. Por eso, la aplicación necesita Internet para cargar esos recursos externos. La interfaz y los archivos principales sí están empaquetados en la APK; esta versión no descarga la app desde un sitio web.

## Identificadores y versión

- Nombre: TACTIC-HUD Pro
- Paquete Android: `com.tactichud.stadiumpro`
- Versión: `1.0.0`
- APK de depuración: `app/build/outputs/apk/debug/app-debug.apk`
