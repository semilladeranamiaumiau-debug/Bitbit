# Bitbit para Android (APK)

## Opción fácil: que GitHub construya el APK por ti (sin instalar nada)
1. Crea una cuenta gratis en github.com y un repositorio nuevo.
2. Pulsa "Add file" > "Upload files" y sube TODO el contenido de esta carpeta
   (incluida la carpeta oculta `.github`; si no se ve, actívala en tu explorador de archivos).
3. Ve a la pestaña "Actions": se ejecutará "Construir APK" (tarda unos 5 minutos).
4. Cuando tenga el check verde, entra y descarga "Bitbit-APK" al final de la página.
5. Descomprime, pasa `app-debug.apk` a tu teléfono y ábrelo
   (Android te pedirá permitir "instalar apps de origen desconocido").

## Opción con tu computador (Android Studio)
1. Instala Node.js y Android Studio.
2. En esta carpeta ejecuta:
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
3. En Android Studio: Build > Build APK(s).

## Cambiar el juego
Todo el juego está en `www/index.html`. Si lo editas, vuelve a subirlo
(o ejecuta `npx cap sync android`) y se genera un APK nuevo.
