# Compilar RadioMixAI APK sin instalar Android Studio

Este proyecto incluye un workflow de GitHub Actions para compilar una APK debug automáticamente.

1. Crear un repositorio en GitHub y subir el contenido de este ZIP (descomprimido) al repositorio.
2. En GitHub, abrir la pestaña **Actions**.
3. Esperar a que termine el workflow **Build RadioMixAI APK** (se ejecuta al subir a `main`, o manualmente con Run workflow).
4. Abrir el resultado terminado y descargar el artifact **RadioMixAI-debug-apk**.
5. Descomprimir el artifact y pasar `app-debug.apk` al Android para instalarlo.

Esta APK debug es para pruebas e instalación personal. Para publicar en Google Play hay que generar un AAB release firmado, completar pruebas y ficha, y cumplir los requisitos de Play Console. No publicar esta APK debug.
