# Cronómetro de Intervalos (Android)

App Android que empaqueta el cronómetro web (`app/src/main/assets/index.html`) en un WebView.

- Cada push a `main` compila el APK con GitHub Actions y lo publica en **Releases**.
- Para instalar o actualizar: abrir la última Release desde el celular y descargar el `.apk`.
- Para cambiar el cronómetro, editar `app/src/main/assets/index.html`.

El APK se firma con una clave fija (`app/debug.keystore`) para que cada versión se instale encima de la anterior. No sirve para publicar en Google Play.
