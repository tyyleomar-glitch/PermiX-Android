# PermiX Android V1.2

Proyecto Android Studio que empaqueta la interfaz PermiX V1.1 como un APK WebView local y añade un puente Kotlin básico.

## Qué incorpora
- HTML local dentro de `app/src/main/assets/PermiX.html` (no necesita internet).
- `PermiXAndroid.getInstalledApps()` para importar las aplicaciones visibles al sistema.
- `PermiXAndroid.openPermissionSettings(packageName, permissionKey)` para abrir pantallas oficiales de ajustes.
- Conserva las funciones HTML de aplicaciones, sesiones, historial y exportación local.

## Límite importante de Android
PermiX NO puede conceder silenciosamente permisos de otras aplicaciones. Para notificaciones y acceso especial de superposición abre la pantalla oficial correspondiente; para permisos normales abre la ficha de la aplicación, donde el usuario puede revisar y cambiar lo que Android permita. La app no declara que un permiso quedó concedido solo porque se abrió Ajustes.

## Compilar
1. Descomprime el ZIP.
2. Abre la carpeta `PermiX_Android_V1.2` en Android Studio.
3. Espera la sincronización de Gradle (requiere conexión para descargar las herramientas).
4. Conecta un Android y pulsa Run, o usa Build > Build APK(s).
5. El APK de depuración suele quedar en `app/build/outputs/apk/debug/app-debug.apk`.

## Identificador
`com.permix.app`

## Nota de distribución
`QUERY_ALL_PACKAGES` se usa para que una instalación personal/sideload pueda enumerar aplicaciones instaladas. Google Play restringe este permiso y exige que el caso de uso cumpla su política. Para publicar en Play habría que revisar elegibilidad y probablemente sustituirlo por consultas limitadas de paquetes.

## Compilar desde el teléfono sin instalar un IDE
El proyecto incluye `.github/workflows/build-apk.yml` para compilar en GitHub Actions:
1. En el navegador del teléfono, inicia sesión en GitHub y crea un repositorio nuevo.
2. Sube el contenido de esta carpeta al repositorio (no subas el ZIP como único archivo: primero descomprímelo y sube los archivos/carpetas).
3. Abre la pestaña Actions del repositorio y ejecuta `Build PermiX APK` si no se ejecutó automáticamente.
4. Cuando termine correctamente, abre la ejecución y descarga el artefacto `PermiX-V1.2-debug-APK`.
5. Descomprime el artefacto descargado y toca `app-debug.apk` para instalarlo. Android puede pedir permitir instalaciones desde el navegador/gestor de archivos.
