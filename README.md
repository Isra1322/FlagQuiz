# Flag Quiz 🏳️

Aplicación móvil para Android desarrollada en Java donde pones a prueba tus conocimientos de geografía adivinando a qué país pertenece cada bandera.

---

## ¿Cómo funciona la app?

- **Partidas de 10 banderas:** En cada ronda se muestran 10 banderas elegidas al azar.
- **Respuesta inmediata:**
  - Si **aciertas**, aparece el nombre del país y pasas automáticamente a la siguiente bandera.
  - Si **fallas**, la bandera vibra en pantalla y puedes seguir intentando hasta encontrar la respuesta correcta.
- **Resultado final:** Al completar las 10 banderas, la app muestra tu total de intentos y tu porcentaje de aciertos, con un botón para volver a jugar.
- **Opciones personalizables (Settings):** Desde el menú de configuración puedes ajustar:
  - **Cantidad de opciones:** mostrar **2, 4, 6 u 8** botones de respuesta (por defecto 4).
  - **Regiones del mundo:** elegir qué continentes/regiones incluir (*África, Asia, Europa, Norteamérica, Oceanía y Sudamérica*).

---

## Requisitos mínimos

- **Android Studio** (para abrir, compilar y ejecutar el proyecto fácilmente).
- Un dispositivo o emulador con **Android 7.0 (API 24)** o superior.

---

## Cómo ejecutarla rápido

### 1. Clonar y abrir el proyecto
1. Descarga o clona este repositorio.
2. Ábrelo en **Android Studio** (`File > Open`) y espera a que Gradle termine de sincronizar.

---

### Opción A: En un teléfono Android (con cable USB)

1. **Activa las opciones de desarrollador en tu teléfono:**
   - Ve a **Ajustes > Acerca del teléfono** y toca **7 veces** seguidas sobre **Número de compilación** (hasta que indique que ya eres desarrollador).
2. **Activa la depuración USB:**
   - Ve a **Ajustes > Sistema > Opciones de desarrollador** (la ubicación exacta puede variar según la marca) y activa **Depuración USB**.
3. **Conecta el teléfono a la PC** con el cable USB.
   - Si aparece una ventana en el teléfono preguntando *"¿Permitir depuración USB?"*, marca **Permitir siempre** y acepta.
4. En **Android Studio**, verifica que tu teléfono aparezca seleccionado en la barra superior y presiona **Run ▶** (`Shift + F10`).

---

### Opción B: En BlueStacks

1. Abre **BlueStacks**.
2. Entra a **Ajustes** (ícono de engranaje) > **Avanzado** y activa la opción **Android Debug Bridge (ADB)**.
   - Fíjate en la dirección/puerto que muestra debajo (normalmente es `127.0.0.1:5555`).
3. Abre la **Terminal** dentro de Android Studio (o PowerShell/CMD) y conecta BlueStacks ejecutando:
   ```bash
   adb connect 127.0.0.1:5555
   ```
   > *Nota: si la terminal dice que no reconoce `adb`, asegúrate de tener `platform-tools` del Android SDK en tu PATH, o ejecútalo desde `%LOCALAPPDATA%\Android\Sdk\platform-tools\adb.exe connect 127.0.0.1:5555`.*
4. En **Android Studio**, selecciona el dispositivo de BlueStacks en la barra superior y presiona **Run ▶** (`Shift + F10`).

---

### Opción rápida por terminal (si ya tienes el teléfono o BlueStacks conectado)

Si ya conectaste tu dispositivo por ADB y solo quieres compilar e instalar la app sin usar el botón Run:

```powershell
.\gradlew.bat installDebug
```
*(En Mac/Linux usa `./gradlew installDebug`)*.
