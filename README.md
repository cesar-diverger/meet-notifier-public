# Meet Notifier · Diverger

Te avisa en cuanto la primera persona entra en tu reunión de Google Meet, con una ventana discreta y un botón para entrar. No depende de las notificaciones del navegador.

Este es el repositorio **público** de distribución. El código de la app está en un repositorio privado; aquí solo está lo que las apps instaladas necesitan descargar sin iniciar sesión:

- **[Releases](../../releases)**: los instaladores de cada versión (`.dmg` para Mac, `.exe` para Windows).
- **[`meet-patterns.json`](meet-patterns.json)**: los textos de la pantalla previa de Google Meet que la app reconoce (ver [Mantenimiento](#mantenimiento)).

Aquí no hay credenciales ni código.

---

## Instalar

Descarga la última versión desde **[Releases](../../releases/latest)**.

### Mac

1. Descarga el `.dmg` que corresponda a tu Mac:
   - **`…-Mac-Apple-Silicon.dmg`**: Mac con chip de Apple (cualquier chip M: M1, M2, M3…). Son casi todos los Mac desde finales de 2020.
   - **`…-Mac-Intel.dmg`**: Mac con procesador Intel (más antiguos).

   Para saber cuál tienes:  → **Acerca de este Mac**. Si pone **"Chip: Apple M…"**, es Apple. Si pone **"Procesador: … Intel …"**, es Intel.

   *(En las versiones 0.4.0 y 0.4.1 los archivos se llaman `…-arm64.dmg` (chip de Apple) y `…-x64.dmg` (Intel).)*

   Los `.zip` de la página son para las actualizaciones automáticas: no hace falta descargarlos.
2. Abre el `.dmg` y arrastra **Meet Notifier** a **Aplicaciones**.
3. Ábrela desde Aplicaciones. La primera vez macOS mostrará un aviso (ver [Avisos de macOS](#avisos-de-macos-son-normales)).

### Windows

1. Descarga **`Meet-Notifier-x.y.z-Windows.exe`** y ejecútalo. *(En versiones anteriores a la 0.4.2: `Meet-Notifier-Setup-x.y.z.exe`.)*
2. Si aparece **"Windows protegió su PC"** (SmartScreen): **Más información → Ejecutar de todas formas**.

### Primer uso (Mac y Windows)

Se abre un asistente de tres pasos:

1. **Tu cuenta de Google**: se abre una ventana de Chrome para que inicies sesión con tu cuenta de **Diverger** (no una personal: con un Gmail personal, Meet no muestra quién está en las reuniones de la empresa). Es un perfil de Chrome propio de la app, independiente del tuyo.
2. **Tu calendario**: se abre el navegador y Google te pide permiso para que *Meet Notifier* pueda **ver los eventos de tus calendarios** y tu **nombre y correo** (para no avisarte cuando el que entra en la reunión eres tú). Pulsa **Permitir**.
3. **Listo**: eliges si se abre al iniciar el ordenador, el sonido, con cuántos minutos de antelación vigila y si quieres un **aviso previo** ("Tienes una reunión en N minutos", desactivado por defecto).

Por si compartes pantalla, los avisos no muestran el nombre de la reunión: aparece solo si pulsas **Ver nombre de la reunión**.

Después, la app se queda en la **barra de menús** (Mac, arriba a la derecha) o en la **bandeja del sistema** (Windows, junto al reloj). Desde ahí puedes ver la próxima reunión, pausar los avisos, probar un aviso o abrir la configuración.

> **Requisito:** tener **Google Chrome** instalado. En Windows también sirve Microsoft Edge.

---

## Avisos de macOS (son normales)

La app no está firmada con una cuenta de desarrollador de Apple (de pago), y además usa Google Chrome por debajo. Por eso macOS muestra algunos avisos que con apps de la App Store no salen. **Son esperados**. Abajo tienes cada uno y, al final, un [resumen de qué pulsar](#resumen).

### 1. "Apple no ha podido verificar «Meet Notifier»…" (solo la primera vez)

macOS bloquea las apps descargadas de internet que no están verificadas por Apple.

1. Pulsa **OK / Done**. **No** pulses "Trasladar a la papelera".
2. Abre **Ajustes del Sistema → Privacidad y seguridad**, baja hasta la sección **Seguridad** y pulsa **Abrir igualmente** junto a "Meet Notifier". Confirma con tu contraseña o Touch ID.
3. macOS pregunta *"¿Abrir «Meet Notifier»?"* con tres botones: pulsa **Abrir igualmente** (el del medio) y confirma con tu contraseña o Touch ID.

Hay que hacerlo la primera vez **y después de cada actualización**: macOS trata cada versión descargada como una app nueva sin verificar.

Desde macOS 15 (Sequoia), el truco de clic derecho → Abrir ya no basta: hay que pasar por Ajustes del Sistema.

**Alternativa desde el Terminal** (quita la marca de "descargado de internet"):

```bash
xattr -dr com.apple.quarantine "/Applications/Meet Notifier.app"
```

### 2. "Meet Notifier quiere usar información confidencial guardada en «Meet Notifier Safe Storage» en tu llavero"

El permiso de lectura de tu calendario se guarda **cifrado en el llavero de tu Mac**, igual que hacen Chrome, Slack o Teams. "Meet Notifier Safe Storage" es la llave con la que la app cifra ese permiso: es suya y no da acceso a nada más.

- **Al instalar desde cero no sale**: la app crea su propia llave y macOS le deja usarla sin preguntar.
- **Puede salir al instalar una versión nueva** encima de la anterior. Sin firma de Apple, macOS puede considerar cada versión como un programa distinto.

Si sale: escribe la **contraseña con la que inicias sesión en tu Mac** y pulsa **Permitir siempre / Always Allow**. No volverá a preguntar hasta la siguiente versión.

Si pulsas "Denegar" por error, la app pedirá conectar de nuevo el calendario (Configuración → Calendario → Conectar).

### 3. En la pantalla de permiso de Google: "Consulta por qué no ves enlaces a la Política de Privacidad…"

Es normal en una app **interna** de la empresa: solo pueden usarla cuentas de Diverger y no tiene páginas legales publicadas. El único permiso que pide es **ver los eventos de tus calendarios** (solo lectura).

### 4. "¿Permitir que «…» busque dispositivos en redes locales?"

Pulsa **No permitir**. La app no necesita la red local: solo se comunica con Google por internet.

Si el aviso dice **"Electron"** en vez de "Meet Notifier", viene de una copia de desarrollo de la app, no de la instalada. Ciérrala.

### 5. "Se ha impedido que «Meet Notifier» modifique apps en tu Mac"

Suele salir **en la primera reunión después de instalar o actualizar**, cuando la app abre Chrome por primera vez. No tienes que hacer nada: ciérrala. La app abre Google Chrome sin ventana para leer la pantalla previa de Meet. Si Chrome intenta actualizarse mientras tanto, macOS se lo atribuye a Meet Notifier y lo bloquea. Chrome se actualizará cuando lo abras tú normalmente.

No le concedas el permiso de "Gestión de apps": la app no lo necesita. Es el actualizador de Google Chrome, que se pone en marcha cuando la app abre Chrome por debajo; puede seguir apareciendo de vez en cuando y es inofensivo.

### 6. Acceso al micrófono o a la cámara: depende de qué app lo pida

- **"Meet Notifier"** (o "Electron") → **No permitir**. Desde la 0.4.4 el propio aviso lo dice: *"Meet Notifier no usa el micrófono. Puedes denegar este permiso."* La app nunca usa el micrófono ni la cámara: lee la pantalla previa de Meet con dispositivos falsos y nunca entra en la reunión. El sonido del aviso es solo de salida.
- **"Google Chrome"** → **Permitir**. macOS guarda este permiso por aplicación: si se lo deniegas a Chrome, tampoco podrás hablar en tus reuniones normales de Meet en Chrome. Normalmente ya lo tendrás concedido y no saldrá.

Si te equivocas, se cambia en **Ajustes del Sistema → Privacidad y seguridad → Micrófono** (o **Cámara**, o **Red local**).

### Resumen

| Aviso | Qué pulsar |
|---|---|
| "Apple no ha podido verificar…" | **OK**, y luego Ajustes → Privacidad y seguridad → **Abrir igualmente** |
| Llavero "Meet Notifier Safe Storage" | Tu contraseña del Mac → **Permitir siempre** |
| Buscar dispositivos en la red local | **No permitir** |
| "Se ha impedido que modifique apps" (sobre todo en la primera reunión tras instalar o actualizar) | Nada: ciérrala |
| Micrófono / cámara para "Meet Notifier" | **No permitir** |
| Micrófono / cámara para "Google Chrome" | **Permitir** |

---

## Actualizaciones

- **Windows**: automáticas. La versión nueva se descarga en segundo plano y se instala al cerrar la app. En la bandeja aparece "Reiniciar para actualizar a la x.y.z" si quieres hacerlo en el momento.
- **Mac**: la app avisa en la barra de menús con **"Descargar la versión x.y.z…"**, que abre esta página. Descarga el `.dmg` nuevo y arrastra la app a Aplicaciones, sustituyendo la anterior. Puede salir el aviso del llavero ([punto 2](#2-meet-notifier-quiere-usar-información-confidencial-guardada-en-meet-notifier-safe-storage-en-tu-llavero)): pulsa **Permitir siempre**. Tus ajustes se conservan.

Sin firma de Apple, macOS no permite que una app se reemplace sola. Si algún día se firma, el Mac pasará a actualizarse automáticamente, como Windows.

---

## Privacidad

- **Todo se queda en tu ordenador.** No hay ningún servidor de Diverger ni de terceros.
- La app **solo ve lo que ves tú** al abrir el enlace de una reunión: la pantalla previa de Meet ("Ana está en esta llamada"). **Nunca entra en la reunión** ni te hace visible para los demás, y la cámara y el micrófono que usa son falsos.
- Del calendario solo **lee** tus eventos (título, hora y enlace de Meet), para saber qué vigilar.
- No accede a transcripciones, grabaciones, correos ni documentos.
- Para quitarle el acceso al calendario: [myaccount.google.com/connections](https://myaccount.google.com/connections) → *Meet Notifier* → Eliminar acceso.

---

## Problemas frecuentes

| Problema | Solución |
|---|---|
| "No se ha encontrado Google Chrome" | Instala Google Chrome (en Windows vale también Edge). |
| "Sin sesión" en Configuración y no aparece la ventana de Chrome al pulsar Volver a iniciar sesión | Lee el mensaje que aparece debajo. Si dice "Esperando…", la ventana está abierta: búscala en el Dock o la barra de tareas. Si no lo resuelves, pulsa **Copiar diagnóstico** (al final de Configuración, desde la 0.4.5) y envíalo a soporte. |
| La barra dice "Sesión de Google caducada" | Configuración → Cuenta de Google → **Volver a iniciar sesión**. |
| La barra dice "Calendario sin conectar" o "No se pudo leer el calendario" | Configuración → Calendario → **Conectar**. |
| No avisa de una reunión | Comprueba en la barra que no está **en pausa**, que la reunión tiene enlace de Meet en el calendario y que no la has **rechazado**. Los días con evento de "Fuera de la oficina", la app no avisa a propósito. |
| No avisa nunca, o Configuración dice que la cuenta no coincide | La sesión de Google de la app tiene que ser de la **misma cuenta que el calendario**. Configuración → Cuenta de Google → **Volver a iniciar sesión** y entra con tu cuenta de Diverger. |
| Avisa cuando solo ha entrado un bot de notas | Añádelo en Configuración → **Bots de notas**. |
| Quiero probar cómo es el aviso | Barra de menús / bandeja → **Probar aviso**. |
| Me avisa de que "ya hay gente" cuando el que ha entrado soy yo | Revisa en Configuración → **Tu nombre en Meet** que el nombre coincide con el que aparece en Meet. Si está vacío (versiones anteriores a la 0.4.3), escríbelo o desconecta y vuelve a conectar el calendario. |

---

## Mantenimiento

*(Para quien mantiene la app.)*

### Textos de Meet

[`meet-patterns.json`](meet-patterns.json) contiene, como expresiones regulares, las frases de la pantalla previa de Meet que la app reconoce ("Aquí no hay nadie más", "… está en esta llamada", etc.) y los nombres de los bots de notas.

**Si Google cambia una frase:**
1. Añádela al grupo que corresponda (`gente`, `vacia`, `fin`, `sinSesion`, `previa` o `bots`).
2. Sube el número de `version`.
3. Haz commit en `main`.

Las apps instaladas lo descargan cada 6 horas, lo validan y empiezan a usarlo **sin reinstalar nada**. Si el archivo tiene un error (JSON roto o una expresión mal escrita), las apps lo descartan y siguen con los textos anteriores.

### Versiones

Las *Releases* se publican automáticamente desde el repositorio privado al crear una etiqueta `vX.Y.Z`. El proceso está documentado allí, en `app/README.md`.
