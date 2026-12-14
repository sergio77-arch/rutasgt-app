# Rutas Sol del Norte — App de Android (APK)

Esta es la **versión nativa de Android** de su app de rutas. Es la misma app que ya
usa en el navegador, pero metida en un "envoltorio" (Capacitor) que le agrega el
**GPS en segundo plano**: graba el recorrido aunque la pantalla esté bloqueada o la
app no esté abierta.

> La misma carpeta sirve también como versión web. No se pierde nada de lo que ya tenía.

---

## Lo más fácil: compilar el APK en la nube (sin instalar Android Studio)

Usa **GitHub Actions**, un compilador gratis en la nube. Usted solo sube estos
archivos y descarga el APK ya hecho.

### Pasos

1. **Cree una cuenta gratis** en https://github.com (si no tiene).
2. **Cree un repositorio nuevo** (botón verde "New"). Puede ser **privado**.
   Póngale un nombre, por ejemplo `rutas-sol-del-norte`.
3. **Suba estos archivos** al repositorio, **respetando las carpetas**:
   - En la página del repo vacío, toque "uploading an existing file".
   - Arrastre todos los archivos y carpetas de este proyecto
     (`package.json`, `capacitor.config.json`, la carpeta `www`, la carpeta
     `.github`, etc.). Confirme con "Commit changes".
   - *Importante:* la carpeta `.github/workflows/android.yml` debe quedar con esa
     misma ruta, o no aparecerá el compilador.
4. Vaya a la pestaña **"Actions"** del repositorio. Si pide activarlo, acepte.
5. En la lista de la izquierda toque **"Compilar APK"** y luego el botón
   **"Run workflow"** → "Run workflow". Espere unos minutos (se pone un ✔ verde).
6. Abra la ejecución terminada y, abajo en **"Artifacts"**, descargue
   **"Rutas-Sol-del-Norte-APK"**. Es un `.zip`; ábralo y adentro está
   **`app-debug.apk`**.
7. **Pase el APK al teléfono** (WhatsApp, cable, correo) e instálelo:
   - Al abrir el APK, Android pedirá permitir "instalar apps de orígenes
     desconocidos". Actívelo.
8. **Abra la app** y, muy importante, dé los permisos de abajo.

---

## Permisos OBLIGATORIOS para que grabe en segundo plano

Sin esto, Android mata el GPS cuando bloquea la pantalla:

1. **Ubicación: "Permitir todo el tiempo"** (no solo "mientras la app está abierta").
   - Ajustes → Aplicaciones → Rutas Sol del Norte → Permisos → Ubicación → **Permitir todo el tiempo**.
2. **Quitar la optimización de batería** para esta app.
   - Ajustes → Batería → Optimización de batería → Rutas Sol del Norte → **No optimizar**.
   - En teléfonos **Xiaomi, Huawei, Honor, Oppo, Samsung** busque también
     "Inicio automático" / "Autostart" y actívelo, y en "Apps protegidas" / "Sin
     restricciones" agregue la app. Esas marcas son las más agresivas cerrando apps.
3. Mientras graba, verá una **notificación fija** ("Grabando el recorrido de la ruta").
   Es normal y necesaria: si la quita, se detiene el GPS.

---

## Alternativa: compilar en su computadora

Si prefiere hacerlo local, necesita **Node.js** y **Android Studio** instalados.

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
# El APK queda en: android/app/build/outputs/apk/debug/app-debug.apk
```

Para abrirlo en Android Studio y compilar desde ahí: `npx cap open android`.

---

## Notas técnicas (por si las necesita)

- **Capacitor 5** + plugin `@capacitor-community/background-geolocation`.
- `appId`: `com.coinosa.rutas` — cámbielo en `capacitor.config.json` si quiere otro.
- El APK que genera es de **prueba (debug)**: se instala directo, sirve para usarlo
  usted y su vendedor. Para subirlo a Google Play se necesita un APK/AAB **firmado**
  (otro paso que podemos hacer después).
- Los datos siguen guardándose en el teléfono; el respaldo funciona igual.

## Si el primer APK no compila

Es normal que la primera vez haya que ajustar una versión (del plugin o de
Capacitor), porque Android cambia seguido. Si el compilador marca error, cópieme el
mensaje de la pestaña "Actions" y se lo corrijo enseguida.
