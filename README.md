# Meet Notifier · distribución

Repositorio **público** de distribución de Meet Notifier (Diverger). El código de la app está en un repositorio privado; aquí solo se publica lo que las apps instaladas necesitan descargar sin iniciar sesión:

- **[`meet-patterns.json`](meet-patterns.json)**: los textos de la pantalla previa de Google Meet. Las apps lo descargan cada 6 horas. Si Google cambia una frase, se edita aquí, se sube `version` y se hace commit. Las apps lo recogen en unas horas, sin reinstalar.
- **[Releases](../../releases)**: los instaladores de cada versión (`.dmg` para Mac, `.exe` para Windows). Se publican automáticamente desde el repositorio privado al crear una etiqueta de versión.

## Instalar

Descarga la última versión desde [Releases](../../releases/latest):

- **Mac**: `Meet-Notifier-x.y.z-arm64.dmg` (Apple Silicon: M1, M2, M3…) o `…-x64.dmg` (Intel). Arrastra la app a **Aplicaciones**. Como no está firmada por Apple, la primera vez macOS dirá *"Apple no ha podido verificar…"*:
  1. Pulsa **OK / Done** (no "Trasladar a la papelera").
  2. Abre **Ajustes del Sistema → Privacidad y seguridad**, baja hasta **Seguridad** y pulsa **Abrir igualmente** junto a "Meet Notifier". Confirma con tu contraseña o Touch ID.
  3. Vuelve a abrir la app y pulsa **Abrir**. Solo hay que hacerlo la primera vez.

  Alternativa desde el terminal: `xattr -dr com.apple.quarantine "/Applications/Meet Notifier.app"`
- **Windows**: `Meet-Notifier-Setup-x.y.z.exe`. Si aparece el aviso de SmartScreen: **Más información → Ejecutar de todas formas**.

## Actualizaciones

- **Windows**: automáticas. La versión nueva se descarga en segundo plano y se aplica al reiniciar la app.
- **Mac**: la app avisa en la barra de menús ("Descargar la versión x.y.z") y abre esta página para descargarla.

Este repositorio no contiene credenciales ni código.
