# EnfermeroYa para Android

Entrega v2026.12.16: acceso oficial con Google en Enfermero 0.1.11/código 12 y Paciente 0.1.7/código 8. Administración conserva exactamente su APK 0.1.9/código 10.

## Descargas

- [Enf.Enf.YA! — Enfermero](https://github.com/julioaleiva/enfermeroya-apk/releases/download/v2026.12.16/enfermeroya-enfermero.apk)
- [Pac.Enf.YA! — Paciente](https://github.com/julioaleiva/enfermeroya-apk/releases/download/v2026.12.16/enfermeroya-paciente.apk)
- [Ad.Enf.YA! — Administración](https://github.com/julioaleiva/enfermeroya-apk/releases/download/v2026.12.16/enfermeroya-admin.apk)
- [Notas de entrega](https://github.com/julioaleiva/enfermeroya-apk/releases/tag/v2026.12.16)

Google sirve para ingresar o registrarse. Correo y contraseña se conservan para cuentas existentes. Cada identidad tiene un único rol, validado por servidor; no cambian el legajo, la aprobación profesional ni las restricciones de deuda. Administración mantiene su acceso habitual.

Google real verificado en web y emulador Android para ambos roles, persistencia tras cierre del proceso y salida aislada entre apps. Administración autenticada verificada. Tipos, 57 comprobaciones MVP y 127 tests aprobados. Teléfono físico pendiente; no se presume validación exhaustiva de teclado/orientación/texto ampliado web. Ver GUIA_PRUEBAS.md.

Instalar como actualización sin desinstalar ni borrar datos. APK con JavaScript incluido, sin Metro; las funciones conectadas requieren Internet. Se conservan paquetes, nombres y firma histórica de pruebas Expo, no Google Play. Los archivos locales están en archivos/ (ignorados por Git) y se distribuyen mediante Releases. Metadatos en version.json y hashes en SHA256SUMS.txt. Releases anteriores conservadas.

Código: https://github.com/julioaleiva/EnfermeroYa/commit/ed25421
